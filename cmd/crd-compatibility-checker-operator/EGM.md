# CRD Compatibility Checker Operator (`crd-compatibility-checker-operator`)

## Overview

The `crd-compatibility-checker-operator` binary runs the topology-aware
controller that manages the CRD Compatibility Checker operand: it sets the
operand Deployment replicas and PodDisruptionBudget from the cluster control
plane topology (single replica vs highly available) and deploys the operand with
its own container image. It is a `main` package; the controller lives in
`pkg/controllers/crdcompatibilityoperator`.

The manager is named `compatibility-requirements-operator`
[main.go:managerName], so its leader election lease is
`compatibility-requirements-operator-leader` in
`openshift-compatibility-requirements-operator`
[pkg/commoncmdoptions/commonoptions.go:InitOperatorConfig]
[pkg/controllers/common_consts.go:DefaultCRDCompatibilityCheckerNamespace].

## Interface

### Entry points

| Symbol | Purpose | Source |
| --- | --- | --- |
| `main` | Builds the config, scheme, and manager, resolves the operand image, then runs it | [main.go:main] |
| `initScheme` | Registers client-go, apps, policy, and OpenShift `config` types | [main.go:initScheme] |
| `setupController` | Registers the operand controller | [main.go:setupController] |
| `getContainerImage` | Reads the operand image from the operator's own pod | [main.go:getContainerImage] |

### Flags

`crd-compatibility-checker-operator` defines no extra flags of its own
(`InitOperatorConfig` is called with a `nil` extra flag set) [main.go:main]; it
accepts the shared manager flags:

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
| CRD Compatibility Checker operand controller | `crdcompatibilityoperator.NewCRDCompatibilityOperatorController` with the operand namespace and image | [main.go:setupController] |

## Invariants

- The controller is always constructed with
  `controllers.DefaultCRDCompatibilityCheckerNamespace` as the operand
  namespace; the flag-provided `--operator-namespace` value is discarded
  (`InitOperatorConfig` result is ignored) [main.go:main]
  [main.go:setupController].
- The cache restricts namespaced objects to the operand namespace
  (`DefaultNamespaces`) [main.go:main]. `configv1.Infrastructure` is cluster
  scoped, so it is served from the cluster-wide informer and the primary watch
  is not namespace scoped [pkg/controllers/crdcompatibilityoperator/controller.go:SetupWithManager].
- `POD_NAME` and `POD_NAMESPACE` must both be set, and the pod spec must contain
  a container named `compatibility-requirements-operator`; otherwise startup
  fails with `errPodIdentityNotSet` or `errContainerNotInPod`
  [main.go:getContainerImage].
- Replica count and PodDisruptionBudget follow
  `Infra.Status.ControlPlaneTopology`: `SingleReplicaTopologyMode` disables the
  PDB, other topologies create it
  [pkg/controllers/crdcompatibilityoperator/controller.go:Reconcile].
- The operand image is resolved before the manager starts; a failure aborts the
  process instead of running without an operand image [main.go:main].
- The operand Deployment and PodDisruptionBudget bases are embedded YAML parsed
  at process start; only the namespace, the replica count, the container image,
  and an injected `RELEASE_VERSION` env var (default `0.0.1-snapshot`) are
  overlaid, and an unparsable asset panics during initialization
  [pkg/controllers/crdcompatibilityoperator/resources.go:buildDesiredDeployment].
- The operand objects are the Deployment
  `compatibility-requirements-controllers` and the PodDisruptionBudget
  `compatibility-requirements-controllers-pdb`
  [pkg/controllers/crdcompatibilityoperator/controller.go:operandDeploymentName]
  [pkg/controllers/crdcompatibilityoperator/controller.go:operandPDBName].

## Side Effects

- Acquires the `compatibility-requirements-operator-leader` lease in
  `openshift-compatibility-requirements-operator`
  [pkg/commoncmdoptions/commonoptions.go:InitOperatorConfig].
- Reads its own `Pod` and the cluster `Infrastructure` object from the API
  server [main.go:getContainerImage]
  [pkg/controllers/crdcompatibilityoperator/controller.go:Reconcile].
- Creates and updates the operand Deployment and PodDisruptionBudget in the
  operand namespace [pkg/controllers/crdcompatibilityoperator/controller.go:Reconcile].
- Serves the health probe endpoint on `--health-addr`
  [pkg/commoncmdoptions/commonoptions.go:initManager].
- Serves the diagnostics/metrics listener on `--diagnostics-address`
  [pkg/commoncmdoptions/commonoptions.go:InitOperatorConfig].
- Exits the process with status 1 on any setup or manager failure
  [main.go:main].

## Verification

- Run: `make build` (Makefile `bin/crd-compatibility-checker-operator` target builds `./cmd/crd-compatibility-checker-operator` of the module)
