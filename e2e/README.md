# e2e

## Overview

End-to-end Ginkgo/Gomega suites for the Cluster API operator, run against a live OpenShift cluster
through the active kubeconfig. The directory is its own Go module
(`github.com/openshift/cluster-capi-operator/e2e`, listed in the repository `go.work`) so that the
provider and Machine API dependencies of the suites stay out of the operator module.

The package contains both the spec files and the helpers they share:

- suite bootstrap: `TestAPIs` → `RunSpecs`, global client/platform discovery, and failure-time
  resource diagnostics that are folded into the JUnit report;
- platform provisioning suites that create Cluster API `MachineSet`s per provider and assert the
  machines reach `Running` with ready nodes;
- migration suites covering Machine API ↔ Cluster API handover of `Machine` and `MachineSet`
  (`AuthoritativeAPI`, pause conditions, `Synchronized` condition, VAP enforcement);
- operator-level suites: `ClusterOperator` health, CRD establishment, webhook validation and
  namespace scoping, CRD compatibility requirements, upgradeability preflight, and unmanaged CRD
  handoff;
- shared helpers for AWS provider-spec conversion and EC2 comparison, CAPI installer revision
  rollout, registry authentication, and release-payload extraction.

The same package is linked into the `openshift-tests-extension` binary
(`openshift-tests-extension/cmd/main.go`), which routes these specs into OpenShift CI suites by
label.

## Interface

### Suite entry points

| Symbol | Role | Citation |
| --- | --- | --- |
| `TestAPIs` | Go test entry point; registers the fail handler and calls `RunSpecs(t, "Cluster API Suite")` | [e2e_test.go:TestAPIs] |
| `InitCommonVariables` | builds the global client from the kubeconfig, records `platform`, `clusterName`, `infra`, `IsMicroShift`, and configures the `komega` client and context | [e2e_common.go:InitCommonVariables] |
| `IsMicroShift` | package-level flag set by `InitCommonVariables`; when true the cluster serves no `Infrastructure` object and Cluster API is absent | [e2e_common.go:IsMicroShift] |
| `BeforeSuite` | calls `InitCommonVariables` and skips the whole suite on MicroShift | [e2e_test.go:BeforeSuite] |
| `JustAfterEach` / `ReportAfterEach` | add a hidden `diagnostics` report entry for failed specs and clear `resourcesUnderTest` | [e2e_test.go:JustAfterEach] [e2e_test.go:ReportAfterEach] |
| `ReportAfterSuite` | rewrites failing specs' messages with diagnostics and writes `junit_cluster_capi_operator.xml` when `ARTIFACT_DIR` is set | [e2e_test.go:ReportAfterSuite] |
| `SynchronizedCondition`, `MAPIPausedCondition`, `CAPIPausedCondition` | condition types asserted during migration | [migration_common.go:SynchronizedCondition] |
| `RegistryAuthClientFunc` | callback type for the registry-credential ladder | [registry_auth_helper.go:RegistryAuthClientFunc] |

### Spec groups

