# Object Pruning Webhook

## Overview

Mutating admission handler that prunes unknown fields from arbitrary custom
resources using the structural schema of the compatibility CRD carried by a
`CompatibilityRequirement`. Pruning is what lets a newer API server version drop
fields that the compatibility schema does not know about, so clients observing
the object do not see fields that will disappear.

This package also builds the `MutatingWebhookConfiguration` that points at the
handler; the compatibility requirement controller applies and removes it.

## Interface

- `NewValidator() *validator`: constructs the handler with an empty schema cache owned by the returned validator - [webhook.go:NewValidator]
- `(*validator).SetupWithManager(ctx, mgr, opts...)`: registers the handler at a dynamic webhook path - [webhook.go:SetupWithManager]
- `(*validator).Handle(ctx, req) admission.Response`: decodes the object, prunes it, and returns the resulting JSON patch - [handle.go:Handle]
- `MutatingWebhookConfigurationFor(obj, crd) *admissionregistrationv1.MutatingWebhookConfiguration`: builds the desired webhook configuration for a requirement - [webhook.go:MutatingWebhookConfigurationFor]
- `(*validator).getStructuralSchema(requirement, version)`: resolves and caches the structural schema per requirement and API version - [webhook.go:getStructuralSchema]

## Invariants

- Requests are addressed to `/compatibility-requirement-object-mutation/{CompatibilityRequirement}`; the requirement name is taken from the request path and carried in the request context - [webhook.go:webhookPrefix]
- `DELETE` operations are always allowed and never pruned - [handle.go:Handle]
- A requirement with `Action: Warn` or with object validation disabled produces no mutation; the handler returns early rather than pruning - [webhook.go:handleObjectPruning]
- Pruning requires a structural schema; an unsupported `CRDData` type is an error, not a silent pass - [webhook.go:getCompatibilityRequirementStructuralSchema]
- Cached schemas are keyed by `(requirement name, version)` and invalidated when the requirement's `UID` or `generation` changes - [webhook.go:isCacheEntryValid]
- The generated webhook configuration has `FailurePolicy: Fail` and `MatchPolicy: Exact`, so a missing webhook blocks writes rather than silently skipping pruning - [webhook.go:MutatingWebhookConfigurationFor]
- The generated configuration is owned by the requirement through a controller owner reference and requests CA bundle injection via `service.beta.openshift.io/inject-cabundle` - [webhook.go:MutatingWebhookConfigurationFor]
- Webhook rules cover exactly the CRD's group, its plural and scope, and every version listed in `spec.versions` — including versions with `served: false` — plus `status` and `scale` subresources when any version declares them - [webhook.go:MutatingWebhookConfigurationFor]
- Selectors and match conditions are copied from `spec.objectSchemaValidation` - [webhook.go:MutatingWebhookConfigurationFor]

## Side Effects

- Registers an HTTP webhook handler on the manager's webhook server - [webhook.go:SetupWithManager]
- Reads the `CompatibilityRequirement` named in the request path on every admission call - [webhook.go:handleObjectPruning]
- Returns a JSON patch that mutates the object being admitted - [handle.go:Handle]
- Populates the validator's own schema cache map, guarded by its `structuralSchemaCacheLock` read/write mutex - [webhook.go:storeStructuralSchemaInCache]

## Verification

- Run: `make unit TEST_DIRS="./pkg/controllers/crdcompatibility/objectpruning/..."`
