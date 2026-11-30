# Revision Controller

## Overview

Generates a rendered installer revision from the configured provider images and
records it in the `ClusterAPI` singleton status, so the installer controller has
something to reconcile. A revision is only created when its content ID differs
from the latest recorded revision; superseded revisions are pruned once the
current one is up to date.

## Interface

- `RevisionController`: controller struct carrying the client, provider profiles, release version, feature gates, and derived manifest substitutions - [revision_controller.go:RevisionController]
- `ResultGenerator`: result generator for this controller's sub-conditions - [revision_controller.go:ResultGenerator]
- `(*RevisionController).SetupWithManager(mgr, tlsOptions...)`: derives TLS manifest substitutions and registers the controller - [revision_controller.go:SetupWithManager]
- `(*RevisionController).Reconcile(ctx, req)`: reconciles then writes the ClusterOperator status - [revision_controller.go:Reconcile]
- `(*RevisionController).generateDesiredRevision(ctx, clusterAPI)`: renders a revision from the cluster platform and provider profiles - [revision_controller.go:generateDesiredRevision]
- `(*RevisionController).mergeRevisions(ctx, log, apiRevisions, desiredRevision)`: prepends a new revision or keeps the existing list - [revision_controller.go:mergeRevisions]
- `(*RevisionController).buildComponentList(infra)`: filters and orders provider components for the platform - [revision_controller.go:buildComponentList]

## Invariants

- No components are selected unless the `ClusterAPIMachineManagement` feature gate is enabled - [revision_controller.go:buildComponentList]
- Providers with no platform restriction are always included; platform-restricted providers are included only when the platform matches and `util.IsCAPIEnabledForPlatform` is true - [revision_controller.go:buildComponentList]
- Component order is install order, then platform (empty platform first), then name, so install ordering is deterministic - [revision_controller.go:buildComponentList]
- A revision whose content ID matches the latest recorded revision is not re-created - [revision_controller.go:mergeRevisions]
- More than 16 revisions is a non-retryable error: pruning cannot be done safely automatically and the condition needs manual intervention - [revision_controller.go:reconcile]
- Only the newest revision is retained in status once it is the current revision; older ones are dropped - [revision_controller.go:reconcile]
- `INFRASTRUCTURE_NAME` is always substituted with the cluster `Infrastructure`'s infrastructure name - [revision_controller.go:generateDesiredRevision]
- `spec.unmanagedCustomResourceDefinitions` read from the `ClusterAPI` singleton is passed to `revisiongenerator.NewRenderedRevision` as the unmanaged CRD set, which is what later makes the installer replace those CRDs with `CompatibilityRequirement` objects - [revision_controller.go:generateDesiredRevision]
- `TLS_MIN_VERSION`, `TLS_CIPHER_SUITES`, and `TLS_CURVE_PREFERENCES` are derived from the TLS options passed to `SetupWithManager` and substituted into provider manifests - [revision_controller.go:SetupWithManager]
- A missing platform status or infrastructure name means the revision waits on external input rather than failing - [revision_controller.go:generateDesiredRevision]
- Every generated revision is validated through `installer.ValidateRevision` before being recorded - [revision_controller.go:generateDesiredRevision]
- A failed ClusterOperator status write is returned as an error even when reconcile succeeded, deliberately forcing a requeue so the status is published - [revision_controller.go:Reconcile]
- `status.observedRevisionGeneration` is set to the `ClusterAPI` generation at write time - [revision_controller.go:writeRevisions]
- When the current revision is already up to date the result carries `r.ReleaseVersion` as the operator version, so the ClusterOperator `versions` entry records the release that is installed - [revision_controller.go:reconcile]
- The `ClusterOperator` watch fires on changes to the fields this controller owns, including `versions`, and re-maps to the `ClusterAPI` singleton - [revision_controller.go:SetupWithManager], [../../operatorstatus/watch_predicates.go:OwnedVersions]
- The `Infrastructure` watch only enqueues once `status.platformStatus` and `status.infrastructureName` are populated, either on create or on the transition from not-ready to ready - [revision_controller.go:infrastructureReadyPredicate]

## Side Effects

- Patches `ClusterAPI.status` with `desiredRevision`, `revisions`, and `observedRevisionGeneration` using server-side apply with forced ownership - [revision_controller.go:writeRevisions]
- Reads the `ClusterAPI` singleton and the cluster `Infrastructure` - [revision_controller.go:reconcile]
- Writes this controller's sub-conditions on the `cluster-api` `ClusterOperator` - [revision_controller.go:Reconcile]
- Publishes the release version on the `cluster-api` `ClusterOperator` once the current revision is up to date - [revision_controller.go:reconcile]

## Verification

- Run: `make unit TEST_DIRS="./pkg/controllers/revision/..."`
