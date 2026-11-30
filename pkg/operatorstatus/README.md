# Operator Status

## Overview

Publishes controller health to the `cluster-api` `ClusterOperator` resource and provides the
watch predicates controllers use to react to that object. Every controller describes the
outcome of a reconcile by returning a `ReconcileResult`, which serves double duty: it carries
the `ctrl.Result`/error back to controller-runtime and it renders the controller's
`<Controller>Progressing` and `<Controller>Available` sub-conditions onto the
`ClusterOperator` via server-side apply.

Consumed by `pkg/controllers/clusteroperator`, `pkg/controllers/installer`,
`pkg/controllers/infracluster`, `pkg/controllers/corecluster`, `pkg/controllers/revision`,
`pkg/controllers/upgradeable`, `pkg/controllers/secretsync`, and `pkg/revisiongenerator`
(for label/annotation domains).

## Interface

- `ReconcileResult` — reconcile outcome plus the conditions to publish; produced only through `ControllerResultGenerator` [controller_status.go:ReconcileResult]
- `ControllerResultGenerator` — string type naming a controller; all constructors hang off it [controller_status.go:ControllerResultGenerator]
- Results: `Success`, `SuccessP`, `Progressing`, `ProgressingP`, `WaitingOnExternal`, `WaitingOnExternalP`, `Error`, `ErrorP`, `NonRetryableError`, `NonRetryableErrorP` [controller_status.go:ControllerResultGenerator.Success], [controller_status.go:ControllerResultGenerator.Error], [controller_status.go:ControllerResultGenerator.NonRetryableError]
- Result accessors/modifiers: `Result()`, `Error()`, `WithRequeueAfter()`, `WithUpdateOperatorVersion()`, `WithConditions()` [controller_status.go:ReconcileResult.Result], [controller_status.go:ReconcileResult.WithUpdateOperatorVersion], [controller_status.go:ReconcileResult.WithConditions]
- `(*ReconcileResult).WriteClusterOperatorStatus(ctx, log, k8sclient) error` — publishes the result [controller_status.go:ReconcileResult.WriteClusterOperatorStatus]
- `MergeConditions(newConditions, existingConditions) bool` — sets `LastTransitionTime` and reports whether anything changed [controller_status.go:MergeConditions]
- `Reason` enum (`ReasonUnknown`, `ReasonAsExpected`, `ReasonUninitialized`, `ReasonProgressing`, `ReasonWaitingOnExternal`, `ReasonEphemeralError`, `ReasonNonRetryableError`), `ReasonFromString`, generated `String()` [controller_status.go:Reason], [controller_status.go:ReasonFromString], [reason_string.go:Reason.String]
- Constants: `ClusterOperatorName` (`cluster-api`), `CAPIOperatorIdentifierDomain` (`capi-operator.openshift.io`), `ConditionAvailableSuffix`, `ConditionProgressingSuffix`, `OperatorVersionKey` (`operator`) [controller_status.go:ClusterOperatorName], [controller_status.go:ConditionAvailableSuffix], [controller_status.go:OperatorVersionKey]
- `CAPIFieldOwner[S ~string](qualifier S) client.FieldOwner` — qualified field owner for server-side apply [controller_status.go:CAPIFieldOwner]
- `ControllerResultGenerator.SubConditionType(condType string) configv1.ClusterStatusConditionType` [controller_status.go:ControllerResultGenerator.SubConditionType]
- Watch predicates: `ClusterOperatorOwnedStateChanged(g, opts...)`, `ClusterOperatorStatusChanged()`, `ToClusterOperator` mapper, and the `OwnedStateOption`s `OwnedConditions`, `OwnedVersions`, `OwnedRelatedObjects` [watch_predicates.go:ClusterOperatorOwnedStateChanged], [watch_predicates.go:ClusterOperatorStatusChanged], [watch_predicates.go:ToClusterOperator], [watch_predicates.go:OwnedConditions]
- `hasOmittedOwnedCondition(applyConfig, desired) bool` — reports whether the field-owner-extracted condition set holds a type the controller no longer publishes [controller_status.go:hasOmittedOwnedCondition]

