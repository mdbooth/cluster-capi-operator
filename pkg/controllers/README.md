# Controllers Blueprint

## System Overview

Every controller that the operator's binaries register lives under this
directory. The grouping follows the binaries that register them:

- `capi-operator` runs the operator-status controller, the upgrade assessment
  controller, and the `capi-installer` Deployment controller.
- `capi-installer` runs the revision controller and the installer controller,
  which render and then apply Cluster API provider components.
- `capi-controllers` runs the cluster-scoped controllers: core cluster,
  infrastructure cluster, and user data secret sync, and it serves the Cluster
  admission webhook - [cmd/capi-controllers/main.go:setupWebhooks]. The webhook is
  set up unconditionally, while every controller is gated on
  `util.ShouldRunAncillaryCAPIControllers` - [cmd/capi-controllers/main.go:setupPlatformReconcilers]
- `crd-compatibility-checker` runs the `CompatibilityRequirement` controller, the
  CRD validator, the static resource installer that applies its webhook
  manifests, and the object validation and object pruning webhooks -
  [cmd/crd-compatibility-checker/main.go:setupControllers]
- `crd-compatibility-checker-operator` runs the CRD Compatibility Checker operand
  controller.
- `machine-api-migration` runs the Machine API ↔ Cluster API machine and machine
  set synchronization and migration controllers.
- `upgradeable-payload-images-extractor` and
  `upgradeable-compatibility-requirements` run the upgrade assessment entrypoints
  that live in [upgradeable/pods](./upgradeable/pods/README.md) - [Makefile:build]

Controllers share three cross-cutting conventions rather than a common base type:
the controllers the ClusterOperator controller aggregates publish sub-conditions
through `operatorstatus.ControllerResultGenerator` - installer, revision and
upgradeable always, corecluster, infracluster and secretsync only when the
ancillary controllers run - [clusteroperator/clusteroperator_controller.go:aggregatedStatus];
all status writes use server-side apply with a per-controller field owner, and
the seven controllers that publish or aggregate those sub-conditions
(clusteroperator, corecluster, infracluster, installer, revision, secretsync,
upgradeable) watch the `cluster-api` `ClusterOperator` so that a status write
skipped against a stale informer is republished -
[pkg/operatorstatus/watch_predicates.go:ClusterOperatorOwnedStateChanged].

## Local Interface & Invariants

Files in this directory are a shared constants package consumed by all
controllers below.

- `DefaultCAPINamespace`, `DefaultMAPINamespace`, `DefaultOperatorNamespace`, `DefaultCRDCompatibilityCheckerNamespace`: canonical namespace names shared by the controllers that import this package. Not every controller consumes them yet: [machinesync/machine_sync_controller.go:capiNamespace], [infracluster/infracluster_controller.go:defaultCAPINamespace], [installer/compatibility.go:capiNamespace] and [secretsync/secret_sync_controller.go:SecretSourceNamespace] each redeclare a namespace literal - [common_consts.go:DefaultCAPINamespace]
- `ClusterOperatorName`: name `cluster-api` of the aggregated `ClusterOperator` - [common_consts.go:ClusterOperatorName]
- `InfrastructureResourceName`: name `cluster` of the cluster global `Infrastructure` - [common_consts.go:InfrastructureResourceName]
- `SynchronizedCondition`: the `Synchronized` condition type - [common_consts.go:SynchronizedCondition]
- `ReasonResourceSynchronized`, `ReasonAuthoritativeAPIChanged`: condition reasons used by sync and migration controllers - [common_consts.go:ReasonResourceSynchronized]
- `MachineSetOpenshiftLabelKey`: label key mapping a Cluster API machine set back to its Machine API machine set - [common_consts.go:MachineSetOpenshiftLabelKey]
- `ErrInvalidSpecAuthoritativeAPI`: returned when `spec.authoritativeAPI` holds an unpermitted value - [common_consts.go:ErrInvalidSpecAuthoritativeAPI]
- Invariant: the `Synchronized` condition should only be true when a synchronization controller has successfully synchronized a non-authoritative resource - [common_consts.go:SynchronizedCondition]
- Invariant: these constants carry no state and perform no I/O; the package is declarations only - [common_consts.go:DefaultCAPINamespace]

