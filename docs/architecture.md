# Cluster CAPI Operator architecture

Design notes and history behind the functional split described in
[../EGM.md](../EGM.md). That document is the contract index: it states what the
boundaries are. This document explains why they exist, what they cost today, and
what would have to change if one of the parts moved.

Code citations here point at the current implementation; where they do not match,
the code wins.

## Four functions, one repository

The repository hosts four functions that are operationally distinct:

| Function | Runs as | Lives in | Gate |
| --- | --- | --- | --- |
| CRD Compatibility Operator | its own operator and operand Deployments | `openshift-compatibility-requirements-operator` | `CRDCompatibilityRequirementOperator` |
| CAPI Operator (installer) | `capi-operator` and `capi-installer` managers | `openshift-cluster-api-operator` | `ClusterAPIOperator` |
| Runtime CAPI controllers | `capi-controllers` manager | `openshift-cluster-api` | `ClusterAPIMachineManagement*` |
| Migration controllers | `machine-api-migration` manager | `openshift-cluster-api` | `MachineAPIMigration*` |

Two further concerns are cross-cutting rather than functions: `manifests-gen`, a
build-time manifest transformer ([../manifests-gen/README.md](../manifests-gen/README.md)),
and the OpenShift Tests Extension binary, which packages e2e suites for CI test
discovery ([../openshift-tests-extension/README.md](../openshift-tests-extension/README.md)).

The split is not how the code grew; it is how it has to be operated. Each
function has a different blast radius, a different audience, and a different
failure mode: one serves admission webhooks for any CRD in the cluster, one has
cluster-admin-equivalent power, two are ordinary namespace-scoped controllers
whose worst case is a wrong field in a machine object.

## CRD Compatibility Operator: interoperability with non-OCP CAPI

OpenShift-managed CAPI exists for one job only: **self-managing the cluster's own
infrastructure**. A pre-existing (non-OCP) CAPI workload on the same cluster was,
by assumption, managing the infrastructure of *other* clusters. The two are not
doing the same job, so they are not competing installations — but the cluster has
to be able to reach the OpenShift release that installs OpenShift-managed CAPI
without that install breaking the workload that was already there.

The CRD Compatibility Operator exists to make that upgrade safe. It reads
`CompatibilityRequirement` objects, records the schema a requirement points at,
and then validates and prunes objects at admission time
([../pkg/controllers/crdcompatibility/README.md](../pkg/controllers/crdcompatibility/README.md)).
Nothing about that job is Cluster API specific — it would serve any operator —
and it must not have an architectural dependency on the Cluster API operator
components. Today it does not: no package under `pkg/controllers/crdcompatibility*`,
`pkg/crdchecker`, or the `crd-compatibility-checker{,-operator}` binaries imports
the installer, revision, runtime-cluster or migration controller packages. Its
only in-repo dependencies are shared plumbing — `pkg/util`, `pkg/commoncmdoptions`,
the namespace constants in `pkg/controllers/common_consts.go`, and its own
`pkg/controllers/staticresourceinstaller` — plus `pkg/test` for tests. It has its
own gate (`CRDCompatibilityRequirementOperator`), its own namespace, its own
ServiceAccounts and RBAC, and no shared runtime state with the rest.

That upgrade implies two obligations, and they are what the design is shaped
around:

1. **The administrator may keep managing their own CAPI CRDs**, including
   versions newer than the ones OpenShift ships, as long as those versions remain
   compatible with what OpenShift requires. Any change to such a CRD must be
   compatible; OpenShift does not make the change for them.
2. **OpenShift components must not act on CAPI objects outside the OpenShift
   namespace.** The pre-existing workload keeps running at the same time, in its
   own namespaces, and must be left alone.
   other namespaces, and must be left alone.

### Unmanaged CRDs

The mechanism is an explicit mark, not a guess. The administrator lists the CRDs
they own in `ClusterAPI.spec.unmanagedCustomResourceDefinitions` — a sticky list
(items cannot be removed once added, up to 128 entries)
([../vendor/github.com/openshift/api/operator/v1/types_clusterapi.go:UnmanagedCustomResourceDefinitions](../vendor/github.com/openshift/api/operator/v1/types_clusterapi.go)).
For each listed CRD the installer does three things and nothing else
([../pkg/controllers/installer/README.md](../pkg/controllers/installer/README.md)):

- it **drops the CRD from the objects it applies**, so the manifest from the
  provider image never becomes a structural change to the existing CRD;
- it emits a `CompatibilityRequirement` named `ccapio-<crd>-<revisionIndex>` that
  freezes the schema OpenShift expects, denies CRD changes that would break that
  schema, and denies/prunes object changes only in namespaces selected by
  `kubernetes.io/metadata.name: openshift-cluster-api`
  ([../pkg/controllers/installer/compatibility.go:buildCompatibilityRequirement](../pkg/controllers/installer/compatibility.go));
