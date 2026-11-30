# Cluster CAPI Operator Blueprint

The Cluster CAPI Operator manages the installation and lifecycle of the Cluster API Components on Openshift clusters.

> **Note:** This operator only runs on TechPreview clusters.

## System Overview

The operator is the bridge between OpenShift's Machine API (MAPI) and the
upstream Cluster API (CAPI). It runs two long-lived control planes plus a
migration control plane, each as a separate manager binary built from `cmd/`
through the Makefile `bin/%` pattern:

- `capi-operator` publishes the operator's own `ClusterOperator` status, and
  manages the `capi-installer` Deployment
  (`pkg/controllers/installerdeployment/deployment.go:deploymentName`) and the
  upgrade-assessment Pods (`pkg/controllers/upgradeable/upgradeable_controller.go:Reconcile`).
- `capi-installer` discovers provider images mounted into its pod
  (`pkg/providerimages`), renders them into content-addressed revisions that it
  records in `ClusterAPI.status.revisions`
  (`pkg/controllers/revision/revision_controller.go:Reconcile`), and applies the
  rendered objects itself through boxcutter phases
  (`pkg/controllers/installer/boxcutter.go:toBoxcutterRevision`).
- `capi-controllers` keeps the management cluster's own Cluster API `Cluster`,
  its infrastructure cluster object, and the worker user data secret in sync
  with the Machine API equivalents.
- `machine-api-migration` performs the handover and continuous synchronization
  between Machine API and Cluster API machine and machine set objects.

Two further binaries are compatibility tooling rather than reconcilers of the
main cluster: `crd-compatibility-checker-operator` manages the
crd-compatibility-checker operand Deployment (and its PDB) that serves the
`CompatibilityRequirement` webhooks, and `crd-compatibility-checker` is that
operand's manager. Two short-lived assessment pod entrypoints
(`upgradeable-compatibility-requirements`, `upgradeable-payload-images-extractor`)
run inside the upgrade assessment workflow. The `manifests-gen` build target and
`bin/cluster-capi-operator-tests-ext` are tooling binaries.

The installation data flow is: provider image reference → manifests mounted in
the installer pod (`pkg/providerimages`) → rendered revision whose content is
hashed into `ContentID()` (`pkg/revisiongenerator`) → `ClusterAPI.status.revisions`
(`pkg/controllers/revision/revision_controller.go:Reconcile`) → boxcutter phases
that apply the rendered objects straight to the cluster
(`pkg/controllers/installer/boxcutter.go:toBoxcutterRevision`). The migration data flow
is: Machine API object + infrastructure object → `pkg/conversion` →
Cluster API object, and the reverse, with `status.authoritativeAPI` and
`status.synchronizedGeneration` (via `pkg/controllers/synccommon`) deciding
which side is authoritative.

### Managed resources

- `operatorv1.ClusterAPI` (`operator.openshift.io/v1`, singleton named
  `cluster`, created by `manifests/0000_30_cluster-api-operator_07_clusterapi.yaml`)
  — the operator's own contract object; the revision controller writes
  `status.revisions`/`status.desiredRevision` and the installer writes
  `status.currentRevision` (`pkg/controllers/revision/revision_controller.go:Reconcile`).
- `operatorv1.ClusterAPIInstallerRevision` — one entry of
  `ClusterAPI.status.revisions`, carrying the content-addressed revision name,
  revision index, content ID and component list that `capi-installer` applies
  (`pkg/revisiongenerator/revision.go:ToAPIRevision`).
