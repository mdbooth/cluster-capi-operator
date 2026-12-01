# Shared Utilities

## Overview

Cross-cutting helpers used by the operator's controllers, conversion libraries, and command
binaries. The package is deliberately flat and grouped by concern: object comparison for
migration (`diff.go`), condition plumbing for both APIs (`conditions.go`, `sync.go`),
platform/feature-gate discovery (`platform.go`, `featuregates.go`), and small
Kubernetes-object, patching, and collection helpers.

Consumers include `pkg/operatorstatus`, `pkg/revisiongenerator`,
`pkg/controllers/{clusteroperator,corecluster,infracluster,installer,revision}`,
`pkg/controllers/crdcompatibility` and the `pkg/conversion` packages.

## Interface

### Object comparison (migration)

- `DiffResult` (`HasChanges`, `String`, `HasMetadataChanges`, `HasSpecChanges`, `HasProviderSpecChanges`, `HasStatusChanges`) [diff.go:DiffResult]
- `NewDefaultDiffer(opts ...DiffOption) *differ` and `(*differ).Diff(a, b client.Object) (DiffResult, error)` [diff.go:NewDefaultDiffer], [diff.go:differ.Diff]
- `DiffOption` builders: `WithIgnoreField`, `WithIgnoreConditionsLastTransitionTime`, `WithConditionsAsMap`, `WithIgnoreConditionType`, `WithProviderSpec` [diff.go:WithIgnoreField], [diff.go:WithIgnoreConditionType], [diff.go:WithProviderSpec]

### Conditions

- `GetCondition`, `GetConditionStatus` — read a condition from any `client.Object` via unstructured conversion [conditions.go:GetCondition], [conditions.go:GetConditionStatus]
- `GetMAPICondition`, `SetMAPICondition`, `SetMAPIProviderCondition` [conditions.go:GetMAPICondition], [conditions.go:SetMAPICondition], [conditions.go:SetMAPIProviderCondition]
- `EnsureCAPIConditions`, `EnsureCAPIV1Beta1Conditions`, `EnsureCAPIV1Beta2Conditions`, `EnsureCAPIDeprecatedV1Beta1Conditions` [conditions.go:EnsureCAPIConditions], [conditions.go:EnsureCAPIV1Beta1Conditions], [conditions.go:EnsureCAPIV1Beta2Conditions], [conditions.go:EnsureCAPIDeprecatedV1Beta1Conditions]
- `SetLastTransitionTime`, `SetLastTransitionTimeMetaV1` — transition-time preservation for apply configurations [sync.go:SetLastTransitionTime], [sync.go:SetLastTransitionTimeMetaV1]

### Platform and feature gates

- `GetPlatform`, `GetPlatformFromInfra`, `GetInfra`, `ErrUnsupportedPlatform` [platform.go:GetPlatform], [platform.go:GetPlatformFromInfra], [platform.go:GetInfra], [platform.go:ErrUnsupportedPlatform]
- `InfraTypes` interface (`Machine`, `Cluster`, `Template`, `ClusterTemplate`) and `GetCAPITypesForInfrastructure` [platform.go:InfraTypes], [platform.go:GetCAPITypesForInfrastructure]
- `GetFeatureGates(ctx, log, componentName, restConfig, ctxCancel) (featuregates.FeatureGate, error)` [featuregates.go:GetFeatureGates]
- `IsCAPIEnabledForPlatform`, `ShouldRunAncillaryCAPIControllers`, `IsMAPIMigrationEnabledForPlatform` [featuregates.go:IsCAPIEnabledForPlatform], [featuregates.go:ShouldRunAncillaryCAPIControllers], [featuregates.go:IsMAPIMigrationEnabledForPlatform]

### Kubernetes object and patch helpers

- `EnsureFinalizer`, `RemoveFinalizer` — patch-based finalizer management returning whether a change was made [finalizer.go:EnsureFinalizer], [finalizer.go:RemoveFinalizer]
- `IsNilObject`, `GetReferencedObject`, `GetResourceVersion` [object.go:IsNilObject], [object.go:GetReferencedObject], [sync.go:GetResourceVersion]
- `ApplyConfigPatch`, `IsPatchRequired` [ssa.go:ApplyConfigPatch], [patch.go:IsPatchRequired]
- `RemoveAnnotation`, `MapiDeleteMachineAnnotation` (`machine.openshift.io/delete-machine`) [annotations.go:RemoveAnnotation], [annotations.go:MapiDeleteMachineAnnotation]
- `IsControlPlaneMAPIMachine` [controlplane.go:IsControlPlaneMAPIMachine]
- `GetProxyEnvVars(ctx, cl) ([]corev1.EnvVar, error)` [proxy.go:GetProxyEnvVars]
- `GetReleaseVersion` — reads `RELEASE_VERSION` from the environment [release.go:GetReleaseVersion]

