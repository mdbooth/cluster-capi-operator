# e2e/framework

## Overview

Shared Ginkgo/Gomega helper library for the Cluster API operator end-to-end suites. It is the
exported `framework` package of the `github.com/openshift/cluster-capi-operator/e2e` Go module and
gives the specs in the parent `e2e` package a common vocabulary: the OpenShift namespace and object
names the suites assert on, the retry/wait budgets they poll with, and object lifecycle helpers built
on controller-runtime clients and `komega`.

The package holds no test files of its own. It is compiled into `e2e` and into the
`openshift-tests-extension` binary, and every helper either reports failures by asserting in the
calling spec or returns an error for the caller to assert on.

## Interface

### Namespaces, names, and timing budgets

| Symbol | Kind | Value / role | Citation |
| --- | --- | --- | --- |
| `CAPINamespace` | const | `openshift-cluster-api`, the namespace holding Cluster API objects | [framework.go:CAPINamespace] |
| `CAPIOperatorNamespace` | const | `openshift-cluster-api-operator`, namespace of the operator deployments | [framework.go:CAPIOperatorNamespace] |
| `CompatibilityRequirementsNamespace` | const | `openshift-compatibility-requirements-operator` | [framework.go:CompatibilityRequirementsNamespace] |
| `MAPINamespace` | const | `openshift-machine-api`, used by Machine API mirrors and secret sync | [framework.go:MAPINamespace] |
| `CAPIClusterOperatorName` | const | `cluster-api`, the `ClusterOperator` name | [framework.go:CAPIClusterOperatorName] |
| `CAPIInstallerImagesConfigMapName` | const | `capi-installer-images` | [framework.go:CAPIInstallerImagesConfigMapName] |
| `RetryShort`, `RetryMedium`, `RetryLong` | const | polling intervals of 1s, 5s, and 10s | [framework.go:RetryShort] |
| `WaitShort`, `WaitMedium`, `WaitLong`, `WaitOverLong` | var | timeouts of 1m, 3m, 15m, and 30m | [framework.go:WaitShort] |

### Object lifecycle

| Symbol | Role | Citation |
| --- | --- | --- |
| `CreateAndCleanup(ctx, cl, obj)` | creates `obj` and registers `DeferCleanup` that deletes it and waits | [framework.go:CreateAndCleanup] |
| `DeleteAndWait(ctx, cl, obj, timeout...)` | deletes `obj` and polls until it is `NotFound` | [framework.go:DeleteAndWait] |
| `DeleteObjects(ctx, cl, objs...)` | deletes each object, tolerating `NotFound` and nil entries | [framework.go:DeleteObjects] |

### Cluster, Machine, and Node helpers

| Symbol | Role | Citation |
| --- | --- | --- |
| `CreateCoreCluster(ctx, cl, clusterName, infraClusterKind)` | creates a `clusterv1.Cluster` in `CAPINamespace` with an `infrastructure.cluster.x-k8s.io` `InfrastructureRef` | [cluster.go:CreateCoreCluster] |
| `GetMachines(selectors...)` | lists `clusterv1.Machine` objects in `CAPINamespace`, optionally label-filtered | [machine.go:GetMachines] |
| `GetMachine`, `GetMachineWithRetry` | reads one `clusterv1.Machine`; the retrying variant polls for up to a minute | [machine.go:GetMachine] |
| `GetAWSMachine`, `GetAWSMachineWithRetry` | reads one `awsv1.AWSMachine`; the retrying variant polls for up to a minute | [machine.go:GetAWSMachine] |
| `DeleteMachines(ctx, cl, namespace, machines...)` | deletes machines and waits until none of them remain listed | [machine.go:DeleteMachines] |
| `GetNodeForMachine(ctx, cl, m)` | reads the `corev1.Node` named by `m.Status.NodeRef` | [node.go:GetNodeForMachine] |

### MachineSet helpers