## Subdirectories & System Boundaries

- [clusteroperator](./clusteroperator/README.md): aggregates per-controller sub-conditions into the `cluster-api` `ClusterOperator` status.
- [corecluster](./corecluster/README.md): creates and maintains the Cluster API `Cluster` representing the OpenShift cluster.
- [crdcompatibility](./crdcompatibility/README.md): reconciles `CompatibilityRequirement`s into validating and mutating webhook configurations.
- [crdcompatibilityoperator](./crdcompatibilityoperator/README.md): manages the CRD Compatibility Checker operand Deployment and PodDisruptionBudget.
- [infracluster](./infracluster/README.md): creates provider infrastructure cluster objects from the Machine API control plane provider spec.
- [installer](./installer/README.md): applies, upgrades, and tears down provider components through boxcutter revisions.
- [installerdeployment](./installerdeployment/README.md): maintains the `capi-installer` Deployment and its provider image volumes.
- [machinemigration](./machinemigration/README.md): performs the `Machine` handover protocol between APIs.
- [machinesetmigration](./machinesetmigration/README.md): performs the `MachineSet` handover protocol between APIs.
- [machinesetsync](./machinesetsync/README.md): keeps Machine API and Cluster API machine sets identical, including infra machine template garbage collection.
- [machinesync](./machinesync/README.md): keeps Machine API and Cluster API machines identical, including infra machines and the `Synchronized` condition.
- [revision](./revision/README.md): renders installer revisions from provider images and records them in `ClusterAPI` status.
- [secretsync](./secretsync/README.md): copies the worker user data secret from the Machine API to the Cluster API namespace.
- [staticresourceinstaller](./staticresourceinstaller/README.md): installs embedded static manifests once and corrects drift.
- [synccommon](./synccommon/README.md): shared server-side-apply helpers for `Synchronized` status and `authoritativeAPI` handover.
- [upgradeable](./upgradeable/README.md): assesses next-minor compatibility and publishes the `Upgradeable` condition.

## Global Invariants

- Namespaces are shared: Machine API resources live in `openshift-machine-api`, Cluster API resources in `openshift-cluster-api`, and the operator and its operand in `openshift-cluster-api-operator` and `openshift-compatibility-requirements-operator` - [common_consts.go:DefaultCAPINamespace]
- A resource's `status.authoritativeAPI` is the single source of truth for sync direction; `spec.authoritativeAPI` only expresses intent, and `Migrating` is a status-only value - [common_consts.go:ErrInvalidSpecAuthoritativeAPI]
- `Synchronized` is only true when a sync controller has successfully synchronized a non-authoritative resource; migration controllers reset it on handover - [common_consts.go:SynchronizedCondition]
- Controllers other than the ClusterOperator and Upgradeable controllers never write the top-level `Available`/`Progressing`/`Degraded` conditions; they publish sub-conditions that the ClusterOperator controller aggregates - [common_consts.go:ClusterOperatorName]
- Status is always written with server-side apply under a controller-specific field owner, so concurrent controllers never contest the same fields - [common_consts.go:ClusterOperatorName]

## Global Side Effects

- The controllers backed by a `ControllerResultGenerator` patch the `cluster-api` `ClusterOperator` status; the machine sync and migration controllers instead patch Machine API object status - [common_consts.go:ClusterOperatorName]
- Several controllers create cluster-scoped objects in the Cluster API namespace and add finalizers to them, so deletion of the operator's managed resources is blocked until finalizers clear - [common_consts.go:DefaultCAPINamespace]
- The CRD compatibility controllers register admission webhooks and apply static webhook configurations, which affect writes to custom resources cluster-wide - [common_consts.go:DefaultCRDCompatibilityCheckerNamespace]

## System Verification

- Run: `make unit TEST_DIRS="./pkg/controllers/..."`
- Run: `make build` to compile the binaries that register these controllers
