# ClusterOperator Controller

## Overview

Aggregates the per-controller statuses of the Cluster CAPI Operator into the
top-level conditions of the `cluster-api` `ClusterOperator`. Individual
controllers do not write `Available`, `Progressing`, or `Degraded` themselves;
they publish sub-conditions, and this controller rolls them up in the order of
severity so a single operator status reflects every component.

Design notes: [docs/controllers/clusteroperator.md](../../../docs/controllers/clusteroperator.md).

## Interface

- `ClusterOperatorController`: controller struct carrying the client, `ReleaseVersion`, feature gates, and the cluster `Infrastructure` - [clusteroperator_controller.go:ClusterOperatorController]
- `(*ClusterOperatorController).Reconcile(ctx, req)`: recomputes and, if needed, writes the aggregated conditions - [clusteroperator_controller.go:Reconcile]
- `(*ClusterOperatorController).SetupWithManager(mgr)`: watches only the `cluster-api` `ClusterOperator` - [clusteroperator_controller.go:SetupWithManager]
- `(*ClusterOperatorController).aggregatedStatus(currentConditions)`: builds the `Degraded`, `Progressing`, and `Available` conditions - [clusteroperator_controller.go:aggregatedStatus]

## Invariants

- `Degraded` is always reported as `False`; degradation is not yet derived from anything - [clusteroperator_controller.go:aggregatedStatus]
- `installer`, `revision`, and `upgradeable` sub-controllers are always required - [clusteroperator_controller.go:aggregatedStatus]
- `corecluster`, `infracluster`, and `secretsync` are only required when `util.ShouldRunAncillaryCAPIControllers` is true, matching the predicate `capi-controllers` uses to start them, so unsupported platforms do not wait on them forever - [clusteroperator_controller.go:aggregatedStatus]
- A missing sub-condition is treated as `Unknown` with reason `Uninitialized` and message `initializing`, not as success - [clusteroperator_controller.go:getSubcontrollerCondition]
- `Progressing` is `True` when any sub-controller's `Progressing` is `True` or `Unknown`; otherwise the highest non-expected reason wins - [clusteroperator_controller.go:aggregatedStatus]
- `Available` is `False` when any sub-controller's `Available` is anything other than `True` - [clusteroperator_controller.go:aggregatedStatus]
- Messages from multiple sub-controllers are joined as `controller: message` and the maximum reason severity is reported - [clusteroperator_controller.go:aggregateReasonAndMessage]
- The status patch is skipped entirely when `operatorstatus.MergeConditions` reports no change - [clusteroperator_controller.go:Reconcile]
- Status is written with server-side apply under the CAPI operator field owner with forced ownership so the aggregation owns only its own conditions - [clusteroperator_controller.go:writeStatus]

## Side Effects

- Reads the `cluster-api` `ClusterOperator` from the API server on every reconcile - [clusteroperator_controller.go:Reconcile]
- Patches `ClusterOperator.status.conditions` with server-side apply - [clusteroperator_controller.go:writeStatus]
- Registers a controller named `ClusterOperatorController` with a status-change predicate - [clusteroperator_controller.go:SetupWithManager]

## Verification

- Run: `make unit TEST_DIRS="./pkg/controllers/clusteroperator/..."`