| Symbol | Role | Citation |
| --- | --- | --- |
| `NewMachineSetParams(msName, clusterName, failureDomain, replicas, infrastructureRef, userDataSecretName)` | validates and builds the package-private `machineSetParams` the create helper takes | [machineset.go:NewMachineSetParams] |
| `CreateMachineSet(ctx, cl, params)` | creates a `clusterv1.MachineSet` in `CAPINamespace` | [machineset.go:CreateMachineSet] |
| `WaitForMachineSet(ctx, cl, name, namespace, timeout...)` | waits for the MachineSet's machines to be `Running` with ready nodes | [machineset.go:WaitForMachineSet] |
| `WaitForMachineSetsDeleted(machineSets...)` | waits for zero matching machines, then for each MachineSet to be `NotFound` | [machineset.go:WaitForMachineSetsDeleted] |
| `DeleteMachineSets(ctx, cl, machineSets...)` | deletes MachineSets, tolerating `NotFound` | [machineset.go:DeleteMachineSets] |
| `GetMachineSet`, `GetMachineSetWithRetry` | reads one `clusterv1.MachineSet`; the retrying variant polls for up to a minute | [machineset.go:GetMachineSet] |
| `GetMachinesFromMachineSet(machineSet)` | filters `GetMachines()` by controller ownership | [machineset.go:GetMachinesFromMachineSet] |
| `GetNewestMachineFromMachineSet(machineSet)` | returns the most recently created machine owned by the set | [machineset.go:GetNewestMachineFromMachineSet] |
| `ScaleCAPIMachineSet(name, replicas, namespace)` | patches `spec.replicas` through `komega.Update` | [machineset.go:ScaleCAPIMachineSet] |

### ProviderSpec and cluster-environment helpers

| Symbol | Role | Citation |
| --- | --- | --- |
| `GetFirstMAPIMachineSet(ctx, cl)` | returns a Machine API worker MachineSet as a read-only template, synthesizing one from a Cluster API worker MachineSet when the cluster has no Machine API worker MachineSet | [providerspec.go:GetFirstMAPIMachineSet] |
| `GetMAPIProviderSpec[T](ctx, cl)` | YAML-decodes that MachineSet's `ProviderSpec.Value` into `T` | [providerspec.go:GetMAPIProviderSpec] |
| `SortListByName(list)` | sorts a list object's items in place by `metadata.name` | [util.go:SortListByName] |
| `GetControlPlaneHostAndPort(ctx, cl)` | parses `Infrastructure/cluster` `status.apiServerURL` into host and port | [util.go:GetControlPlaneHostAndPort] |
| `IsFeatureGateEnabled(ctx, cl, name)` | reports whether a feature gate is enabled for the cluster's desired version | [util.go:IsFeatureGateEnabled] |
| `AssertDeploymentAvailable(name, namespace)` | asserts a `Deployment` carries `Available=True` | [util.go:AssertDeploymentAvailable] |

Package-private helpers: `resolveTimeout` applies a caller override to a default timeout
[framework.go:resolveTimeout], `isNodeReady` reads the `NodeReady` condition [node.go:isNodeReady],
and `machineSetParams`/`machineSetOpenshiftLabelKey` back the MachineSet create path
[machineset.go:machineSetParams].

## Invariants

- Every exported helper must be invoked from within a Ginkgo node: all of them call
  `GinkgoHelper()` so assertions attribute the failure to the caller, and they report through
  `Expect`/`Fail` [framework.go:DeleteObjects]. The error-returning helpers `GetMachine`,
  `GetAWSMachine`, `GetMachineSet`, `GetNodeForMachine`, and `GetControlPlaneHostAndPort` skip
  `GinkgoHelper` and leave assertions to the caller [machine.go:GetMachine]
  [node.go:GetNodeForMachine]; `IsFeatureGateEnabled` returns a bool but still asserts internally
  while reading `ClusterVersion` and `FeatureGate`, and it too skips `GinkgoHelper`, so a failed read
  attributes to `util.go` instead of the calling spec [util.go:IsFeatureGateEnabled].
- Timeout overrides are single-valued: `DeleteAndWait` and `WaitForMachineSet` take at most the first
  override and otherwise fall back to `WaitMedium` / `WaitOverLong` respectively
  [framework.go:resolveTimeout] [machineset.go:WaitForMachineSet].
- `CreateCoreCluster` tolerates `AlreadyExists`, copies the API server host and port into
  `spec.controlPlaneEndpoint` for `infraClusterKind == "VSphereCluster"`, and returns only after the
  deprecated `ControlPlaneInitialized` condition is true [cluster.go:CreateCoreCluster].
- `GetMachines` always scopes its list to `CAPINamespace`; callers cannot widen it and can only
  narrow it with label selectors [machine.go:GetMachines].
