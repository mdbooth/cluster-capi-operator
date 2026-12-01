# Upgradeable Compatibility Requirements (`upgradeable-compatibility-requirements`)

## Overview

`upgradeable-compatibility-requirements` is a short-lived assessment pod
entrypoint, not a controller manager. It is started with the current and target
release versions as positional arguments, discovers the CRDs shipped in the
provider image manifests, and converges the `CompatibilityRequirement` objects
that describe which CRDs the target payload provides. The work is implemented by
`pkg/controllers/upgradeable/pods/create-requirements` through the shared
`pkg/controllers/upgradeable/pods` runtime.

## Interface

### Entry point

| Symbol | Purpose | Source |
| --- | --- | --- |
| `main` | Delegates to `createrequirements.Run` with `ctrl.SetupSignalHandler()` and `os.Args[1:]` | [main.go:main] |
| `createrequirements.Run` | Wires the assessment step into the shared pod runtime under the name `upgradeable-compatibility-requirements` | [pkg/controllers/upgradeable/pods/create-requirements/command.go:Run] |
| `createrequirements.Step` | Converges the requirement set for one current/target pair | [pkg/controllers/upgradeable/pods/create-requirements/command.go:Step] |

### Arguments

| Argument | Meaning | Source |
| --- | --- | --- |
| `currentVersion` | Release version being upgraded from | [pkg/controllers/upgradeable/pods/common.go:Run] |
| `targetVersion` | Release version being upgraded to | [pkg/controllers/upgradeable/pods/common.go:Run] |

Exactly two positional arguments are required; `--help` prints the usage line and
is treated as success by `main` [main.go:main]
[pkg/controllers/upgradeable/pods/common.go:Run].

## Invariants

- The entrypoint exits 0 for `flag.ErrHelp` and 1 for every other failure, after
  writing the error to stderr [main.go:main].
- `Run` requires exactly two positional arguments and fails with
  `errInvalidArguments` otherwise
  [pkg/controllers/upgradeable/pods/common.go:Run].
- Transient API failures are retried by `pods.Loop` with exponential backoff;
  errors wrapped with `pods.Terminal` are returned immediately so the pod exits
  and the failure surfaces in pod status
  [pkg/controllers/upgradeable/pods/common.go:Loop].
- Every non-help failure is written to the kubelet termination message path
  [pkg/controllers/upgradeable/pods/common.go:Run].
- All requirements are built before anything is published, so malformed YAML in
  a later profile cannot leave a partially created requirement set
  [pkg/controllers/upgradeable/pods/create-requirements/command.go:Step].
- The target payload is the complete requirement set: requirements whose CRD is
  no longer present are deleted [pkg/controllers/upgradeable/pods/create-requirements/command.go:Step].
  Convergence only lists requirements carrying `pods.ManagedLabel`
  (`capi-operator.openshift.io/upgradeable-managed`), so a requirement without
  that label is never considered stale and is never deleted
  [pkg/controllers/upgradeable/pods/create-requirements/command.go:deleteUnexpected].
- Stale requirements are deleted asynchronously, and the step then polls once
  per second until no requirement it is about to apply is still terminating. A
  deletion that never completes is terminal (`pods.Terminal`), so the pod can
  block until its active deadline instead of reporting a verdict
  [pkg/controllers/upgradeable/pods/create-requirements/command.go:waitForExpected].
- An empty target converges the requirement set to empty and creates no owner
  reference [pkg/controllers/upgradeable/pods/create-requirements/command.go:Step].
- Requirements are observation-only: `BuildRequirement` sets
  `CustomResourceDefinitionSchemaValidation.Action` to `Warn`, so a CRD schema
  change is never blocked, and `RequiredVersions.DefaultSelection` to
  `AllServed`, so every served version is preflighted
  [pkg/controllers/upgradeable/pods/create-requirements/command.go:BuildRequirement].
- A CRD annotated with `revisiongenerator.AdoptExistingAnnotation` set to
  `always` has that annotation copied onto its requirement; CRDs without it
  produce a requirement with no annotations
  [pkg/controllers/upgradeable/pods/create-requirements/command.go:adoptionAnnotations].
- Requirements are named with the `capi-operator-upgradeable-` prefix; when the
  prefixed name would exceed `validation.DNS1123SubdomainMaxLength`, the
  requirement is named with the prefix plus the SHA-256 of the CRD name instead
  of being truncated [pkg/controllers/upgradeable/pods/create-requirements/command.go:RequirementName].
- Requirement sets are applied with server side apply under the
  `UpgradeableCompatibilityRequirements` field manager with forced ownership, so
  replays after an ambiguous failure and external edits are repaired
  [pkg/controllers/upgradeable/pods/create-requirements/command.go:Step].

## Side Effects

- Reads provider manifest files from `providerimages.ProviderImageMountBase`
  (`/var/lib/provider-images`)
  [pkg/controllers/upgradeable/pods/create-requirements/command.go:Run]
  [pkg/providerimages/providerimages.go:ProviderImageMountBase].
- Creates, patches, and deletes `CompatibilityRequirement` objects in the
  cluster [pkg/controllers/upgradeable/pods/create-requirements/command.go:Step].
- Reads the `ClusterOperator` to set the requirement owner reference
  [pkg/controllers/upgradeable/pods/create-requirements/command.go:Step].
- Writes the kubelet termination message file on failure and emits JSON logs to
  stderr [pkg/controllers/upgradeable/pods/common.go:Run].

## Verification

- Run: `make build` (Makefile `bin/upgradeable-compatibility-requirements` target builds `./cmd/upgradeable-compatibility-requirements` of the module)
