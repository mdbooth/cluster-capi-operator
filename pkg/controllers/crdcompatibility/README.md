# CRD Compatibility Checker

## Overview

Reconciles `CompatibilityRequirement` custom resources. A requirement carries a
frozen copy of a CRD schema that a newer release expects; this controller turns
each requirement into the admission machinery that enforces it — a validating
webhook for object validation and a mutating webhook for object pruning — and
reports whether the cluster's current CRD is still compatible with the frozen
schema.

The controller owns only the requirement and the webhook configurations derived
from it. Schema comparison lives in `pkg/crdchecker`; the admission handlers live
in the child packages.

The checker is deliberately workload-agnostic: a requirement supplies the schema to
enforce and the selectors that bound enforcement, and this controller applies
exactly that. It has no knowledge of, and no dependency on, whatever operator
recorded the requirement. Object validation and pruning are bounded by the
requirement's `objectSchemaValidation` selectors, which are copied into the
generated webhook configurations verbatim and never widened
[`crdcompatibility_webhook.go:deepCopyLabelSelector`,
`objectvalidation/webhook.go:ValidatingWebhookConfigurationFor`,
`objectpruning/webhook.go:MutatingWebhookConfigurationFor`].

## Interface

- `NewCompatibilityRequirementReconciler(client) *CompatibilityRequirementReconciler`: constructor - [controller.go:NewCompatibilityRequirementReconciler]
- `CompatibilityRequirementReconciler`: controller struct holding the client, a Kubernetes clientset, and a resource cache - [controller.go:CompatibilityRequirementReconciler]
- `(*CompatibilityRequirementReconciler).SetupWithManager(ctx, mgr, opts...)`: registers the requirement webhook and controller, the field index, and the watches - [controller.go:SetupWithManager]
- `(*CompatibilityRequirementReconciler).Reconcile(ctx, req)`: reconciles the requirement and writes its status - [reconcile.go:Reconcile]
- `crdRequirementValidator`: admission validator for `CompatibilityRequirement` objects - [crdcompatibility_webhook.go:crdRequirementValidator]
- `finalizerName`: `compatibilityrequirement.operator.openshift.io/finalizer` - [finalizer.go:finalizerName]
- `[bindata](./bindata/README.md)`: generated embedded webhook manifests
- `[crdvalidation](./crdvalidation/README.md)`: CRD admission webhook validating CRDs against requirements
- `[index](./index/README.md)`: `status.crdName` field index shared by controller and webhooks
- `[objectpruning](./objectpruning/README.md)`: mutating webhook pruning fields absent from the compatibility schema
- `[objectvalidation](./objectvalidation/README.md)`: validating webhook validating custom resources against the compatibility schema

## Invariants

- The finalizer is set before any other work, and cleared only after both webhook configurations have been removed, so a requirement cannot disappear while its webhooks still exist - [reconcile.go:reconcileCreateOrUpdate]
- A webhook configuration of the same name that is not controlled by the requirement is a terminal `OwnershipConflict`: the controller refuses to take over an object it does not own - [reconcile.go:ensureObjectValidationWebhook]
- Removal only deletes webhook configurations the requirement controls, and deletion is a no-op when they are already gone - [reconcile.go:removeObjectValidationWebhook]
- Object validation is considered enabled when any of action, match conditions, namespace selector, or object selector is set; when disabled, both webhooks are removed - [reconcile.go:isObjectValidationWebhookEnabled]
- The requirement's `namespaceSelector`/`objectSelector` are copied verbatim into the generated webhook configuration, so the controller never widens the scope a requirement declares - [crdcompatibility_webhook.go:deepCopyLabelSelector]
- Nothing outside the requirement drives scope: enforcement covers only the object type named by `status.crdName` and only the namespaces/objects the requirement's selectors match - [objectvalidation/webhook.go:ValidatingWebhookConfigurationFor]
- Only YAML compatibility CRD data is supported; any other type is a terminal `ConfigurationError` - [reconcile.go:parseCompatibilityCRD]
- Compatibility is checked only when both the compatibility CRD and the live CRD are present; a missing live CRD is not an error at reconcile time - [reconcile.go:checkCompatibilityRequirement]
- Status is skipped while the object is being deleted and no longer carries the finalizer - [status.go:writeStatus]
- Conditions are `Admitted`, `Compatible`, and `Progressing`, each stamped with the object's observed generation and with `lastTransitionTime` preserved from the previous conditions - [status.go:writeStatus]
- Alongside the conditions the status records `status.crdName` from the compatibility CRD name while it is parsed, and `status.observedCRD` with the live CRD's UID and generation while the live CRD is present; both fields are omitted when their source is nil - [status.go:writeStatus]
- `Admitted` is true exactly when a compatibility CRD has been parsed - [status.go:getAdmittedCondition]
- `Compatible` distinguishes live-CRD-not-found, requirements-not-met, compatible-with-warnings, and compatible, in that precedence - [status.go:getCompatibleCondition]
- `Progressing` is `False` for terminal errors with the terminal reason, `True` with `TransientError` for retryable errors, and `False` with `UpToDate` on success - [status.go:getProgressingCondition]
- Requirement admission validates the compatibility CRD as a complete CRD after applying API-server defaults, and validates the generated webhook selectors and match conditions - [crdcompatibility_webhook.go:validateCompatibilitySchema]
- `requiredVersions` may add versions only if the compatibility schema defines them, and `excludedFields` may only reference versions retained by `requiredVersions` selection - [crdcompatibility_webhook.go:validateExcludedFields]

## Side Effects

- Applies and deletes `ValidatingWebhookConfiguration` and `MutatingWebhookConfiguration` objects owned by the requirement, using `resourceapply` and a Kubernetes clientset - [reconcile.go:ensureObjectPruningWebhook]
- Patches `CompatibilityRequirement.status` with server-side apply under field owner `compatibilityrequirement.operator.openshift.io-Status` and forced ownership - [status.go:writeStatus]
- Patches the requirement's finalizers with server-side apply - [finalizer.go:writeFinalizer]
- Registers the requirement admission webhook, the controller, and the `status.crdName` field index on the manager - [controller.go:SetupWithManager]
- Emits Kubernetes events under the recorder name `crd-compatibility` in the `default` namespace - [reconcile.go:ensureObjectValidationWebhook]

## Verification

- Run: `make unit TEST_DIRS="./pkg/controllers/crdcompatibility/..."`
