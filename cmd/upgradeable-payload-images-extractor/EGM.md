# Upgradeable Payload Images Extractor (`upgradeable-payload-images-extractor`)

## Overview

`upgradeable-payload-images-extractor` is a short-lived assessment pod
entrypoint, not a controller manager. It is started with the current and target
release versions as positional arguments, reads the provider image ConfigMap
manifest from the mounted target release payload, and applies only that image
data to the assessment ConfigMap in place. The work is implemented by
`pkg/controllers/upgradeable/pods/extract-images` through the shared
`pkg/controllers/upgradeable/pods` runtime.

## Interface

### Entry point

| Symbol | Purpose | Source |
| --- | --- | --- |
| `main` | Delegates to `extractimages.Run` with `ctrl.SetupSignalHandler()` and `os.Args[1:]` | [main.go:main] |
| `extractimages.Run` | Wires the extraction step into the shared pod runtime under the name `upgradeable-payload-images-extractor` | [pkg/controllers/upgradeable/pods/extract-images/command.go:Run] |
| `extractimages.Step` | Applies the payload's provider image data to the assessment ConfigMap | [pkg/controllers/upgradeable/pods/extract-images/command.go:Step] |
| `extractimages.readProviderImages` | Reads and strictly parses the payload manifest | [pkg/controllers/upgradeable/pods/extract-images/command.go:readProviderImages] |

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
- The payload manifest path is fixed to
  `/release-image/release-manifests/0000_30_cluster-api-operator_05_provider-images-configmap.yaml`
  [pkg/controllers/upgradeable/pods/extract-images/command.go:manifestPath].
- A missing, unparsable, or non-`v1`-ConfigMap manifest is terminal
  (`pods.Terminal`), because the mounted payload is immutable and a retry cannot
  repair it [pkg/controllers/upgradeable/pods/extract-images/command.go:readProviderImages].
- The manifest must be a `v1` `ConfigMap` with non-empty data, otherwise
  `errInvalidManifest` is returned
  [pkg/controllers/upgradeable/pods/extract-images/command.go:readProviderImages].
- Only `ConfigMap.Data` is copied: payload metadata such as annotations never
  reaches the assessment ConfigMap
  [pkg/controllers/upgradeable/pods/extract-images/command.go:Step].
- The assessment labels (`capi-operator.openshift.io/upgradeable-current-version`,
  `capi-operator.openshift.io/upgradeable-target-version`,
  `capi-operator.openshift.io/upgradeable-managed`), which the controller
  matches before it consumes the ConfigMap, are written onto it as well
  [pkg/controllers/upgradeable/pods/extract-images/command.go:Step]
  [pkg/controllers/upgradeable/pods/common.go:AssessmentLabels].
- With an empty target, no data is applied, which removes the previous
  assessment's images in place [pkg/controllers/upgradeable/pods/extract-images/command.go:Step].
- The ConfigMap is applied in place with server side apply under the
  `UpgradeableExtractor` field manager with forced ownership, so its data and
  its assessment labels are owned and repaired by this manager; it is never
  recreated [pkg/controllers/upgradeable/pods/extract-images/command.go:Step].
- Every non-help failure is written to the kubelet termination message path
  [pkg/controllers/upgradeable/pods/common.go:Run].

## Side Effects

- Reads the release payload manifest file from the mounted release image
  [pkg/controllers/upgradeable/pods/extract-images/command.go:readProviderImages].
- Creates or patches the `upgradeable-payload-images` ConfigMap in the
  `openshift-cluster-api-operator` namespace
  [pkg/controllers/upgradeable/pods/extract-images/command.go:Step]
  [pkg/controllers/upgradeable/pods/common.go:Namespace]
  [pkg/controllers/upgradeable/pods/common.go:ImagesConfigMapName].
- Reads the `ClusterOperator` to set the ConfigMap owner reference
  [pkg/controllers/upgradeable/pods/extract-images/command.go:Step].
- Writes the kubelet termination message file on failure and emits JSON logs to
  stderr [pkg/controllers/upgradeable/pods/common.go:Run].

## Verification

- Run: `make build` (Makefile `bin/upgradeable-payload-images-extractor` target builds `./cmd/upgradeable-payload-images-extractor` of the module)
