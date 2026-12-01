# Cluster Bootstrap Scripts (`hack/clusters`)

## Overview

Shell helpers that create the Cluster API `Cluster` and infrastructure-cluster
objects for a *live* OpenShift cluster, so the operator can be exercised without
waiting for it to reconcile the objects itself. Each `create-<platform>.sh`
reads the required values from the cluster with `kubectl`, exports them as
environment variables, and renders the matching template with `envsubst` before
applying it with `kubectl apply`.

These scripts are development aids invoked through Makefile targets
(`aws-cluster`, `azure-cluster`, `gcp-cluster`, `powervs-cluster`,
`vsphere-cluster`), not part of any operator binary.

## Interface

Per-platform entry points (each defines its own `printcolor` helper and exports
the variables consumed by its templates):

| Script | Exported variables | Templates applied |
| --- | --- | --- |
| `create-aws.sh` | `CLUSTER_NAME`, `AWS_REGION`, `INFRASTRUCTURE_KIND`, `CLUSTER_CONTROLPLANE_ENDPOINT`, `CLUSTER_CONTROLPLANE_HOST`, `CLUSTER_CONTROLPLANE_PORT` [`hack/clusters/create-aws.sh:CLUSTER_CONTROLPLANE_ENDPOINT`] | `templates/aws.yaml`, `templates/core.yaml` |
| `create-azure.sh` | `CLUSTER_NAME`, `AZURE_REGION`, `INFRASTRUCTURE_KIND` [`hack/clusters/create-azure.sh:AZURE_REGION`] | `templates/azure.yaml`, `templates/core.yaml` |
| `create-gcp.sh` | `CLUSTER_NAME`, `GCP_PROJECT`, `GCP_REGION`, `INFRASTRUCTURE_KIND` [`hack/clusters/create-gcp.sh:GCP_PROJECT`] | `templates/gcp.yaml`, `templates/core.yaml` |
| `create-powervs.sh` | `CLUSTER_NAME`, `IBMPOWERVS_SERVICE_INSTANCE_ID`, `IBMPOWERVS_NETWORK_REGEX`, `INFRASTRUCTURE_KIND` [`hack/clusters/create-powervs.sh:IBMPOWERVS_NETWORK_REGEX`] | `templates/powervs.yaml`, `templates/core.yaml` |
| `create-vsphere.sh` | `CLUSTER_NAME`, `INFRASTRUCTURE_KIND`, `CONTROL_PLANE_ENDPOINT_IP`, `VSPHERE_SERVER` [`hack/clusters/create-vsphere.sh:CONTROL_PLANE_ENDPOINT_IP`] | `templates/secret-vsphere.yaml`, `templates/vsphere.yaml`, `templates/core-vsphere.yaml` |

Templates rendered by the scripts (`templates/`, Kubernetes YAML only, no
generated contract):

- `templates/core.yaml` / `templates/core-vsphere.yaml` — `cluster.x-k8s.io/v1beta1` `Cluster` whose `spec.infrastructureRef.kind` is `${INFRASTRUCTURE_KIND}` [`hack/clusters/templates/core.yaml:infrastructureRef`]
- `templates/aws.yaml`, `templates/azure.yaml`, `templates/gcp.yaml`, `templates/powervs.yaml`, `templates/vsphere.yaml` — platform infrastructure clusters
- `templates/secret-vsphere.yaml` — vSphere credentials `Secret` [`hack/clusters/templates/secret-vsphere.yaml:stringData`]

## Invariants

- Scripts must be run from the repository root: templates are addressed by the
  literal relative path `hack/clusters/templates/...`, not by a path derived
  from `BASH_SOURCE` [`hack/clusters/create-aws.sh:envsubst`].
- `CLUSTER_NAME` is always taken from the cluster, not from the environment:
  `Infrastructure.status.infrastructureName` [`hack/clusters/create-aws.sh:CLUSTER_NAME`].
- `INFRASTRUCTURE_KIND` must match both the `kind` of the rendered
  infrastructure template and `spec.infrastructureRef.kind` in
  `templates/core.yaml`; the scripts export the constant themselves
  [`hack/clusters/create-vsphere.sh:INFRASTRUCTURE_KIND`].
- Region/provider values are read from the cluster's own Machine API
  `machineset.machine.openshift.io` in `openshift-machine-api` (AWS, Azure, Power VS)
  or from `Infrastructure.status.platformStatus` (GCP, vSphere)
  [`hack/clusters/create-aws.sh:AWS_REGION`,
  `hack/clusters/create-azure.sh:AZURE_REGION`].
- Objects land in the namespace set by the templates; every template hardcodes
  `openshift-cluster-api` except `templates/gcp.yaml`, which sets no namespace,
  so `GCPCluster` lands in the current `kubectl` context namespace
  [`hack/clusters/templates/core.yaml:namespace`,
  `hack/clusters/templates/gcp.yaml:metadata`].
- `create-vsphere.sh` requires `VSPHERE_USERNAME` and `VSPHERE_PASSWORD` to
  already be set in the environment; the script never exports them
  [`hack/clusters/templates/secret-vsphere.yaml:stringData`].
- Re-running a script is safe: every template is applied with
  `kubectl apply -f -` [`hack/clusters/create-gcp.sh:envsubst`].

## Side Effects

- Reads cluster state via `kubectl get` (Infrastructure, MachineSet) — requires
  a reachable cluster and `kubectl` context.
- Creates or updates `Cluster`, infrastructure-cluster, and (vSphere only)
  `Secret` objects in `openshift-cluster-api` (the GCP `GCPCluster` excepted:
  it lands in the current namespace).
- Writes stdout status lines through `printcolor`
  [`hack/clusters/create-aws.sh:printcolor`]; no files are written locally.
- Requires `envsubst` (gettext) on `PATH`.

## Verification

No automated tests — the scripts mutate a live cluster. Exercised manually via
the Makefile targets against an installed OpenShift cluster running Cluster API:

```bash
make aws-cluster        # ./hack/clusters/create-aws.sh
make azure-cluster
make gcp-cluster
make powervs-cluster
make vsphere-cluster
```
