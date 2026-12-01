# Installer Controller

## Overview

Applies and manages the lifecycle of Cluster API provider components using
[boxcutter](https://github.com/package-operator/boxcutter). For each recorded
installer revision it builds a set of ordered phases, reconciles the newest
revision to completion, then tears older revisions down. Installation-time
transformations — proxy injection, adoption of existing objects, and replacement
of unmanaged CRDs with `CompatibilityRequirement` objects — happen here.

Design notes: [docs/controllers/revision-installer.md](../../../docs/controllers/revision-installer.md).

## Interface

- `InstallerController`: controller struct holding the client, API reader, tracking cache, boxcutter revision engine, provider profiles, and REST mapper - [installer_controller.go:InstallerController]
- `ResultGenerator`: result generator for this controller's sub-conditions - [installer_controller.go:ResultGenerator]
- `SetupWithManager(mgr, providerProfiles, additionalSources...)`: builds the boxcutter dependencies and registers the controller - [installer_controller.go:SetupWithManager]
- `(*InstallerController).Reconcile(ctx, req)`: reconciles revisions and writes the ClusterOperator status - [installer_controller.go:Reconcile]
- `toBoxcutterRevision(revision, proxyEnvVars, collectObjects)`: converts an installer revision into ordered boxcutter phases - [boxcutter.go:toBoxcutterRevision]
- `ValidateRevision(revision)`: runs the same installation-time transformations without applying anything - [boxcutter.go:ValidateRevision]
- `ProxyInjectAnnotation`: annotation opting named workload containers into proxy environment injection - [proxy.go:ProxyInjectAnnotation]
- `staticRelatedObjects()`, `mergeRelatedObjects(static, dynamic)`, `writeRelatedObjects(ctx, client, refs)`: ClusterOperator `relatedObjects` management - [related_objects.go:staticRelatedObjects]

## Invariants

- Each component contributes up to two phases — its CRDs, then its remaining objects — because CRDs must exist before their instances are applied - [boxcutter.go:toBoxcutterRevision]
- A `compatibility-requirements` phase is prepended before all component phases whenever any unmanaged CRD produced a requirement - [boxcutter.go:toBoxcutterRevision]
- A CRD named in `spec.unmanagedCustomResourceDefinitions` is dropped from the objects to install and replaced by a `CompatibilityRequirement` in the compatibility phase - [boxcutter.go:transformComponentObjects]
- Objects are collected for `relatedObjects` even when they are dropped as unmanaged CRDs, so must-gather still fetches their instances - [boxcutter.go:transformComponentObjects]
- The `adopt-existing` annotation is stripped from the applied object, and only the `always` value disables boxcutter collision protection for that object - [boxcutter.go:processAdoptExistingAnnotations]
- Every phase is gated on the combined progress probe: CRDs on `Established`, Deployments on `Available`, and `CompatibilityRequirement`s on both `Admitted` and `Compatible` - [probes.go:progressProbe]
- Only the newest revision is reconciled at first; once it completes, older revisions are torn down using that revision's unmanaged CRD set - [revision_reconciler.go:reconcileRevisions]
- When the newest revision is incomplete or fails, the same algorithm recurses onto the older revisions instead of tearing them down, so the previously applied revision keeps being reconciled while the new one cannot complete - [revision_reconciler.go:reconcileRevisions]
- Unmanaged CRDs are torn down with orphan options, so they are removed from management without being deleted - [revision_reconciler.go:teardownRevision]
- A create collision and a revision validation failure are terminal errors - [revision_reconciler.go:reconcileRevision]
- If any non-terminal error is present, terminal errors are unwrapped and retried too, so a transient failure cannot permanently wedge the controller - [installer_controller.go:error]
- `currentRevision` is written in its own server-side apply transaction, separate from the health conditions; `observedRevisionGeneration` and `desiredRevision` are owned by the revision controller and never written here - [installer_controller.go:writeCurrentRevision]
- `relatedObjects` collection only covers CRD instances and cluster-scoped objects, because must-gather and the API server already cover standard namespaced objects and the CRDs themselves - [revision_reconciler.go:collectObjects]
- A cluster-scoped object whose resource type is neither a CRD from the manifest set nor found by the REST mapper makes `relatedObjects` resolution a terminal error; other REST mapper failures are retried - [revision_reconciler.go:resolveCollectedObjects]
- The boxcutter tracking cache is scoped to objects carrying the revision-managed label, and only `Secret` informers are narrowed further, to the Cluster API namespace - [installer_controller.go:setupTrackingCache]
- `relatedObjects` is written with a non-SSA merge patch so the conditions apply never claims ownership of that field - [related_objects.go:writeRelatedObjects]
- The static `relatedObjects` entries mirror the CVO manifest, and dynamic entries are deduped against them and sorted for stability - [related_objects.go:mergeRelatedObjects]
- Proxy environment variables are only injected into `apps/v1` `Deployment`, `DaemonSet`, and `StatefulSet` objects, and only into containers named by the inject annotation - [proxy.go:injectProxyEnvVarsIntoObject]
- An inject annotation that names no container, or names a container the pod template does not have, is an error rather than a silent skip - [proxy.go:injectProxyEnvVarsIntoPodTemplate]
- Any pre-existing `HTTP_PROXY`, `HTTPS_PROXY`, and `NO_PROXY` variables are stripped from an opted-in container before the cluster proxy variables are appended - [proxy.go:injectProxyEnvVarsIntoPodTemplate]
- After injection the pod template is stamped with a `<domain>/proxy-config-hash` annotation holding a SHA-256 of the injected variables, so a proxy change rolls the workload - [proxy.go:proxyConfigHashAnnotation]
- The generated `CompatibilityRequirement` for an unmanaged CRD is named `ccapio-<crd name>-<revision index>` and is a terminal error when that name would exceed the 253 character limit - [compatibility.go:buildCompatibilityRequirement]
- That requirement freezes the defaulted CRD as YAML, sets `requiredVersions.defaultSelection` to `StorageOnly`, sets both CRD and object validation to `Deny`, and limits object validation to the `kubernetes.io/metadata.name=openshift-cluster-api` namespace - [compatibility.go:buildCompatibilityRequirement]
- Enforcement is not done here. This controller writes the `CompatibilityRequirement` and then waits: nothing in this package compares schemas or serves admission, so the compatibility phase only completes once the CRD Compatibility Operator reports the requirement `Admitted` and `Compatible` - [probes.go:progressProbe]. The behaviour being relied on is contracted in [../crdcompatibility/README.md](../crdcompatibility/README.md); a change to how requirements are enforced there is a change to what this phase guarantees.

## Side Effects

- Applies, updates, and deletes cluster objects through boxcutter phase reconciliation - [revision_reconciler.go:reconcileRevision]
- Tears down objects belonging to superseded revisions - [revision_reconciler.go:teardownRevision]
- Patches `ClusterAPI.status.currentRevision` with server-side apply - [installer_controller.go:writeCurrentRevision]
- Patches `ClusterOperator.status.relatedObjects` with a JSON merge patch - [related_objects.go:writeRelatedObjects]
- Registers watches for every GVK seen in the applied manifests on the boxcutter tracking cache - [installer_controller.go:updateWatches]
- Reads cluster-wide proxy configuration from the API server - [revision_reconciler.go:toBoxcutterRevision]

## Verification

- Run: `make unit TEST_DIRS="./pkg/controllers/installer/..."`
