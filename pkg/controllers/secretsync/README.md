# Secret Sync Controller

## Overview

Copies the worker user data secret from the Machine API namespace into the
Cluster API namespace, translating the Machine API secret shape into the shape
Cluster API bootstrap providers expect. Without this copy, Cluster API machines
cannot bootstrap because the ignition payload lives only in the Machine API
namespace.

Design notes: [docs/controllers/secretsync.md](../../../docs/controllers/secretsync.md).

## Interface

- `UserDataSecretController`: controller struct holding the client, managed namespace, and scheme - [secret_sync_controller.go:UserDataSecretController]
- `SecretSourceNamespace`: source namespace `openshift-machine-api` - [secret_sync_controller.go:SecretSourceNamespace]
- `ResultGenerator`: result generator for this controller's sub-conditions - [secret_sync_controller.go:ResultGenerator]
- `(*UserDataSecretController).SetupWithManager(mgr)`: watches the secret in both namespaces and the `ClusterOperator` - [secret_sync_controller.go:SetupWithManager]
- `(*UserDataSecretController).Reconcile(ctx, req)`: reconciles then writes the ClusterOperator status - [secret_sync_controller.go:Reconcile]
- `(*UserDataSecretController).syncSecretData(ctx, source, target)`: creates or updates the target secret - [secret_sync_controller.go:syncSecretData]
- `(*UserDataSecretController).areSecretsEqual(source, target)`: equality check that suppresses redundant writes - [secret_sync_controller.go:areSecretsEqual]

## Invariants

- Both secrets are named `worker-user-data`; only the namespaces differ - [secret_sync_controller.go:managedUserDataSecretName]
- The Machine API `userData` key maps to the Cluster API `value` key, and the target always gains `format: ignition` - [secret_sync_controller.go:syncSecretData]
- A missing source secret is success, not an error: there is nothing to synchronize yet - [secret_sync_controller.go:reconcile]
- A source secret without the `userData` key is an error rather than an empty copy - [secret_sync_controller.go:syncSecretData]
- Equality covers `Immutable`, the user data bytes, `StringData`, and `Type`, so any drift in those fields triggers a write - [secret_sync_controller.go:areSecretsEqual]
- Secret events are filtered to exactly `<namespace>/worker-user-data` in the managed and source namespaces - [watch_predicates.go:userDataSecretPredicate]
- The controller's reconcile is triggered from the `ClusterOperator` it owns, so its own status writes feed back into reconciliation - [secret_sync_controller.go:SetupWithManager]

## Side Effects

- Creates or updates a Secret in the managed namespace - [secret_sync_controller.go:syncSecretData]
- Reads the Machine API user data secret from `openshift-machine-api` - [secret_sync_controller.go:reconcile]
- Writes this controller's sub-conditions on the `cluster-api` `ClusterOperator` - [secret_sync_controller.go:Reconcile]

## Verification

- Run: `make unit TEST_DIRS="./pkg/controllers/secretsync/..."`
