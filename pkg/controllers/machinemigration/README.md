# Machine Migration Controller

## Overview

Hands a `Machine` over between the Machine API and Cluster API when a user
changes `spec.authoritativeAPI`. Migration is a multi-step protocol rather than
a single write: the controller seeds the status, waits for the outgoing copy to
be fully synchronized, marks the resource as migrating, pauses the outgoing
authoritative resource, requests the incoming one be unpaused, and only then
switches `status.authoritativeAPI` and resets the sync status.

## Interface

- `MachineMigrationReconciler`: reconciler holding the client, scheme, event recorder, `Infrastructure`, platform, infra types, and both namespaces - [machine_migration_controller.go:MachineMigrationReconciler]
- `(*MachineMigrationReconciler).SetupWithManager(mgr)`: watches Machine API `Machine`s plus their Cluster API and infra counterparts - [machine_migration_controller.go:SetupWithManager]
- `(*MachineMigrationReconciler).Reconcile(ctx, req)`: runs the migration protocol - [machine_migration_controller.go:Reconcile]
- `(*MachineMigrationReconciler).isSynchronized(ctx, m)`: checks the outgoing copy is synchronized and up to date - [machine_migration_controller.go:isSynchronized]
- `(*MachineMigrationReconciler).requestOldAuthoritativeResourcePaused(ctx, m)`: requests pausing of the outgoing authoritative resource - [machine_migration_controller.go:requestOldAuthoritativeResourcePaused]
- `(*MachineMigrationReconciler).ensureUnpauseRequestedOnNewAuthoritativeResource(ctx, m)`: requests unpausing of the incoming authoritative resource - [machine_migration_controller.go:ensureUnpauseRequestedOnNewAuthoritativeResource]

## Invariants

- Nothing happens while `spec.authoritativeAPI` equals `status.authoritativeAPI` - [machine_migration_controller.go:Reconcile]
- An empty `status.authoritativeAPI` means first sight of the resource: the status is seeded from the spec and reconciliation returns without proceeding - [machine_migration_controller.go:Reconcile]
- Synchronization must be verified *before* `status.authoritativeAPI` is set to `Migrating`, because after that point the sync controller no longer runs and the resource would deadlock - [machine_migration_controller.go:Reconcile]
- `Migrating` is not a valid spec value and is rejected by OpenAPI validation; the controller only ever writes it to status - [machine_migration_controller.go:requestOldAuthoritativeResourcePaused]
- Only when migrating back to Machine API must both the Cluster API `Machine` and its infra machine report paused; when `spec.authoritativeAPI` is Cluster API the outgoing Machine API `Machine`'s own `Paused` condition is the only check - [machine_migration_controller.go:isOldAuthoritativeResourcePaused]
- The final switch resets `synchronizedGeneration` to zero and sets the `Synchronized` condition to `Unknown` with reason `AuthoritativeAPIChanged`, so the sync controller re-publishes it - [machine_migration_controller.go:Reconcile]
- Both namespaces default to the production namespaces when unset, which exists so tests can override them - [machine_migration_controller.go:SetupWithManager]
- The initial status seed mirrors logic that also lives in the Machine API controllers, so a change here must be reflected there - [machine_migration_controller.go:Reconcile]

## Side Effects

- Patches the Machine API `Machine` status, including `authoritativeAPI`, through server-side apply with forced ownership - [machine_migration_controller.go:applyStatusAuthoritativeAPIWithPatch]
- Adds or removes the Cluster API `paused` annotation on the Cluster API `Machine` and its infra machine - [machine_migration_controller.go:requestOldAuthoritativeResourcePaused]
- Reads Cluster API `Machine` and infra machine objects from the CAPI namespace - [machine_migration_controller.go:isOldAuthoritativeResourcePaused]
- Requeues after one second when a pause request needs to propagate, because there is no watch on infra machine paused conditions - [machine_migration_controller.go:Reconcile]

## Verification

- Run: `make unit TEST_DIRS="./pkg/controllers/machinemigration/..."`
