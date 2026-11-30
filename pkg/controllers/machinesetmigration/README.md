# MachineSet Migration Controller

## Overview

Hands a `MachineSet` over between the Machine API and Cluster API when a user
changes `spec.authoritativeAPI`. The protocol mirrors the Machine migration
controller: seed status, wait for synchronization, mark migrating, pause the
outgoing authoritative resource, unpause the incoming one, then switch
`status.authoritativeAPI` and reset the sync status.

## Interface

- `MachineSetMigrationReconciler`: reconciler holding the client, scheme, event recorder, `Infrastructure`, platform, infra types, and both namespaces - [machineset_migration_controller.go:MachineSetMigrationReconciler]
- `(*MachineSetMigrationReconciler).SetupWithManager(mgr)`: watches Machine API `MachineSet`s plus their Cluster API and infra template counterparts - [machineset_migration_controller.go:SetupWithManager]
- `(*MachineSetMigrationReconciler).Reconcile(ctx, req)`: runs the migration protocol - [machineset_migration_controller.go:Reconcile]
- `(*MachineSetMigrationReconciler).isSynchronized(ctx, ms)`: checks the outgoing copy is synchronized and up to date - [machineset_migration_controller.go:isSynchronized]
- `(*MachineSetMigrationReconciler).requestOldAuthoritativeResourcePaused(ctx, ms)`: requests pausing of the outgoing authoritative resource - [machineset_migration_controller.go:requestOldAuthoritativeResourcePaused]
- `(*MachineSetMigrationReconciler).ensureUnpauseRequestedOnNewAuthoritativeResource(ctx, ms)`: requests unpausing of the incoming authoritative resource - [machineset_migration_controller.go:ensureUnpauseRequestedOnNewAuthoritativeResource]

## Invariants

- Nothing happens while `spec.authoritativeAPI` equals `status.authoritativeAPI` - [machineset_migration_controller.go:Reconcile]
- An empty `status.authoritativeAPI` seeds the status from the spec and returns without proceeding - [machineset_migration_controller.go:Reconcile]
- Synchronization must be verified before `status.authoritativeAPI` becomes `Migrating`, otherwise the sync controller stops running and the migration deadlocks - [machineset_migration_controller.go:Reconcile]
- Only the Cluster API `MachineSet` paused condition is required; the infra machine template is intentionally not paused because it has no reconciler beyond status updates - [machineset_migration_controller.go:isOldAuthoritativeResourcePaused]
- The synchronized-generation comparison is made against the Cluster API `MachineSet` generation, never the infra machine template, which is immutable - [machineset_migration_controller.go:isSynchronized]
- The final switch resets the synchronized generation and condition through the shared sync helpers - [machineset_migration_controller.go:Reconcile]
- Both namespaces default to the production namespaces when unset - [machineset_migration_controller.go:SetupWithManager]

## Side Effects

- Patches the Machine API `MachineSet` status, including `authoritativeAPI`, through server-side apply with forced ownership - [machineset_migration_controller.go:applyStatusAuthoritativeAPIWithPatch]
- Adds or removes the Cluster API `paused` annotation on the Cluster API `MachineSet` - [machineset_migration_controller.go:requestOldAuthoritativeResourcePaused]
- Reads Cluster API `MachineSet` objects from the CAPI namespace - [machineset_migration_controller.go:isOldAuthoritativeResourcePaused]

## Verification

- Run: `make unit TEST_DIRS="./pkg/controllers/machinesetmigration/..."`
