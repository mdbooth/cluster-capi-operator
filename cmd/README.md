# cmd

## Overview

`cmd` groups the module's executable entry points. Every child directory is a Go
`main` package, and the Makefile builds each one into a binary of the same name
through the `bin/%` pattern (`go build -o "$@" "./cmd/$*"`) [../Makefile:bin/%].

Six children are controller-runtime managers. Each calls
`commoncmdoptions.InitOperatorConfig` with a distinct manager name, which fixes
its leader-election lease as `<managerName>-leader`
[../pkg/commoncmdoptions/commonoptions.go:InitOperatorConfig]:

| Binary | Manager name | Leader-election lease | Manager namespace |
| --- | --- | --- | --- |
| `capi-operator` | `capi-operator` | `capi-operator-leader` | `openshift-cluster-api-operator` |
| `capi-installer` | `capi-installer` | `capi-installer-leader` | `openshift-cluster-api-operator` |
| `capi-controllers` | `cluster-capi-operator` | `cluster-capi-operator-leader` | `openshift-cluster-api` |
| `machine-api-migration` | `machine-api-migration` | `machine-api-migration-leader` | `openshift-cluster-api` |
| `crd-compatibility-checker` | `crd-compatibility-checker` | `crd-compatibility-checker-leader` | `openshift-compatibility-requirements-operator` |
| `crd-compatibility-checker-operator` | `compatibility-requirements-operator` | `compatibility-requirements-operator-leader` | `openshift-compatibility-requirements-operator` |

The remaining two children are short-lived assessment pod entrypoints with no
manager, no leader election, and two positional arguments (`currentVersion`,
`targetVersion`) [../pkg/controllers/upgradeable/pods/common.go:Run].

Manager names are declared per binary:
[./capi-operator/main.go:managerName], [./capi-installer/main.go:managerName],
[./capi-controllers/main.go:managerName],
[./machine-api-migration/main.go:managerName],
[./crd-compatibility-checker/main.go:managerName],
[./crd-compatibility-checker-operator/main.go:managerName]. The manager
namespace defaults come from
[../pkg/controllers/common_consts.go:DefaultCAPINamespace],
[../pkg/controllers/common_consts.go:DefaultOperatorNamespace], and
[../pkg/controllers/common_consts.go:DefaultCRDCompatibilityCheckerNamespace].

## Subdirectories & Boundaries

- [capi-controllers](./capi-controllers/README.md) - Configures cluster-owned
  Cluster API resources: the core cluster, infrastructure cluster, and machine
  user-data secrets, and serves the Cluster admission webhook.
- [capi-installer](./capi-installer/README.md) - Installs and revises the
  Cluster API providers from the provider image manifests mounted in its pod.
- [capi-operator](./capi-operator/README.md) - Reports Cluster Operator status,
  maintains the upgradeable condition, and deploys the `capi-installer`
  Deployment; not responsible for runtime operation of Cluster API resources.
- [crd-compatibility-checker](./crd-compatibility-checker/README.md) - Operand
  that reconciles `CompatibilityRequirement` objects, validates CRDs, installs
  its static resources, and serves the object validation and pruning webhooks.
- [crd-compatibility-checker-operator](./crd-compatibility-checker-operator/README.md) -
  Topology-aware operator that manages the CRD Compatibility Checker operand
  Deployment and PodDisruptionBudget.
- [machine-api-migration](./machine-api-migration/README.md) - Migrates and
  synchronizes machine and machine set resources between Machine API and Cluster
  API.
- [upgradeable-compatibility-requirements](./upgradeable-compatibility-requirements/README.md) -
  Assessment pod that converges the `CompatibilityRequirement` set for a target
  payload.
- [upgradeable-payload-images-extractor](./upgradeable-payload-images-extractor/README.md) -
  Assessment pod that applies the target payload's provider image data to the
  assessment ConfigMap.

## Global Invariants

- Every manager child obtains its scheme, logger, TLS options, leader-election
  options, and manager factory from `commoncmdoptions.InitOperatorConfig`; a
  binary never constructs `ctrl.Options` from scratch
  [../pkg/commoncmdoptions/commonoptions.go:InitOperatorConfig].
- The release version comes from the `RELEASE_VERSION` environment variable and
  is read through `util.GetReleaseVersion`, which defaults to `unknown`; it is
  never a flag value [../pkg/util/release.go:GetReleaseVersion]. Feature gate
  resolution and the `capi-operator`/`capi-installer` controllers use it, while
  the two operand Deployment builders bypass it and read the variable directly,
  each defaulting to `0.0.1-snapshot`
  ([../pkg/controllers/installerdeployment/deployment.go:buildDesiredDeployment],
  [../pkg/controllers/crdcompatibilityoperator/resources.go:buildDesiredDeployment]).
- The four feature-aware managers (`capi-operator`, `capi-installer`,
  `capi-controllers`, `machine-api-migration`) resolve feature gates before
  controllers are registered, and a feature gate change cancels the manager
  context so the pod restarts
  [../pkg/util/featuregates.go:GetFeatureGates]. The two
  `crd-compatibility-checker` binaries never call it, so a feature gate change
  neither reconfigures nor restarts them
  ([./crd-compatibility-checker/main.go:setupControllers],
  [./crd-compatibility-checker-operator/main.go:main]).
- The TLS profile (min version, cipher suites, curve preferences) defaults to the
  cluster `APIServer` profile and restarts the manager when it changes
  [../pkg/commoncmdoptions/tls.go:resolveTLSProfile].
- Manager binaries that read their own image require `POD_NAME` and
  `POD_NAMESPACE`
  ([./capi-operator/main.go:getContainerImage],
  [./crd-compatibility-checker-operator/main.go:getContainerImage]) or, for
  provider discovery, the same variables
  [./capi-installer/main.go:loadProviderImages].
- Assessment pod binaries exit 0 on `--help` and 1 on any other failure
  [../pkg/controllers/upgradeable/pods/common.go:Run].

## Global Side Effects

- All six managers acquire a leader-election lease in their manager namespace
  [../pkg/commoncmdoptions/commonoptions.go:InitOperatorConfig] and bind a health
  probe address (`:9440` by default)
  [../pkg/commoncmdoptions/commonoptions.go:initManager].
- All six managers also bind a diagnostics/metrics server on `:8443` by default
  (`--diagnostics-address`); it serves metrics over HTTPS with authentication
  and authorization plus pprof and log-level endpoints, or plain HTTP without
  either when `--insecure-diagnostics` is set
  [../pkg/commoncmdoptions/commonoptions.go:InitOperatorConfig].
- Webhook managers (`capi-controllers`, `crd-compatibility-checker`) bind a TLS
  webhook listener (default port `9443`)
  [./capi-controllers/main.go:main],
  [./crd-compatibility-checker/main.go:main].
- Assessment pods write the kubelet termination message file on failure and emit
  JSON logs to stderr [../pkg/controllers/upgradeable/pods/common.go:Run].
- All managers and assessment pods exit the process when setup fails instead of
  running degraded [../pkg/commoncmdoptions/commonoptions.go:InitOperatorConfig].

## Verification

- Run: `make build`

`make build` compiles every binary in this directory through the `bin/%` rule and
is the appropriate check for `main` packages, which contain no test suites. Unit
tests for controller behaviour live in the `pkg/...` packages and run with
`make unit`.