- it **skips the CRD during teardown** of older revisions, so a rollback cannot
  delete or revert a CRD the administrator owns.

OpenShift therefore never makes structural changes to an unmanaged CRD, and today
makes no metadata changes to it either (no labels or annotations are added).
Conversion webhooks for an unmanaged CRD are the administrator's responsibility:
the operator does not manage them, because it never applies the CRD object.

Instances of those types are a different matter: OpenShift's operands create and
patch them, but only inside OpenShift's own namespace, which is what the
requirement's namespace selector enforces.

### Coexistence: different jobs, not a migration path

Both installations run at the same time, and neither replaces the other.
OpenShift-managed CAPI manages this cluster's own infrastructure in
`openshift-cluster-api`; the pre-existing CAPI workload manages other clusters and
continues in its own namespaces, untouched. Migrating that workload to
OpenShift-managed CAPI is **never** a goal — it is a different job, for different
clusters, and taking it over is out of scope for this operator.

The one case that looks like a migration is when the pre-existing workload was
self-managing *this* cluster's infrastructure. There is then only one job, and
two installations competing for it. That is outside the scope of this operator
too: the administrator retires whichever installation they do not want. The
operator neither detects nor adopts a pre-existing installation, and offers no
migration path for it.

Authoring `CompatibilityRequirement` objects directly is a supported API — an
administrator can use it to protect their own CRDs — but it is out of scope for
these documents; the requirements described here are the ones OpenShift generates
for itself.

**History.** It was developed in this repository for expediency: the admission
plumbing it shares with this operator (webhook configuration, service-ca
annotations, revision-style manifest application) already existed here, and a
second repository would have meant a second set of release plumbing. That was a
schedule decision, not an architectural one, which is why the independence above
is held as a rule rather than assumed. Pulling it into its own repository remains
an option and would be a code move, not a redesign.

**What a split would take.** The dependency scan above is the whole list of what
must travel with it: move `pkg/controllers/crdcompatibility*`, `pkg/crdchecker`,
`pkg/controllers/crdcompatibilityoperator`, both `cmd/` binaries, the
`manifests/0000_20_*` and `manifests/0000_21_*` trees, and that function's
`docs/controllers/` page. The parts that would not move cleanly are the shared
plumbing it uses: `pkg/util` (`GetFeatureGates`, condition helpers,
`SetLastTransitionTime`), `pkg/commoncmdoptions` (manager construction, TLS
profile, leader election), and the namespace constants package. Those would
either be duplicated, or extracted into a third shared module that both
repositories depend on.

The dependency is prose-enforced today: `.golangci.yml` has no `depguard` rules
forbidding these imports, so a future change could add one silently. The reverse
direction already holds by construction — the installer and runtime packages do
not import the compatibility packages.

## CAPI Operator (installer): privileged, and therefore isolated

The installer creates and updates arbitrary cluster objects on behalf of
providers: CRDs, ClusterRoles, webhook configurations,
`ValidatingAdmissionPolicy` pairs, Deployments, and provider-specific resources
it has never seen. It cannot have a narrow role, so it has effectively
cluster-admin.

That is expressed directly in its RBAC: the `capi-installer` ServiceAccount is
bound to the `openshift-capi-installer` ClusterRole, which grants `*` on `*`
([../manifests/0000_30_cluster-api-operator_03_capi-installer-clusterrole.yaml](../manifests/0000_30_cluster-api-operator_03_capi-installer-clusterrole.yaml)).
The comment in that file is the reason: creating a VAP binding requires
`get`/`list` on every resource, because the policy it references may not exist
yet, and the boxcutter tracking cache reads across the cluster.

Because the credential is that broad, it is also operationally fenced:

- The installer runs in `openshift-cluster-api-operator`, never in the namespace
  that holds the Cluster API objects ([../pkg/controllers/common_consts.go](../pkg/controllers/common_consts.go)).
- It must remain operationally independent of the runtime components. A broken
  runtime controller must not block an install, an upgrade, or a rollback, and
  the runtime controllers must not need the installer's credential to do their
  work.
- Nothing in the runtime or migration path may require the installer's
  ServiceAccount.

