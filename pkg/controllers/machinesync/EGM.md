# Machine Sync Controller

## Overview

Keeps a Machine API `Machine` and its Cluster API `Machine` identical, in the
direction determined by the Machine API object's `status.authoritativeAPI`. It
converts between the two APIs (including provider-specific infrastructure
machines), mirrors owner references, manages deletion of mirrored resources, and
publishes the `Synchronized` condition and synchronized generation that the
migration controllers depend on.

## Interface

- `MachineSyncReconciler`: reconciler holding the client, scheme, event recorder, `Infrastructure`, platform, infra types, and both namespaces - [machine_sync_controller.go:MachineSyncReconciler]
- `SyncFinalizer`: finalizer `sync.machine.openshift.io/finalizer` coordinating deletion of mirrored resources - [machine_sync_controller.go:SyncFinalizer]
- `(*MachineSyncReconciler).SetupWithManager(mgr)`: watches Machine API `Machine`s, Cluster API `Machine`s, and infra machines - [machine_sync_controller.go:SetupWithManager]
- `(*MachineSyncReconciler).Reconcile(ctx, req)`: fetches both objects and dispatches on authority - [machine_sync_controller.go:Reconcile]
- `(*MachineSyncReconciler).shouldMirrorCAPIMachineToMAPIMachine(ctx, logger, machine)`: decides whether a CAPI-only machine should be mirrored into the Machine API - [machine_sync_controller.go:shouldMirrorCAPIMachineToMAPIMachine]
- `(*MachineSyncReconciler).validateMachineAWSLoadBalancers(ctx, mapiMachine)`: platform-specific validation for AWS load balancer references - [aws.go:validateMachineAWSLoadBalancers]
- `(*MachineSyncReconciler).ensureSyncFinalizer(ctx, mapiMachine, capiMachine, infraMachine)`: adds the sync finalizer to all participants - [machine_sync_controller.go:ensureSyncFinalizer]

## Invariants

- A machine is only mirrored Cluster API → Machine API when it is not deleting, is owned by a Cluster API `MachineSet`, and a same-named Machine API `MachineSet` exists; unrelated Cluster API machines are left alone - [machine_sync_controller.go:shouldMirrorCAPIMachineToMAPIMachine]
- `status.authoritativeAPI == Migrating`, empty, or unexpected all result in a no-op - [machine_sync_controller.go:Reconcile]
- With Cluster API as the authoritative API and no Cluster API machine present, reconciliation falls back to Machine API → Cluster API, recreating the source copy - [machine_sync_controller.go:Reconcile]
- An empty cluster name or an empty infrastructure machine reference is a terminal configuration error: it is surfaced with a dedicated log message and not requeued - [machine_sync_controller.go:isTerminalConfigurationError]
- The sync finalizer is added to the Machine API machine, the Cluster API machine, and the infra machine, and any addition forces a requeue before further work - [machine_sync_controller.go:ensureSyncFinalizer]
- On AWS, worker machines must not declare load balancers, and control plane machines must match the `AWSCluster` control plane load balancers by name and type - [aws.go:validateMachineAWSLoadBalancers]
- The AWSCluster's primary and secondary control plane load balancers are matched strictly by name and type; any extra machine load balancer, missing expected name, or type mismatch is a field error. The `-int` naming preference is not part of this check - [aws.go:validateLoadBalancerReferencesAgainstExpected]
- Conversion of machines owned by a `ControlPlaneMachineSet` is explicitly unsupported and produces a dedicated error - [machine_sync_controller.go:errUnsupportedCPMSOwnedMachineConversion]
- The `paused` condition is excluded from Cluster API machine comparison because the Cluster API controller owns it; `NodeHealthy` and `UpToDate` are also ignored, the latter because MachineDeployments are unsupported - [machine_sync_controller.go:compareCAPIMachines]

## Side Effects

- Creates, updates, and deletes Cluster API `Machine` objects and their infra machines - [machine_sync_controller.go:createOrUpdateCAPIMachine]
- Creates, updates, and deletes Machine API `Machine` objects - [machine_sync_controller.go:createOrUpdateMAPIMachine]
- Deletes mirrored resources during teardown in both directions - [machine_sync_controller.go:reconcileMAPItoCAPIMachineDeletion]
- Patches the Machine API machine `Synchronized` condition and synchronized generation with forced field ownership - [machine_sync_controller.go:applySynchronizedConditionWithPatch]
- Adds the sync finalizer to Machine API machines, Cluster API machines, and infra machines - [machine_sync_controller.go:ensureSyncFinalizer]
- Reads Cluster API machines and infra machines from the CAPI namespace - [machine_sync_controller.go:fetchCAPIInfraResources]

## Verification

- Run: `make unit TEST_DIRS="./pkg/controllers/machinesync/..."`
