# Cluster API to Machine API Conversion

## Overview

Library that converts a Cluster API `Machine` (or `MachineSet`) plus its infrastructure
machine (`AWSMachine`, `OpenStackMachine`, `IBMPowerVSMachine`) and the matching
infrastructure cluster object into the Machine API equivalents: a Machine API `Machine`
or `MachineSet` whose `spec.providerSpec` is the Machine API provider config
(`AWSMachineProviderConfig`, `OpenstackProviderSpec`, `PowerVSMachineProviderConfig`).

The package is a pure in-memory transformer: callers hand in already-fetched Cluster API
objects, and the result is consumed by the machine sync and machine set sync controllers
to write the Machine API side of the migration. Conversion problems are reported as
accumulated `field.ErrorList` values rather than impeding the whole conversion, so a
single pass reports every unsupported field.

## Interface

- `MachineAndInfrastructureMachine` - interface for a wrapped Cluster API Machine plus
  infrastructure machine; `ToMachine() (*mapiv1beta1.Machine, []string, error)` [pkg/conversion/capi2mapi/interface.go:MachineAndInfrastructureMachine]
- `MachineSetAndMachineTemplate` - interface for a wrapped Cluster API MachineSet plus
  machine template; `ToMachineSet() (*mapiv1beta1.MachineSet, []string, error)` [pkg/conversion/capi2mapi/interface.go:MachineSetAndMachineTemplate]
- `FromMachineAndAWSMachineAndAWSCluster(m *clusterv1.Machine, am *awsv1.AWSMachine, ac *awsv1.AWSCluster) MachineAndInfrastructureMachine` [pkg/conversion/capi2mapi/aws.go:FromMachineAndAWSMachineAndAWSCluster]
- `FromMachineSetAndAWSMachineTemplateAndAWSCluster(ms *clusterv1.MachineSet, mts *awsv1.AWSMachineTemplate, ac *awsv1.AWSCluster) MachineSetAndMachineTemplate` [pkg/conversion/capi2mapi/aws.go:FromMachineSetAndAWSMachineTemplateAndAWSCluster]
- `ConvertAWSLoadBalancerToMAPI(loadBalancer *awsv1.AWSLoadBalancerSpec) (mapiv1beta1.LoadBalancerReference, error)` [pkg/conversion/capi2mapi/aws.go:ConvertAWSLoadBalancerToMAPI]
- `ConvertAWSCPUOptionsToMAPI(cpuOptions awsv1.CPUOptions) *mapiv1beta1.CPUOptions` [pkg/conversion/capi2mapi/aws.go:ConvertAWSCPUOptionsToMAPI]
- `TenancyDefault`, `TenancyDedicated`, `TenancyHost` - Cluster API AWS tenancy strings [pkg/conversion/capi2mapi/aws.go:TenancyHost]
- `FromMachineAndOpenStackMachineAndOpenStackCluster(m *clusterv1.Machine, am *openstackv1.OpenStackMachine, ac *openstackv1.OpenStackCluster) MachineAndInfrastructureMachine` [pkg/conversion/capi2mapi/openstack.go:FromMachineAndOpenStackMachineAndOpenStackCluster]
- `FromMachineSetAndOpenStackMachineTemplateAndOpenStackCluster(ms *clusterv1.MachineSet, mts *openstackv1.OpenStackMachineTemplate, ac *openstackv1.OpenStackCluster) MachineSetAndMachineTemplate` [pkg/conversion/capi2mapi/openstack.go:FromMachineSetAndOpenStackMachineTemplateAndOpenStackCluster]
- `FromMachineAndPowerVSMachineAndPowerVSCluster(m *clusterv1.Machine, pm *ibmpowervsv1.IBMPowerVSMachine, pc *ibmpowervsv1.IBMPowerVSCluster) MachineAndInfrastructureMachine` [pkg/conversion/capi2mapi/powervs.go:FromMachineAndPowerVSMachineAndPowerVSCluster]
- `FromMachineSetAndPowerVSMachineTemplateAndPowerVSCluster(ms *clusterv1.MachineSet, mts *ibmpowervsv1.IBMPowerVSMachineTemplate, pc *ibmpowervsv1.IBMPowerVSCluster) MachineSetAndMachineTemplate` [pkg/conversion/capi2mapi/powervs.go:FromMachineSetAndPowerVSMachineTemplateAndPowerVSCluster]
- `RawExtensionFromInterface(spec interface{}) (*runtime.RawExtension, error)` - JSON
  marshals a provider spec into a `runtime.RawExtension`, returning `nil, nil` for a nil
  spec [pkg/conversion/capi2mapi/common.go:RawExtensionFromInterface]

Internal seams that callers should know about (not exported):

- `fromCAPIMachineToMAPIMachine` builds the core Machine API `Machine` from the Cluster API
  `Machine` [pkg/conversion/capi2mapi/machine.go:fromCAPIMachineToMAPIMachine]
