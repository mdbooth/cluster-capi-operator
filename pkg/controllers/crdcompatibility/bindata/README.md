# CRD Compatibility Bindata

## Overview

Generated asset bundle for the CRD Compatibility Checker. The `assets/` directory
holds the webhook manifests that the compatibility checker installs as static
resources; this package compiles them into the binary and exposes them through a
small `Asset` reader so callers never touch the filesystem at runtime.

The payload files under `assets/` are generated assets. They are intentionally
not enumerated here: treat the directory as build output and regenerate it from
its source manifests rather than editing it by hand.

## Interface

- `Assets`: singleton `*assets` value, consumed as the `Assets` implementation passed to the static resource installer - [assets.go:Assets]
- `(*assets).Asset(name string) ([]byte, error)`: reads one embedded asset by path - [assets.go:Asset]
- `(*assets).ReadAssets() ([]fs.DirEntry, error)`: lists the embedded `assets` directory - [assets.go:ReadAssets]
- `f`: the `embed.FS` populated by the `//go:embed assets/*` directive - [assets.go:f]

## Invariants

- Asset content is compiled into the binary through `//go:embed assets/*`; there is no runtime disk read - [assets.go:f]
- `ReadAssets` returns bare directory entries, so consumers must join the `assets/` prefix themselves before calling `Asset` - [assets.go:ReadAssets]
- Read failures are wrapped with the asset name rather than returned raw - [assets.go:Asset]

## Side Effects

- Reads the read-only embedded filesystem only; no network, disk, or API calls - [assets.go:Asset]

## Verification

- Run: `make unit TEST_DIRS="./pkg/controllers/crdcompatibility/..."`
- This directory has plain Go tests and no Ginkgo suite, so the recursive
  `crdcompatibility` target is the one that exercises it.
