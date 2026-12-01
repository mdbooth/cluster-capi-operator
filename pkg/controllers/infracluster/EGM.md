# Infra Cluster Controller

## Overview

Ensures the provider-specific infrastructure cluster object (for example
`AWSCluster`, `GCPCluster`, `AzureCluster`, `Metal3Cluster`) exists for the
OpenShift cluster, generating it from the Machine API control plane provider spec
so the Cluster API infrastructure provider adopts infrastructure it did not
create. For platforms where the provider can populate status itself, the
controller leaves the object alone.

Design notes: [docs/controllers/infra-cluster.md](../../../docs/controllers/infra-cluster.md).

## Interface

- `InfraClusterController`: controller struct carrying the client, scheme, REST config, platform, `Infrastructure`, and both namespaces - [infracluster_controller.go:InfraClusterController]
- `ResultGenerator`: result generator for this controller's sub-conditions - [infracluster_controller.go:ResultGenerator]
- `(*InfraClusterController).SetupWithManager(mgr, watchedObject)`: watches the provider infrastructure cluster, `ControlPlaneMachineSet`, Machines, and the `ClusterOperator` - [infracluster_controller.go:SetupWithManager]
- `(*InfraClusterController).Reconcile(ctx, req)`: reconciles then writes the ClusterOperator status - [infracluster_controller.go:Reconcile]
- `(*InfraClusterController).ensureInfraCluster(ctx, log)`: platform dispatch that creates the infrastructure cluster object - [infracluster_controller.go:ensureInfraCluster]
- `(*InfraClusterController).reconcileInfraCluster(ctx, log, infraCluster)`: applies the managed-by policy and sets readiness - [infracluster_controller.go:reconcileInfraCluster]
- `(*InfraClusterController).getRawMAPIProviderSpec(ctx, cl)`: derives the provider spec from the active `ControlPlaneMachineSet` or the newest control plane Machine - [infracluster_controller.go:getRawMAPIProviderSpec]
- `ErrNoControlPlaneLoadBalancerConfigured`, `ErrNilProviderSpec`, `ErrInvalidNumberOfControlPlaneLoadBalancers`, `ErrUnsupportedLoadBalancerType`: exported AWS load balancer sentinels - [aws.go:ErrNoControlPlaneLoadBalancerConfigured]

## Invariants

- An unsupported platform is reported as success, not as an error, so the operator does not degrade on platforms without infrastructure cluster support - [infracluster_controller.go:reconcile]
- An infrastructure cluster without the Cluster API `managed-by` annotation is left untouched: by definition the provider manages it - [infracluster_controller.go:reconcileInfraCluster]
- An infrastructure cluster with an unrecognised `managed-by` value is also left untouched, because neither this controller nor the provider owns it - [infracluster_controller.go:reconcileInfraCluster]
- `status.ready` is only forced to true when this controller set the managed-by value `cluster-capi-operator-infracluster-controller` - [infracluster_controller.go:managedByAnnotationValueClusterCAPIOperatorInfraClusterController]
- Readiness is read and written through the unstructured `status.ready` field because infrastructure cluster types have no shared Go type for it - [infracluster_controller.go:getReadiness]
- The provider spec is taken from the active `ControlPlaneMachineSet` when there is one, otherwise from the newest control plane Machine by creation timestamp then name - [infracluster_controller.go:getRawMAPIProviderSpec]
- Control plane Machines are selected by the fixed `machine.openshift.io/cluster-api-machine-role=master` and `machine-type=master` labels - [infracluster_controller.go:controlPlaneSelector]
- Azure Stack is reported as an unsupported platform rather than partially reconciled - [infracluster_controller.go:ensureInfraCluster]
- On AWS exactly one or two control plane load balancers are accepted; with two, the name ending in `-int` becomes the internal primary and the other becomes internet-facing, while a single load balancer is always forced to `Scheme: internal` whatever its Machine API type - [aws.go:extractLoadBalancerConfigFromMAPIAWSProviderSpec]
- Azure derives the location, credentials, and cluster identity from the Cluster Credential Operator bootstrap secret, and the generated `AzureClusterIdentity` carries the operator's managed-by annotation - [azure.go:createAzureClusterIdentity]
- GCP resolves the project ID from `Infrastructure` when available and falls back to the Machine API provider spec - [gcp.go:getGCPProjectID]
- vSphere reads credentials from the `kube-system/vsphere-creds` secret keyed by `<server>.username` and `<server>.password` - [vsphere.go:getVSphereCredentials]
- The vSphere server address comes from `Infrastructure.spec.platformSpec.vSphere.vCenters[0].server`, with the Machine API provider spec's `workspace.server` used only when the `Infrastructure` lists no vCenter; the copied credential secret is named after `status.infrastructureName` and carries `username` and `password` keys - [vsphere.go:getVSphereServerAddr], [vsphere.go:ensureVSphereSecret]
- PowerVS maps the Machine API `serviceInstance` and `network` resources onto the Cluster API provider reference by resource type — ID, Name, or RegEx — and treats any other type as an error - [powervs.go:getPowerVSServiceInstance], [powervs.go:getPowerVSNetwork]
- OpenStack deliberately does not set the managed-by annotation, because the provider must populate the cluster status - [openstack.go:ensureOpenStackCluster]
- OpenStack accepts only the OpenShift-managed-default or user-managed load balancer types and requires at least one internal API server IP - [openstack.go:ensureOpenStackCluster]
- The OpenStack control plane endpoint is `platformStatus.apiServerInternalIPs[0]` on port `6443`, not the `Infrastructure` API server URL - [openstack.go:ensureOpenStackCluster]
- The OpenStack `spec.network` is inferred from the control plane Machines: the controller walks the ports of each `openstack:///` provider ID and picks the first subnet whose CIDR contains an internal API VIP, failing with a terminal error when no control plane Machine, port, or subnet matches - [openstack.go:getDefaultSubnetFromMachines]
- `Metal3Cluster` is always created with `spec.noCloudProvider: true` - [metal3.go:ensureMetal3Cluster]
- When no router can be inferred, OpenStack resolves the external network directly and disables it when several candidates exist - [openstack.go:resolveExternalNetworkWithoutRouter]

## Side Effects

- Creates provider infrastructure cluster objects in the CAPI namespace - [infracluster_controller.go:ensureInfraCluster]
- Creates supporting Secrets and identities: the Azure cluster credential secret [azure.go:ensureClusterSecret], the Azure `AzureClusterIdentity` [azure.go:createAzureClusterIdentity], and the vSphere credentials secret [vsphere.go:ensureVSphereSecret]
- Patches `status.ready` on the infrastructure cluster - [infracluster_controller.go:reconcileInfraCluster]
- Reads OpenStack networking (subnets, ports, routers, external networks) through the OpenStack API - [openstack.go:resolveRouterAndExternalNetwork]
- Writes this controller's sub-conditions on the `cluster-api` `ClusterOperator` - [infracluster_controller.go:Reconcile]

## Verification

- Run: `make unit TEST_DIRS="./pkg/controllers/infracluster/..."`
