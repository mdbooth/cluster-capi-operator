# Machine API Migration Manager (`machine-api-migration`)

## Overview

The `machine-api-migration` binary runs the controllers that migrate resources
between Machine API and Cluster API: machine and machine set synchronization plus
machine and machine set migration (authoritative API handover and pausing). It is
a `main` package; the reconcilers live in `pkg/controllers/machinesync`,
`pkg/controllers/machinesetsync`, `pkg/controllers/machinemigration`, and
`pkg/controllers/machinesetmigration`.

The manager is named `machine-api-migration` [main.go:managerName], so its leader
election lease is `machine-api-migration-leader` in `openshift-cluster-api`
[pkg/commoncmdoptions/commonoptions.go:InitOperatorConfig].

## Interface

### Entry points

| Symbol | Purpose | Source |
| --- | --- | --- |
| `main` | Builds the config, scheme, and manager, then runs the selected controllers | [main.go:main] |
| `initScheme` | Registers OpenShift `config`, Machine API `v1alpha1`/`v1beta1`, core Cluster API, and AWS/OpenStack/vSphere provider types | [main.go:initScheme] |
| `getControllers` | Gate and platform selection that returns the controller set | [main.go:getControllers] |
| `allControllers` | Builds the name-keyed controller map for one platform | [main.go:allControllers] |
| `getDefaultCacheOptions` | Builds the namespaced cache configuration | [main.go:getDefaultCacheOptions] |
| `controller` | Interface every registered reconciler satisfies (`SetupWithManager`) | [main.go:controller] |

### Flags

`machine-api-migration` defines no extra flags of its own (`InitOperatorConfig`
is called with a `nil` extra flag set) [main.go:main]; it accepts the shared
manager flags:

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

| Map key | Controller | Source |
| --- | --- | --- |
| `machine sync` | `machinesync.MachineSyncReconciler` | [main.go:allControllers] |
| `machineset sync` | `machinesetsync.MachineSetSyncReconciler` | [main.go:allControllers] |
| `machine migration` | `machinemigration.MachineMigrationReconciler` | [main.go:allControllers] |
| `machineset migration` | `machinesetmigration.MachineSetMigrationReconciler` | [main.go:allControllers] |

## Invariants

- `getControllers` returns an empty map when the `MachineAPIMigration` feature
  gate is disabled; the manager still starts and idles until termination
  [main.go:getControllers].
- Controllers are also skipped when
  `util.IsMAPIMigrationEnabledForPlatform(featureGates, platform)` is false, or
  when `util.GetCAPITypesForInfrastructure` returns `util.ErrUnsupportedPlatform`
  [main.go:getControllers].
- Every reconciler is constructed with both namespaces from
  `commoncmdoptions.OperatorConfig` (`MAPINamespace`, `CAPINamespace`) plus the
  detected `Infrastructure`, `platform`, and `InfraTypes`; controllers never
  infer the platform themselves [main.go:allControllers].
- Reconcilers are registered by iterating the map returned by `getControllers`;
  a setup failure exits the process instead of skipping the controller
  [main.go:main].
- Cache default namespace is the Cluster API namespace with a 10 minute resync;
  Machine API `Machine` and `MachineSet` are cached only in the Machine API
  namespace [main.go:getDefaultCacheOptions].
- A change to cluster feature gates cancels the manager context and restarts the
  process [pkg/util/featuregates.go:GetFeatureGates].

## Side Effects

- Acquires the `machine-api-migration-leader` lease in the Cluster API namespace
  [pkg/commoncmdoptions/commonoptions.go:InitOperatorConfig].
- Reads the `Infrastructure` object before controllers are registered
  [main.go:getControllers].
- Watches and writes both Machine API and Cluster API machine objects in their
  respective namespaces [main.go:getDefaultCacheOptions]
  [main.go:allControllers].
- Serves the health probe endpoint on `--health-addr`
  [pkg/commoncmdoptions/commonoptions.go:initManager].
- Serves the diagnostics/metrics listener on `--diagnostics-address`
  [pkg/commoncmdoptions/commonoptions.go:InitOperatorConfig].
- Exits the process with status 1 on any setup or manager failure
  [main.go:main].

## Verification

- Run: `make build` (Makefile `bin/machine-api-migration` target builds `./cmd/machine-api-migration` of the module)
