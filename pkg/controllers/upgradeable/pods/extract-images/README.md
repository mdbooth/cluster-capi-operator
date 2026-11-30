# Upgradeable Payload Images Extractor

## Overview

Entrypoint of the `upgradeable-payload-images-extractor` assessment pod. It reads
the provider image references from the target release payload's Cluster API
ConfigMap and publishes them to a well-known ConfigMap so the second assessment
stage can mount those provider images and read their manifests.

The binary is built into the operator image (`bin/upgradeable-payload-images-extractor`)
and executed by the operator's own assessment pod with the release image mounted
read-only.

## Interface

- `Run(ctx, args) error`: pod entrypoint; delegates to `pods.Run` with the payload manifest path - [command.go:Run]
- `Step(ctx, c, current, target, path) error`: applies the payload's provider image data to the assessment ConfigMap - [command.go:Step]
- `manifestPath`: `0000_30_cluster-api-operator_05_provider-images-configmap.yaml` inside the mounted release image - [command.go:manifestPath]

## Invariants

- Only the payload ConfigMap's `Data` is copied; annotations and labels from the payload cannot influence assessment behaviour - [command.go:Step]
- An empty target version applies no data, which clears the previous assessment's images in place rather than leaving them behind - [command.go:Step]
- The ConfigMap is applied in place under a fixed name, never deleted and recreated, so both its data and its assessment labels are owned by one field manager - [command.go:Step]
- The payload manifest must be a `v1` `ConfigMap` with non-empty data; anything else is a terminal error - [command.go:readProviderImages]
- The mounted payload is immutable, so read and parse failures are terminal rather than retried - [command.go:readProviderImages]

## Side Effects

- Reads the release image manifest from the mounted image volume - [command.go:readProviderImages]
- Creates or updates the `upgradeable-payload-images` ConfigMap in `openshift-cluster-api-operator` through server-side apply with forced ownership - [command.go:Step]
- Resolves and sets the shared `ClusterOperator` owner reference - [command.go:Step]
- Writes the pod termination message on failure through `pods.Run` - [command.go:Run]

## Verification

- Run: `make unit TEST_DIRS="./pkg/controllers/upgradeable/pods/extract-images/..."`
- Run: `make build` to build the `bin/upgradeable-payload-images-extractor` binary