| Ginkgo suite | Gating in code | Citation |
| --- | --- | --- |
| `Cluster API AWS MachineSet` | `platform == AWSPlatformType` | [aws_test.go:36] |
| `Cluster API Azure MachineSet` | `platform == AzurePlatformType` | [azure_test.go:42] |
| `Cluster API Baremetal MachineSet` | `platform == BareMetalPlatformType` | [baremetal_test.go:38] |
| `Cluster API GCP MachineSet` | `platform == GCPPlatformType` | [gcp_test.go:38] |
| `Cluster API OpenStack MachineSet` | `platform == OpenStackPlatformType` | [openstack_test.go:39] |
| `Cluster API IBMPowerVS MachineSet` | `platform == PowerVSPlatformType` | [powervs_test.go:38] |
| `Cluster API vSphere MachineSet` | `platform == VSpherePlatformType` | [vsphere_test.go:42] |
| `Machine Sync` | AWS or OpenStack, plus `MachineAPIMigration` gate | [machine_sync_test.go:34] |
| `Machine Migration CAPI Authoritative Tests` | AWS, plus `MachineAPIMigration` gate | [machine_migration_capi_authoritative_test.go:33] |
| `Machine Migration MAPI Authoritative Tests` | AWS, plus `MachineAPIMigration` gate | [machine_migration_mapi_authoritative_test.go:33] |
| `MAPI Machine VAP Tests` | AWS, plus `MachineAPIMigration` gate | [machine_migration_vap_test.go:55] |
| `MachineSet Migration CAPI Authoritative Tests` | AWS, plus `MachineAPIMigration` gate | [machineset_migration_capi_authoritative_test.go:32] |
| `MachineSet Migration MAPI Authoritative Tests` | AWS, plus `MachineAPIMigration` gate | [machineset_migration_mapi_authoritative_test.go:34] |
| `Cluster API Webhook Namespace Scoping` | `Serial`; skips unless the Clusters CRD is present | [webhook_test.go:54] |
| `Cluster API Webhook Validation Inside Managed Namespace` | `Serial`; skips on platforms without Cluster API types | [webhook_test.go:114] |
| `Cluster API Operator` | `ClusterAPIOperator` gate, non-External topology, non-MicroShift | [cluster_api_operator.go:30] |
| `Cluster API Machine Management` | `ClusterAPIMachineManagement` gate, non-External topology | [cluster_api_machine_management.go:42] |
| `Cluster_Infrastructure CAPI` | `ClusterAPIMachineManagement` gate, non-External topology | [cluster_api_machine_management.go:126] |
| `Cluster API Webhook Validation` | `ClusterAPIMachineManagement` gate, non-External topology; the `should enforce webhook validations for Cluster API cluster resources` spec runs only when `platform` is AWS or GCP | [cluster_api_machine_management.go:172] |
| `Cluster_Infrastructure CAPI IPAM` | non-MicroShift, non-External topology | [cluster_api_machine_management.go:232] |
| `Cluster API Machine Management AWS` | `platform:aws`, `ClusterAPIMachineManagementAWS` gate, non-External topology | [cluster_api_machine_management_aws.go:32] |
| `Cluster API Secret Sync` (AWS) | `platform:aws`, `ClusterAPIMachineManagementAWS` gate | [cluster_api_machine_management_aws.go:83] |
| `Cluster API Secret Sync` (GCP) | `platform:gcp`, `ClusterAPIMachineManagementGCP` gate | [cluster_api_machine_management_gcp.go:25] |
| `Cluster API Secret Sync` (vSphere) | `platform:vsphere`, `ClusterAPIMachineManagementVSphere` gate | [cluster_api_machine_management_vsphere.go:25] |
| `CRD Compatibility Checker` | `Ordered`; `CRDCompatibilityRequirementOperator` gate | [crd_compatibility.go:94] |
| `Cluster API upgradeability preflight` | `Serial`, `Ordered`, `Lifecycle:informing`, non-External topology, non-MicroShift; `ClusterAPIOperator` and `CRDCompatibilityRequirementOperator` gates | [upgradeable.go:93] [upgradeable.go:148] |
| `Cluster API unmanaged CRD handoff` | `Serial`, non-External topology, non-MicroShift; `ClusterAPIMachineManagement` and `CRDCompatibilityRequirementOperator` gates | [unmanaged_crd_handoff.go:112] [unmanaged_crd_handoff.go:130] |

Supported platforms are therefore AWS, Azure, BareMetal, GCP, OpenStack, IBM PowerVS, and vSphere.
The migration and VAP suites are AWS-only; `Machine Sync` covers AWS and OpenStack; Secret Sync
covers AWS, GCP, and vSphere.

### Shared helpers

