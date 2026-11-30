# Upgradeable Controller

## Overview

Reports whether the cluster can safely move to the next minor release from the
point of view of the Cluster API components. It resolves the target release
payload, runs two short-lived assessment pods (payload image extraction, then
compatibility requirement generation), reads the resulting
`CompatibilityRequirement` conditions, and publishes the `Upgradeable` condition
on the `cluster-api` `ClusterOperator`.

The assessment is deliberately split into pods so that reading an
architecture-specific payload and building requirements happens on a node that
can run the target images, using only code shipped in the current operator image.

Design notes: [docs/controllers/upgradeable.md](../../../docs/controllers/upgradeable.md).

## Interface

- `UpgradeableController`: controller struct holding the client, assessment container image, and event recorder - [upgradeable_controller.go:UpgradeableController]
- `ResultGenerator`: result generator for this controller's sub-conditions - [upgradeable_controller.go:ResultGenerator]
- `(*UpgradeableController).SetupWithManager(mgr)`: registers the controller and its watches - [upgradeable_controller.go:SetupWithManager]
- `(*UpgradeableController).Reconcile(ctx, req)`: runs the assessment and publishes every outcome - [upgradeable_controller.go:Reconcile]
- `(*UpgradeableController).reconcile(ctx) UpgradeableResult`: assessment pipeline - [reconcile.go:reconcile]
- `(*UpgradeableController).processRequirements(ctx, assessmentLabels, targetVersion) UpgradeableResult`: turns requirement verdicts into the `Upgradeable` condition - [reconcile.go:processRequirements]
- `UpgradeableResult`: `operatorstatus.ReconcileResult` carrying the assessment verdict - [result.go:UpgradeableResult]
- `(UpgradeableResult).WithUpgradeable(status, reason, message)`: attaches the `Upgradeable` condition - [result.go:WithUpgradeable]
- `resolveTarget(cv) (*configv1.Release, error)`: selects the next minor payload to assess - [target.go:resolveTarget]
- `[pods](./pods/README.md)`: shared entrypoint contract for the two assessment pods, including their labels, owner reference, and retry loop - [pods/common.go:Run]

## Invariants

- The target is the next minor `.0` release taken from `availableUpdates` and `conditionalUpdates`; patch updates and later minors are ignored - [target.go:resolveTarget]
- Among candidate targets the semantically greater version wins, so prerelease numbers order correctly - [target.go:resolveTarget]
- With no target there is nothing that could block an upgrade, so `Upgradeable` is reported `True` with reason `NoUpdate` regardless of earlier verdicts - [reconcile.go:processRequirements]
- The verdict is only published once every requirement is conclusive, because a partial result cannot represent the whole payload - [reconcile.go:processRequirements]
- A conclusive verdict requires both `Admitted` true and a `Compatible` condition that is not `Unknown` and whose `observedGeneration` is at least the requirement's generation - [reconcile.go:conclusiveVerdict]
- Conflicts are sorted before being written so status does not churn with API list order - [reconcile.go:processRequirements]
- Condition messages are truncated to 4000 characters at a rune boundary, because a message may be a log tail - [result.go:truncateConditionMessage]
- Health and the verdict are written under one server-side-apply field owner so neither write relinquishes the other's fields - [result.go:WithUpgradeable]
- Every outcome, including waiting and errors, is published, so a stale verdict cannot remain visible while the next assessment is incomplete - [upgradeable_controller.go:Reconcile]
- Assessment pods use fixed names, `RestartPolicyNever`, and a 1800 second active deadline, so terminal failures stay visible and a persistent API outage becomes a failed assessment rather than indefinite progress - [pods.go:basePod]
- Each assessment pod runs under a service account named after itself (the pod name), so the extractor and the requirements creator use distinct `upgradeable-payload-images-extractor` and `upgradeable-compatibility-requirements` service accounts - [pods.go:basePod]
- Assessment pods request the `restricted-v2` SCC through the `openshift.io/required-scc` annotation and are owned by the `cluster-api` `ClusterOperator` with `blockOwnerDeletion` cleared, so assessment cleanup never blocks deleting the operator - [pods.go:basePod]
- Pods run on the control plane node role with `system-cluster-critical` priority, matching the installer's read of architecture-specific manifests - [pods.go:basePod]
- A failed pod is deleted before the controller retries, and repeated identical failures are collapsed using a bounded fingerprint list of 32 entries - [upgradeable_controller.go:reportPodFailure]
- A missing payload images ConfigMap, or one whose labels belong to a previous assessment, means the assessment waits rather than proceeding - [reconcile.go:reconcile]
- A CRD the target payload declares it adopts is not a foreign owner and therefore not a conflict - [reconcile.go:adoptableByInstaller]
- An unmanaged CRD that is absent, or present but incompatible, is a conflict with an explicit remediation message - [reconcile.go:requirementConflicts]

## Side Effects

- Creates and deletes assessment pods in `openshift-cluster-api-operator` - [pods.go:ensureAssessmentPod]
- Emits `Warning` events with reason `AssessmentPodFailed` on failed assessment pods - [upgradeable_controller.go:reportPodFailure]
- Writes the `Upgradeable` condition and this controller's sub-conditions on the `cluster-api` `ClusterOperator` - [upgradeable_controller.go:Reconcile]
- Reads `ClusterVersion`, `ClusterOperator`, `ClusterAPI`, the payload images ConfigMap, and assessment `CompatibilityRequirement`s - [reconcile.go:reconcile]

## Verification

- Run: `make unit TEST_DIRS="./pkg/controllers/upgradeable/..."`
