# CRD Compatibility Operator Controller

## Overview

Manages the CRD Compatibility Checker operand: the controllers Deployment and its
PodDisruptionBudget. Replica count and disruption budget follow the cluster's
control plane topology, so a single-replica control plane gets a single operand
replica and no disruption budget, while highly available control planes get two
replicas protected by a budget.

Design notes: [docs/controllers/crd-compatibility-checker-operator.md](../../../docs/controllers/crd-compatibility-checker-operator.md).

## Interface

- `CRDCompatibilityOperatorController`: controller struct holding the client, scheme, operand namespace, and operand image - [controller.go:CRDCompatibilityOperatorController]
- `NewCRDCompatibilityOperatorController(client, scheme, namespace, operandImage) *CRDCompatibilityOperatorController`: constructor - [controller.go:NewCRDCompatibilityOperatorController]
- `(*CRDCompatibilityOperatorController).SetupWithManager(mgr)`: watches the cluster `Infrastructure` and both operand objects - [controller.go:SetupWithManager]
- `(*CRDCompatibilityOperatorController).Reconcile(ctx, req)`: derives the topology and reconciles the operand - [controller.go:Reconcile]
- `buildDesiredDeployment(namespace, image, replicas)`, `buildDesiredPDB(namespace)`: overlay dynamic fields onto the embedded manifests - [resources.go:buildDesiredDeployment]
- `[bindata](./bindata/README.md)`: generated embedded operand manifests

## Invariants

- The default is two replicas with a PodDisruptionBudget; `SingleReplicaTopologyMode` switches to one replica and no budget - [controller.go:Reconcile]
- On single-replica topologies the PodDisruptionBudget is actively deleted, not merely left unmanaged, and a `NotFound` result is tolerated - [controller.go:reconcilePDB]
- Operand object names are fixed: `compatibility-requirements-controllers` for the Deployment and `compatibility-requirements-controllers-pdb` for the budget - [controller.go:operandDeploymentName]
- All watches collapse to a single fixed reconcile key, because the controller has one logical operand regardless of which event arrived - [controller.go:SetupWithManager]
- The embedded Deployment and PDB are parsed strictly at package init; a parse failure or a missing asset panics rather than starting a broken controller - [resources.go:init]
- `RELEASE_VERSION` is taken from the operator's own environment and defaults to `0.0.1-snapshot` - [resources.go:buildDesiredDeployment]
- The Deployment's spec and labels and the PDB's spec are the only fields patched; other fields are left as-is - [controller.go:reconcileDeployment]

## Side Effects

- Creates or patches the operand Deployment in the operand namespace - [controller.go:reconcileDeployment]
- Creates, patches, or deletes the operand PodDisruptionBudget - [controller.go:reconcilePDB]
- Reads the cluster `Infrastructure` to determine control plane topology - [controller.go:Reconcile]
- Reads the `RELEASE_VERSION` environment variable - [resources.go:buildDesiredDeployment]

## Verification

- Run: `make unit TEST_DIRS="./pkg/controllers/crdcompatibilityoperator/..."`