**Why the installer's namespace matters to users.** Infrastructure management is a
legitimate delegated task: a platform team may be granted rights in
`openshift-cluster-api` to manage Cluster API objects for their platform. That
delegation must not carry access to `openshift-cluster-api-operator`, because
rights there amount to installing code with cluster-admin reach. See
[Why every component is namespaced](#why-every-component-is-namespaced).

## Runtime CAPI controllers

The runtime controllers make the running cluster's own Cluster API objects true:
the core `Cluster` representing this cluster, its infrastructure cluster object,
and the worker user data secret ([../pkg/controllers/corecluster/README.md](../pkg/controllers/corecluster/README.md)).
They are the Cluster API equivalent of the Machine API controllers that already
configure the cluster, and they are expected to run continuously for the life of
the cluster. They are namespace-scoped by design and hold no elevated
credentials beyond what their own objects need.

## Migration controllers

The migration controllers exist because the two APIs coexist: a machine or
machine set has exactly one authoritative side (`status.authoritativeAPI`), and
the controllers hand authority over on request and then keep both objects
identical until the non-authoritative side is removed
([../pkg/controllers/machinesync/README.md](../pkg/controllers/machinesync/README.md)).
They are transitional in purpose but long-lived in practice: the window during
which a cluster runs both APIs is measured in releases, not minutes. They share
the runtime namespace because they mutate the same objects, but they are kept as
a separate manager so that migration can be enabled per platform by feature gate
without enabling the runtime controllers, and vice versa.

## Why every component is namespaced

Namespace confinement is a deliberate design constraint, not an artefact of how
the controllers were written. It buys three things, in order of importance:

1. **RBAC is confined to specific namespaces.** The installer needs
   cluster-admin-equivalent rights (see above), but everything else does not: the
   runtime and migration controllers work inside `openshift-cluster-api`, and the
   CRD Compatibility Operator inside `openshift-compatibility-requirements-operator`.
   A user granted rights in one of those namespaces therefore gains nothing in the
   other, and nothing at all in `openshift-cluster-api-operator`. This is why the
   runtime controllers are built with a cache restricted to the Cluster API
   namespace ([../cmd/capi-controllers/main.go:getDefaultCacheOptions](../cmd/capi-controllers/main.go))
   rather than a cluster-wide one: a controller that cannot read a namespace
   cannot be induced to act in it.
2. **Informer memory is bounded.** A controller-runtime cache that watches a
   namespace holds only that namespace's objects. On a large cluster with many
   machines, machine sets and provider objects — most of them not ours — the
   difference between a namespaced cache and a cluster-wide one is the difference
   between a small and a large resident set for each manager, multiplied by the
   number of managers we run.
3. **Non-payload Cluster API operators can coexist.** A cluster may already run
   its own Cluster API installation, managed by hand or by an operator from
   outside the OpenShift payload, to manage *other* clusters. Namespacing is what
   lets the two exist at the same time: OpenShift manages objects in its own
   namespace and does not adopt, reconcile, annotate or delete the other
   installation's objects. See
   [Coexistence: different jobs, not a migration path](#coexistence-different-jobs-not-a-migration-path).

The same reasoning extends past namespaces to API objects: OCP manages the CRDs
it installs, and for CRDs it does not install it keeps a compatibility check
without ever modifying them.

## Tooling and test packaging

`manifests-gen` is a build-time tool, not a running component: it turns upstream
provider manifests into the OpenShift-shaped profile directories that the
installer later applies, and it ships no runtime behaviour
([../manifests-gen/README.md](../manifests-gen/README.md)). It is also consumed by
the provider forks, which vendors it, which is why its contract is documented to
the same standard as runtime code.

The OpenShift Tests Extension is cross-function by nature: it does not implement
operator behaviour, it exposes the e2e suites of the components in this
repository (and, through them, of the providers) as OTE suites so that OpenShift
CI can discover and run them. Its suites are the reason a new test here can start
running in other repositories' jobs without any change to those repositories —
see [../openshift-tests-extension/README.md](../openshift-tests-extension/README.md).

## Invariants and how they are held

The boundaries above are stated as invariants in
[../EGM.md](../EGM.md#global-invariants). Today they are held by:

- code review and the package layout (no cross-function imports in the
  compatibility and installer trees);
- separate feature gates, namespaces, ServiceAccounts and RBAC in `manifests/`;
- namespaced controller caches in the runtime managers;
- the unmanaged-CRD path: an administrator-listed CRD is dropped from the applied
  objects, recorded as a `CompatibilityRequirement`, and skipped during teardown
  ([../pkg/controllers/installer/README.md](../pkg/controllers/installer/README.md));
- the namespace selector on every OpenShift-generated requirement, which confines
  object validation and pruning to `openshift-cluster-api`
  ([../pkg/controllers/installer/compatibility.go:buildCompatibilityRequirement](../pkg/controllers/installer/compatibility.go)).

They are not yet machine-checked: a `depguard` policy or an import-restriction
test would turn the two import invariants into CI failures, and is the obvious
next step if the compatibility operator is ever split out.
