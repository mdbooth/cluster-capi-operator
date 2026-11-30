# CRD Compatibility Checker

## Overview

Thin wrapper around [`sigs.k8s.io/crdify`](https://github.com/openshift/crdify) that decides
whether a target CustomResourceDefinition is compatible with a "requirement" CRD recorded
earlier. It is the comparison engine behind the Cluster API CRD compatibility checker
controllers in `pkg/controllers/crdcompatibility`, which gate upgrades on whether a CRD
would break a user-declared compatibility requirement.

On top of the crdify defaults this package registers one custom validation,
`servedVersionRemoval`, because the operator must be able to assert against *any* served
version listed in a compatibility requirement, not only the storage version.

## Interface

- `CheckCompatibilityRequirement(requirement, target *apiextensionsv1.CustomResourceDefinition) (errors []string, warnings []string, err error)` — runs the curated crdify registry over the pair [crdchecker.go:CheckCompatibilityRequirement]
- `ErrRemovedServedVersions` — sentinel for "a served version disappeared" [servedversionremoval.go:ErrRemovedServedVersions]
- `servedVersionComparatorName` — the validation name registered with crdify, `"servedVersionRemoval"` [servedversionremoval.go:servedVersionComparatorName]
- `servedVersionComparatorFactory(map[string]interface{}) (validations.Validation, error)` — factory used at registry construction [servedversionremoval.go:servedVersionComparatorFactory]
- `servedVersionRemoval` — implements `validations.Validation` and `validations.Comparator[apiextensionsv1.CustomResourceDefinition]` [servedversionremoval.go:servedVersionRemoval], [servedversionremoval.go:servedVersionRemoval.Compare]

## Invariants

- The first argument is the *requirement* (old) CRD and the second is the *target* (new) CRD; `run.Run(requirement, target)` preserves that order [crdchecker.go:CheckCompatibilityRequirement].
- Only two validations are registered: crdify's `existingfieldremoval` plus `servedVersionRemoval`. crdify's default registry is deliberately not used, so no other breaking-change class is reported [crdchecker.go:CheckCompatibilityRequirement].
- A served version present in the requirement CRD but absent from the target CRD yields an `ErrRemovedServedVersions` error naming the removed versions [servedversionremoval.go:servedVersionRemoval.Compare].
- Removed version names are sorted before being formatted so the message is deterministic [servedversionremoval.go:servedVersionRemoval.Compare].
- Non-empty `errors` mean the target CRD is incompatible; non-empty `warnings` mean it is compatible but potentially problematic [crdchecker.go:CheckCompatibilityRequirement].
- Enforcement policy comes from crdify's `config.Config` defaults and is applied through `svr.enforcement` [servedversionremoval.go:servedVersionRemoval.SetEnforcement].

## Side Effects

- None: everything is in-memory comparison of two CRD objects. No cluster, disk, or network access [crdchecker.go:CheckCompatibilityRequirement].

## Verification

```sh
make unit TEST_DIRS="./pkg/crdchecker/..."
```
