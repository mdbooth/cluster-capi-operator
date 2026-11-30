# CAPI Operator Manager (`capi-operator`)

## Overview

The `capi-operator` binary runs the controllers required to deploy Cluster API
resources: Cluster Operator status reporting, the upgradeable condition, and the
`capi-installer` Deployment. No controller in this manager is responsible for
the runtime operation of Cluster API resources; that is the job of the
`capi-installer` and `capi-controllers` managers. It is a `main` package with
the controller implementations in `pkg/controllers`.

The manager is named `capi-operator` [main.go:managerName], so its leader
election lease is `capi-operator-leader` in the operator namespace
[pkg/commoncmdoptions/commonoptions.go:InitOperatorConfig].

## Interface

### Entry points

| Symbol | Purpose | Source |
| --- | --- | --- |
| `main` | Builds the config, scheme, and manager, then runs it | [main.go:main] |
| `initScheme` | Registers client-go, OpenShift `config`/`operator`/`apiextensions`, apps, and apiextensions types | [main.go:initScheme] |
| `setupControllers` | Resolves feature gates, infrastructure, and the container image, then registers controllers | [main.go:setupControllers] |
| `getContainerImage` | Reads the `capi-operator` container image from the operator's own pod | [main.go:getContainerImage] |

### Flags

`capi-operator` defines no extra flags of its own
(`InitOperatorConfig` is called with a `nil` extra flag set)
[main.go:main]; it accepts the shared manager flags:

| Flag | Default | Source |
| --- | --- | --- |
| `--capi-namespace` | `openshift-cluster-api` | [pkg/commoncmdoptions/commonoptions.go:InitOperatorConfig] |
| `--mapi-namespace` | `openshift-machine-api` | [pkg/commoncmdoptions/commonoptions.go:InitOperatorConfig] |
| `--operator-namespace` | `openshift-cluster-api-operator` | [pkg/commoncmdoptions/commonoptions.go:InitOperatorConfig] |
| `--health-addr` | `:9440` | [pkg/commoncmdoptions/commonoptions.go:InitOperatorConfig] |
| `--diagnostics-address` | `:8443` | [pkg/commoncmdoptions/commonoptions.go:InitOperatorConfig] |
| `--insecure-diagnostics` | `false` | [pkg/commoncmdoptions/commonoptions.go:InitOperatorConfig] |
| `--leader-elect` and the related leader election flags | electing | [pkg/commoncmdoptions/commonoptions.go:InitOperatorConfig] |
| `--tls-min-version`, `--tls-cipher-suites`, `--tls-curve-preferences` | cluster TLS profile | [pkg/commoncmdoptions/commonoptions.go:InitOperatorConfig] |

### Registered controllers

| Controller | Construction | Source |
| --- | --- | --- |
| Cluster Operator status reconciler | `clusteroperator.ClusterOperatorController` with release version, feature gates, and `Infrastructure` | [main.go:setupControllers] |
| Upgradeable condition reconciler | `upgradeable.UpgradeableController` with the operator container image; drives the assessment pods in the operator namespace | [main.go:setupControllers] |
| Installer Deployment reconciler | `installerdeployment.InstallerDeploymentReconciler` with the operator namespace and container image | [main.go:setupControllers] |

## Invariants

- Initialization fails fast when the platform status is not set on the
  `Infrastructure` object, because `setupControllers` calls
  `util.GetPlatform` [main.go:setupControllers].
- `POD_NAME` and `POD_NAMESPACE` must both be set, and the pod spec must contain
  a container named `capi-operator`; otherwise setup fails with
  `errPodIdentityNotSet` or `errContainerNotInPod` [main.go:getContainerImage].
- The container image used by the upgradeable and installer-deployment
  controllers is always the running operator image, never a flag value
  [main.go:getContainerImage].
- The cache default namespace is the Cluster API and operator namespaces with a
  10 minute resync; `Pod` objects are cached only for the operator namespace
  [main.go:main].
- All three controllers are registered unconditionally inside
  `setupControllers`; only feature gates are resolved conditionally
  [main.go:setupControllers].
- A change to cluster feature gates cancels the manager context and restarts the
  process [pkg/util/featuregates.go:GetFeatureGates].

## Side Effects

- Acquires the `capi-operator-leader` lease in the operator namespace
  [pkg/commoncmdoptions/commonoptions.go:InitOperatorConfig].
- Reads the `Infrastructure` object and its own `Pod` from the API server before
  controllers start [main.go:setupControllers] [main.go:getContainerImage].
- Writes the `ClusterOperator` status and its `Upgradeable`/`Progressing`
  conditions through `clusteroperator.ClusterOperatorController`
  [main.go:setupControllers].
- Creates and updates the `capi-installer` Deployment in the operator namespace
  through `installerdeployment.InstallerDeploymentReconciler`
  [main.go:setupControllers].
- Serves the health probe endpoint on `--health-addr`
  [pkg/commoncmdoptions/commonoptions.go:initManager].
- Creates and deletes the two fixed-name assessment pods,
  `upgradeable-payload-images-extractor` and
  `upgradeable-compatibility-requirements`, in `openshift-cluster-api-operator`,
  owned by the `cluster-api` `ClusterOperator`
  [pkg/controllers/upgradeable/pods.go:ensureAssessmentPod]
  [pkg/controllers/upgradeable/pods/common.go:Namespace].
- Emits `AssessmentPodFailed` warning events carrying the failure detail of an
  assessment pod, one per assessment and failure
  [pkg/controllers/upgradeable/upgradeable_controller.go:reportPodFailure].
- Serves the diagnostics/metrics listener on `--diagnostics-address`
  [pkg/commoncmdoptions/commonoptions.go:InitOperatorConfig].
- Exits the process with status 1 on any setup or manager failure
  [main.go:main].

## Verification

- Run: `make build` (Makefile `bin/capi-operator` target builds `./cmd/capi-operator` of the module)
