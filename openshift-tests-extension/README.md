# OpenShift Tests Extension (OTE)

## Overview

This directory contains a separate Go module that builds the OTE binary
(`cluster-capi-operator-tests-ext`). The binary is embedded gzipped in the
operator image at `/usr/bin/cluster-capi-operator-tests-ext.gz` and used by
`openshift-tests` to discover and run e2e tests as part of the OpenShift test
infrastructure.

It is a *separate module* (`github.com/openshift/cluster-capi-operator/openshift-tests-extension`)
rather than part of the root module, so the OTE library never enters the
operator's own module graph — the root `go.mod` does not require
`openshift-tests-extension` at all. It consumes the e2e suites through a
`replace github.com/openshift/cluster-capi-operator/e2e => ../e2e` directive,
which means the tests it exposes are exactly the Ginkgo specs compiled into
`e2e/` — nothing is duplicated here.

## Interface

- [cmd](./cmd/README.md) — `main()`: registers the `cluster-capi-operator` extension, the three `capio/*` suites, and the OTE default commands
- Build target: `make bin/cluster-capi-operator-tests-ext` (also part of `make build`)
  [`Makefile:bin/cluster-capi-operator-tests-ext`]
- Test source of truth: the `e2e` package, wired in via module `replace`
  [`openshift-tests-extension/go.mod:replace`]
- Modules: `github.com/openshift-eng/openshift-tests-extension` and
  `github.com/spf13/cobra` are the only direct dependencies outside `e2e`
  [`openshift-tests-extension/go.mod:require`]

## Invariants

**Test discoverability is decided by file suffix.** Whether a test file is
visible to OTE depends entirely on its suffix:

| File | `make e2e` | OTE (`list tests`) |
| --- | --- | --- |
| `e2e/my_test.go` | ✅ | ❌ |
| `e2e/my.go` | ✅ | ✅ |
| `e2e/my.go` + `//go:build !e2e` | ❌ | ✅ |

**To make a test discoverable by OTE:** write it in a regular `.go` file (not
`_test.go`). No changes to the extension binary are needed — ginkgo
auto-discovery picks it up on the next build.

**To keep a test out of OTE:** use the standard `_test.go` suffix. It still runs
via `make e2e`.

**To make a test run via OTE only (not `make e2e`):** use a regular `.go` file
with `//go:build !e2e`. `make e2e` passes `--tags=e2e` internally which causes
`!e2e` files to be excluded from compilation. The OTE binary is built without
that tag, so the file is included.

**Labels route tests into suites.** Labels on a test control which OTE suite it
lands in, and therefore which nightly conformance job picks it up via the
`Parents` field [`openshift-tests-extension/cmd/main.go:AddSuite`]:

| Label on test | OTE suite | Parent suite |
| --- | --- | --- |
| none (default) | `capio/parallel` | `openshift/conformance/parallel` |
| `Label("Serial")` | `capio/serial` | `openshift/conformance/serial` |
| `Label("Disruptive")` | `capio/disruptive` | `openshift/disruptive-longrunning` |

A test runs in **any** OpenShift CI job that runs the suite named in its
`Parents` entry — presubmit, postsubmit or periodic, in this repository or any
other payload repository — provided the cluster's effective feature-gate status
enables the test's feature gate
[`openshift-tests-extension/cmd/main.go:AddSuite`]. Adding a test here is
therefore not a local change: a default-labelled test joins
`openshift/conformance/parallel`, so it starts running in every job in the
payload that runs that suite, without those jobs or repositories changing.

**Environment labels are auto-translated.** Ginkgo labels with specific prefixes
are automatically translated into OTE environment selectors in
`openshift-tests-extension/cmd/main.go`
[`openshift-tests-extension/cmd/main.go:specs.Walk`]:

| Ginkgo label | OTE effect | Example |
| --- | --- | --- |
| `Label("platform:<name>")` | Include only on matching platform | `Label("platform:AWS")` |
| `Label("skip-topology:<mode>")` | Exclude on matching topology | `Label("skip-topology:External")` |

These labels have no effect when running via `make e2e` — use a runtime
`Skip()` in `BeforeAll` as a fallback for that path.

