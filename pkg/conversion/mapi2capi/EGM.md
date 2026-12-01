# Machine API to Cluster API Conversion

## Overview

Library that converts a Machine API `Machine` (or `MachineSet`) plus the OpenShift
`Infrastructure` object into the Cluster API pair: a core Cluster API `Machine` /
`MachineSet` and the matching infrastructure machine object (`AWSMachine`,
`OpenStackMachine`, `IBMPowerVSMachine`) or its template.

The Machine API `spec.providerSpec.value` is the source of truth for provider details: it
is unmarshalled into the Machine API provider config and then mapped field by field onto
the corresponding Cluster API infrastructure kind. Fields that Cluster API keeps on the
core Machine instead of the infrastructure object (failure domain, bootstrap data secret
name, cluster name) are lifted from the provider config and the `Infrastructure` object.
Results are consumed by the machine sync and machine set sync controllers.

## Interface

- `Machine` - interface for a wrapped Machine API Machine; `ToMachineAndInfrastructureMachine() (*clusterv1.Machine, client.Object, []string, error)` [pkg/conversion/mapi2capi/interface.go:Machine]
- `MachineSet` - interface for a wrapped Machine API MachineSet; `ToMachineSetAndMachineTemplate() (*clusterv1.MachineSet, client.Object, []string, error)` [pkg/conversion/mapi2capi/interface.go:MachineSet]
- `FromAWSMachineAndInfra(m *mapiv1beta1.Machine, i *configv1.Infrastructure) Machine` [pkg/conversion/mapi2capi/aws.go:FromAWSMachineAndInfra]
- `FromAWSMachineSetAndInfra(m *mapiv1beta1.MachineSet, i *configv1.Infrastructure) MachineSet` [pkg/conversion/mapi2capi/aws.go:FromAWSMachineSetAndInfra]
- `DefaultCredentialsSecretName` - `aws-cloud-credentials` [pkg/conversion/mapi2capi/aws.go:DefaultCredentialsSecretName]
- `AWSProviderSpecFromRawExtension(rawExtension *runtime.RawExtension) (mapiv1beta1.AWSMachineProviderConfig, error)` [pkg/conversion/mapi2capi/aws.go:AWSProviderSpecFromRawExtension]
- `AWSProviderStatusFromRawExtension(rawExtension *runtime.RawExtension) (mapiv1beta1.AWSMachineProviderStatus, error)` [pkg/conversion/mapi2capi/aws.go:AWSProviderStatusFromRawExtension]
- `FromOpenStackMachineAndInfra(m *mapiv1beta1.Machine, i *configv1.Infrastructure) Machine` [pkg/conversion/mapi2capi/openstack.go:FromOpenStackMachineAndInfra]
- `FromOpenStackMachineSetAndInfra(m *mapiv1beta1.MachineSet, i *configv1.Infrastructure) MachineSet` [pkg/conversion/mapi2capi/openstack.go:FromOpenStackMachineSetAndInfra]
- `FromPowerVSMachineAndInfra(m *mapiv1beta1.Machine, i *configv1.Infrastructure) Machine` [pkg/conversion/mapi2capi/powervs.go:FromPowerVSMachineAndInfra]
- `FromPowerVSMachineSetAndInfra(m *mapiv1beta1.MachineSet, i *configv1.Infrastructure) MachineSet` [pkg/conversion/mapi2capi/powervs.go:FromPowerVSMachineSetAndInfra]
- `ProviderSpecFromRawExtension(platform configv1.PlatformType, rawExtension *runtime.RawExtension) (any, error)` - platform switch that currently supports only AWS and returns `errUnsupportedPlatform` otherwise [pkg/conversion/mapi2capi/util.go:ProviderSpecFromRawExtension]

Internal seams that callers should know about (not exported):

- `fromMAPIMachineToCAPIMachine` builds the core Cluster API `Machine`, including the
  infrastructure reference [pkg/conversion/mapi2capi/machine.go:fromMAPIMachineToCAPIMachine]
- `fromMAPIMachineSetToCAPIMachineSet` builds the core Cluster API `MachineSet`
  [pkg/conversion/mapi2capi/machineset.go:fromMAPIMachineSetToCAPIMachineSet]
- per-provider `toAWSMachine` / `toOpenStackMachine` / `toPowerVSMachine` build the
  infrastructure machine [pkg/conversion/mapi2capi/aws.go:toAWSMachine]

## Invariants

- Constructors are infallible wrappers storing pointers only; all errors surface from
  `ToMachineAndInfrastructureMachine` / `ToMachineSetAndMachineTemplate`
  [pkg/conversion/mapi2capi/aws.go:FromAWSMachineAndInfra] [pkg/conversion/mapi2capi/interface.go:Machine].
- Errors are accumulated in `field.ErrorList` and returned with a partially built result
  [pkg/conversion/mapi2capi/aws.go:toMachineAndInfrastructureMachine]
  [pkg/conversion/mapi2capi/openstack.go:toMachineAndInfrastructureMachine].