- `fromCAPIMachineSetToMAPIMachineSet` builds the core Machine API `MachineSet`
  [pkg/conversion/capi2mapi/machineset.go:fromCAPIMachineSetToMAPIMachineSet]
- per-provider `toProviderSpec` methods build the provider config
  [pkg/conversion/capi2mapi/aws.go:toProviderSpec]

## Invariants

- Constructors are infallible wrappers that only store pointers; every conversion error
  surfaces from `ToMachine` / `ToMachineSet` [pkg/conversion/capi2mapi/aws.go:FromMachineAndAWSMachineAndAWSCluster]
  [pkg/conversion/capi2mapi/interface.go:MachineAndInfrastructureMachine].
- Any nil input object yields a sentinel error instead of a panic
  [pkg/conversion/capi2mapi/aws.go:ToMachine] [pkg/conversion/capi2mapi/openstack.go:ToMachine]
  [pkg/conversion/capi2mapi/powervs.go:ToMachine].
- The MachineSet path delegates to the Machine path first so Machine-level validation and
  spec translation are reused, then copies the resulting `spec`, labels, and annotations
  into the template [pkg/conversion/capi2mapi/aws.go:ToMachineSet]
  [pkg/conversion/capi2mapi/openstack.go:ToMachineSet] [pkg/conversion/capi2mapi/powervs.go:ToMachineSet].
- MachineSet wrappers mark their embedded Machine conversion with
  `excludeMachineAPILabelsAndAnnotations: true`, so template-derived Machines never receive
  the instance metadata labels/annotations that only make sense for a live machine
  [pkg/conversion/capi2mapi/aws.go:FromMachineSetAndAWSMachineTemplateAndAWSCluster]
  [pkg/conversion/capi2mapi/openstack.go:FromMachineSetAndOpenStackMachineTemplateAndOpenStackCluster]
  [pkg/conversion/capi2mapi/powervs.go:FromMachineSetAndPowerVSMachineTemplateAndPowerVSCluster].
- Converted Machines always land in the `openshift-machine-api` namespace regardless of the
  source namespace [pkg/conversion/capi2mapi/machine.go:mapiNamespace]
  [pkg/conversion/capi2mapi/machine.go:fromCAPIMachineToMAPIMachine].
- `metadata.ownerReferences` is never populated and the MAPI Machine finalizer is always
  added; ownership is the machine sync controller's job
  [pkg/conversion/capi2mapi/machine.go:fromCAPIMachineToMAPIMachine]. The MachineSet path
  likewise sets no finalizers and no owner references
  [pkg/conversion/capi2mapi/machineset.go:fromCAPIMachineSetToMAPIMachineSet].
- `spec.providerSpec` is deliberately left unset by the core Machine conversion and is
  filled in by the provider-specific `ToMachine` implementations
  [pkg/conversion/capi2mapi/machine.go:fromCAPIMachineToMAPIMachine]
  [pkg/conversion/capi2mapi/aws.go:ToMachine].
- Errors are accumulated in `field.ErrorList` and returned as an aggregate together with a
  partially built object; the code does not stop at the first unsupported field
  [pkg/conversion/capi2mapi/machine.go:fromCAPIMachineToMAPIMachine]
  [pkg/conversion/capi2mapi/aws.go:toProviderSpec].
- Explicitly rejected Cluster API Machine fields: `spec.version` and
  `spec.deletion.nodeDrainTimeoutSeconds` / `nodeVolumeDetachTimeoutSeconds` are errors;
  `nodeDeletionTimeoutSeconds` is tolerated only at the Cluster API default of 10 seconds
  [pkg/conversion/capi2mapi/machine.go:fromCAPIMachineToMAPIMachine].
- Explicitly rejected AWSMachine fields: `spec.ami.eksOptimizedLookupType`,
  `spec.imageLookupFormat` / `imageLookupOrg` / `imageLookupBaseOS`,
  `spec.securityGroupOverrides`, `spec.networkInterfaces`, `spec.uncompressedUserData`,
  `spec.cloudInit`, and `spec.ignition.proxy` / `spec.ignition.tls` each produce a field error;
  `spec.privateDNSName` and `spec.assignPrimaryIPv6` are deliberately not checked because the
  infrastructure cluster carries that information
  [pkg/conversion/capi2mapi/aws.go:handleUnsupportedAWSMachineFields]
  [pkg/conversion/capi2mapi/aws.go:toProviderSpec].
- Label handling: `node-role.kubernetes.io/<role>` becomes both
  `machine.openshift.io/cluster-api-machine-role` and
  `machine.openshift.io/cluster-api-machine-type`, unhandled `cluster.x-k8s.io/` keys are
  dropped, and additional Machine API labels win only when non-empty
  [pkg/conversion/capi2mapi/common.go:convertCAPILabelsToMAPILabels].
