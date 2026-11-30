# pkg

## Overview

`pkg` is the library half of the module: everything the binaries under
[`../cmd/README.md`](../cmd/README.md) execute is implemented here. No directory
under `pkg` is a `main` package, so this subtree is only reachable through the
`cmd/` entry points or through the test suites.

The packages fall into four layers:

- **Controller implementations** — [`./controllers/README.md`](./controllers/README.md)
  holds every reconciler plus the shared constants package consumed by all of
  them.
- **Domain libraries** — [`./conversion/README.md`](./conversion/README.md)
  translates machine objects between Machine API and Cluster API,
  [`./revisiongenerator/README.md`](./revisiongenerator/README.md) renders
  provider manifests into installer revisions, and
  [`./providerimages/README.md`](./providerimages/README.md) maps provider image
  references to the manifests mounted from those images.
- **Cluster-surface adapters** — [`./operatorstatus/README.md`](./operatorstatus/README.md)
  publishes controller health as `cluster-api` `ClusterOperator` sub-conditions,
  [`./webhook/README.md`](./webhook/README.md) validates Cluster API `Cluster`
  objects, and [`./crdchecker/README.md`](./crdchecker/README.md) performs the
  CRD compatibility check used by the compatibility-requirements operand.
- **Shared plumbing** — [`./commoncmdoptions/README.md`](./commoncmdoptions/README.md)
  builds the manager from CLI flags, [`./util/README.md`](./util/README.md)
  provides flat cross-package helpers, and
  [`./admissionpolicy/README.md`](./admissionpolicy/README.md) supplies
  ValidatingAdmissionPolicy fixtures for envtest suites. Test-only harnesses
  (`./test`, `./admissionpolicy/testutils`) are documented as boundaries only.

## Subdirectories & Boundaries

- controllers: [./controllers/README.md](./controllers/README.md) — reconcilers
  grouped by the binary that registers them, plus `common_consts.go`.
- conversion: [./conversion/README.md](./conversion/README.md) — pure
  Machine API ↔ Cluster API conversion library.
- admissionpolicy: [./admissionpolicy/README.md](./admissionpolicy/README.md) —
  test-only ValidatingAdmissionPolicy helpers. Its `testutils` subdirectory is
  test-only and has no separate contract.
- test: envtest harness consumed by controller suites (fixture builders,
  cleanup, condition and matcher helpers, warning handlers). It is test-only, so
  it has no contract file: `cleanup.go`, `conditions.go`, `crdbuilder.go`,
  `envtest.go`, `matchers.go`, `namespace_cleanup.go`, `object_builder.go`,
  `provider_fixtures.go`, `schema_builder.go`, `warninghandler.go`.
- commoncmdoptions: [./commoncmdoptions/README.md](./commoncmdoptions/README.md) —
  operator CLI/manager bootstrapping.
- crdchecker: [./crdchecker/README.md](./crdchecker/README.md) — CRD
  compatibility checking via `crdify`.
- operatorstatus: [./operatorstatus/README.md](./operatorstatus/README.md) —
  ClusterOperator sub-condition publishing and watch predicates.
- providerimages: [./providerimages/README.md](./providerimages/README.md) —
  provider manifest discovery from mounted provider images.
- revisiongenerator: [./revisiongenerator/README.md](./revisiongenerator/README.md) —
  content-addressed `InstallerRevision` rendering.
- util: [./util/README.md](./util/README.md) — flat shared helpers.
- webhook: [./webhook/README.md](./webhook/README.md) — Cluster API `Cluster`
  admission validation.

## Global Invariants

- Controllers that publish `cluster-api` `ClusterOperator` sub-conditions build
  their results through `operatorstatus.ControllerResultGenerator` rather than
  assembling conditions by hand; the shared imports are visible in
  [`controllers/secretsync/secret_sync_controller.go`](./controllers/secretsync/secret_sync_controller.go),
  [`controllers/corecluster/corecluster_controller.go`](./controllers/corecluster/corecluster_controller.go),
  [`controllers/infracluster/infracluster_controller.go`](./controllers/infracluster/infracluster_controller.go),
  [`controllers/installer/installer_controller.go`](./controllers/installer/installer_controller.go),
  [`controllers/revision/revision_controller.go`](./controllers/revision/revision_controller.go),
  and [`controllers/upgradeable/result.go`](./controllers/upgradeable/result.go).
  The Machine API ↔ Cluster API sync and migration controllers are not part of
  that set: they patch the `Synchronized` condition and `authoritativeAPI`
  status onto the Machine API objects they own instead
  [`controllers/synccommon/syncstatus.go:ApplySyncStatus`].
- Manager names are the single source of leader-election identity:
  `InitOperatorConfig` sets `ResourceName = managerName + "-leader"`
  [`commoncmdoptions/commonoptions.go:InitOperatorConfig`]. Two binaries sharing
  a manager name would contend for the same lease.
- Provider image references are resolved to mount subdirectories through
  `providerimages` only; no controller computes mount paths itself
  [`providerimages/providerimages.go:ScanProviderImages`].
- `conversion` performs no client, cache, or network access: callers fetch the
  source objects and pass them in
  [`conversion/capi2mapi/interface.go:MachineAndInfrastructureMachine`].

## Side Effects

- Creates and patches cluster-scoped `ClusterOperator`/`CompatibilityRequirement`
  status and, in controllers, provider-namespace objects; all writes stay behind
  the package boundaries above.
- Reads provider manifests from the filesystem paths passed in by the binaries
  [`providerimages/providerimages.go:ScanProviderImages`]; nothing under `pkg`
  writes outside namespaces it owns or patches.
- `revisiongenerator` computes content hashes over rendered manifest sets and
  names revisions from them, so identical input yields the same revision name
  [`revisiongenerator/revision.go:NewRenderedRevision`].

## Verification

- Run: `make unit TEST_DIRS="./pkg/..."`
- Full gate: `make test`