### Watch mappers and predicates

- `RewriteNamespace`, `ResolveCAPIMachineSetFromInfraMachineTemplate`, `ResolveCAPIMachineFromInfraMachine`, `FilterNamespace` [watch_filters.go:RewriteNamespace], [watch_filters.go:ResolveCAPIMachineSetFromInfraMachineTemplate], [watch_filters.go:ResolveCAPIMachineFromInfraMachine], [watch_filters.go:FilterNamespace]

### Collections and errors

- `SliceMap`, `SliceFilter`, `IterFilter`, `ContainsString`, `MergeMaps`, `DeepCopyMapStringString` [functional.go:SliceMap], [functional.go:SliceFilter], [functional.go:IterFilter], [slice.go:ContainsString], [maps.go:MergeMaps], [maps.go:DeepCopyMapStringString]
- `GenerateInfraMachineTemplateNameWithSpecHash(name, spec)` — `<name>-<8 hex chars>` using FNV-1a 32-bit over the JSON spec [hash.go:GenerateInfraMachineTemplateNameWithSpecHash]
- `TerminalWithReasonError`, `AsTerminalWithReasonError`, `IsTerminalWithReasonError` [terminalerror.go:TerminalWithReasonError], [terminalerror.go:AsTerminalWithReasonError], [terminalerror.go:IsTerminalWithReasonError]

## Invariants

- `NewDefaultDiffer` always ignores `kind` and `apiVersion` (input types are compared instead),
  all volatile `metadata` fields, the Cluster API `cluster.x-k8s.io/conversion-data`
  annotation, condition `lastTransitionTime`, and compares conditions keyed by type
  [diff.go:NewDefaultDiffer].
- `Diff` rejects nil operands and operands of different Go types before diffing
  [diff.go:differ.Diff].
- Diff output is deterministic: per-key results and the rendered string are sorted
  [diff.go:differ.Diff], [diff.go:diffResult.String].
- Condition paths covered by the modifiers are `status.conditions`,
  `status.v1beta2.conditions` and `status.deprecated.v1beta1.conditions` [diff.go:conditionPaths].
- `HasProviderSpecChanges` can only be true when `WithProviderSpec` was used, because it relies
  on the custom `providerSpecPath` key [diff.go:diffResult.HasProviderSpecChanges].
- `SetMAPICondition` and `SetMAPIProviderCondition` preserve `LastTransitionTime` when
  `Status`/`Reason`/`Message` are unchanged, otherwise take the supplied transition time or
  `now`; new conditions always get a transition time truncated to the second
  [conditions.go:SetMAPICondition], [conditions.go:SetMAPIProviderCondition].
- The `EnsureCAPI*Conditions` helpers copy the converted object's conditions onto the existing
  object with the CAPI `conditions.Set` helper and then copy the merged list back, so the
  existing object's transition times win [conditions.go:EnsureCAPIConditions].
- `SetLastTransitionTimeMetaV1` panics if type, status, reason, or message are unset — a
  programming error [sync.go:SetLastTransitionTimeMetaV1].
- The two helpers disagree on what counts as a state change: `SetLastTransitionTime` compares
  via `hasSameState`, which looks at `Type` and `Status` only, so a reason- or message-only
  change keeps the old transition time, whereas `SetLastTransitionTimeMetaV1` also compares
  `Reason` and `Message` (and `ObservedGeneration` when the apply configuration sets it)
  [sync.go:hasSameState], [sync.go:SetLastTransitionTimeMetaV1].
- `GetConditionStatus` returns `Unknown` with no error only when `status.conditions` exists but
  holds no condition of the requested type; a missing `status` map or `status.conditions` list
  surfaces `errStatusNotMap` / `errStatusConditionsNotInterface` from `GetCondition` as an error
  [conditions.go:GetConditionStatus], [conditions.go:GetCondition].
- `GetResourceVersion` returns the string `"0"` for a nil or typed-nil object
  [sync.go:GetResourceVersion].