## Invariants

- Condition types are namespaced per controller: `<controllerName><Suffix>`, e.g.
  `MyControllerProgressing`; two controllers can never collide [controller_status.go:ControllerResultGenerator.SubConditionType].
- `Reason` values are ordered from least to most severe; when reasons are aggregated only the
  most severe reason may be reported, so the iota order must not be rearranged
  [controller_status.go:Reason]. The generated `String()` in `reason_string.go` must be
  regenerated (`go generate`) if the enum changes [reason_string.go:Reason.String].
- Every `ReconcileResult` carries an explicit `Progressing` condition; `Available` is optional
  [controller_status.go:ReconcileResult].
- When `Available` is not set explicitly it is copied from the existing `ClusterOperator`
  condition if present, and omitted entirely if absent — this is what keeps the operator from
  claiming `Available=True` before its first successful reconcile
  [controller_status.go:constructPartialConditions].
- `Available=False` is only published for non-retryable errors; ephemeral errors leave
  `Available` untouched [controller_status.go:nonRetryableError].
- An error that is already a controller-runtime terminal error is treated exactly like
  `NonRetryableError`; `NonRetryableError` wraps non-terminal errors in
  `reconcile.TerminalError` [controller_status.go:ControllerResultGenerator.Error], [controller_status.go:ControllerResultGenerator.NonRetryableError].
- `Result()` returns an empty `ctrl.Result` whenever an error is set, because controller-runtime
  requires that [controller_status.go:ReconcileResult.Result].
- `LastTransitionTime` is preserved when `Status`, `Reason` and `Message` are unchanged, and
  reset to `now` when any of them changes [controller_status.go:MergeConditions].
- `MergeConditions` panics if a condition is missing type, status, reason or message — a
  programming error, not a runtime condition [controller_status.go:MergeConditions].
- Status is written with server-side apply under the field owner
  `capi-operator.openshift.io/<controller>` with `client.ForceOwnership`, and the write is
  skipped when neither conditions nor the operator version changed
  [controller_status.go:ReconcileResult.WriteClusterOperatorStatus].
- `status.conditions` is always rebuilt from scratch before writing (the apply builders are
  append-only), while `status.versions` is rebuilt only when `WithUpdateOperatorVersion`
  supplied a version; without one, the field-owner-extracted versions are preserved
  [controller_status.go:ReconcileResult.WriteClusterOperatorStatus].
- A status patch is forced even when `MergeConditions` saw no change if the
  field-owner-extracted conditions contain a type absent from the desired set, which is how
  sub-conditions the controller no longer publishes get pruned
  [controller_status.go:hasOmittedOwnedCondition].
- Predicates only ever match the `cluster-api` `ClusterOperator`; delete and generic events are
  always ignored [watch_predicates.go:ClusterOperatorOwnedStateChanged], [watch_predicates.go:ClusterOperatorStatusChanged].
- Owned-state predicate comparison is semantic (`status`, `reason`, `message`): a
  `lastTransitionTime`-only change does not requeue [watch_predicates.go:clusterOperatorConditionChanged].
- `OwnedVersions` compares the whole `status.versions` list, which is equivalent to the single
  `operator` entry today [watch_predicates.go:OwnedVersions].

## Side Effects

- Reads the `cluster-api` `ClusterOperator` and patches its status (SSA, forced ownership)
  [controller_status.go:ReconcileResult.WriteClusterOperatorStatus].
- Writes `status.versions[operator]` when `WithUpdateOperatorVersion` was used
  [controller_status.go:ReconcileResult.WriteClusterOperatorStatus].
- Appends caller-supplied extra conditions to the published set without validating their types
  [controller_status.go:ReconcileResult.WithConditions].

## Verification

```sh
make unit TEST_DIRS="./pkg/operatorstatus/..."
```
