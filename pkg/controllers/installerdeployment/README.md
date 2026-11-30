# Installer Deployment Controller

## Overview

Maintains the `capi-installer` Deployment. The installer runs on the management
cluster and needs the container images of every provider it may install:
provider image references come from the current-release image ConfigMap and from
the images recorded in the `ClusterAPI` revisions. The controller unions both
sets and mounts each image as a volume so the installer never pulls from a
registry itself.

## Interface

- `InstallerDeploymentReconciler`: reconciler holding the client, target namespace, and the operator's own container image - [controller.go:InstallerDeploymentReconciler]
- `(*InstallerDeploymentReconciler).Reconcile(ctx, req)`: unions the image references and applies the Deployment - [controller.go:Reconcile]
- `(*InstallerDeploymentReconciler).SetupWithManager(mgr)`: watches the Deployment, the image ConfigMap, and the `ClusterAPI` singleton - [controller.go:SetupWithManager]
- `buildDesiredDeployment(containerImage, namespace, imageRefs)`: overlays dynamic fields onto the embedded base Deployment - [deployment.go:buildDesiredDeployment]

## Invariants

- The desired image set is the union of the current-release ConfigMap references and the `ClusterAPI` revision references, so an upgrade keeps old provider images available during teardown - [controller.go:Reconcile]
- A missing image ConfigMap is treated as an empty set rather than an error - [controller.go:getConfigMap]
- A missing `ClusterAPI` singleton is treated as having no revisions rather than an error - [controller.go:getClusterAPI]
- The base Deployment is parsed strictly from the embedded `assets/deployment.yaml` at package init; a parse failure panics instead of starting a broken controller - [deployment.go:init]
- `RELEASE_VERSION` is taken from the operator's own environment and defaults to `0.0.1-snapshot` - [deployment.go:buildDesiredDeployment]
- Each image reference yields one image volume mounted read-only under the provider image mount base, named by `providerimages.VolumeNameForImageRef`; references are sorted for deterministic output - [deployment.go:buildDesiredDeployment]
- `TypeMeta` is set before patching because server-side apply requires the applied manifest to be self-describing - [controller.go:applyDeployment]

## Side Effects

- Patches the `capi-installer` Deployment with server-side apply, field manager `capi-operator-installer-deployment`, forcing ownership - [controller.go:applyDeployment]
- Reads the image ConfigMap and the `ClusterAPI` singleton from the API server - [controller.go:Reconcile]
- Reads the `RELEASE_VERSION` environment variable - [deployment.go:buildDesiredDeployment]

## Verification

- Run: `make unit TEST_DIRS="./pkg/controllers/installerdeployment/..."`
