# Provider Images

## Overview

Discovers Cluster API provider manifests that ship inside provider container images, and
maps image references to their on-disk mount locations. Each provider image exposes a
`capi-operator-manifests/<profile>/` directory containing `metadata.yaml` and
`manifests.yaml`; this package turns that directory layout into typed
`ProviderImageManifests` values that `pkg/revisiongenerator` renders into installer
revisions.

The package also answers "which images does the operator care about?" from three sources:
the current-release `capi-installer-images` ConfigMap, `ClusterAPIInstallerRevision`
components, and the running pod's image volumes.

## Interface

- `ProviderImageManifests` — one profile of one provider image: embedded `ProviderMetadata`, `ImageRef`, `Profile`, `ManifestsPath` [providerimages.go:ProviderImageManifests]
- `(*ProviderImageManifests).Manifests() iter.Seq2[string, error]` — lazy iterator over the YAML documents in `ManifestsPath` [manifestreader.go:ProviderImageManifests.Manifests]
- `Profile` — discovered profile before it is bound to an image reference: `Profile`, `Metadata`, `ManifestsPath` [providerimages.go:Profile]
- `ProviderMetadata` — alias of `providermetadata.ProviderMetadata` [providerimages.go:ProviderMetadata]
- `ScanProviderImages(logger, providerImageDir string, imageRefMap map[string]string) ([]ProviderImageManifests, error)` [providerimages.go:ScanProviderImages]
- `DiscoverProfiles(dir string) ([]Profile, error)` [providerimages.go:DiscoverProfiles]
- `BuildImageRefMapFromRefs(imageRefs sets.Set[string]) map[string]string` and `BuildImageRefMap(podSpec corev1.PodSpec, containerName string) (map[string]string, error)` [providerimages.go:BuildImageRefMapFromRefs], [providerimages.go:BuildImageRefMap]
- `VolumeNameForImageRef(imageRef string) string` — deterministic, DNS-label-safe volume name [providerimages.go:VolumeNameForImageRef]
- `ImageRefsFromConfigMap(cm *corev1.ConfigMap) (sets.Set[string], error)` and `ConfigMapName` (`capi-installer-images`) [configmap.go:ImageRefsFromConfigMap], [configmap.go:ConfigMapName]
- `ImageRefsFromRevisions(revisions []operatorv1.ClusterAPIInstallerRevision) sets.Set[string]` [revision_images.go:ImageRefsFromRevisions]
- Constants `ProviderImageMountBase` (`/var/lib/provider-images`), `AttributeKeyType`, `AttributeKeyVersion` [providerimages.go:ProviderImageMountBase], [providerimages.go:AttributeKeyType]
- `ErrNoCapiManifests` — sentinel meaning "this image ships no Cluster API manifests" [providerimages.go:ErrNoCapiManifests]

## Invariants

- The recognised on-disk layout is `<dir>/capi-operator-manifests/<profile>/metadata.yaml`
  plus `manifests.yaml` [providerimages.go:discoverProfiles].
- A profile directory must contain *both* files. Having only one is an error
  (`errMissingMetadata` / `errMissingManifests`) and aborts the whole directory scan; having
  neither is treated as "not a profile" and skipped [providerimages.go:loadProfile].
- `ErrNoCapiManifests` is not fatal to a scan: it is returned both when the
  `capi-operator-manifests` directory is missing (providers not built for the current
  architecture ship a placeholder image) and when that directory exists but yields no complete
  profile directory (`if len(profiles) == 0`) [providerimages.go:discoverProfiles],
  [providerimages.go:ErrNoCapiManifests].
- `ScanProviderImages` iterates the expected subdirectory names in sorted order, skips
  subdirectories that are missing or not directories (logging at info level) and skips images
  returning `ErrNoCapiManifests`; any other discovery error fails the scan
  [providerimages.go:ScanProviderImages].
- Subdirectory names are derived from `filepath.Base(volumeMount.MountPath)`, matched to the
  volume whose `v.Image.Reference` is set; a pod spec without the named container is an error
  (`errContainerNotFound`) [providerimages.go:BuildImageRefMap].
- `VolumeNameForImageRef` is a pure function: it lowercases the last path element of the image
  name, replaces every non `[a-z0-9-]` rune with `-`, appends the first 8 hex characters of the
  SHA-256 of the full image reference, and prefixes `img-` if the result does not start with a
  lowercase letter or digit [providerimages.go:VolumeNameForImageRef].
- `ImageRefsFromRevisions` only considers components whose `Source.Type` is
  `operatorv1.InstallerComponentTypeImage` [revision_images.go:ImageRefsFromRevisions].
- `ImageRefsFromConfigMap` discards ConfigMap keys and returns the set of values; a `nil`
  ConfigMap is an error (`errConfigMapNil`) [configmap.go:ImageRefsFromConfigMap].
- `Manifests()` strips the leading `---\n` that `utilyaml.YAMLReader` leaves on the first
  document, so callers receive bare document bodies [manifestreader.go:ProviderImageManifests.Manifests].

## Side Effects

- Directory and file probing on the local filesystem: `os.Stat`, `os.ReadDir`, `os.ReadFile`
  [providerimages.go:ScanProviderImages], [providerimages.go:loadProfile].
- `Manifests()` opens `ManifestsPath` at iteration start and closes it when iteration ends
  [manifestreader.go:ProviderImageManifests.Manifests].
- Emits informational `logr` messages when skipping provider directories
  [providerimages.go:ScanProviderImages].
- No cluster writes; no in-memory caching between calls.

## Verification

```sh
make unit TEST_DIRS="./pkg/providerimages/..."
```