- [Cluster](https://cluster-api.sigs.k8s.io/developer/architecture/controllers/cluster.html) - CAPI Cluster CR that
represents current cluster, it is treated as management and workload cluster at the same time.
- [InfrastructureCluster](https://cluster-api.sigs.k8s.io/developer/providers/cluster-infrastructure.html) - CAPI Infrastructure Cluster CR that represents the infrastructure cluster.
- Worker userdata secret - a secret that contains ignition configuration to be used by the worker nodes.
- [Management kubeconfig Secret](docs/management-kubeconfig.md) - `<InfrastructureName>-kubeconfig` in `openshift-cluster-api`, consumed by CAPI components running in-cluster.

### Controller design documents

- [ClusterOperator Controller](docs/controllers/clusteroperator.md)
- [Core cluster Controller](docs/controllers/core-cluster.md)
- [Infra cluster Controller](docs/controllers/infra-cluster.md)
- [Secret sync Controller](docs/controllers/secretsync.md)
- [CRD Compatibility Checker Operator](docs/controllers/crd-compatibility-checker-operator.md)
- [Revision installer](docs/controllers/revision-installer.md)
- [Upgradeable (upgrade assessment)](docs/controllers/upgradeable.md)

## Subdirectories & System Boundaries

- cmd: [./cmd/README.md](./cmd/README.md) — the manager, operand, assessment-pod,
  and tooling entry points, with their manager names, leader-election leases and
  registered controllers.
- pkg: [./pkg/README.md](./pkg/README.md) — the library half of the module:
  controllers, the Machine API ↔ Cluster API conversion library, provider image
  discovery, revision rendering, ClusterOperator status publishing and webhooks.
- e2e: [./e2e/README.md](./e2e/README.md) — live-cluster Ginkgo/Gomega suites and
  the shared `framework` helper library.
- hack: [./hack/README.md](./hack/README.md) — Makefile-invoked development and
  CI scripts, including per-platform cluster creation and rebasebot hooks.
- manifests-gen: [./manifests-gen/README.md](./manifests-gen/README.md) — the
  standalone transformer that converts upstream provider manifests into
  OpenShift-compatible per-profile `manifests.yaml` output.
- openshift-tests-extension: [./openshift-tests-extension/README.md](./openshift-tests-extension/README.md) —
  the separate Go module that builds `cluster-capi-operator-tests-ext` for
  OpenShift test discovery.
- manifests: deployment manifests for the operator itself (no code; not
  documented as a code contract).
- docs: prose design and onboarding documentation linked above (no code).

## Global Invariants

- Feature-gated behaviour is decided once per binary from the cluster's
  `FeatureGate`/`ClusterVersion` state via `util.GetFeatureGates`, and every
  reconciler that must respect it is registered under that gate
  (`cmd/capi-controllers/main.go:setupPlatformReconcilers`).
- Leader election identity is derived from the manager name
  (`<managerName>-leader`), so two binaries must never share a manager name
  (`pkg/commoncmdoptions/commonoptions.go:InitOperatorConfig`).
- Cluster API objects created by this operator live in the namespaces fixed by
  `pkg/controllers/common_consts.go` (`DefaultCAPINamespace`,
  `DefaultMAPINamespace`, `DefaultOperatorNamespace`); Machine API objects stay
  in the openshift machine namespace.
- `status.authoritativeAPI` has exactly one authoritative side per machine or
  machine set; synchronization controllers only mirror from the authoritative
  side (`pkg/controllers/synccommon/migratestatus.go:ApplyAuthoritativeAPI`).
- Revision content is hashed into `ContentID()` and the revision name is
  `<releaseVersion>-<contentID[:8]>-<index>`, so identical rendered content
  always yields the same revision name
  (`pkg/revisiongenerator/revision.go:buildRevisionName`).

## Global Side Effects

- Writes cluster-scoped OpenShift API objects: `ClusterOperator/cluster-api`
  status and `CompatibilityRequirement` objects.
- Creates and updates Cluster API namespaced objects (`Cluster`, provider
  infrastructure clusters, `Machine`, `MachineSet`, secrets) in
  `openshift-cluster-api`, the `capi-installer` Deployment in
  `openshift-cluster-api-operator`, the upgrade-assessment pods, and the operand
  Deployment and PDB in `openshift-compatibility-requirements-operator`.
- Applies the rendered provider manifests as unstructured objects
  (`pkg/controllers/installer/boxcutter.go:toBoxcutterRevision`), so provider
  kinds are written from manifests rather than from typed Go structs. CRDs named
  in `ClusterAPI.spec.unmanagedCustomResourceDefinitions` are dropped instead of
  installed and replaced by a `CompatibilityRequirement`
  (`pkg/controllers/installer/boxcutter.go:transformComponentObjects`).
- Reads provider manifests from inside the installer pod's filesystem, and reads
  release-payload image references from the cluster version / release image.
- On migration, patches Machine API and Cluster API objects' spec, labels,
  annotations, finalizers and paused state, so it mutates both APIs' objects for
  the same underlying machine.

## System Verification

- Build everything: `make build`
- Unit and envtest suites: `make unit` (single package subtree: `make unit TEST_DIRS="./pkg/.../..."`)
- Full gate (`make test`: `verify` — `generate`, `fmt`, `lint`,
  `verify-ocp-manifests` — then `unit`)
- Live-cluster e2e: `make e2e` (requires `KUBECONFIG`)

## New infrastructure provider onboarding

Steps for infrastructure provider onboarding are documented in
[docs/provideronboarding.md](docs/provideronboarding.md).

## Running operator locally

Downscale cluster version operator deployment;

```sh
kubectl scale deployment cluster-version-operator -nopenshift-cluster-version --replicas=0
```

Downscale capi-operator deployment:

```sh
kubectl scale deployment capi-operator -nopenshift-cluster-api-operator --replicas=0
```

Downscale capi-controllers deployment:

```sh
kubectl scale deployment capi-controllers -nopenshift-cluster-api --replicas=0
```

Compile and run operator:

```sh
make build && ./bin/capi-operator
```

Or run the controllers:

```sh
make build && ./bin/capi-controllers
```

## Unit tests

```sh
make test
```

### Enabling technical preview featureset

```sh
kubectl edit featuregate
```

Set the spec to the following

```yaml
spec:
  featureSet: TechPreviewNoUpgrade
```
