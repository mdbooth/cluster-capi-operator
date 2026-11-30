# CRD Compatibility Checker (`crd-compatibility-checker`)

## Overview

The `crd-compatibility-checker` binary serves the CRD compatibility checking
operand: it reconciles `CompatibilityRequirement` objects, validates
`CustomResourceDefinition` create/update/delete events, installs its own static
resources, and serves the object validation and object pruning admission
webhooks. It is a `main` package; the controllers and webhooks live in
`pkg/controllers/crdcompatibility`, `pkg/controllers/staticresourceinstaller`,
and their subpackages.

The manager is named `crd-compatibility-checker` [main.go:managerName], so its
leader election lease is `crd-compatibility-checker-leader` in
`openshift-compatibility-requirements-operator`
[pkg/commoncmdoptions/commonoptions.go:InitOperatorConfig]
[pkg/controllers/common_consts.go:DefaultCRDCompatibilityCheckerNamespace].

## Interface

### Entry points

| Symbol | Purpose | Source |
| --- | --- | --- |
| `main` | Builds the config, scheme, webhook server, and manager, then runs it | [main.go:main] |
| `initScheme` | Registers admissionregistration, apiextensions, OpenShift `apiextensions`/`config`/`operator`, and client-go types | [main.go:initScheme] |
| `setupControllers` | Registers the reconcilers, validators, installer, and pruner | [main.go:setupControllers] |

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
| `--leader-elect` and the related leader election flags | electing | Leader election, bound by `options.BindLeaderElectionFlags` | [pkg/commoncmdoptions/commonoptions.go:InitOperatorConfig] |
| `--tls-min-version`, `--tls-cipher-suites`, `--tls-curve-preferences` | cluster TLS profile | TLS options for metrics and webhooks | [pkg/commoncmdoptions/commonoptions.go:InitOperatorConfig] |

### Registered controllers and webhooks

| Component | Construction | Source |
| --- | --- | --- |
| `CompatibilityRequirement` reconciler | `crdcompatibility.NewCompatibilityRequirementReconciler` | [main.go:setupControllers] |
| CRD validator | `crdvalidation.NewValidator` | [main.go:setupControllers] |
| Static resource installer | `staticresourceinstaller.NewStaticResourceInstallerController(crdcompatibilitybindata.Assets, ...)` | [main.go:setupControllers] |
| Object validation webhook | `objectvalidation.NewValidator` | [main.go:setupControllers] |
| Object pruning controller and webhook | `objectpruning.NewValidator` | [main.go:setupControllers] |

## Invariants

- The static resource installer always targets the `Namespace` object reference
  `openshift-compatibility-requirements-operator` with the embedded
  `crdcompatibilitybindata.Assets` [main.go:setupControllers]
  [pkg/controllers/common_consts.go:DefaultCRDCompatibilityCheckerNamespace].
- Webhook readiness is part of readiness: `mgr.AddReadyzCheck("webhook",
  ...StartedChecker())` must succeed before the manager starts
  [main.go:main].
- Every component is registered through a `setupControllers` error path; a
  single registration failure aborts the process instead of running a partial
  operand [main.go:setupControllers].
- The webhook server TLS configuration is always taken from
  `operatorConfig.TLSOptions`, which defaults to the cluster TLS profile
  [main.go:main] [pkg/commoncmdoptions/tls.go:resolveTLSProfile].
- Only `WebhookServer` is overridden on the manager options; the cache keeps the
  controller-runtime default scope [main.go:main].
- A change to the `APIServer` TLS profile cancels the manager context and
  restarts the process [pkg/commoncmdoptions/tls.go:resolveTLSProfile]. This
  binary never resolves cluster feature gates, so a feature gate change neither
  reconfigures nor restarts it [main.go:setupControllers].

## Side Effects

- Acquires the `crd-compatibility-checker-leader` lease in the
  `openshift-compatibility-requirements-operator` namespace
  [pkg/commoncmdoptions/commonoptions.go:InitOperatorConfig].
- Serves the webhook server TLS listener on `--webhook-port` and the health probe
  endpoint on `--health-addr` [main.go:main]
  [pkg/commoncmdoptions/commonoptions.go:initManager].
- Serves the diagnostics/metrics listener on `--diagnostics-address`
  [pkg/commoncmdoptions/commonoptions.go:InitOperatorConfig].
- Creates and updates the embedded static resources in the operand namespace
  through `staticresourceinstaller` [main.go:setupControllers].
- Writes `CompatibilityRequirement` status and admission webhook responses
  [main.go:setupControllers].
- Exits the process with status 1 on any setup or manager failure
  [main.go:main].

## Verification

- Run: `make build` (Makefile `bin/crd-compatibility-checker` target builds `./cmd/crd-compatibility-checker` of the module)
