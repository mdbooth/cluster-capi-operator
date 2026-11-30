# Upgradeable Compatibility Requirements

## Overview

Entrypoint of the `upgradeable-compatibility-requirements` assessment pod. It
reads the Cluster API manifests shipped in the provider images of the next minor
release payload, builds one `CompatibilityRequirement` per target CRD, and
converges the assessment's requirement set in the cluster through server-side
apply. The Upgradeable controller then reads the resulting conditions to decide
whether an upgrade is blocked.

The binary is built into the operator image (`bin/upgradeable-compatibility-requirements`)
and executed by the operator's own assessment pod.

## Interface

- `Run(ctx, args) error`: pod entrypoint; delegates to `pods.Run` with the provider image mount root - [command.go:Run]
- `Step(ctx, c, current, target, root) error`: converges the requirement set for one assessment - [command.go:Step]
- `DiscoverCRDs(root) (map[string]*apiextensionsv1.CustomResourceDefinition, error)`: collects CRDs from the provider image volumes - [command.go:DiscoverCRDs]
- `BuildRequirement(crd) (*openshiftapiextensionsv1.CompatibilityRequirement, error)`: builds a requirement from one CRD - [command.go:BuildRequirement]
- `RequirementName(crdName) string`: derives the requirement name from a CRD name, falling back to a hash when the name would be too long - [command.go:RequirementName]
- `RequirementNamePrefix`: name prefix `capi-operator-upgradeable-` for every assessment requirement - [command.go:RequirementNamePrefix]

## Invariants

- Requirement names are prefixed with `RequirementNamePrefix`, so assessment requirements are distinguishable from installer-created ones - [command.go:RequirementNamePrefix]
- When the prefix plus the CRD name exceeds `validation.DNS1123SubdomainMaxLength`, the name becomes the prefix plus a SHA-256 of the CRD name, because truncating could make distinct CRD names collide - [command.go:RequirementName]
- `Step` deletes stale assessment requirements first, then polls once a second until every expected requirement still terminating has finished deleting, because applying to a requirement an earlier pass deleted would leave the assessment without a verdict; a deletion that never completes is a terminal error - [command.go:waitForExpected]
- The `adopt-existing: always` annotation is copied from the assessed CRD manifest onto the requirement annotation, which is what makes the Upgradeable controller treat that CRD as adoptable by the installer rather than as a foreign owner - [command.go:adoptionAnnotations], [../../reconcile.go:adoptableByInstaller]
- The requirement set converges to exactly the target payload's CRD set: requirements outside the expected set are deleted before the expected ones are applied - [command.go:Step]
- With no target version there is no payload to read, so the requirement set converges to empty and no owner reference is resolved - [command.go:Step]
- Every profile is parsed before anything is published, so malformed YAML in a later profile cannot leave a partially created set - [command.go:Step]
- Requirements compare every served API version, not just the storage version - [command.go:BuildRequirement]
- Requirements use `CustomResourceDefinitionSchemaValidation.Action: Warn`, so incompatibility is observable without blocking the CRD changes needed to remediate it; upgrade blocking is the Upgradeable condition's job - [command.go:BuildRequirement]
- Requirements are applied with `client.Apply` and forced ownership, so replay after an ambiguous API failure repairs the labels identifying the assessment - [command.go:Step]
- Duplicate CRD names across profiles resolve deterministically by sorting profile names before reading - [command.go:DiscoverCRDs]
- A provider image with no Cluster API manifests is skipped rather than treated as an error - [command.go:DiscoverCRDs]
- A missing provider image mount root is not an error, because a payload may legitimately ship no provider images - [command.go:DiscoverCRDs]

## Side Effects

- Reads the mounted provider image directories under the given root - [command.go:DiscoverCRDs]
- Creates, updates, and deletes `CompatibilityRequirement` objects through server-side apply with field owner `UpgradeableCompatibilityRequirements` - [command.go:Step]
- Reads and sets an owner reference from the `ClusterOperator` - [command.go:Step]
- Writes the pod termination message on failure through `pods.Run` - [command.go:Run]

## Verification

- Run: `make unit TEST_DIRS="./pkg/controllers/upgradeable/pods/create-requirements/..."`
- Run: `make build` to build the `bin/upgradeable-compatibility-requirements` binary