- Converted Cluster API Machines and their infrastructure machine or template always land in
  the `openshift-cluster-api` namespace [pkg/conversion/mapi2capi/machine.go:capiNamespace]
  [pkg/conversion/mapi2capi/aws.go:toAWSMachine]; the converted `MachineSet` is the exception
  and keeps the source Machine API namespace
  [pkg/conversion/mapi2capi/machineset.go:fromMAPIMachineSetToCAPIMachineSet].
- The core Machine conversion always adds the Cluster API Machine finalizer and leaves
  `ownerReferences` empty for the machine sync controller
  [pkg/conversion/mapi2capi/machine.go:fromMAPIMachineToCAPIMachine]; the MachineSet
  conversion sets neither finalizers nor owner references
  [pkg/conversion/mapi2capi/machineset.go:fromMAPIMachineSetToCAPIMachineSet].
- `spec.clusterName` and the `cluster.x-k8s.io/cluster-name` label are derived from
  `Infrastructure.status.infrastructureName`; a nil `Infrastructure` or an empty name is a
  field error [pkg/conversion/mapi2capi/aws.go:toMachineAndInfrastructureMachine]
  [pkg/conversion/mapi2capi/openstack.go:toMachineAndInfrastructureMachine]
  [pkg/conversion/mapi2capi/powervs.go:toMachineAndInfrastructureMachine].
- The infrastructure machine receives the same labels and annotations as the converted
  Machine, mirroring how the Cluster API MachineSet controller clones Machine metadata
  [pkg/conversion/mapi2capi/aws.go:toMachineAndInfrastructureMachine]
  [pkg/conversion/mapi2capi/openstack.go:toMachineAndInfrastructureMachine]
  [pkg/conversion/mapi2capi/powervs.go:toMachineAndInfrastructureMachine].
- `spec.providerSpec.value` is decoded with `sigs.k8s.io/yaml` (JSON-tag aware); a nil
  `RawExtension` yields the zero-value provider config and no error
  [pkg/conversion/mapi2capi/aws.go:AWSProviderSpecFromRawExtension]
  [pkg/conversion/mapi2capi/openstack.go:openstackProviderSpecFromRawExtension]
  [pkg/conversion/mapi2capi/powervs.go:powerVSProviderSpecFromRawExtension].
- AWS provider spec tags and dynamic-host-allocation tags are sorted by name right after
  decoding, because the Cluster API side stores them as a map with no stable order
  [pkg/conversion/mapi2capi/aws.go:AWSProviderSpecFromRawExtension].
- A non-empty Machine API `providerID` is split into a CAPA instance ID plus provider ID,
  and an unparseable provider ID is a field error
  [pkg/conversion/mapi2capi/aws.go:toMachineAndInfrastructureMachine]
  [pkg/conversion/mapi2capi/aws.go:instanceIDFromProviderID].
- Provider-config fields that belong on the core Machine are lifted out of the provider
  config: `placement.availabilityZone` becomes `spec.failureDomain` and `userDataSecret`
  becomes `spec.bootstrap.dataSecretName` [pkg/conversion/mapi2capi/aws.go:toMachineAndInfrastructureMachine]
  [pkg/conversion/mapi2capi/openstack.go:toMachineAndInfrastructureMachine]. PowerVS forces
  `spec.failureDomain` to empty because the platform has no failure domains
  [pkg/conversion/mapi2capi/powervs.go:toMachineAndInfrastructureMachine].
- `spec.deletion.nodeDeletionTimeoutSeconds` is hardcoded to the Cluster API default of
  10 seconds until Machine API models it [pkg/conversion/mapi2capi/machine.go:fromMAPIMachineToCAPIMachine].
- Node labels and annotations move from Machine API `spec.metadata` to the top-level
  Cluster API `metadata` maps [pkg/conversion/mapi2capi/machine.go:fromMAPIMachineToCAPIMachine]
  [pkg/conversion/mapi2capi/util.go:setMAPINodeLabelsToCAPINodeLabels]
  [pkg/conversion/mapi2capi/util.go:setMAPINodeAnnotationsToCAPINodeAnnotations].
- Machine API `spec.lifecycleHooks` are re-expressed as the Cluster API pre-drain /
  pre-terminate delete-hook annotations [pkg/conversion/mapi2capi/util.go:setCAPILifecycleHookAnnotations].
- The Machine API metadata keys (`machine.openshift.io/instance-type|region|zone` labels,
  `machine.openshift.io/instance-state` annotation) are dropped instead of copied onto
  Cluster API objects [pkg/conversion/mapi2capi/util.go:convertMAPILabelsToCAPI]
  [pkg/conversion/mapi2capi/util.go:convertMAPIAnnotationsToCAPI]; the Machine API
  `cluster-api-machine-type` / `-role` labels become `node-role.kubernetes.io/<role>`
  labels [pkg/conversion/mapi2capi/util.go:convertMAPILabelsToCAPI].
