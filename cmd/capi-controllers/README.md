# CAPI Controllers Manager (`capi-controllers`)

## Overview

The `capi-controllers` binary runs the controllers that configure cluster-owned
Cluster API resources for an OpenShift cluster: the core `Cluster` object, the
infrastructure cluster object, and the machine user-data secrets. It is a
single `main` package; all reconciliation logic lives in `pkg/controllers`.

The manager is named `cluster-capi-operator`
[main.go:managerName], which makes its leader-election lease
`cluster-capi-operator-leader` in the manager namespace
[pkg/commoncmdoptions/commonoptions.go:InitOperatorConfig].

## Interface

### Entry points

| Symbol | Purpose | Source |
| --- | --- | --- |
| `main` | Builds the config, scheme, and manager, then runs it | [main.go:main] |
| `initScheme` | Registers client-go, apiextensions, admissionregistration, provider, and OpenShift API types | [main.go:initScheme] |
| `setupPlatformReconcilers` | Detects platform and feature gates, sets up webhooks, then conditionally sets up reconcilers | [main.go:setupPlatformReconcilers] |
| `setupReconcilers` | Registers the three controllers | [main.go:setupReconcilers] |
| `setupWebhooks` | Registers the Cluster webhook server | [main.go:setupWebhooks] |
| `getDefaultCacheOptions` | Builds the namespaced cache configuration | [main.go:getDefaultCacheOptions] |

### Flags

| Flag | Default | Purpose | Source |
| --- | --- | --- | --- |
| `--webhook-port` | `9443` | Webhook server listen port | [main.go:main] |
| `--webhook-cert-dir` | `/tmp/k8s-webhook-server/serving-certs/` | Certificate directory for the webhook server | [main.go:main] |
| `--capi-namespace` | `openshift-cluster-api` | Namespace where Cluster API components are installed | [pkg/commoncmdoptions/commonoptions.go:InitOperatorConfig] |
| `--mapi-namespace` | `openshift-machine-api` | Namespace where Machine API components are installed | [pkg/commoncmdoptions/commonoptions.go:InitOperatorConfig] |
| `--operator-namespace` | `openshift-cluster-api-operator` | Namespace where the operator runs | [pkg/commoncmdoptions/commonoptions.go:InitOperatorConfig] |
| `--health-addr` | `:9440` | Health probe bind address | [pkg/commoncmdoptions/commonoptions.go:InitOperatorConfig] |
| `--diagnostics-address` | `:8443` | Diagnostics and metrics listener address | [pkg/commoncmdoptions/commonoptions.go:InitOperatorConfig] |
| `--insecure-diagnostics` | `false` | Serve diagnostics over HTTP without authentication or authorization | [pkg/commoncmdoptions/commonoptions.go:InitOperatorConfig] |
| `--leader-elect`, `--leader-elect-lease-duration`, `--leader-elect-renew-deadline`, `--leader-elect-retry-period`, `--leader-elect-resource-namespace` | electing, `137s`/`107s`/`26s` | Leader election, bound by `options.BindLeaderElectionFlags` | [pkg/commoncmdoptions/commonoptions.go:InitOperatorConfig] |
| `--tls-min-version`, `--tls-cipher-suites`, `--tls-curve-preferences` | cluster TLS profile | TLS options for metrics and webhooks | [pkg/commoncmdoptions/commonoptions.go:InitOperatorConfig] |

### Registered controllers

| Controller | Package symbol | Source |
| --- | --- | --- |
| Core Cluster API `Cluster` reconciler | `corecluster.CoreClusterController` | [main.go:setupReconcilers] |
| User-data secret reconciler | `secretsync.UserDataSecretController` | [main.go:setupReconcilers] |
| Infrastructure cluster reconciler | `infracluster.InfraClusterController` | [main.go:setupReconcilers] |
| `Cluster` admission webhook | `webhook.ClusterWebhook` | [main.go:setupWebhooks] |

## Invariants

- The Cluster webhook is registered on every platform, including platforms
  where the ancillary controllers are skipped, because the webhook
  configuration is installed with the core Cluster API components
  [main.go:setupPlatformReconcilers].
- Controllers are registered only when
  `util.ShouldRunAncillaryCAPIControllers(featureGates, infra)` reports that the
  `ClusterAPIMachineManagement` and per-platform gates are enabled
  [pkg/util/featuregates.go:ShouldRunAncillaryCAPIControllers].
- The infrastructure cluster object passed to `InfraClusterController` must be
  the `Cluster()` object of the detected infrastructure type
  (`util.GetCAPITypesForInfrastructure`) [main.go:setupPlatformReconcilers].
- `corecluster.CoreClusterController` and
  `secretsync.UserDataSecretController` receive `operatorConfig.CAPINamespace`
  as their managed namespace; the namespace is never derived from the object
  being reconciled [main.go:setupReconcilers]. `infracluster.InfraClusterController`
  is constructed without `CAPINamespace` or `MAPINamespace` and falls back to
  its package defaults (`openshift-cluster-api`, `openshift-machine-api`), so
  `--capi-namespace` and `--mapi-namespace` do not reach it
  [pkg/controllers/infracluster/infracluster_controller.go:SetupWithManager].
- Cache scope is fixed at startup: the default namespace is the Cluster API
  namespace with a 10 minute resync; `Secret` is additionally cached for the
  Cluster API namespace, `secretsync.SecretSourceNamespace`
  (`openshift-machine-api`) and `kube-system`; `ControlPlaneMachineSet` and
  `Machine` are cached only in `openshift-machine-api`
  [main.go:getDefaultCacheOptions].
- The scheme must contain `clusterv1beta1` and `clusterv1`, all supported
  provider types, and the OpenShift `config`/`machine` types before the manager
  starts [main.go:initScheme].
- A change to cluster feature gates cancels the manager context, which restarts
  the process instead of reconfiguring controllers in place
  [pkg/util/featuregates.go:GetFeatureGates].
- A change to the `APIServer` TLS profile or TLS adherence policy also cancels
  the manager context [pkg/commoncmdoptions/tls.go:resolveTLSProfile].

## Side Effects

- Acquires the `cluster-capi-operator-leader` lease through the manager's leader
  election [pkg/commoncmdoptions/commonoptions.go:InitOperatorConfig].
- Serves the webhook server TLS listener on `--webhook-port` and the health probe
  endpoint on `--health-addr` [main.go:main] [pkg/commoncmdoptions/commonoptions.go:initManager].
- Serves the diagnostics/metrics listener on `--diagnostics-address`
  [pkg/commoncmdoptions/commonoptions.go:InitOperatorConfig].
- Reads `Infrastructure` from the API server before the manager starts
  [main.go:setupPlatformReconcilers].
- Creates and updates Cluster API `Cluster`, infrastructure cluster, and
  user-data `Secret` objects in the managed namespace through the registered
  controllers [main.go:setupReconcilers].
- Starts informer caches for the namespaces listed in `getDefaultCacheOptions`
  [main.go:getDefaultCacheOptions].
- Exits the process with status 1 on any manager, controller, or webhook setup
  failure [main.go:main].

## Verification

- Run: `make build` (Makefile `bin/capi-controllers` target builds `./cmd/capi-controllers` of the module)
