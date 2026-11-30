# Development Scripts (`hack`)

## Overview

Shell entry points for the repository's build, test, and release-sync
chores. Nearly every script here exists to be called from the root `Makefile` —
the Make targets own policy (timeouts, test directories, CI detection) and the
`hack/` scripts own the mechanics. The one hard rule the rest of the repository
depends on: **envtest-backed Go tests are only ever launched through
`hack/test.sh`**, because it sources the assets file Ginkgo suites require. (The
single exception is the `test-e2e-diagnostics` prereq of `make unit`, which runs
`go test` for cluster-free e2e unit tests and needs no envtest assets.)

Subdirectories:

- [clusters](./clusters/README.md) — per-platform scripts that create Cluster API `Cluster` and infrastructure-cluster objects on a live cluster
- [rebasebot-hook-scripts](./rebasebot-hook-scripts/README.md) — post-rebase hooks run by rebasebot inside forked provider repositories
- [tools](./tools/README.md) — dependency-only Go module pinning linter/reporter/Ginkgo/Kustomize versions

## Interface

| Script | Invoked by | Purpose |
| --- | --- | --- |
| `test.sh` | `make unit`, `make e2e` | Ginkgo runner with envtest assets and CI reporting [`hack/test.sh:REPO_ROOT`] |
| `vendor.sh` | `make vendor` | Tidy, sync, verify, and vendor the Go workspace [`hack/vendor.sh:go work use`] |
| `verify-diff.sh` | `verify-%` pattern rule (`make verify-<target>`) | Fail if a generation step dirtied the worktree [`hack/verify-diff.sh:UNTRACKED`] |
| `unit-tests.sh` | nothing (not referenced by the Makefile) | Legacy `go test` runner with its own envtest bootstrap [`hack/unit-tests.sh:setupEnvtest`] |
| `e2e-openstack.sh` | nothing (legacy CI entry point) | `exec make e2e` shim [`hack/e2e-openstack.sh:exec make e2e`] |

`hack/test.sh` accepted inputs:

- `$1` or `TEST_DIRS` — Ginkgo target directories; defaults to the Makefile's
  `TEST_DIRS` [`hack/test.sh:TEST_DIRS`]
- `$2` — Ginkgo `--timeout`; defaults to `5m` and is passed as `40m` for
  `make unit` and `120m` for `make e2e` [`hack/test.sh:TIMEOUT`]
- `.localtestenv` at the repo root — sourced and `export`ed when present, which
  is how `KUBEBUILDER_ASSETS` reaches the suites [`hack/test.sh:.localtestenv`]

`hack/test.sh` environment variables:

| Variable | Effect |
| --- | --- |
| `OPENSHIFT_CI` | `true` switches to CI limits and enables coverage/JUnit output [`hack/test.sh:OPENSHIFT_CI`] |
| `ARTIFACT_DIR` | Destination for coverage and JUnit artifacts; must be an existing directory [`hack/test.sh:ARTIFACT_DIR`] |
| `GINKGO` | Runner command; defaults to `go run -mod=vendor <repo>/vendor/github.com/onsi/ginkgo/v2/ginkgo` [`hack/test.sh:GINKGO`] |
| `GINKGO_ARGS` | Full Ginkgo argument override [`hack/test.sh:GINKGO_ARGS`] |
| `GINKGO_EXTRA_ARGS` | Additional arguments appended after the defaults (preferred extension point) [`hack/test.sh:GINKGO_EXTRA_ARGS`] |
| `SHARD_ARGS` | Sharding arguments, empty by default [`hack/test.sh:SHARD_ARGS`] |

## Invariants

- `hack/test.sh` always exits with the Ginkgo result, even when coverage
  reporting runs afterwards: `TEST_RESULT` is captured and re-`exit`ed
  [`hack/test.sh:exit ${TEST_RESULT}`].
