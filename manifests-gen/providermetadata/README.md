# Provider Metadata (`manifests-gen/providermetadata`)

## Overview

Defines the on-disk provider profile metadata contract shared by the generator
and the operator. `manifests-gen` writes one `metadata.yaml` per generated
profile; the operator reads the same file back out of each provider image to
decide which profiles apply to the current cluster and in which order they are
installed. Keeping the type in a package with no generator dependencies is what
lets both sides import it.

## Interface

- `ProviderMetadata` — struct serialized to `metadata.yaml`
  [`manifests-gen/providermetadata/metadata.go:ProviderMetadata`]
  - `Name string` (JSON `name`) — provider name, e.g. `cluster-capi-operator`
  - `Attributes map[string]string` (JSON `attributes,omitempty`) — free-form key/value attributes
  - `OCPPlatform configv1.PlatformType` (JSON `ocpPlatform,omitempty`) — platform this profile targets; empty means all platforms
  - `SelfImageRef string` (JSON `selfImageRef,omitempty`) — image reference substituted with the provider release image at install time
  - `InstallOrder int` (JSON `installOrder,omitempty`) — lower values install first
- `MatchesPlatform(clusterPlatform configv1.PlatformType) bool` — platform predicate [`manifests-gen/providermetadata/metadata.go:MatchesPlatform`]. It has **no production caller**: the operator's only profile selector compares `OCPPlatform` inline instead, and additionally requires the platform to be feature-gated on (`util.IsCAPIEnabledForPlatform`) [`pkg/controllers/revision/revision_controller.go:buildComponentList`].
- `AttributeKeyType = "type"` and `AttributeKeyVersion = "version"` — well-known `Attributes` keys [`manifests-gen/providermetadata/metadata.go:AttributeKeyType`]

Consumers:

- `manifests-gen` populates the struct from CLI flags and writes it via
  `sigs.k8s.io/yaml` [`manifests-gen/generate.go:writeMetadata`]
- `pkg/providerimages` re-exports the type (`type ProviderMetadata = providermetadata.ProviderMetadata`)
  and the two attribute-key constants, then parses `metadata.yaml` from provider
  images [`pkg/providerimages/providerimages.go:ProviderMetadata`]

## Invariants

- `OCPPlatform == ""` matches **every** cluster platform: `MatchesPlatform`
  returns true when the field is empty and otherwise requires exact equality
  with the cluster platform [`manifests-gen/providermetadata/metadata.go:MatchesPlatform`].
  The install-time selection is stricter than that predicate: a profile with no
  `ocpPlatform` is always selected, while a platform-specific profile is
  selected only when `OCPPlatform` equals `Infrastructure.status.platformStatus.type`
  *and* the platform is enabled for Cluster API in the current feature gates
  [`pkg/controllers/revision/revision_controller.go:buildComponentList`].
- Struct fields must stay JSON-tagged and JSON-tag-compatible: the file on disk
  is marshalled by `sigs.k8s.io/yaml`, which round-trips through the JSON tags,
  so a tag rename is a breaking change to `metadata.yaml`
  [`manifests-gen/generate.go:writeMetadata`].
- `Name` is always emitted (no `omitempty`); `Attributes`, `OCPPlatform`,
  `SelfImageRef`, and `InstallOrder` are omitted when zero/empty
  [`manifests-gen/providermetadata/metadata.go:ProviderMetadata`].
- `AttributeKeyType` and `AttributeKeyVersion` are the single source of truth for
  the attribute key spelling; `pkg/providerimages` aliases them rather than
  redefining the strings [`pkg/providerimages/providerimages.go:AttributeKeyVersion`].
- This package must not import `manifests-gen` (package `main`) or any generator
  dependency — it is imported by the operator's module
  [`manifests-gen/providermetadata/metadata.go:package providermetadata`].

## Side Effects

None. The package is pure data and one unused predicate: no I/O, no network, no
mutation of shared state. All file access happens in the callers
[`manifests-gen/generate.go:writeMetadata`, `pkg/providerimages/providerimages.go:loadProfile`].

## Verification

The package has no test files of its own; its serialization is exercised by the
`manifests-gen` tests, which run as part of the `manifests-gen` module:

```bash
make unit TEST_DIRS="./manifests-gen/..."
```