| Concern | Symbols | Citation |
| --- | --- | --- |
| Machine API → Cluster API factories used by the platform suites | `createCAPIMachine`, `createMAPIMachineWithAuthority`, `updateMachineAuthoritativeAPI`, `verifyMachineRunning`, `verifyMachinePausedCondition`, `verifyMAPIMachineSynchronizedCondition`, `cleanupMachineResources` | [machine_migration_helpers.go:createCAPIMachine] [machine_migration_helpers.go:createMAPIMachineWithAuthority] [machine_migration_helpers.go:verifyMachinePausedCondition] |
| MachineSet migration factories and mirrors | `createCAPIMachineSet`, `createMAPIMachineSetWithAuthoritativeAPI`, `switchMachineSetAuthoritativeAPI`, `switchMachineSetTemplateAuthoritativeAPI`, `waitForMAPIMachineSetMirrors`, `waitForMachineSetAWSMachineTemplate`, `cleanupMachineSetTestResources` | [machineset_migration_helpers.go:createCAPIMachineSet] [machineset_migration_helpers.go:createMAPIMachineSetWithAuthoritativeAPI] [machineset_migration_helpers.go:waitForMachineSetAWSMachineTemplate] |
| AWS provider-spec conversion and EC2 assertions | `newAWSMachineTemplate`, `createAWSClient`, `getMAPICreatedInstance`, `getCAPICreatedInstance`, `compareInstances`, `verifyCAPIInstanceOwnershipTag`, `resolveAWSMachineTemplateForMachineSet` | [aws_helpers.go:newAWSMachineTemplate] [aws_helpers.go:createAWSClient] [aws_helpers.go:compareInstances] [aws_helpers.go:resolveAWSMachineTemplateForMachineSet] |
| CAPI installer revision rollout and unmanaged-CRD CEL handling | `waitForRevisionRollout`, `resetUnmanagedCRDsEntry`, `stripUnmanagedCRDsCELValidationOnce`, `restoreUnmanagedCRDsCELValidation` | [capi_installer_helper.go:waitForRevisionRollout] [capi_installer_helper.go:resetUnmanagedCRDsEntry] |
| Upgradeability preflight payload plumbing | `resolveUpdateTargetRelease`, `resolvePayloadComponentImage`, `digestPinnedReleaseRef`, `resolveGraphServerImage`, `clustersCRDFromReleaseImage`, `clustersCRDFromManifests`, `nextMinorVersion`, `deployFakeUpdateService`, `redirectClusterVersionAtFixture`, `restoreClusterVersionUpstream`, `markClustersCRDUnmanaged`, `remediateClustersCRDToPayload`, `runOC` | [upgradeable_helper.go:resolveUpdateTargetRelease] [upgradeable_helper.go:runOC] [upgradeable.go:deployFakeUpdateService] [upgradeable.go:redirectClusterVersionAtFixture] [upgradeable.go:markClustersCRDUnmanaged] |
| Registry credentials | `determineRegistryAuthFilePath`, `registryAuthFilePathFrom`, `ocAuthArgs`, `registryAuthClient` | [registry_auth_helper.go:determineRegistryAuthFilePath] [upgradeable_helper.go:registryAuthClient] |
| Failure diagnostics | `trackResource`, `collectTrackedResourceDiagnostics`, `dumpSingleResource`, `dumpNamespaceEvents`, `diagnosticsFromReport` | [e2e_common.go:trackResource] [e2e_common.go:collectTrackedResourceDiagnostics] [e2e_test.go:diagnosticsFromReport] |
| No-cluster unit tests (build tag `!e2e`) | `TestDiagnostics`, `TestIsMicroShiftCluster` | [e2e_diagnostics_test.go:TestDiagnostics] [e2e_diagnostics_test.go:TestIsMicroShiftCluster] |

Package-private identity helpers: `generateName` appends a random 5-character suffix to avoid
ordering collisions [migration_common.go:generateName], `isMicroShiftCluster` probes the
`kube-public/microshift-version` ConfigMap [e2e_common.go:isMicroShiftCluster], and `secretSyncTest`
is the shared body of the three Secret Sync specs [cluster_api_machine_management.go:secretSyncTest].

### Subdirectories

- [framework](./framework/README.md): shared Ginkgo helper library (namespaces, wait budgets, object
  lifecycle, Machine/MachineSet/Node helpers) used by every suite in this package.
- `testdata/upgradeable/manifests.yaml`: release-manifests fixture read only by the no-cluster test
  in `upgradeable_helper_test.go` (`upgradeableFixturePath`, `upgradeable_helper_test.go:44`); no
  runtime spec depends on it.

### Environment variables

| Variable | Required | Role | Citation |
| --- | --- | --- | --- |
| `KUBECONFIG` | yes (live suites) | client bootstrap in `InitCommonVariables`, and `--kubeconfig` for `oc` calls | [e2e_common.go:InitCommonVariables] [registry_auth_helper.go:ocAuthArgs] |
| `ARTIFACT_DIR` | no | destination for `junit_cluster_capi_operator.xml`; no report is written when unset | [e2e_test.go:ReportAfterSuite] |
| `REGISTRY_AUTH_FILE` | no | first source of the registry-credential ladder | [registry_auth_helper.go:determineRegistryAuthFilePath] |
| `OPENSHIFT_AVAILABLE_UPDATE` | no (upgradeability preflight) | release image the preflight assesses; when unset the preflight falls back to `RELEASE_IMAGE_LATEST` | [upgradeable.go:upgradeTargetEnvVar] [upgradeable_helper.go:resolveUpdateTargetRelease] |
| `RELEASE_IMAGE_LATEST` | no | interim update target supplied by CI | [upgradeable_helper.go:resolveUpdateTargetRelease] |
| `OPENSHIFT_CI` | no | when `true`, a missing update target fails the preflight instead of skipping it | [upgradeable.go:93] |

