# Tool Dependencies (`hack/tools`)

## Overview

A dependency-only Go module that pins the versions of the build/verification
tools this repository relies on — linter, JUnit reporter, and Ginkgo — without
adding them to the operator's own module graph. It also pins the Kustomize CLI,
although no script or Makefile target in this repository invokes a `kustomize`
binary: `manifests-gen` consumes the kustomize API packages from its own module
[`manifests-gen/generate.go:generateKustomizeResources`,
`manifests-gen/go.mod:require`]. Nothing here is compiled into an operator
binary: the module exists so `go mod tidy`, `go work vendor`, and
`go build -tags=tools <tool package>` resolve deterministic tool versions.

## Interface

- `package tools` — deliberately contains no exported symbols; it imports the
  tools for their side effect on `go.mod` [`hack/tools/tools.go:package tools`]
- Blank imports, each pinning one tool:
  - `github.com/golangci/golangci-lint/v2/cmd/golangci-lint` — used by `make lint` / `make fmt` [`hack/tools/tools.go:golangci-lint`]
  - `github.com/jstemmer/go-junit-report` — builds `bin/go-junit-report` in `hack/unit-tests.sh` [`hack/tools/tools.go:go-junit-report`]
  - `github.com/onsi/ginkgo/v2` — Ginkgo runner used by `hack/test.sh` [`hack/tools/tools.go:ginkgo`]
  - `sigs.k8s.io/kustomize/kustomize/v5` — Kustomize CLI, pinned only; no repo
    script or Makefile target invokes it [`hack/tools/tools.go:kustomize`]
- Module path `github.com/openshift/cluster-capi-operator/hack/tools`, listed in
  the `go.work` `use` block and in the module list of `hack/vendor.sh`
  [`hack/tools/go.mod:module`]

## Invariants

- Every file in this package must carry the `tools` build tag; `tools.go` is
  excluded from normal builds via `//go:build tools` so the blank imports never
  reach a shipped binary [`hack/tools/tools.go:build tools`].
- A tool's version is changed by editing `go.mod` here (and re-running
  `make vendor`), not by installing it ad hoc — the workspace vendor directory
  is regenerated from this module [`hack/vendor.sh:go work vendor`].
- Adding a module to the workspace requires adding it to the module list in
  `hack/vendor.sh`, which currently covers `.`, `e2e`, `manifests-gen`,
  `hack/tools`, `openshift-tests-extension` [`hack/vendor.sh:for module in`].
- Consumers must request the tag, e.g.
  `go build -tags=tools -mod=readonly -o bin/go-junit-report github.com/jstemmer/go-junit-report`
  [`hack/unit-tests.sh:go build -tags=tools`].

## Side Effects

- No runtime side effects: the package is import-only and never executed.
- Building or vendoring this module downloads/populates tool sources into the
  workspace `vendor/` tree via `go work vendor`
  [`hack/vendor.sh:go work vendor`].
- `hack/unit-tests.sh` writes the built reporter binary to `hack/tools/bin/`
  inside the source tree [`hack/unit-tests.sh:bin/go-junit-report`].

## Verification

The module has no test files; it is verified by building a pinned tool by
package path. A `./...` build does **not** work — the `golangci-lint` and
`kustomize` pins are commands, not importable packages
[`hack/tools/tools.go:import`]:

```bash
cd hack/tools && go build -tags=tools -mod=readonly -o bin/go-junit-report github.com/jstemmer/go-junit-report
```

End-to-end coverage comes from the root targets that consume the pinned tools
(`make lint`, `make unit`, `make ocp-manifests`).
