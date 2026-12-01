# MachineSet Sync Controller

## Overview

Keeps a Machine API `MachineSet` and its Cluster API `MachineSet` identical. The
Machine API object's `status.authoritativeAPI` decides the direction: the
authoritative set is the source, the other is mirrored from it. Because the
Cluster API set references an infrastructure machine template rather than
embedding a provider spec, this controller also creates, updates, and garbage
collects the infrastructure machine templates that belong to a Machine API
machine set.

## Interface

- `MachineSetSyncReconciler`: reconciler holding the client, scheme, event recorder, `Infrastructure`, platform, infra types, and both namespaces - [machineset_sync_controller.go:MachineSetSyncReconciler]
- `(*MachineSetSyncReconciler).SetupWithManager(mgr)`: watches Machine API `MachineSet`s, Cluster API `MachineSet`s, and infra machine templates - [machineset_sync_controller.go:SetupWithManager]
- `(*MachineSetSyncReconciler).Reconcile(ctx, req)`: fetches both objects and dispatches on authority - [machineset_sync_controller.go:Reconcile]
- `(*MachineSetSyncReconciler).syncMachineSets(ctx, mapiMachineSet, capiMachineSet)`: direction switch on `status.authoritativeAPI` - [machineset_sync_controller.go:syncMachineSets]
- `(*MachineSetSyncReconciler).fetchCAPIInfraResources(ctx, capiMachineSet)`: resolves the infra cluster and infra machine template - [machineset_sync_controller.go:fetchCAPIInfraResources]
- `(*MachineSetSyncReconciler).deleteAllOutdatedCAPIInfraMachineTemplates(ctx, mapiMachineSet, name)`: garbage collects superseded infra machine templates - [machineset_sync_controller.go:deleteAllOutdatedCAPIInfraMachineTemplates]

## Invariants

- `Migration` in progress (`status.authoritativeAPI == Migrating`), an empty status, or an unexpected value all result in a no-op - [machineset_sync_controller.go:syncMachineSets]
- When the Cluster API machine set is absent, Machine API remains the source even if the authoritative API says Cluster API - [machineset_sync_controller.go:syncMachineSets]
- A Cluster API machine set without the sync finalizer `sync.machine.openshift.io/finalizer` is ignored when its Machine API counterpart is gone - [machineset_sync_controller.go:Reconcile]
- An empty `spec.clusterName` or an empty infrastructure machine template reference name is a terminal configuration error requiring user intervention, not something the controller can repair - [machineset_sync_controller.go:fetchCAPIInfraResources]
- Outdated infra machine templates are selected by the `machine.openshift.io/cluster-api-machineset` label matching the Machine API machine set name, excluding the template currently in use - [machineset_sync_controller.go:deleteAllOutdatedCAPIInfraMachineTemplates]
- Template cleanup distinguishes templates still to be deleted from templates already terminating, and requeues while any are terminating - [machineset_sync_controller.go:categorizeInfraMachineTemplates]
- Only AWS, IBM PowerVS, and OpenStack infra machine template list types are supported; anything else is an error - [machineset_sync_controller.go:filterOutdatedInfraMachineTemplates]
- Status fields owned by the other controller are restored onto the converted object before comparison, so a round-trip does not fight over shared fields - [machineset_sync_controller.go:restoreCAPIFields]

## Side Effects

- Creates, updates, and deletes Cluster API `MachineSet` objects - [machineset_sync_controller.go:createOrUpdateCAPIMachineSet]
- Creates and deletes provider infra machine templates - [machineset_sync_controller.go:deleteOutdatedCAPIInfraMachineTemplates]
- Stamps every infra machine template it writes with the `machine.openshift.io/cluster-api-machineset` label and the Cluster owner reference, and adds the `cluster.x-k8s.io/paused` annotation when the Machine API machine set is authoritative so the newly converted template starts paused - [machineset_sync_controller.go:ensureCAPIInfraMachineTemplate]
- Creates, updates, and deletes Machine API `MachineSet` objects - [machineset_sync_controller.go:updateMAPIMachineSet]
- Patches the Machine API machine set `Synchronized` condition with forced field ownership - [machineset_sync_controller.go:applySynchronizedConditionWithPatch]
- Adds the sync finalizer to both machine sets - [machineset_sync_controller.go:ensureSyncFinalizer]

## Verification

- Run: `make unit TEST_DIRS="./pkg/controllers/machinesetsync/..."`