### Artifacts

| Artifact | Produced by | Citation |
| --- | --- | --- |
| `$ARTIFACT_DIR/junit_cluster_capi_operator.xml` | `ReportAfterSuite`, with diagnostics appended to failing specs' messages (replaces ginkgo's `--junit-report` for this suite) | [e2e_test.go:ReportAfterSuite] |
| Hidden `diagnostics` report entry per failed spec | `JustAfterEach` / `ReportAfterEach` (resource YAML, per-object events, AWSMachineTemplates on AWS, events in both Cluster API and Machine API namespaces) | [e2e_common.go:collectTrackedResourceDiagnostics] |
| Fake Cincinnati update service namespace `upgradeable-preflight-e2e-*` | upgradeability preflight | [upgradeable.go:deployFakeUpdateService] |

## Invariants

- `BeforeSuite` calls `InitCommonVariables` and skips the entire suite on MicroShift
  [e2e_test.go:BeforeSuite]; `InitCommonVariables` returns early on MicroShift before touching
  `config.openshift.io/Infrastructure`, and must not call `Skip`/`Fail` because the OTE bootstrap
  runs it outside a Ginkgo lifecycle node [e2e_common.go:InitCommonVariables].
- The live run is compiled with `-tags=e2e`, which excludes the `//go:build !e2e` files in
  `e2e_diagnostics_test.go`, `machineset_migration_helpers_test.go`, `registry_auth_helper_test.go`,
  and `upgradeable_helper_test.go`; the no-cluster run compiles those files instead and filters the
  cluster suites out with `-run` selection.
- Suites read package-level globals (`cl`, `ctx`, `platform`, `clusterName`, `infra`,
  `resourcesUnderTest`) instead of taking them as parameters; each `BeforeEach`/`BeforeAll` re-checks
  the platform and feature gate and skips unsupported combinations
  [e2e_common.go:InitCommonVariables] [machine_migration_capi_authoritative_test.go:33].
- Platform suites clean up in `AfterEach` and repeat the platform check there, because `AfterEach`
  runs even for specs that were skipped [vsphere_test.go:42]. The `Ordered` AWS suite is the one
  exception: it has no teardown node, creates and deletes its fixture through
  `createCAPIMachineSetFromMAPI` with `DeferCleanup` registered inside `BeforeAll`, so its platform
  check is never repeated [aws_test.go:36] [aws_test.go:createCAPIMachineSetFromMAPI].
- Platform-specific behaviour keys off `configv1.PlatformType` read from the `Infrastructure`
  object, and unsupported combinations skip instead of failing [e2e_common.go:InitCommonVariables]
  [cluster_api_machine_management.go:172].
- Feature gating goes through `cluster-capi-operator/e2e/framework.IsFeatureGateEnabled`, which
  matches the gate against the cluster's desired version, so a gate listed only for a future version
  keeps the spec skipped [framework/util.go:IsFeatureGateEnabled].
- `Ordered` migration suites reuse the same cluster sequentially, so helper-created objects take a
  random suffix from `generateName` to stay collision-free [migration_common.go:generateName].
- Specs that mutate cluster-wide singletons are marked `Serial` and must not run under
  `--procs > 1`: the upgradeability preflight and the unmanaged CRD handoff both edit the `ClusterAPI`
  singleton and the Clusters CRD [upgradeable.go:93] [unmanaged_crd_handoff.go:112].
- `resourcesUnderTest` is reset after every spec by `ReportAfterEach`, so diagnostics only ever cover
  objects the just-failed spec created through `trackResource` [e2e_test.go:ReportAfterEach]
  [e2e_common.go:trackResource].
- The unmanaged CRD tests only remove an `unmanagedCustomResourceDefinitions` entry they added
  themselves; `resetUnmanagedCRDsEntry` deletes just the Clusters entry and never replaces the list
  with a snapshot [capi_installer_helper.go:resetUnmanagedCRDsEntry], and the preflight fails if
  `clusters.cluster.x-k8s.io` was already listed by someone else [upgradeable.go:failIfClustersCRDAlreadyUnmanaged].
- The `ClusterAPI` CRD's CEL validation makes `spec.unmanagedCustomResourceDefinitions` irreversible,
  so mutation tests strip the validation, retry the removal, and always restore the validation from a
  snapshot [capi_installer_helper.go:resetUnmanagedCRDsEntry].
