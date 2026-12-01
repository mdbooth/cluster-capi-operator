# OTE Extension Binary (`openshift-tests-extension/cmd`)

## Overview

Entry point of the `cluster-capi-operator-tests-ext` binary. It builds an
OpenShift Tests Extension (OTE) registry out of the Ginkgo specs compiled into
the `e2e` package, declares the three Cluster API suites and their conformance
parents, and hands execution to the standard OTE command set. All CLI behaviour
(`list tests`, `run-suite`, `run-test`, …) comes from the upstream
`openshift-tests-extension` library; this package only performs registration.

## Interface

- `main()` — the only function; registers one extension and executes the cobra
  root command [`openshift-tests-extension/cmd/main.go:main`]
- Extension identity: `e.NewExtension("openshift", "payload", "cluster-capi-operator")`
  [`openshift-tests-extension/cmd/main.go:NewExtension`]
- Suites registered with `ext.AddSuite` [`openshift-tests-extension/cmd/main.go:AddSuite`]:

| Suite | Qualifier | Parent (`Parents`) | Parallelism | Timeout | Cluster stability |
| --- | --- | --- | --- | --- | --- |
| `capio/parallel` | no `Serial`, no `Disruptive` label | `openshift/conformance/parallel` | default | 30m | default |
| `capio/serial` | `Serial` and not `Disruptive` | `openshift/conformance/serial` | 1 | 30m | default |
| `capio/disruptive` | `Disruptive` | `openshift/disruptive-longrunning` | 1 | 90m | `ClusterStabilityDisruptive` |

- Spec discovery: `g.BuildExtensionTestSpecsFromOpenShiftGinkgoSuite()`
  [`openshift-tests-extension/cmd/main.go:BuildExtensionTestSpecsFromOpenShiftGinkgoSuite`]
- `specs.AddBeforeAll(e2e.InitCommonVariables)` — cluster-wide fixtures resolved
  before any spec runs [`openshift-tests-extension/cmd/main.go:AddBeforeAll`]
- Label translation in `specs.Walk`: `platform:<name>` → `et.PlatformEquals`,
  `skip-topology:<mode>` → `et.TopologyEquals` (exclusion)
  [`openshift-tests-extension/cmd/main.go:specs.Walk`]
- Root command composed from `cmd.DefaultExtensionCommands(extensionRegistry)`
  [`openshift-tests-extension/cmd/main.go:DefaultExtensionCommands`]

## Invariants

- Suite names, qualifier expressions, and `Parents` values are a public contract:
  they determine which periodic conformance job picks a test up, so renaming a
  suite silently removes tests from that job
  [`openshift-tests-extension/cmd/main.go:capio/serial`].
- The `Serial` and `Disruptive` labels are mutually exclusive in routing:
  `capio/serial` requires `Serial` *and* the absence of `Disruptive`, while
  `capio/disruptive` requires `Disruptive` alone
  [`openshift-tests-extension/cmd/main.go:Qualifiers`].
- Timeouts are fixed per suite: 30 minutes for parallel/serial, 90 minutes for
  disruptive — `defaultTimeout`/`disruptiveTimeout` are the only sources
  [`openshift-tests-extension/cmd/main.go:defaultTimeout`].
- Only the exact label prefixes `platform:` and `skip-topology:` are interpreted;
  any other label is left untouched by the walk
  [`openshift-tests-extension/cmd/main.go:strings.CutPrefix`].
- Spec-build failure is fatal by design: the process panics rather than running a
  partial registry
  [`openshift-tests-extension/cmd/main.go:panic`].
- `run-suite` / `run-test` require a reachable cluster because the `BeforeAll`
  hook calls `e2e.InitCommonVariables`, which reads the `cluster` Infrastructure
  object [`e2e/e2e_common.go:InitCommonVariables`].
- No subcommands are added beyond the OTE defaults; this package must not grow
  custom CLI surface without changing that contract
  [`openshift-tests-extension/cmd/main.go:DefaultExtensionCommands`].

## Side Effects

- Executes Ginkgo specs in-process against the cluster targeted by `KUBECONFIG`.
- Exits the process with status 1 when `root.Execute()` fails
  [`openshift-tests-extension/cmd/main.go:os.Exit`]; panics on spec-build errors.
- Reads no files of its own; the gzipped binary is embedded in the operator image
  by the build, not by this package.

## Verification

The package has no test files. It is verified by compiling the binary through the
root Makefile (which also builds it as part of `make build`):

```bash
make bin/cluster-capi-operator-tests-ext
./bin/cluster-capi-operator-tests-ext list suites   # no cluster required
```

Behavioural coverage comes from `make e2e` (`./hack/test.sh "./e2e/..." 120m`),
which runs the same Ginkgo specs without the OTE wrapper.