- `NewMachineSetParams` requires non-empty `msName`, `clusterName`, and
  `infrastructureRef.{APIGroup,Kind,Name}` [machineset.go:NewMachineSetParams].
- `CreateMachineSet` labels both the selector and the template with
  `machine.openshift.io/cluster-api-cluster` and `machine.openshift.io/cluster-api-machineset`, sets
  the bootstrap `DataSecretName`, and only sets `FailureDomain` when the caller supplied one
  [machineset.go:CreateMachineSet] [machineset.go:machineSetOpenshiftLabelKey].
- `WaitForMachineSet` treats the MachineSet as ready only when the machine count equals
  `spec.replicas`, every machine is in `MachinePhaseRunning`, and each backing node is ready
  [machineset.go:WaitForMachineSet] [node.go:isNodeReady].
- `GetMAPIProviderSpec` requires a non-nil `ProviderSpec.Value` and fails on YAML decode errors
  [providerspec.go:GetMAPIProviderSpec].
- `IsFeatureGateEnabled` compares `FeatureGate.status.featureGates[].version` against
  `ClusterVersion.status.desired.version`, falling back to `status.history[0].version` when the
  desired version is empty; a gate is enabled only when it appears in that version's `enabled` list
  [util.go:IsFeatureGateEnabled].
- The retrying getters poll with `RetryShort` for one minute and return the object, while the plain
  getters make a single attempt and return an error [machine.go:GetMachineWithRetry]
  [machineset.go:GetMachineSetWithRetry].

## Side Effects

- `CreateAndCleanup` writes to the cluster and registers a `DeferCleanup` that deletes the object and
  polls until it is gone [framework.go:CreateAndCleanup].
- `DeleteAndWait`, `DeleteObjects`, `DeleteMachines`, `DeleteMachineSets`, and
  `WaitForMachineSetsDeleted` issue delete calls and poll list/get results via the supplied client or
  through `komega` [framework.go:DeleteAndWait] [machine.go:DeleteMachines]
  [machineset.go:WaitForMachineSetsDeleted].
- `CreateCoreCluster` and `CreateMachineSet` create cluster-scoped test fixtures in `CAPINamespace`;
  neither registers cleanup, so callers own teardown [cluster.go:CreateCoreCluster]
  [machineset.go:CreateMachineSet].
- `ScaleCAPIMachineSet` mutates the live MachineSet's `spec.replicas`, which provisions or deletes
  machines through the provider [machineset.go:ScaleCAPIMachineSet].
- `GetMachines`, `GetAWSMachine*`, `GetMachine*`, `GetMachineSet*`,
  `GetMachinesFromMachineSet`, `GetNewestMachineFromMachineSet`, `ScaleCAPIMachineSet`,
  `WaitForMachineSet`, `WaitForMachineSetsDeleted`, and `AssertDeploymentAvailable` go through the
  process-global `komega` client and context, which the parent `e2e` bootstrap configures in
  `InitCommonVariables` [machine.go:GetMachineWithRetry] [util.go:AssertDeploymentAvailable]
  [machineset.go:WaitForMachineSet] [machineset.go:WaitForMachineSetsDeleted]. The `cl` argument of
  `WaitForMachineSet` only serves the node reads it performs on the matched machines
  [machineset.go:WaitForMachineSet].
- `GetControlPlaneHostAndPort` and `IsFeatureGateEnabled` read the cluster-wide
  `configv1.Infrastructure` and `configv1.ClusterVersion` singletons [util.go:GetControlPlaneHostAndPort]
  [util.go:IsFeatureGateEnabled].
- `GetFirstMAPIMachineSet` lists worker MachineSets through the vendored
  `cluster-api-actuator-pkg` framework and may synthesize a Machine API MachineSet in memory when the
  cluster only has Cluster API worker MachineSets [providerspec.go:GetFirstMAPIMachineSet].
- `SortListByName` mutates the passed list object in place [util.go:SortListByName].

## Verification

No test suite lives in this package; it is compiled and exercised through the parent suite.

- Compile check (workspace mode, from the repository root): `go build ./e2e/framework/...`
- Exercised by the end-to-end suites (requires a live cluster): `make e2e`
- Exercised by the no-cluster package tests: `make test-e2e-diagnostics`
