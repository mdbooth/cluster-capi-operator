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

The operator bridges OpenShift's Machine API (MAPI) and the upstream Cluster API
(CAPI). The Cluster API components it installs exist for one purpose: managing
**this cluster's own infrastructure**. They are never used to manage other
clusters, and taking over a pre-existing Cluster API installation that manages
other clusters is not a goal [docs/architecture.md](docs/architecture.md#coexistence-different-jobs-not-a-migration-path). It is organised around four functions plus a build-time tooling
component, and every package, binary and manifest set in this repository
implements one of them or is shared plumbing used by several — the code split
follows the functions, not the binaries, because two of the functions span more
than one manager. The reasoning behind the split, the privilege model and the
history of the CRD Compatibility Operator are in
[`docs/architecture.md`](docs/architecture.md).

### Functional components

| Function | Purpose | Implemented by | Contracts |
| --- | --- | --- | --- |
| CRD Compatibility Operator | Serves the `CompatibilityRequirement` validating and mutating webhooks, checking object and CRD changes against a recorded schema. Exists so that a cluster already running its own Cluster API workload for other clusters can be upgraded to a release that also self-manages this cluster's infrastructure, without disturbing it; deliberately independent of every other function here. | `crd-compatibility-checker-operator` (manages the operand) and `crd-compatibility-checker` (the operand); `pkg/controllers/crdcompatibility*`, `pkg/crdchecker` | [./cmd/crd-compatibility-checker-operator/README.md](./cmd/crd-compatibility-checker-operator/README.md), [./pkg/controllers/crdcompatibility/README.md](./pkg/controllers/crdcompatibility/README.md) |
| CAPI Operator (installer) | Installs and upgrades the Cluster API components and providers that the rest of the system runs on. Highly privileged by necessity. | `capi-operator` (operator status, upgrade assessment, `capi-installer` Deployment) and `capi-installer` (renders provider manifests into revisions and applies them); `pkg/controllers/{installer,revision,installerdeployment,upgradeable}`, `pkg/providerimages`, `pkg/revisiongenerator` | [./cmd/capi-operator/README.md](./cmd/capi-operator/README.md), [./cmd/capi-installer/README.md](./cmd/capi-installer/README.md), [./pkg/controllers/installer/README.md](./pkg/controllers/installer/README.md) |
| Runtime CAPI controllers | Configures the Cluster API resources the running cluster needs: the cluster's own `Cluster`, its infrastructure cluster object, and the worker user data secret, kept in step with the Machine API equivalents. | `capi-controllers`; `pkg/controllers/{corecluster,infracluster,secretsync}`, `pkg/webhook` | [./cmd/capi-controllers/README.md](./cmd/capi-controllers/README.md), [./pkg/controllers/corecluster/README.md](./pkg/controllers/corecluster/README.md) |
| Migration controllers | Hands machine and machine set objects over between Machine API and Cluster API, then keeps the two APIs' objects synchronized while both exist. | `machine-api-migration`; `pkg/controllers/{machinemigration,machinesetmigration,machinesync,machinesetsync}`, `pkg/conversion` | [./cmd/machine-api-migration/README.md](./cmd/machine-api-migration/README.md), [./pkg/controllers/machinesync/README.md](./pkg/controllers/machinesync/README.md), [./pkg/conversion/README.md](./pkg/conversion/README.md) |
| Tooling (`manifests-gen`) | Turns upstream provider manifests into the OpenShift-shaped, per-profile manifest directories the installer applies. Build-time only, ships no runtime behaviour, and is vendored by the provider forks. | `manifests-gen` (a separate Go module); `manifests-gen/` | [./manifests-gen/README.md](./manifests-gen/README.md) |

The functions are separated operationally as well as in code: each has its own
feature gate, and each has its own namespace except the runtime and migration
functions, which share `openshift-cluster-api`; the installer's credentials are
not available to the others (see [Global Invariants](#global-invariants)). Two
short-lived assessment pod entrypoints (`upgradeable-compatibility-requirements`,
`upgradeable-payload-images-extractor`) belong to the installer function.

One binary is deliberately cross-function rather than belonging to a single row
above: `bin/cluster-capi-operator-tests-ext`. It implements no operator
behaviour; it packages the e2e suites of the components in this repository as OTE
suites so that OpenShift CI discovers and runs them, which is how a test added
here begins running in other repositories' jobs without those repositories
changing [`./openshift-tests-extension/README.md`](./openshift-tests-extension/README.md).

### Architectural data flows

- **Installation**: a provider image reference resolves to that provider's
  manifests, which are rendered into a content-addressed `InstallerRevision`,
  recorded in `ClusterAPI.status.revisions` and applied to the cluster as ordered
  boxcutter phases [`pkg/controllers/revision/revision_controller.go:Reconcile`,
  `pkg/controllers/installer/boxcutter.go:toBoxcutterRevision`]. How the image
  reference is discovered belongs to
  [`pkg/providerimages/README.md`](./pkg/providerimages/README.md).
- **Migration**: a Machine API object plus its infrastructure object is converted
  to the Cluster API pair and back [`pkg/conversion/README.md`](./pkg/conversion/README.md),
  with `status.authoritativeAPI` and `status.synchronizedGeneration` deciding
  which side is authoritative
  [`pkg/controllers/synccommon/migratestatus.go:ApplyAuthoritativeAPI`].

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
- [Architecture: functional split, privilege model and history](docs/architecture.md)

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

- **The CRD Compatibility Operator is architecturally independent.** No package
  under `pkg/controllers/crdcompatibility*`, `pkg/crdchecker` or either of its
  binaries imports the installer, revision, runtime-cluster or migration
  controller packages; it depends only on shared plumbing (`pkg/util`,
  `pkg/commoncmdoptions`) and the shared namespace constants. It also has its own
  feature gate (`CRDCompatibilityRequirementOperator`) and its own namespace
  [`pkg/controllers/common_consts.go:DefaultCRDCompatibilityCheckerNamespace`].
- **The installer is privileged and must stay operationally independent of the
  runtime components.** The `capi-installer` ServiceAccount is bound to the
  `openshift-capi-installer` ClusterRole, which grants `*` on `*` because it must
  create arbitrary provider objects
  [`manifests/0000_30_cluster-api-operator_03_capi-installer-clusterrole.yaml:rules`,
  `manifests/0000_30_cluster-api-operator_04_capi-installer-clusterrolebinding.yaml:roleRef`].
  Nothing in the runtime or migration path may require those credentials, and the
  installer itself must not depend on runtime controllers having run.
- **Namespace access is the privilege boundary.** The installer function runs in
  `openshift-cluster-api-operator`, the runtime and migration functions in
  `openshift-cluster-api` with Machine API objects staying in
  `openshift-machine-api`, and the CRD Compatibility Operator in
  `openshift-compatibility-requirements-operator` — all fixed in
  [`pkg/controllers/common_consts.go:DefaultOperatorNamespace`]. Granting a user
  rights in `openshift-cluster-api` for infrastructure management must never
  imply rights in `openshift-cluster-api-operator`; runtime controllers are
  scoped accordingly, with a cache restricted to the Cluster API namespace
  [`cmd/capi-controllers/main.go:getDefaultCacheOptions`]. Namespacing also bounds
  informer memory and is what lets a non-OCP Cluster API installation coexist in
  other namespaces [docs/architecture.md](docs/architecture.md#why-every-component-is-namespaced).
- **CAPI objects outside the Cluster API namespace are not ours.** No function
  here creates, patches, annotates or deletes Cluster API objects outside
  `openshift-cluster-api`: OpenShift-generated `CompatibilityRequirement` objects
  confine object validation and pruning with a `kubernetes.io/metadata.name`
  selector [`pkg/controllers/installer/compatibility.go:buildCompatibilityRequirement`],
  and the runtime and migration managers cache only their own namespace
  [`cmd/capi-controllers/main.go:getDefaultCacheOptions`]. A pre-existing Cluster
  API workload that manages other clusters keeps running untouched in its own
  namespaces; OpenShift-managed CAPI self-manages this cluster only, and migrating
  a pre-existing installation to it is never a goal
  [docs/architecture.md](docs/architecture.md#coexistence-different-jobs-not-a-migration-path).
- **An unmanaged CRD stays the administrator's.** A CRD listed in
  `ClusterAPI.spec.unmanagedCustomResourceDefinitions` is never applied, patched
  or torn down by the installer; instead a `CompatibilityRequirement` freezes the
  schema OpenShift expects and denies changes that would break it
  [`pkg/controllers/installer/boxcutter.go:transformComponentObjects`,
  `pkg/controllers/installer/compatibility.go:buildCompatibilityRequirement`].
  The administrator may move such a CRD to a newer version as long as it stays
  compatible, and owns its conversion webhooks — the operator never applies the
  CRD object, so it never manages them.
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
