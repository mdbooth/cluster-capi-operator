# Sync Common

## Overview

Shared server-side-apply machinery for the Machine API ↔ Cluster API
synchronization controllers. Both directions of sync need to publish the same
`Synchronized` condition and synchronized generation, and the migration
controllers need to switch `authoritativeAPI` and reset that status atomically.
Keeping this in one place lets a single write carry the fields of two different
field owners where a validation rule requires it.

## Interface

```go
func ApplySyncStatus(ctx, k8sClient, controllerName, applyConfigConstructor, mapiObj, status, reason, message, generation) error
func ApplyAuthoritativeAPI(ctx, k8sClient, controllerName, newApplyConfig, mapiObj, authority) error
func ApplyAuthoritativeAPIAndResetSyncStatus(ctx, k8sClient, controllerName, newApplyConfig, mapiObj, authority) error
```

- `ApplySyncStatus`: writes the `Synchronized` condition and synchronized generation - [syncstatus.go:ApplySyncStatus]
- `ApplyAuthoritativeAPI`: writes the migration controller's `authoritativeAPI` status - [migratestatus.go:ApplyAuthoritativeAPI]
- `ApplyAuthoritativeAPIAndResetSyncStatus`: writes `authoritativeAPI` and resets the sync status in one operation - [migratestatus.go:ApplyAuthoritativeAPIAndResetSyncStatus]
- `syncObjApplyConfiguration`, `syncStatusApplyConfiguration`, `syncObjApplyConfigurationP`, `syncStatusApplyConfigurationP`, `syncObjApplyConfigurationConstructor`: generic constraints over generated apply configurations - [applyconfiguration.go:syncObjApplyConfiguration]
- All three entry points are generic over the object pointer, its status pointer, and the constructor for the generated apply configuration - [syncstatus.go:ApplySyncStatus]

## Invariants

- Only Machine API `Machine` and `MachineSet` are supported; any other type is rejected with `errUnsupportedSyncStatusType` - [syncstatus.go:getPreviousSyncStatus]
- The condition type is always `Synchronized`, reason and message are caller supplied, and the previous `lastTransitionTime` is preserved unless the condition's status changed - [syncstatus.go:newSyncStatusApplyConfiguration]
- Condition severity is derived from status: `True` → `None`, `False` → `Error`, `Unknown` → `Info`; an unrecognized status is an error - [syncstatus.go:newSyncStatusApplyConfiguration]
- An explicit generation argument overrides the previously recorded synchronized generation; otherwise the existing value is carried forward - [syncstatus.go:newSyncStatusApplyConfiguration]
- Sync status writes include the object's `resourceVersion`, because the migration and sync controllers can race on the same object - [syncstatus.go:newSyncStatusApplyConfiguration]
- The reset path sets the synchronized generation to zero and reports `Unknown`/`AuthoritativeAPIChanged` with the message `Waiting for resync after change of AuthoritativeAPI` - [migratestatus.go:ApplyAuthoritativeAPIAndResetSyncStatus]
- `ApplyAuthoritativeAPIAndResetSyncStatus` writes sync-controller-owned fields under the migration controller's authority in one patch, because a validation rule forbids resetting the synchronized generation without also changing `authoritativeAPI` - [migratestatus.go:applyAuthoritativeAPI]
- `authoritativeAPI` status is written under field owner `<controllerName>-AuthoritativeAPI` with forced ownership - [migratestatus.go:applyAuthoritativeAPI]
- `Synchronized` status is written under field owner `<controllerName>-SynchronizedCondition` with forced ownership - [syncstatus.go:ApplySyncStatus]

## Side Effects

- Patches the Machine API object's status subresource using server-side apply with `ForceOwnership` - [syncstatus.go:ApplySyncStatus]
- Patches the Machine API object's status subresource from the migration controllers, taking ownership of fields normally owned by the sync controller - [migratestatus.go:applyAuthoritativeAPI]

## Verification

- Run: `make unit TEST_DIRS="./pkg/controllers/..."`
- This package has no test suite of its own; it is exercised by the
  `machinesync`, `machinemigration`, and `machinesetmigration` suites.