- Suite convergence assertions on installer state require
  `status.observedRevisionGeneration >= generation` and `currentRevision == desiredRevision` before
  the revision's `UnmanagedCustomResourceDefinitions` is inspected
  [capi_installer_helper.go:waitForRevisionRollout].
- Identity/instance-specific fields must be cleared when cloning a reference machine into a new one:
  `createCAPIMachine` empties `Spec.ProviderID`, repoints `InfrastructureRef.Name`, resets
  `Bootstrap.DataSecretName` to `worker-user-data`, drops labels and status
  [machine_migration_helpers.go:createCAPIMachine].
- The registry-credential ladder resolves in a fixed order — `REGISTRY_AUTH_FILE`, the CI cluster
  profile pull secret, then `openshift-config/pull-secret`, then anonymous — and an empty result means
  the caller must read images anonymously [registry_auth_helper.go:determineRegistryAuthFilePath].
- The upgradeability preflight requires a digest-pinned target: component images resolved from a
  release must carry `@sha256:` and the graph-server image must come from the payload `tools:latest`
  ImageStreamTag [upgradeable_helper.go:resolvePayloadComponentImage]
  [upgradeable_helper.go:resolveGraphServerImage].

## Side Effects

- Creates, scales, and deletes real cluster objects and cloud resources: `Machine`/`AWSMachine` pairs
  ([machine_migration_helpers.go:createCAPIMachine]), `MachineSet`s and `AWSMachineTemplate`s
  ([machineset_migration_helpers.go:createCAPIMachineSet]), and EC2 instances read through the AWS SDK
  using the `capa-manager-bootstrap-credentials` secret [aws_helpers.go:createAWSClient].
- Deletes the `worker-user-data` Secret in `openshift-cluster-api` and waits for it to be recreated
  with a new UID, proving the Machine API → Cluster API secret sync [cluster_api_machine_management.go:secretSyncTest].
- Issues dry-run delete and patch requests against infrastructure cluster objects and the Cluster API
  `Cluster` to observe webhook denial [cluster_api_machine_management.go:172].
- Creates real `clusterv1.Cluster` objects: `webhook-scope-test` in the `default` namespace, which the
  spec creates, updates and deletes, and `webhook-reject-test` in `openshift-cluster-api`, whose
  creation the webhook must deny. `AfterEach` then deletes whatever exists and strips its finalizers
  with live updates so no CAPI finalizer holds it
  [webhook_test.go:newTestClusterAPICluster] [webhook_test.go:cleanupTestCluster].
- Deploys a fake Cincinnati update service into a `upgradeable-preflight-e2e-*` namespace, patches
  `ClusterVersion/version` `spec.channel` and `spec.upstream` to point at it, then restores both and
  waits until the CVO stops offering the fake target [upgradeable.go:redirectClusterVersionAtFixture]
  [upgradeable.go:restoreClusterVersionUpstream].
- Writes the `ClusterAPI` CRD (`x-kubernetes-validations` stripped and restored) and the `ClusterAPI`
  singleton's `spec.unmanagedCustomResourceDefinitions`; CVO drift-revert is expected and handled by
  retrying [capi_installer_helper.go:resetUnmanagedCRDsEntry]
  [upgradeable.go:markClustersCRDUnmanaged].
- Creates and deletes `CompatibilityRequirement` objects and test CRDs, which in turn makes the
  compatibility operator install dynamic `ValidatingWebhookConfiguration`s
  [crd_compatibility.go:createTestCRDAndRequirement].
- Shells out to `oc` for `adm release info`, component image extraction, and ImageStreamTag lookups
  [upgradeable_helper.go:runOC].
- Writes a temporary docker auth file (`.dockerconfigjson`, mode `0600`) into the caller's temp
  directory when it falls back to the cluster pull secret
  [registry_auth_helper.go:determineRegistryAuthFilePath].
- Writes the JUnit XML artifact into `$ARTIFACT_DIR` on suite completion
  [e2e_test.go:ReportAfterSuite].
- Reads cluster-wide state without mutating it: `Infrastructure`, `ClusterVersion`, `FeatureGate`,
  `ClusterOperator`, and deployments across the Cluster API namespaces
  [e2e_common.go:InitCommonVariables] [framework/util.go:IsFeatureGateEnabled].

## Verification

- Run against the active kubeconfig (requires a live cluster; adds `--tags=e2e`): `make e2e`
- Run the no-cluster package tests (no envtest assets or cluster required): `make test-e2e-diagnostics`
- Shared helper library, compiled by both targets: [framework](./framework/README.md)
