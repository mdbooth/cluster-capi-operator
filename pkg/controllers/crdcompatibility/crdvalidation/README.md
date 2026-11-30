# CRD Validation Webhook

## Overview

Admission webhook for `CustomResourceDefinition` objects. It enforces every
`CompatibilityRequirement` that targets a CRD by comparing the CRD being
admitted against the compatibility schema each requirement carries, and it
prevents deleting a CRD that a denying requirement still protects.

The comparison itself lives in `pkg/crdchecker`; this package owns the admission
surface, requirement lookups, excluded-field pruning, and the admit-action
translation into warnings versus denials.

## Interface

- `NewValidator(client client.Client) *Validator`: constructs the partial validator - [crdvalidator_webhook.go:NewValidator]
- `Validator`: implements `admission.Validator[*apiextensionsv1.CustomResourceDefinition]` - [crdvalidator_webhook.go:Validator]
- `(*Validator).SetupWithManager(ctx, mgr, opts...)`: registers the CRD webhook and calls `index.AddIndexThreadSafe` for the `status.crdName` field index - [crdvalidator_webhook.go:SetupWithManager]
- `(*Validator).ValidateCreate` / `ValidateUpdate`: run the same create-or-update path - [crdvalidator_webhook.go:ValidateCreate]
- `(*Validator).ValidateDelete`: rejects deletion while denying requirements exist - [crdvalidator_webhook.go:ValidateDelete]
- `ErrCRDHasRequirements`: exported sentinel returned when deletion is disallowed - [crdvalidator_webhook.go:ErrCRDHasRequirements]

## Invariants

- Requirements with an unset `spec.customResourceDefinitionSchemaValidation` are skipped entirely, so an empty field means no CRD admission enforcement - [crdvalidator_webhook.go:validateCreateOrUpdate]
- Requirements are looked up by the `status.crdName` field index rather than by label or name convention - [crdvalidator_webhook.go:validateCreateOrUpdate]
- That lookup only works because of registration order: this package registers `status.crdName` against `apiextensionsv1.CustomResourceDefinition`, which is the wrong object type, and only skips the mistake because the requirement controller already registered the same index name for `CompatibilityRequirement` on the same manager and `index.AddIndexThreadSafe` dedupes - [crdvalidator_webhook.go:SetupWithManager], [../controller.go:SetupWithManager]
- Only `Action: Deny` requirements block deletion; `Warn` requirements never do - [crdvalidator_webhook.go:ValidateDelete]
- Compatibility errors and warnings are always attributed to the originating requirement by name before being surfaced - [crdvalidator_webhook.go:validateCreateOrUpdate]
- Warnings are returned together with a denial error, never dropped - [crdvalidator_webhook.go:validateCreateOrUpdate]
- Fields listed in `spec.compatibilitySchema.excludedFields` are pruned from the compatibility CRD before comparison, per version - [crdvalidator_webhook.go:pruneExcludedFields]
- An unsupported `CRDData` type is an error; only YAML compatibility CRDs are accepted - [crdvalidator_webhook.go:validateCreateOrUpdate]

## Side Effects

- Lists `CompatibilityRequirement` objects through the controller-runtime reader on every admission request - [crdvalidator_webhook.go:validateCreateOrUpdate]
- Calls `index.AddIndexThreadSafe` for `status.crdName`; in the shipped binary this is a no-op because the requirement controller indexed the same name on the same manager first - [crdvalidator_webhook.go:SetupWithManager]

## Verification

- Run: `make unit TEST_DIRS="./pkg/controllers/crdcompatibility/..."`
- This directory has plain Go tests and no Ginkgo suite, so the recursive
  `crdcompatibility` target is the one that exercises it.
