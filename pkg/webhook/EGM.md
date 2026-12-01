# Cluster Webhook

## Overview

Admission validation for the Cluster API `Cluster` resource. `ClusterWebhook` is a
controller-runtime `admission.Validator[*clusterv1.Cluster]` that constrains which
`Cluster` objects may be created, updated, or deleted on an OpenShift cluster. It is
the guard rail that keeps the single management `Cluster` in `openshift-cluster-api`
consistent with the cluster's `Infrastructure` object and with the set of
infrastructure providers this operator supports.

Registered by the `capi-controllers` binary (`cmd/capi-controllers/main.go`).

## Interface

- `ClusterWebhook` — validator struct holding a `client.Client` [cluster.go:ClusterWebhook]
- `(*ClusterWebhook).SetupWebhookWithManager(mgr ctrl.Manager) error` — captures `mgr.GetClient()` and registers the validator for `clusterv1.Cluster` [cluster.go:SetupWebhookWithManager]
- `(*ClusterWebhook).ValidateCreate(ctx, cluster) (admission.Warnings, error)` [cluster.go:ValidateCreate]
- `(*ClusterWebhook).ValidateUpdate(ctx, oldObj, newObj) (admission.Warnings, error)` [cluster.go:ValidateUpdate]
- `(*ClusterWebhook).ValidateDelete(ctx, cluster) (admission.Warnings, error)` [cluster.go:ValidateDelete]
- `knownInfraClusterKinds() []string` / `isKnownInfraClusterKind(kind string) bool` — allowed `spec.infrastructureRef.kind` values [cluster.go:knownInfraClusterKinds]
- Sentinel errors `errUnexpectedClusterName`, `errNamespaceDeletionNotAllowed` [cluster.go:errUnexpectedClusterName], [cluster.go:errNamespaceDeletionNotAllowed]

## Invariants

- Only `clusterv1.Cluster` is validated; no other kind is registered by this package [cluster.go:SetupWebhookWithManager].
- `spec.infrastructureRef` must be defined on both create and update, and failure is reported against the field path `spec.infrastructureRef` [cluster.go:ValidateCreate], [cluster.go:ValidateUpdate].
- `spec.infrastructureRef.kind` must be one of `AWSCluster`, `AzureCluster`, `GCPCluster`, `IBMPowerVSCluster`, `OpenStackCluster`, `VSphereCluster`, `Metal3Cluster` [cluster.go:knownInfraClusterKinds].
- In the `openshift-cluster-api` namespace, the `Cluster` name must equal `Infrastructure.Status.InfrastructureName`; any other namespace skips the check [cluster.go:validateClusterName].
- The name check only runs on create; update validates `infrastructureRef` only [cluster.go:ValidateUpdate].
- A `Cluster` in `openshift-cluster-api` can never be deleted; deletion in other namespaces is allowed [cluster.go:ValidateDelete].
- Create-time violations are aggregated with `utilerrors.NewAggregate`, with one exception: an
  undefined `spec.infrastructureRef` returns `field.Required` immediately, so the cluster-name
  check is skipped on that path and the aggregate only ever carries the unsupported-kind and
  cluster-name errors [cluster.go:ValidateCreate].

## Side Effects

- Reads the `Infrastructure` singleton at name `cluster`, namespace `default` on every create in
  `openshift-cluster-api`, through the manager client captured at setup — a caching client, so
  the object is served from the manager cache rather than a live API read per request
  [cluster.go:fetchInfrastructureObject], [cluster.go:SetupWebhookWithManager]. In
  `capi-controllers` that cache is namespace-restricted for namespaced objects
  [../../cmd/capi-controllers/main.go:getDefaultCacheOptions].
- Registering the webhook mutates the manager's webhook builder and stores the manager client on the receiver [cluster.go:SetupWebhookWithManager].
- No writes: the validator never mutates or patches objects.

## Verification

```sh
make build   # compiles pkg/webhook into bin/capi-controllers (no test files in this package)
```
