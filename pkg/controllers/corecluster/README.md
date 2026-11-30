# Core Cluster Controller

## Overview

Creates the upstream Cluster API `Cluster` object that represents the OpenShift
cluster as both management and workload cluster. The Cluster is named after the
cluster `Infrastructure`'s `status.infrastructureName` and points at the
platform's infrastructure cluster object for its `infrastructureRef`.

Design notes: [docs/controllers/core-cluster.md](../../../docs/controllers/core-cluster.md).

## Interface

- `CoreClusterController`: controller struct carrying the client, managed namespace, the core `Cluster`, the cluster `Infrastructure`, and the platform type - [corecluster_controller.go:CoreClusterController]
- `ResultGenerator`: `operatorstatus.ControllerResultGenerator` used to publish this controller's sub-conditions - [corecluster_controller.go:ResultGenerator]
- `(*CoreClusterController).SetupWithManager(mgr)`: watches the owned core `Cluster` and the `ClusterOperator` - [corecluster_controller.go:SetupWithManager]
- `coreClusterPredicate(namespace)`: unexported predicate that filters the `Cluster` watch for the managed namespace - [watch_predicates.go:coreClusterPredicate]
- `(*CoreClusterController).Reconcile(ctx, req)`: reconciles then writes the ClusterOperator status - [corecluster_controller.go:Reconcile]
- `(*CoreClusterController).ensureCoreCluster(ctx, key, logger)`: creates the core Cluster if absent - [corecluster_controller.go:ensureCoreCluster]
- `(*CoreClusterController).generateCoreClusterObject(ctx, key, group, kind)`: builds the Cluster from the infrastructure API server URL - [corecluster_controller.go:generateCoreClusterObject]
- `(*CoreClusterController).ensureCoreClusterControlPlaneInitializedCondition(ctx, cluster)`: sets the control plane initialized conditions - [corecluster_controller.go:ensureCoreClusterControlPlaneInitializedCondition]

## Invariants

- The Cluster name and namespace come from `Infrastructure.status.infrastructureName`; an empty name or nil `Infrastructure` is an error - [corecluster_controller.go:getOCPInfrastructureName]
- Reconciliation stops once the Cluster carries a deletion timestamp, without touching status - [corecluster_controller.go:reconcile]
- A Cluster is only created when the platform's infrastructure cluster object already exists in the same namespace/name; otherwise creation fails rather than producing a dangling reference - [corecluster_controller.go:ensureCoreCluster]
- `status.platformStatus` must be set before a Cluster can be created - [corecluster_controller.go:ensureCoreCluster]
- The control plane endpoint host and port are parsed from `Infrastructure.status.apiServerInternalURL`; an unparsable URL or port is an error - [corecluster_controller.go:generateCoreClusterObject]
- Platform mapping is fixed: AWS uses the `infrastructure.cluster.x-k8s.io/v1beta2` API, Azure, GCP, vSphere and OpenStack use `v1beta1`, PowerVS maps to `ibmpowervscluster`, and bare metal maps to `Metal3Cluster`; any other platform is unsupported - [corecluster_controller.go:mapOCPPlatformToInfraClusterKindAndVersionAndGroup]
- Both the deprecated v1beta1 `ControlPlaneInitialized` condition and the current `metav1.Condition` are set, so consumers of either form see the cluster as initialized - [corecluster_controller.go:ensureCoreClusterControlPlaneInitializedCondition]
- A Cluster that already carries the deprecated v1beta1 condition is left untouched and returns before the `metav1.Condition` is set, so pre-existing Clusters are never backfilled with the new condition - [corecluster_controller.go:ensureCoreClusterControlPlaneInitializedCondition]
- The condition patch is only issued when `util.IsPatchRequired` reports a real difference - [corecluster_controller.go:ensureCoreClusterControlPlaneInitializedCondition]
- The `Cluster` watch drops events for any Cluster outside the managed namespace, so Cluster API Clusters in other namespaces never trigger a reconcile - [watch_predicates.go:isOwnedCoreCluster]

## Side Effects

- Creates a `Cluster` object in the managed namespace - [corecluster_controller.go:ensureCoreCluster]
- Patches `Cluster.status` with a merge patch to record the control plane initialized conditions - [corecluster_controller.go:ensureCoreClusterControlPlaneInitializedCondition]
- Writes the controller's sub-conditions on the `cluster-api` `ClusterOperator` - [corecluster_controller.go:Reconcile]

## Verification

- Run: `make unit TEST_DIRS="./pkg/controllers/corecluster/..."`
