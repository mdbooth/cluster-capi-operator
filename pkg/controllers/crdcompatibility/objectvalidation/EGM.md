# Object Validation Webhook

## Overview

Validating admission handler for arbitrary custom resources. For each request it
loads the `CompatibilityRequirement` named in the webhook path, builds a
`rest.RESTCreateUpdateStrategy` from that requirement's compatibility schema, and
runs the API server's own create/update validation against the incoming
unstructured object. This rejects objects a newer API server would refuse, before
the API server version changes.

The package also builds the `ValidatingWebhookConfiguration` that the
compatibility requirement controller applies and removes.

## Interface

- `NewValidator() *validator`: constructs the handler with an empty strategy cache - [webhook.go:NewValidator]
- `(*validator).SetupWithManager(ctx, mgr, opts...)`: registers the handler at a dynamic webhook path - [webhook.go:SetupWithManager]
- `(*validator).ValidateCreate(ctx, requirementName, obj)` / `ValidateUpdate(ctx, requirementName, oldObj, obj)`: validate against the requirement's schema - [webhook.go:ValidateCreate]
- `(*validator).ValidateDelete(ctx, requirementName, obj)`: always permits deletion - [webhook.go:ValidateDelete]
- `(*validator).Handle(ctx, req) admission.Response`: operation dispatch for the admission handler - [handle.go:Handle]
- `ValidatingWebhookConfigurationFor(obj, crd) *admissionregistrationv1.ValidatingWebhookConfiguration`: builds the desired webhook configuration for a requirement - [webhook.go:ValidatingWebhookConfigurationFor]
- `(*validator).getValidationStrategy(requirement, version)`: resolves and caches the strategy per requirement and API version - [webhook.go:getValidationStrategy]

## Invariants

- Requests are addressed to `/compatibility-requirement-object-admission/{CompatibilityRequirement}`; the requirement name comes from the request path - [webhook.go:webhookPrefix]
- `Action: Deny` returns `apierrors.NewInvalid` when validation reports errors; `Action: Warn` downgrades the same errors to warnings - [webhook.go:ValidateCreate]
- In the deny path the only warnings returned are the strategy's own `WarningsOnCreate`/`WarningsOnUpdate`; validation errors are folded into warnings solely in the warn path, so a denial carries its errors in the error and not in the warning list - [webhook.go:ValidateUpdate]
- An action outside `Warn`/`Deny` is an error rather than a default, even though the API schema constrains the value - [webhook.go:ValidateCreate]
- A requirement with object validation disabled returns success without touching the schema, covering the window before the controller removes the webhook configuration - [webhook.go:ValidateCreate]
- Delete requests are always permitted - [webhook.go:ValidateDelete]
- Cached strategies are keyed by `(requirement name, version)` and invalidated when the requirement's `UID` or `generation` changes - [webhook.go:isCacheEntryValid]
- The cache is a map owned by the validator instance and guarded by its `validationStrategyCacheLock`; it is read under a read lock and written under a write lock, and re-checked under the write lock before construction - [webhook.go:getValidationStrategy]
- Strategy construction requires the compatibility data to decode to an `apiextensions.k8s.io/v1` `CustomResourceDefinition`; the universal deserializer is used deliberately so CRD field casing round-trips - [webhook.go:createVersionedStrategyFromYAML]
- The generated webhook configuration has `FailurePolicy: Fail` and is owned by the requirement, with CA bundle injection requested - [webhook.go:ValidatingWebhookConfigurationFor]
- Webhook rules cover the CRD's group, its plural and scope, and every version listed in `spec.versions` — including versions with `served: false` — plus `status` and `scale` subresources when declared - [webhook.go:ValidatingWebhookConfigurationFor]

## Side Effects

- Registers an HTTP webhook handler on the manager's webhook server - [webhook.go:SetupWithManager]
- Reads the `CompatibilityRequirement` named in the request path on every admission call - [webhook.go:ValidateCreate]
- Populates the validator's own strategy cache map under a read/write lock - [webhook.go:storeValidationStrategyInCache]
- Returns admission denials derived from the API server's own validation messages - [handle.go:Handle]

## Verification

- Run: `make unit TEST_DIRS="./pkg/controllers/crdcompatibility/objectvalidation/..."`