- `.localtestenv` is only sourced when the file exists — running `make unit`
  without the `.localtestenv` prerequisite leaves `KUBEBUILDER_ASSETS` unset and
  envtest suites fail to start [`hack/test.sh:.localtestenv`].
- Ginkgo is executed from the **vendored** copy (`-mod=vendor`), so `vendor/`
  must be in sync before tests run [`hack/test.sh:GINKGO`].
- `HOME` is forced away from `/` because the kubebuilder cache breaks with a
  root-owned home; the default is `/tmp/kubebuilder-testing`
  [`hack/test.sh:HOME`].
- In CI, non-e2e suites are capped at `--procs=2` and `--compilers=2` (each
  Ginkgo process starts its own envtest control plane, and race-enabled links are
  memory-hungry); e2e suites use `--procs=4` [`hack/test.sh:PARALLEL_FLAG`,
  `hack/test.sh:COMPILERS_FLAG`].
- Coverage and JUnit reporting are CI-only and require both `OPENSHIFT_CI=true`
  and an existing `ARTIFACT_DIR`; e2e suites deliberately skip the JUnit flag
  because they emit their own report [`hack/test.sh:ARTIFACT_DIR`].
- `hack/vendor.sh` must keep its module list in sync with `go.work`: it iterates
  the literal list `. e2e manifests-gen hack/tools openshift-tests-extension`
  [`hack/vendor.sh:for module in`].
- `hack/vendor.sh` tidies twice — once before `go work sync` and once after,
  because sync can raise required versions [`hack/vendor.sh:pass 2`].
- `make unit` fronts two runners: `test-e2e-diagnostics` (plain `go test` on
  cluster-free e2e unit tests, no envtest assets) and `hack/test.sh` for
  everything else; new envtest suites must go through `hack/test.sh`
  [`hack/test.sh:localtestenv`].
- `hack/verify-diff.sh` treats *untracked* files as failure, so a generation
  target that creates a new file fails verification even if the diff is empty
  [`hack/verify-diff.sh:UNTRACKED`].
- `hack/unit-tests.sh` is not invoked by any Makefile target (`make unit` calls
  `hack/test.sh` instead) and runs `go test ./...` directly, bypassing the
  `.localtestenv` assets [`hack/unit-tests.sh:go_test`].

## Side Effects

- `hack/test.sh` mutates the calling shell environment (`export` of every
  `KEY=VALUE` in `.localtestenv`, plus `HOME`), and when run in CI writes
  `test-unit-coverage.out`, `test-unit-coverage.html`, and
  `junit_cluster_capi_operator.xml` into `ARTIFACT_DIR`
  [`hack/test.sh:go tool cover`].
- `hack/vendor.sh` rewrites `go.mod`/`go.sum` of every workspace module,
  regenerates `vendor/`, and runs `go list -mod=readonly -m all` to reproduce
  Prow's `go-verify-deps` side effects [`hack/vendor.sh:go list -mod=readonly -m all`].
- `hack/unit-tests.sh` downloads the setup-envtest script and envtest binaries
  into `/tmp/testbin`, writes `cover.out`, and builds `hack/tools/bin/go-junit-report`
  inside the source tree [`hack/unit-tests.sh:ENVTEST_ASSETS_DIR`].
- `hack/verify-diff.sh` runs read-only `git` queries and prints untracked files
  and the dirty diff [`hack/verify-diff.sh:git diff --exit-code`].
- `hack/e2e-openstack.sh` replaces its own process with `make e2e`
  [`hack/e2e-openstack.sh:exec make e2e`].

## Verification

The scripts are exercised through the root targets that call them:

```bash
make unit     # test-e2e-diagnostics + .localtestenv + ./hack/test.sh "$(TEST_DIRS)" 40m
make e2e      # ./hack/test.sh "./e2e/..." 120m with --tags=e2e
make verify   # generate + fmt + lint + verify-ocp-manifests; each verify-* runs ./hack/verify-diff.sh
make vendor   # ./hack/vendor.sh
```

There are no unit tests for the shell scripts themselves.
