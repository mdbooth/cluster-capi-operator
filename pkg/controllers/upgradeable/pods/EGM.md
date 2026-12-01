# Upgradeable Pods

## Overview

Shared plumbing for the two short-lived assessment pods that the Upgradeable
controller runs: the payload image extractor and the compatibility requirements
creator. Both execute only code shipped in the current operator image, mount the
target release and provider images as data, and write a deterministic failure
detail to their termination message so the controller can report why an
assessment failed.

This package owns the pod entrypoint contract — argument parsing, API client
construction, retry loop, terminal error classification, assessment labels, and
the shared cluster-scoped owner reference.

## Interface

- `AssessmentLabels(current, target string) map[string]string`: labels identifying all resources belonging to one assessment - [common.go:AssessmentLabels]
- `CurrentVersionLabel`, `TargetVersionLabel`, `ManagedLabel`, `ManagedLabelValue`: assessment label keys and value - [common.go:CurrentVersionLabel]
- `Namespace`, `ImagesConfigMapName`, `ExtractorPodName`, `RequirementsPodName`: fixed identities shared with the controller - [common.go:Namespace]
- `Run(ctx, name, args, step) error`: entrypoint wrapper that parses `currentVersion targetVersion`, builds a client, and runs the step - [common.go:Run]
- `Loop(ctx, log, step) error`: retries transient failures with bounded exponential backoff - [common.go:Loop]
- `OwnerReference(ctx, c) (metav1.OwnerReference, error)`: resolves the shared cluster-scoped owner - [common.go:OwnerReference]
- `Terminal(err) error` / `IsTerminal(err) bool`: mark and detect errors that must not be retried in-process - [common.go:Terminal]
- `APIError(err) error`: classifies invalid-input and permission errors as terminal - [common.go:APIError]

## Invariants

- Exactly two positional arguments are required; anything else is an error - [common.go:Run]
- `flag.ErrHelp` is not a failure: no termination message is written and the entrypoint exits successfully - [common.go:Run]
- Any other failure writes its detail to the kubelet termination message path, because the log fallback is non-deterministic - [common.go:writeTerminationMessage]
- Terminal errors end the pod instead of being retried, leaving recovery to the controller - [common.go:IsTerminal]
- `Forbidden`, `Unauthorized`, `Invalid`, and `BadRequest` responses are terminal, since repeating the same step cannot fix permissions or invalid input - [common.go:APIError]
- The owner reference is the cluster-scoped `ClusterOperator`, because a namespaced pod cannot own cluster-scoped requirements - [common.go:OwnerReference]
- `BlockOwnerDeletion` is cleared on the owner reference so assessment cleanup never blocks deleting the operator - [common.go:OwnerReference]
- `ManagedLabelValue` is always `true`, and `AssessmentLabels` always sets the current-version, target-version, and managed labels together - [common.go:AssessmentLabels]

## Side Effects

- Writes the termination message file at the kubelet termination message path on failure - [common.go:writeTerminationMessage]
- Reads the `ClusterOperator` to build the owner reference - [common.go:OwnerReference]
- Builds a controller-runtime client from the in-cluster configuration, registering `corev1`, `configv1`, and `apiextensions.openshift.io/v1` schemes - [common.go:Run]
- Emits structured JSON logs to stderr - [common.go:Run]

## Verification

- Run: `make unit TEST_DIRS="./pkg/controllers/upgradeable/pods/..."`
