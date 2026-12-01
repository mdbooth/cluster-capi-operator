# CRD Compatibility Indexes

## Overview

Field index definitions shared by the CRD compatibility controllers and webhooks.
The index maps a `CompatibilityRequirement` to the CRD it protects, so both the
controller (to fan a CRD event out to requirements) and the CRD validation webhook
(to find requirements during admission) can select requirements with a field
selector instead of listing and filtering in memory.

## Interface

- `FieldCRDByName`: index name `status.crdName` - [crdcompatibilityrequirement.go:FieldCRDByName]
- `CRDByName(obj client.Object) []string`: index function returning the requirement's `Status.CRDName` - [crdcompatibilityrequirement.go:CRDByName]
- `AddIndexThreadSafe(ctx, mgr, obj, indexName, indexFunc) error`: registers an index at most once per manager - [crdcompatibilityrequirement.go:AddIndexThreadSafe]

## Invariants

- The index key is the status field `crdName`, not a spec reference - [crdcompatibilityrequirement.go:FieldCRDByName]
- `AddIndexThreadSafe` is idempotent: the `(indexName, manager)` pair is recorded in a package-level `sync.Map`, so repeated setup calls for the same manager do not re-register the index - [crdcompatibilityrequirement.go:AddIndexThreadSafe]
- The `(indexName, manager)` key is stored before `IndexField` runs, so a registration that fails is still recorded and is never retried for that manager - [crdcompatibilityrequirement.go:AddIndexThreadSafe]
- `CRDByName` panics on any object that is not a `CompatibilityRequirement`, because a wrong-typed object means the index was registered for the wrong type - [crdcompatibilityrequirement.go:CRDByName]

## Side Effects

- Mutates the manager's field indexer by registering `FieldCRDByName` for the indexed object - [crdcompatibilityrequirement.go:AddIndexThreadSafe]
- Mutates package-level state in the `indexesAdded` map - [crdcompatibilityrequirement.go:AddIndexThreadSafe]

## Verification

- Run: `make unit TEST_DIRS="./pkg/controllers/crdcompatibility/..."`
- This directory has no test suite of its own; the recursive target covers it.
