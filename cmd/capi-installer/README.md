# CAPI Installer Manager (`capi-installer`)

## Overview

The `capi-installer` binary runs the controllers that install and revise the
Cluster API providers. It discovers the provider image manifests mounted into
its own pod, cross-checks them against the provider image set recorded by the
current release, and registers a revision controller plus the installer
controller for the full provider set. It is a `main` package; the controller
implementations live in `pkg/controllers` and `pkg/providerimages`.

The manager is named `capi-installer` [main.go:managerName], so its leader
election lease is `capi-installer-leader` in the operator namespace
[pkg/commoncmdoptions/commonoptions.go:InitOperatorConfig].

## Interface

### Entry points

| Symbol | Purpose | Source |
| --- | --- | --- |
| `main` | Builds the config, scheme, and manager, then runs it | [main.go:main] |
| `initScheme` | Registers client-go, OpenShift `config`/`operator`, apiextensions, and apps types | [main.go:initScheme] |
| `setupControllers` | Loads feature gates, provider profiles, and release refs, then registers controllers | [main.go:setupControllers] |
| `loadProviderImages` | Reads the pod spec, builds the image-ref map, and scans the provider image directory | [main.go:loadProviderImages] |
| `loadCurrentReleaseImageRefs` | Reads the provider image ConfigMap for the current release | [main.go:loadCurrentReleaseImageRefs] |

### Flags

| Flag | Default | Purpose | Source |
| --- | --- | --- | --- |
| `--provider-image-dir` | `/var/lib/provider-images` (`providerimages.ProviderImageMountBase`) | Directory containing provider image manifests | [main.go:main] [pkg/providerimages/providerimages.go:ProviderImageMountBase] |
| `--capi-namespace` | `openshift-cluster-api` | Namespace where Cluster API components are installed | [pkg/commoncmdoptions/commonoptions.go:InitOperatorConfig] |
| `--mapi-namespace` | `openshift-machine-api` | Namespace where Machine API components are installed | [pkg/commoncmdoptions/commonoptions.go:InitOperatorConfig] |
| `--operator-namespace` | `openshift-cluster-api-operator` | Namespace where the operator runs | [pkg/commoncmdoptions/commonoptions.go:InitOperatorConfig] |
| `--health-addr` | `:9440` | Health probe bind address | [pkg/commoncmdoptions/commonoptions.go:InitOperatorConfig] |
| `--diagnostics-address` | `:8443` | Diagnostics and metrics listener address | [pkg/commoncmdoptions/commonoptions.go:InitOperatorConfig] |
| `--insecure-diagnostics` | `false` | Serve diagnostics over HTTP without authentication or authorization | [pkg/commoncmdoptions/commonoptions.go:InitOperatorConfig] |
| `--leader-elect` and the related leader election flags | electing | Leader election, bound by `options.BindLeaderElectionFlags` | [pkg/commoncmdoptions/commonoptions.go:InitOperatorConfig] |
| `--tls-min-version`, `--tls-cipher-suites`, `--tls-curve-preferences` | cluster TLS profile | TLS options for metrics | [pkg/commoncmdoptions/commonoptions.go:InitOperatorConfig] |

### Registered controllers

| Controller | Construction | Source |
| --- | --- | --- |
| Revision reconciler | `revision.RevisionController` with `currentReleaseProfiles`, `util.GetReleaseVersion()`, and the resolved feature gates | [main.go:setupControllers] |
| Installer reconciler | `installer.SetupWithManager(mgr, allProviderProfiles)` | [main.go:setupControllers] |

## Invariants

- `POD_NAME` and `POD_NAMESPACE` must both be set; otherwise
  `loadProviderImages` returns `errPodIdentityNotSet`
  [main.go:loadProviderImages].
- Provider profiles are resolved from the pod's container images through
  `providerimages.BuildImageRefMap`, then matched against the manifest directory
  with `providerimages.ScanProviderImages`
  [main.go:loadProviderImages].
- The revision controller receives only the profiles whose `ImageRef` is in the
  current release image-ref set read from the `capi-installer-images` ConfigMap;
  the installer controller receives all profiles
  [main.go:setupControllers] [pkg/providerimages/configmap.go:ConfigMapName].
- The ConfigMap is read from the operator namespace with the uncached API reader
  [main.go:loadCurrentReleaseImageRefs].
- A missing `capi-installer-images` ConfigMap is fatal: `loadCurrentReleaseImageRefs`
  returns the `Get` error, `setupControllers` propagates it, and `main` exits 1,
  so the pod crash-loops until the ConfigMap exists
  [main.go:loadCurrentReleaseImageRefs] [main.go:main].
- The cache covers only the Cluster API and operator namespaces, with a 12 hour
  resync period [main.go:main].
- Release version and feature gates are resolved once before controllers are
  registered; the installer never re-reads them in place
  [main.go:setupControllers].
- A change to cluster feature gates cancels the manager context and restarts the
  process [pkg/util/featuregates.go:GetFeatureGates].

## Side Effects

- Acquires the `capi-installer-leader` lease in the operator namespace
  [pkg/commoncmdoptions/commonoptions.go:InitOperatorConfig].
- Reads its own `Pod` object and the `capi-installer-images` `ConfigMap` from
  the API server [main.go:loadProviderImages]
  [main.go:loadCurrentReleaseImageRefs].
- Reads provider manifest files from `--provider-image-dir`
  [main.go:loadProviderImages].
- Creates and updates Cluster API provider components and namespaces through the
  installer and revision controllers [main.go:setupControllers].
- Serves the health probe endpoint on `--health-addr`
  [pkg/commoncmdoptions/commonoptions.go:initManager].
- Serves the diagnostics/metrics listener on `--diagnostics-address`
  [pkg/commoncmdoptions/commonoptions.go:InitOperatorConfig].
- Exits the process with status 1 on any setup or manager failure
  [main.go:main].

## Verification

- Run: `make build` (Makefile `bin/capi-installer` target builds `./cmd/capi-installer` of the module)