- `GetPlatformFromInfra` errors on a nil `Infrastructure` or nil `Status.PlatformStatus`
  [platform.go:GetPlatformFromInfra].
- `GetCAPITypesForInfrastructure` returns `ErrUnsupportedPlatform` for unknown platforms and for
  Azure Stack, which reports `Azure` but is not supported [platform.go:GetCAPITypesForInfrastructure],
  [platform.go:getAzureCloudEnvironment].
- `IsCAPIEnabledForPlatform` requires the per-platform
  `FeatureGateClusterAPIMachineManagement<Platform>` gate; `ShouldRunAncillaryCAPIControllers`
  additionally requires the global `FeatureGateClusterAPIMachineManagement` gate, and is the
  single predicate shared by controller setup and status aggregation
  [featuregates.go:IsCAPIEnabledForPlatform], [featuregates.go:ShouldRunAncillaryCAPIControllers].
- Like `GetCAPITypesForInfrastructure`, `IsCAPIEnabledForPlatform` returns false for Azure when
  the cluster is Azure Stack Hub, which reports the `Azure` platform type but is unsupported
  [featuregates.go:IsCAPIEnabledForPlatform], [platform.go:getAzureCloudEnvironment].
- `GetFeatureGates` waits at most one minute for initial feature-gate observation and returns an
  error if that times out [featuregates.go:GetFeatureGates].
- `EnsureFinalizer`/`RemoveFinalizer` return `false` with no error when no change was needed, and
  report `NotFound` distinctly from other patch failures
  [finalizer.go:EnsureFinalizer], [finalizer.go:RemoveFinalizer].
- `IsPatchRequired` treats `{}` as "no patch" [patch.go:IsPatchRequired].
- `IsControlPlaneMAPIMachine` returns true when the Machine is owned by a
  `ControlPlaneMachineSet` or carries `machine.openshift.io/cluster-api-machine-role: master`,
  and false for a nil Machine [controlplane.go:IsControlPlaneMAPIMachine].
- `ResolveCAPIMachineSetFromInfraMachineTemplate` only enqueues when the
  `machine.openshift.io/cluster-api-machineset` label is present;
  `ResolveCAPIMachineFromInfraMachine` only matches owner references of kind `Machine` in the
  Cluster API group [watch_filters.go:ResolveCAPIMachineSetFromInfraMachineTemplate],
  [watch_filters.go:ResolveCAPIMachineFromInfraMachine].
- `MergeMaps` returns `nil` when both inputs are empty and never mutates its inputs; `SliceMap`
  returns `nil` for an empty source while `SliceFilter` returns an empty non-nil slice
  [maps.go:MergeMaps], [functional.go:SliceMap], [functional.go:SliceFilter].
- `GetReleaseVersion` falls back to `"unknown"` when `RELEASE_VERSION` is unset
  [release.go:GetReleaseVersion].
- `TerminalWithReasonError` wraps errors in `reconcile.TerminalError`, so the reconcile is not
  retried [terminalerror.go:TerminalWithReasonError].

## Side Effects

- Cluster reads: `GetInfra` reads the `cluster` `Infrastructure` singleton [platform.go:GetInfra];
  `GetProxyEnvVars` reads the `cluster` `Proxy` singleton and returns `nil` when absent
  [proxy.go:GetProxyEnvVars]; `GetReferencedObject` reads an arbitrary object resolved from an
  `ObjectReference` [object.go:GetReferencedObject].
- Cluster writes: `EnsureFinalizer` and `RemoveFinalizer` issue `MergeFrom` patches on the passed
  object [finalizer.go:EnsureFinalizer], [finalizer.go:RemoveFinalizer].
- `GetFeatureGates` builds a config client, starts a shared informer factory and the feature-gate
  accessor in background goroutines, and cancels `ctxCancel` when the gates change
  [featuregates.go:GetFeatureGates].
- Process environment and logging: `GetReleaseVersion` reads `RELEASE_VERSION` and logs when it is
  missing [release.go:GetReleaseVersion]; platform resolution logs unsupported Azure cloud
  environments [platform.go:GetCAPITypesForInfrastructure]; watch mappers log at verbosity 4
  [watch_filters.go:RewriteNamespace].
- `WithProviderSpec` re-marshals `spec.providerSpec` and moves it to a top-level
  `providerSpecPath` key in the unstructured copy, mutating that copy only
  [diff.go:WithProviderSpec].

## Verification

```sh
make unit TEST_DIRS="./pkg/util/..."
```