- Annotation handling: the Cluster API paused annotation is dropped, the Cluster API
  delete-machine annotation is remapped to the Machine API one, and remaining
  `cluster.x-k8s.io/` keys are dropped [pkg/conversion/capi2mapi/common.go:convertCAPIAnnotationsToMAPIAnnotations].
- Empty inputs stay `nil` rather than becoming empty maps, to avoid spurious diffs against
  the original Machine API object [pkg/conversion/capi2mapi/common.go:convertCAPILabelsToMAPILabels]
  [pkg/conversion/capi2mapi/common.go:convertCAPIAnnotationsToMAPIAnnotations].
- Lifecycle hooks are split out of the annotations into `spec.lifecycleHooks` before the
  remaining annotations are converted [pkg/conversion/capi2mapi/machine.go:convertCAPILifecycleHookAnnotationsToMAPILifecycleHooksAndAnnotations].
- Phase mapping is lossy by design: `Deleted` becomes `Deleting`; empty, `Pending`,
  `Unknown` and unrecognised phases become `nil` [pkg/conversion/capi2mapi/machine.go:convertCAPIMachinePhaseToMAPI].
  Unrecognised address types are reported as errors [pkg/conversion/capi2mapi/machine.go:convertCAPIMachineAddressesToMAPI].
- MachineSet status never converts Cluster API conditions; `Paused`/`Synchronized` are owned
  by the sync and migration controllers [pkg/conversion/capi2mapi/machineset.go:convertCAPIMachineSetStatusToMAPI].
- AWS `hostAffinity: host` requires exactly one of `hostID` or `dynamicHostAllocation`, and
  a user-provided host ID must match `^h-(?:[0-9a-f]{8}|[0-9a-f]{17})$`
  [pkg/conversion/capi2mapi/aws.go:convertHostAffinityHost] [pkg/conversion/capi2mapi/aws.go:awsDedicatedHostNamePattern].
- AWS dynamic host allocation tags are emitted in sorted key order for determinism, and an
  empty tag set produces no `DynamicHostAllocationSpec` because the Machine API type
  requires at least one property [pkg/conversion/capi2mapi/aws.go:convertDynamicHostAllocationTags].
- OpenStack flavour-by-ID is rejected; only names are supported
  [pkg/conversion/capi2mapi/openstack.go:toProviderSpec]. The OpenStack identity reference
  is converted to a cloud name plus a secret *name* only, since namespaces are reconciled by
  the controller [pkg/conversion/capi2mapi/openstack.go:convertCAPOOpenStackIdentityReferenceToMAPO].
- The OpenStack metadata label set deliberately omits the region, which cannot be derived
  without fetching identity resources [pkg/conversion/capi2mapi/openstack.go:ToMachine].
- PowerVS has no failure-domain equivalent in its Machine API provider config, so
  `spec.failureDomain` is never written into the provider spec: it is copied only into the
  `machine.openshift.io/zone` metadata label
  [pkg/conversion/capi2mapi/powervs.go:ToMachine] and is otherwise ignored by the core
  conversion [pkg/conversion/capi2mapi/machine.go:fromCAPIMachineToMAPIMachine].

## Side Effects

- Provider specs are JSON-marshalled into `runtime.RawExtension` and stored in
  `spec.providerSpec.value` [pkg/conversion/capi2mapi/common.go:RawExtensionFromInterface]
  [pkg/conversion/capi2mapi/aws.go:ToMachine] [pkg/conversion/capi2mapi/openstack.go:openstackRawExtensionFromProviderSpec].
- The AWS conversion additionally marshals a provider status and stores it in
  `status.providerStatus` [pkg/conversion/capi2mapi/aws.go:ToMachine] [pkg/conversion/capi2mapi/aws.go:toProviderStatus].
- No cluster, network, or disk access: no client is imported, and all inputs arrive from the
  caller [pkg/conversion/capi2mapi/interface.go:MachineAndInfrastructureMachine].
- Warnings are returned to the caller as `[]string` and are never turned into errors
  [pkg/conversion/capi2mapi/openstack.go:toProviderSpec].
- AWS tenancy/host validation failures are reported through `field.Invalid`/`field.Required`
  errors on the returned list rather than by mutating the provider config
  [pkg/conversion/capi2mapi/aws.go:convertAWSDedicatedHostToMAPI].

## Verification

- Run: `make unit TEST_DIRS="./pkg/conversion/capi2mapi/..."`
- The suite is Ginkgo-based and registers the Cluster API AWS, OpenStack, and core schemes
  in `init` before the tree is compiled [pkg/conversion/capi2mapi/suite_test.go:init].
- Fuzz-based round-trip suites live alongside the unit suites, one per provider
  [pkg/conversion/capi2mapi/aws_fuzz_test.go:Describe], and rely on the shared helpers in
  [../test/fuzz/fuzz.go](../test/fuzz/fuzz.go).
