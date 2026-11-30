# Cluster CAPI Operator Blueprint

The Cluster CAPI Operator manages the installation and lifecycle of the Cluster API Components on Openshift clusters.

The operator itself installs through the normal CVO path on a default cluster: its
payload manifests are gated on the `ClusterAPIOperator` feature gate
[`manifests/0000_30_cluster-api-operator_00_namespace.yaml:feature-gate`], which
is enabled in the `Default` feature set from OCP 5.1 onwards. What remains
tech-preview is the Cluster API machine-management functionality the operator
delivers: every provider component is gated per platform, so a cluster must have
the relevant gates enabled before any Cluster API provider is installed — see
[Feature gates](#feature-gates).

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

### Feature gates

Every gate the operator reads is defined in `openshift/api` and resolved once at
manager start-up by `util.GetFeatureGates`, which turns the cluster's
`FeatureGate` status into a readable gate set
[`pkg/util/featuregates.go:GetFeatureGates`]. A disabled gate never aborts a
manager: the affected controllers are simply not registered, or the provider
component is not selected at all
[`cmd/machine-api-migration/main.go:getControllers`,
`cmd/capi-controllers/main.go:setupPlatformReconcilers`].

Gates are switched on through the cluster `FeatureGate` object's
`spec.featureSet`: `Default` (enabled for everyone), `TechPreviewNoUpgrade`,
`DevPreviewNoUpgrade`, `OKD`, or `CustomNoUpgrade` with an explicit
`spec.customNoUpgrade.enabled` list — the last of which is unsupported and
prevents upgrades [`vendor/github.com/openshift/api/config/v1/types_feature.go:CustomFeatureGates`].

#### Gates used by this operator

| Gate | What it controls here | Where it is used |
| --- | --- | --- |
| `ClusterAPIOperator` | Ships the operator–ClusterAPI payload itself: namespace, deployment, RBAC, `ClusterOperator`, `ClusterAPI` CR, services and network policies. Not read by Go code | [`manifests/0000_30_cluster-api-operator_00_namespace.yaml:feature-gate`] |
| `ClusterAPIMachineManagement` | Base gate: without it no provider component is selected and no ancillary controller or reconciler runs | [`pkg/util/featuregates.go:ShouldRunAncillaryCAPIControllers`], [`pkg/controllers/revision/revision_controller.go:buildComponentList`] |
| `ClusterAPIMachineManagementAWS` | Pulls AWS in as a Cluster API-managed platform (includes the AWS `CredentialsRequest` and the AWS provider profile) | [`pkg/util/featuregates.go:IsCAPIEnabledForPlatform`], [`manifests/0000_30_cluster-api_01_credentials-request.yaml:feature-gate`] |
| `ClusterAPIMachineManagementAzure` | As above for Azure (Azure Stack excluded) | [`pkg/util/featuregates.go:IsCAPIEnabledForPlatform`] |
| `ClusterAPIMachineManagementBareMetal` | As above for BareMetal | [`pkg/util/featuregates.go:IsCAPIEnabledForPlatform`] |
| `ClusterAPIMachineManagementGCP` | As above for GCP | [`pkg/util/featuregates.go:IsCAPIEnabledForPlatform`] |
| `ClusterAPIMachineManagementOpenStack` | As above for OpenStack | [`pkg/util/featuregates.go:IsCAPIEnabledForPlatform`] |
| `ClusterAPIMachineManagementPowerVS` | As above for PowerVS | [`pkg/util/featuregates.go:IsCAPIEnabledForPlatform`] |
| `ClusterAPIMachineManagementVSphere` | As above for vSphere | [`pkg/util/featuregates.go:IsCAPIEnabledForPlatform`] |
| `CRDCompatibilityRequirementOperator` | Ships the CRD Compatibility Checker operand and its managing operator, including the `CompatibilityRequirement` CRDs and webhook assets. Not read by Go code | [`manifests/0000_20_crd-compatibility-checker_00_namespace.yaml:feature-gate`], [`manifests/0000_21_crd-compatibility-checker-operator_04_deployment.yaml:feature-gate`] |
| `MachineAPIMigration` | Enables the migration manager; without it that binary starts, logs and registers no controllers | [`cmd/machine-api-migration/main.go:getControllers`] |
| `MachineAPIMigrationAWS` | Registers the machine/machine-set migration and sync controllers for AWS | [`pkg/util/featuregates.go:IsMAPIMigrationEnabledForPlatform`] |
| `MachineAPIMigrationAzure` | Same for Azure — defined in the API but disabled in every feature set | [`pkg/util/featuregates.go:IsMAPIMigrationEnabledForPlatform`] |
| `MachineAPIMigrationBareMetal` | Same for BareMetal — disabled in every feature set | [`pkg/util/featuregates.go:IsMAPIMigrationEnabledForPlatform`] |
| `MachineAPIMigrationGCP` | Same for GCP — disabled in every feature set | [`pkg/util/featuregates.go:IsMAPIMigrationEnabledForPlatform`] |
| `MachineAPIMigrationOpenStack` | Same for OpenStack | [`pkg/util/featuregates.go:IsMAPIMigrationEnabledForPlatform`] |
| `MachineAPIMigrationPowerVS` | Same for PowerVS — disabled in every feature set | [`pkg/util/featuregates.go:IsMAPIMigrationEnabledForPlatform`] |
| `MachineAPIMigrationVSphere` | Same for vSphere, gated more strictly than the other enabled platforms (DevPreview only) | [`pkg/util/featuregates.go:IsMAPIMigrationEnabledForPlatform`] |

#### Availability by release

Each cell is the **most available** FeatureSet that enables the gate in that
release, ordered `Default` > `OKD` > `TechPreviewNoUpgrade` >
`DevPreviewNoUpgrade`. `Default` means the gate is on with no opt-in;
`DevPreviewNoUpgrade` means the gate is preview-gated only, and is also enabled
under `TechPreviewNoUpgrade`. `—` means the gate is absent from that release, or
is registered but disabled in every feature set.

| Gate | 4.19 | 4.20 | 4.21 | 4.22 | 4.23 | 5.0 | 5.1 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| `ClusterAPIOperator` | — | — | — | — | — | — | Default |
| `ClusterAPIMachineManagement` | — | — | TechPreviewNoUpgrade | TechPreviewNoUpgrade | TechPreviewNoUpgrade | TechPreviewNoUpgrade | TechPreviewNoUpgrade |
| `ClusterAPIMachineManagementAWS` | — | — | — | TechPreviewNoUpgrade | TechPreviewNoUpgrade | TechPreviewNoUpgrade | TechPreviewNoUpgrade |
| `ClusterAPIMachineManagementAzure` | — | — | — | TechPreviewNoUpgrade | TechPreviewNoUpgrade | TechPreviewNoUpgrade | TechPreviewNoUpgrade |
| `ClusterAPIMachineManagementBareMetal` | — | — | — | TechPreviewNoUpgrade | TechPreviewNoUpgrade | TechPreviewNoUpgrade | TechPreviewNoUpgrade |
| `ClusterAPIMachineManagementGCP` | — | — | — | TechPreviewNoUpgrade | TechPreviewNoUpgrade | TechPreviewNoUpgrade | TechPreviewNoUpgrade |
| `ClusterAPIMachineManagementOpenStack` | — | — | — | TechPreviewNoUpgrade | TechPreviewNoUpgrade | TechPreviewNoUpgrade | TechPreviewNoUpgrade |
| `ClusterAPIMachineManagementPowerVS` | — | — | — | TechPreviewNoUpgrade | TechPreviewNoUpgrade | TechPreviewNoUpgrade | TechPreviewNoUpgrade |
| `ClusterAPIMachineManagementVSphere` | — | — | DevPreviewNoUpgrade | TechPreviewNoUpgrade | TechPreviewNoUpgrade | TechPreviewNoUpgrade | TechPreviewNoUpgrade |
| `CRDCompatibilityRequirementOperator` | — | — | TechPreviewNoUpgrade | TechPreviewNoUpgrade | TechPreviewNoUpgrade | TechPreviewNoUpgrade | Default |
| `MachineAPIMigration` | TechPreviewNoUpgrade | TechPreviewNoUpgrade | TechPreviewNoUpgrade | TechPreviewNoUpgrade | TechPreviewNoUpgrade | TechPreviewNoUpgrade | TechPreviewNoUpgrade |
| `MachineAPIMigrationAWS` | — | — | — | TechPreviewNoUpgrade | TechPreviewNoUpgrade | TechPreviewNoUpgrade | TechPreviewNoUpgrade |
| `MachineAPIMigrationAzure` | — | — | — | — | — | — | — |
| `MachineAPIMigrationBareMetal` | — | — | — | — | — | — | — |
| `MachineAPIMigrationGCP` | — | — | — | — | — | — | — |
| `MachineAPIMigrationOpenStack` | — | — | — | TechPreviewNoUpgrade | TechPreviewNoUpgrade | TechPreviewNoUpgrade | TechPreviewNoUpgrade |
| `MachineAPIMigrationPowerVS` | — | — | — | — | — | — | — |
| `MachineAPIMigrationVSphere` | — | — | — | DevPreviewNoUpgrade | DevPreviewNoUpgrade | DevPreviewNoUpgrade | DevPreviewNoUpgrade |

The matrix starts at 4.19 because that is the first release in which any gate
this repository uses is enabled (`MachineAPIMigration`), and ends at 5.1, the
newest release branch. `release-5.2` already exists in `openshift/api` and
currently carries identical gate state, so a 5.2 column would repeat the 5.1
column.

Sources: `features/features.go` on each `release-X.Y` branch of `openshift/api`,
for example
[`release-5.1`](https://github.com/openshift/api/blob/release-5.1/features/features.go)
and
[`release-4.22`](https://github.com/openshift/api/blob/release-4.22/features/features.go),
cross-checked against the generated per-feature-set payload artifacts
[`payload-manifests/featuregates/`](https://github.com/openshift/api/tree/release-5.1/payload-manifests/featuregates)
(`featureGate-*-SelfManagedHA-*.yaml`), which enumerate the gates each set
enables.

#### Enabling a feature set

```sh
kubectl edit featuregate
```

Set the spec to the following

```yaml
spec:
  featureSet: TechPreviewNoUpgrade
```

To enable a subset instead, set `featureSet: CustomNoUpgrade` and list the gates
under `spec.customNoUpgrade.enabled` — note that `CustomNoUpgrade` is
unsupported and prevents upgrades
[`vendor/github.com/openshift/api/config/v1/types_feature.go:CustomFeatureGates`].

### New infrastructure provider onboarding

Steps for infrastructure provider onboarding are documented in
[docs/provideronboarding.md](docs/provideronboarding.md).

### Running operator locally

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
- admission-policies: hand-written `ValidatingAdmissionPolicy` inputs rendered
  into the operator's `default` and `aws` profiles (no code; no contract).
- capi-operator-manifests: generated per-profile `manifests.yaml` and
  `metadata.yaml`, committed and shipped in the operator image; read back at
  runtime as provider profiles (generated; no contract).
- manifests: deployment manifests for the operator itself (no code; not
  documented as a code contract).
- ocp-manifests-input: kustomize overlay input for the operator's `default`
  profile (no code; no contract).
- docs: prose design and onboarding documentation linked above (no code).

## Global Invariants

- The operator starts on a cluster with no non-default feature gates enabled:
  gates only select which controllers are registered and which payload objects
  CVO applies, and a disabled gate is handled as "nothing to do" rather than as
  an error [`pkg/util/featuregates.go:GetFeatureGates`,
  `cmd/machine-api-migration/main.go:getControllers`].
- Every gate a controller depends on is checked through `util`
  (`IsCAPIEnabledForPlatform`, `IsMAPIMigrationEnabledForPlatform`,
  `ShouldRunAncillaryCAPIControllers`) rather than by nameless string lookups,
  so a platform cannot be half-enabled
  [`pkg/util/featuregates.go:IsCAPIEnabledForPlatform`].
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

- Run: `make build`
- Run: `make unit` — envtest suites; fetches the API server and etcd binaries into `.localtestenv` first, and accepts `TEST_DIRS` for a single subtree (e.g. `make unit TEST_DIRS="./pkg/.../..."`)
- Run: `make test` — `verify` (`generate`, `fmt`, `lint`, `verify-ocp-manifests`) followed by `unit`
- Run: `make e2e` — live-cluster suites against the active kubeconfig
