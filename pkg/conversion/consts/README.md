# Conversion Metadata Constants

## Overview

Shared string constants describing the Machine API metadata keys that both conversion
directions must agree on. They identify the labels and annotations that Machine API
tooling uses to render `kubectl` columns (instance type, region, zone, instance state)
on a Machine API `Machine`.

The Cluster API to Machine API conversion writes these keys onto the converted Machine
API `Machine`; the Machine API to Cluster API conversion deliberately skips them so the
in-memory-only metadata is not persisted onto Cluster API objects.

## Interface

- `MAPIMachineMetadataLabelInstanceType` - `machine.openshift.io/instance-type` label [pkg/conversion/consts/consts.go:MAPIMachineMetadataLabelInstanceType]
- `MAPIMachineMetadataLabelRegion` - `machine.openshift.io/region` label [pkg/conversion/consts/consts.go:MAPIMachineMetadataLabelRegion]
- `MAPIMachineMetadataLabelZone` - `machine.openshift.io/zone` label [pkg/conversion/consts/consts.go:MAPIMachineMetadataLabelZone]
- `MAPIMachineMetadataAnnotationInstanceState` - `machine.openshift.io/instance-state` annotation [pkg/conversion/consts/consts.go:MAPIMachineMetadataAnnotationInstanceState]

## Invariants

- The constants are the single source of truth for the metadata keys of both directions:
  the Cluster API to Machine API conversion adds them as additional labels/annotations on
  the converted Machine [pkg/conversion/capi2mapi/aws.go:ToMachine], and the Machine API to
  Cluster API conversion subtracts the same keys so they never leak into Cluster API
  labels or annotations [pkg/conversion/mapi2capi/util.go:convertMAPILabelsToCAPI]
  [pkg/conversion/mapi2capi/util.go:convertMAPIAnnotationsToCAPI].
- Values are plain string literals with no `init` or generated lookup, so consumers may
  depend on them being compile-time constants [pkg/conversion/consts/consts.go:MAPIMachineMetadataLabelInstanceType].

## Side Effects

- None: the package only declares constant key strings; it performs no I/O, registration,
  or mutation [pkg/conversion/consts/consts.go:MAPIMachineMetadataAnnotationInstanceState].

## Verification

- Run: `make unit TEST_DIRS="./pkg/conversion/..."`
- This package has no test file of its own; it is exercised through the conversion
  suites that import it [pkg/conversion/capi2mapi/powervs.go:FromMachineAndPowerVSMachineAndPowerVSCluster]
  [pkg/conversion/mapi2capi/util.go:convertMAPILabelsToCAPI].