- Rejected Machine API inputs produce field errors instead of being silently dropped:
  taints [pkg/conversion/mapi2capi/util.go:handleUnsupportedMachineFields], and
  `spec.metadata.name` / `generateName` / `namespace` on both Machines and MachineSet
  templates [pkg/conversion/mapi2capi/util.go:handleUnsupportedMAPIObjectMetaFields].
- MachineSet `spec.deletePolicy` defaults to `Random` when unset
  [pkg/conversion/mapi2capi/machineset.go:fromMAPIMachineSetToCAPIMachineSet].
- MachineSet status always reports `upToDateReplicas: 0` and derives `status.selector` from
  the converted spec selector on a best-effort basis; v1beta1 conditions are emitted in
  sorted type order [pkg/conversion/mapi2capi/machineset.go:convertMAPIMachineSetToCAPIMachineSetStatus]
  [pkg/conversion/mapi2capi/machineset.go:convertMAPIMachineSetConditionsToCAPIMachineSetConditions]
  [pkg/conversion/mapi2capi/machineset.go:convertMAPIMachineSetConditionsToCAPIMachineSetV1Beta2StatusConditions].
- The deprecated v1beta1 status block is set to `nil` when every field it would carry is
  zero, so converted objects do not grow empty status scaffolding
  [pkg/conversion/mapi2capi/machine.go:convertMAPIMachineToCAPIMachineStatus]
  [pkg/conversion/mapi2capi/machineset.go:convertMAPIMachineSetToCAPIMachineSetStatus].
- The MachineSet path derives the template name from the MachineSet name plus a hash of the
  infrastructure machine spec, and rewrites the template `infrastructureRef` kind to the
  template kind [pkg/conversion/mapi2capi/aws.go:awsMachineToAWSMachineTemplate]
  [pkg/conversion/mapi2capi/aws.go:ToMachineSetAndMachineTemplate]
  [pkg/conversion/mapi2capi/openstack.go:openstackMachineToOpenStackMachineTemplate].
- `spec.template.spec.minReadySeconds` from the MachineSet is preserved when the Machine
  conversion did not set it, and template labels/annotations are merged with the Machine
  metadata so neither side is lost [pkg/conversion/mapi2capi/aws.go:ToMachineSetAndMachineTemplate].
- Unsupported provider fields are rejected explicitly: PowerVS provider-spec `metadata` and
  `loadBalancers` [pkg/conversion/mapi2capi/powervs.go:toPowerVSMachine], AWS market types,
  provider-spec `metadata`, a non-zero `deviceIndex`, a `networkInterfaceType` other than
  ENA/EFA, and `loadBalancers` on a non-control-plane Machine
  [pkg/conversion/mapi2capi/aws.go:toAWSMachine], block device mappings that set `noDevice`
  or `virtualName` [pkg/conversion/mapi2capi/aws.go:convertAWSBlockDeviceMappingSpecToCAPI],
  and OpenStack port `profile` keys other than `capabilities` and `trusted`
  [pkg/conversion/mapi2capi/openstack.go:convertMAPOPortsToCAPO].

## Side Effects

- Provider specs and statuses are YAML/JSON unmarshalled from `runtime.RawExtension` bytes
  [pkg/conversion/mapi2capi/aws.go:AWSProviderSpecFromRawExtension]
  [pkg/conversion/mapi2capi/aws.go:AWSProviderStatusFromRawExtension]
  [pkg/conversion/mapi2capi/powervs.go:powerVSProviderSpecFromRawExtension].
- The freshly decoded AWS provider spec slices are sorted in place; only the local copy is
  touched, never the caller's object [pkg/conversion/mapi2capi/aws.go:AWSProviderSpecFromRawExtension].
- No cluster, network, or disk access: no `client.Client` is used and every input is passed
  in by the caller [pkg/conversion/mapi2capi/interface.go:Machine].
- The MachineSet conversions abort the process with a panic when the converted
  infrastructure object has an unexpected concrete type
  [pkg/conversion/mapi2capi/aws.go:ToMachineSetAndMachineTemplate]
  [pkg/conversion/mapi2capi/openstack.go:ToMachineSetAndMachineTemplate]
  [pkg/conversion/mapi2capi/powervs.go:ToMachineSetAndMachineTemplate]
  [pkg/conversion/mapi2capi/errors.go:errUnexpectedObjectTypeForMachine].
- Warnings from helper conversions are propagated to the caller as `[]string` and never
  escalate to errors [pkg/conversion/mapi2capi/aws.go:toAWSMachine]
  [pkg/conversion/mapi2capi/openstack.go:toOpenStackMachine].

## Verification

- Run: `make unit TEST_DIRS="./pkg/conversion/mapi2capi/..."`
- The suite registers only the Machine API scheme in `init`, before the test tree is compiled,
  because the fuzzers need it up front [pkg/conversion/mapi2capi/suite_test.go:init].
- Fuzz-based round-trip suites live alongside the unit suites, one per provider
  [pkg/conversion/mapi2capi/aws_fuzz_test.go:Describe], and rely on the shared helpers in
  [../test/fuzz/fuzz.go](../test/fuzz/fuzz.go).