**Serial and parallel eligibility is defined upstream, not here.** The rule set
is the OpenShift test-convention guidance:
[`dev-guide/test-conventions.md`](https://github.com/openshift/enhancements/blob/master/dev-guide/test-conventions.md#additional-guidelines-for-conformance-tests)
states that parallel tests "must be quick, lightweight and able to run
concurrently with other tests", must not modify the cluster in a way that could
interfere with other tests, and must clean up after themselves "including in
error conditions", while serial tests "are isolated from each other and only run
serially";
[`dev-guide/feature-zero-to-hero.md`](https://github.com/openshift/enhancements/blob/master/dev-guide/feature-zero-to-hero.md#writing-your-tests)
defines the labels, noting that a test without `[Serial]` is assumed safe to run
in parallel and that `[Disruptive]` tests "are inherently serial tests as well".
Apply those criteria before choosing a label here: an unlabelled test joins
`capio/parallel` and will run concurrently with other tests in that suite.

**Disruptive means temporary instability, not lasting damage.** A disruptive
test may cause cluster instability while it runs — nodes or control-plane
components restarting, API blips, operators briefly degraded — but it must leave
the cluster stable on completion: no in-flight restarts, no operators still
degraded, and no cluster state left unrepaired. That is why `capio/disruptive`
declares `ClusterStabilityDisruptive` [`openshift-tests-extension/cmd/main.go:AddSuite`],
telling the always-running monitoring tests to expect disruption during the run,
and why it is kept out of the parallel and serial suites rather than added to
them.

**Every test must carry its feature gate tag.** Each e2e test must have the
appropriate `[OCPFeatureGate:FeatureName]` tag in its `Describe` block name.
This tells `openshift-tests` to skip the test automatically on clusters where
the feature gate is not enabled. Without this tag, a test runs on every cluster
regardless of feature gate status, which will cause failures on clusters where
the feature is not active.

**Informing lifecycle is OTE-only.** By default every test is `blocking` — a
failure causes the suite exit code to be non-zero. `Label("Lifecycle:informing")`
is honored **only** when the test runs through the OTE binary (`run-suite`,
`run-test`); `make e2e` has no informing concept, so a failing informing test
still fails the run. Informing failures appear in the JSON output and Sippy
dashboards but do not gate merges or promotions; use it temporarily to gather
stability data before promoting a test to blocking. Tests must not remain
informing indefinitely.

**Cluster access is required for execution, not for listing.** `KUBECONFIG` is
read directly by `config.GetConfig()` — it must point to a reachable OCP
cluster, not just whatever `kubectl` has as `current-context`, because the
`BeforeAll` hook runs `e2e.InitCommonVariables()` which fetches the `cluster`
Infrastructure object
[`openshift-tests-extension/cmd/main.go:AddBeforeAll`].

## Side Effects

- The built binary discovers tests by launching the compiled Ginkgo suite
  in-process and mutates the cluster it is pointed at when running
  `run-suite`/`run-test`.
- `make build` produces `bin/cluster-capi-operator-tests-ext`, which the image
  build copies (gzipped) to `/usr/bin/cluster-capi-operator-tests-ext.gz`
  [`Dockerfile.rhel:cluster-capi-operator-tests-ext.gz`].
- No generated files are written into this directory; the module has no
  codegen step.

## Verification

The module builds as part of the root targets:

```bash
make bin/cluster-capi-operator-tests-ext    # go build -mod=vendor ./openshift-tests-extension/cmd/
make build                                  # includes the above
```

There are no unit tests inside this module — the specs it exposes are tested
through the e2e package (`make e2e`, which runs `./hack/test.sh "./e2e/..." 120m`).

## Running locally

`list tests` and `list suites` work without a cluster. `run-suite` and
`run-test` require a reachable OCP cluster because `InitCommonVariables()`
fetches the `cluster` Infrastructure object.

```bash
# Build the binary
make bin/cluster-capi-operator-tests-ext

# List all discovered tests (no cluster needed)
./bin/cluster-capi-operator-tests-ext list tests

# Run a specific suite against a cluster
./bin/cluster-capi-operator-tests-ext run-suite capio/serial

# Run a single test by exact name
./bin/cluster-capi-operator-tests-ext run-test "[sig-cluster-lifecycle]... test name"
```

## Examples

A serial test that lands in `capio/serial → openshift/conformance/serial`:

```go
// e2e/aws_machineset.go  (regular .go, not _test.go — visible to OTE)
var _ = Describe("[sig-cluster-lifecycle][OCPFeatureGate:ClusterAPIMachineManagementAWS] Cluster API AWS", func() {
    It("should scale a MachineSet", Label("Serial"), func() {
        // test body
    })
})
```

A parallel test (no label) that lands in `capio/parallel → openshift/conformance/parallel`:

```go
var _ = Describe("[sig-cluster-lifecycle][OCPFeatureGate:ClusterAPIMachineManagementAWS] Cluster API AWS", func() {
    It("should have a running cluster", func() {
        // test body
    })
})
```

Skip a test on External topology clusters (both OTE and `make e2e`):

```go
var _ = Describe("My test", Label("skip-topology:External"), func() {
    BeforeAll(func() {
        if infra.Status.ControlPlaneTopology == configv1.ExternalTopologyMode {
            Skip("Not supported on External topology clusters.")
        }
    })
    // ...
})
```

Mark a test as informing while gathering stability data:

```go
It("should be stable but not yet required", Label("Lifecycle:informing"), func() { ... })
```
