# Conversion Library (Machine API <-> Cluster API)

## Overview

Shared conversion library that translates between Machine API and Cluster API machine
objects. Both directions are pure, in-memory transformers: the caller fetches the source
objects and passes them in, and the library returns the converted objects plus accumulated
warnings and field-level errors. No client, cache, or network access happens inside the
library.

The two conversion directions are intentionally asymmetric:

- Machine API to Cluster API splits one Machine API `Machine` into a core Cluster API
  `Machine` plus a separate infrastructure machine object, and uses
  `Infrastructure.status.infrastructureName` as the Cluster API cluster name.
- Cluster API to Machine API folds the core Cluster API `Machine` and its infrastructure
  machine back into a single Machine API `Machine` whose provider details live in
  `spec.providerSpec.value` as a `runtime.RawExtension`.

Supported platforms in both directions: AWS, OpenStack, and IBM PowerVS. Each direction is
owned by one subpackage, `mapi2capi` and `capi2mapi` respectively, and both consume the
shared metadata key constants in `consts`.

These packages are used by the machine sync and machine set sync controllers under
`pkg/controllers/machinesync` and `pkg/controllers/machinesetsync`.

## Subdirectories & Boundaries

- capi2mapi: [./capi2mapi/README.md](./capi2mapi/README.md) - Cluster API `Machine`/`MachineSet` plus infrastructure machine and infrastructure cluster, converted into Machine API `Machine`/`MachineSet` with a marshalled `spec.providerSpec`.
- mapi2capi: [./mapi2capi/README.md](./mapi2capi/README.md) - Machine API `Machine`/`MachineSet` plus the OpenShift `Infrastructure`, converted into a Cluster API `Machine`/`MachineSet` and the matching infrastructure machine or machine template.
- consts: [./consts/README.md](./consts/README.md) - Machine API metadata label and annotation keys shared by both directions.
- util: [./util/README.md](./util/README.md) - Label classification helper for Cluster API managed (Node-propagated) labels.
- test (no contract by design): test-only helpers, not part of the conversion API surface - `test/fuzz` provides the shared round-trip fuzz harness and `test/matchers` provides Gomega matchers, both consumed only by the conversion test suites.

## Global Invariants

- Machines are placed in a fixed namespace in both directions: Machine API `Machine` objects
  always in `openshift-machine-api` [capi2mapi/machine.go:mapiNamespace] and Cluster API
  `Machine` objects plus the matching infrastructure machine or template in
  `openshift-cluster-api` [mapi2capi/machine.go:capiNamespace]
  [mapi2capi/aws.go:toAWSMachine]. `MachineSet` conversion is the exception: both directions
  copy the source namespace verbatim and leave the caller to place the converted MachineSet
  [capi2mapi/machineset.go:fromCAPIMachineSetToMAPIMachineSet]
  [mapi2capi/machineset.go:fromMAPIMachineSetToCAPIMachineSet].
- Ownership metadata is never fabricated by conversion. `ownerReferences` is left empty in
  both directions and the respective sync controller fills it in
  [capi2mapi/machine.go:fromCAPIMachineToMAPIMachine]
  [mapi2capi/machine.go:fromMAPIMachineToCAPIMachine].
- Provider details only travel inside the provider-specific objects: on the Cluster API to
  Machine API path through the marshalled provider config
  [capi2mapi/common.go:RawExtensionFromInterface], and on the Machine API to Cluster API
  path through the decoded Machine API provider config
  [mapi2capi/aws.go:AWSProviderSpecFromRawExtension].
- Errors never short-circuit silently: both directions return `field.ErrorList` aggregates
  alongside a partially built object so every unsupported field is reported at once
  [capi2mapi/machine.go:fromCAPIMachineToMAPIMachine]
  [mapi2capi/aws.go:toMachineAndInfrastructureMachine].
- Unsupported inputs are rejected rather than approximated: taints
  [mapi2capi/util.go:handleUnsupportedMachineFields], `spec.version` and node drain/volume
  detach timeouts [capi2mapi/machine.go:fromCAPIMachineToMAPIMachine], and unsupported
  provider fields such as OpenStack flavour-by-ID
  [capi2mapi/openstack.go:toProviderSpec] or PowerVS load balancers
  [mapi2capi/powervs.go:toPowerVSMachine].
- Cluster API metadata keys are hidden from the Machine API side and vice versa, so a
  round-trip does not accumulate foreign labels: `cluster.x-k8s.io/` keys are dropped when
  converting to Machine API [capi2mapi/common.go:convertCAPILabelsToMAPILabels], and
  `machine.openshift.io/instance-*` metadata is dropped when converting to Cluster API
  [mapi2capi/util.go:convertMAPILabelsToCAPI].
- Lifecycle hooks are stored as annotations on the Cluster API side and as a dedicated spec
  field on the Machine API side, converted in both directions
  [capi2mapi/machine.go:convertCAPILifecycleHookAnnotationsToMAPILifecycleHooksAndAnnotations]
  [mapi2capi/util.go:setCAPILifecycleHookAnnotations].

## Global Side Effects

- The only serialization boundary is `runtime.RawExtension`: JSON marshalling of the Machine
  API provider config/status [capi2mapi/common.go:RawExtensionFromInterface], and
  YAML/JSON unmarshalling of the same bytes
  [mapi2capi/aws.go:AWSProviderSpecFromRawExtension].
- No Kubernetes API calls, no disk or network I/O, and no logging inside the library; the
  Machine API to Cluster API MachineSet path can however panic on an unexpected converted
  infrastructure object type [mapi2capi/aws.go:ToMachineSetAndMachineTemplate]
  [mapi2capi/errors.go:errUnexpectedObjectTypeForMachine].

## Verification

- Run: `make unit TEST_DIRS="./pkg/conversion/..."`
- Both conversion suites are Ginkgo suites that need no API server or envtest assets: `init`
  only seeds a shared `runtime.Scheme` ahead of test-tree compilation so the fuzzers can use
  it, registering the Cluster API core, AWS, and OpenStack schemes on the Cluster API to
  Machine API side [capi2mapi/suite_test.go:init] and only the Machine API scheme on the
  Machine API to Cluster API side [mapi2capi/suite_test.go:init].
- Run the suites through `make unit` rather than `go test`, so that `hack/test.sh` supplies the
  repository's Ginkgo arguments and race detector. The `consts` package carries no test file
  of its own and is covered indirectly through the conversion suites.
