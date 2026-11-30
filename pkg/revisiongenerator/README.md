# Revision Generator

## Overview

Renders Cluster API provider manifests into an `InstallerRevision`: a content-addressed,
reproducible snapshot of the objects the operator will apply to the cluster. Manifests are
read from provider images (see [`../providerimages/README.md`](../providerimages/README.md)),
variable-substituted, labelled as operator-managed, hashed, and then given a revision name
and index.

The package is the single source of truth for two things: the **content ID** (a hash that
identifies a revision's exact rendered content) and the **revision name** derived from it.
`pkg/controllers/installer` and `pkg/controllers/revision` use it to decide whether a new
revision is needed.

## Interface

- `RenderedRevision` — content-addressed rendered content: `ContentID()`, `Components()`, `UnmanagedCRDs()`, `ForInstall(releaseVersion, revisionIndex)` [revision.go:RenderedRevision]
- `InstallerRevision` — a `RenderedRevision` with identity: `RevisionName()`, `RevisionIndex()`, `ToAPIRevision()` [revision.go:InstallerRevision]
- `RenderedComponent` — one provider component with parsed manifests: `Name()`, `Objects()` [revision.go:RenderedComponent]
- `NewRenderedRevision(profiles []providerimages.ProviderImageManifests, opts ...revisionRenderOption) (RenderedRevision, error)` [revision.go:NewRenderedRevision]
- `NewInstallerRevisionFromAPI(apiRev operatorv1.ClusterAPIInstallerRevision, profiles, opts...) (InstallerRevision, error)` — re-renders an API revision and verifies its content ID [revision.go:NewInstallerRevisionFromAPI]
- `RevisionsToApplyConfig(revs []operatorv1.ClusterAPIInstallerRevision) ([]operatorv1apply.ClusterAPIInstallerRevisionApplyConfiguration, error)` [revision.go:RevisionsToApplyConfig]
- Options: `WithManifestSubstitutions(map[string]string)` (merging, later wins) and `WithUnmanagedCRDs([]string)` (replacing) [revision.go:WithManifestSubstitutions], [revision.go:WithUnmanagedCRDs]
- `ManagedLabelKey` — `capi-operator.openshift.io/managed-by`, set to the component name on every rendered object [transform.go:ManagedLabelKey]
- Adoption controls: `AdoptExistingAnnotation` (`capi-operator.openshift.io/adopt-existing`), `AdoptExistingAlways`, `AdoptExistingNever`, `ValidateAdoptExistingAnnotation`, `ErrInvalidAdoptExistingAnnotation` [validate.go:AdoptExistingAnnotation], [validate.go:ValidateAdoptExistingAnnotation], [validate.go:ErrInvalidAdoptExistingAnnotation]

## Invariants

- `ContentID()` is a SHA-256 over each component's content ID plus the JSON-encoded
  substitutions and unmanaged CRD list; it is computed once and cached
  [revision.go:renderedRevision.ContentID]. It is documented as opaque — callers must not
  depend on the algorithm [revision.go:RenderedRevision].
- A component's content ID hashes only its marshalled rendered objects; the component `name`,
  `imageRef` and `profile` are not part of the hash, so an image-reference-only change whose
  rendered objects stay byte-identical leaves `ContentID()` unchanged
  [revision.go:renderedComponent.contentID].
- Substitutions are always hashed in the revision content, even when unused, so that changing
  them produces a different content ID [revision.go:renderedRevision.ContentID].
- Substitutions are serialised sorted by key and unmanaged CRDs are sorted and deduplicated,
  so identical inputs always hash identically [revision.go:substitutionsFromMap],
  [revision.go:orderedCRDList].
- `NewInstallerRevisionFromAPI` matches API components to profiles by
  `(Source.Image.Ref, Source.Image.Profile)` and fails with `errProviderProfileNotFound` if a
  component has no profile [revision.go:NewInstallerRevisionFromAPI].
- `NewInstallerRevisionFromAPI` fails with `errContentIDMismatch` unless the re-rendered content
  ID equals `apiRev.ContentID`; the revision name and index are taken verbatim from the API
  revision [revision.go:NewInstallerRevisionFromAPI].
- `NewInstallerRevisionFromAPI` prepends the options derived from the API revision
  (`WithManifestSubstitutions` from `apiRev.ManifestSubstitutions`, `WithUnmanagedCRDs` from
  `apiRev.UnmanagedCustomResourceDefinitions`) ahead of the caller's options, so caller options
  override the recorded values: a caller substitution with the same key wins, and a
  caller-supplied unmanaged CRD list replaces the API revision's list entirely
  [revision.go:NewInstallerRevisionFromAPI].
- `ForInstall` is idempotent on an `InstallerRevision`: the implementation ignores
  `releaseVersion` and `revisionIndex` and returns the receiver, so re-stamping an
  already-identified revision is a no-op [revision.go:installerRevision.ForInstall].
- Revision names have the form `<releaseVersion>-<contentID[:8]>-<index>`, are capped at 255
  characters, and truncate the release version (never the suffix) when too long
  [revision.go:buildRevisionName].
- `WithUnmanagedCRDs` replaces rather than merges, because unmanaged CRDs change over time;
  `WithManifestSubstitutions` merges with later calls overriding earlier values
  [revision.go:WithUnmanagedCRDs], [revision.go:WithManifestSubstitutions].
- Every rendered object receives the `managed-by` label; existing labels are preserved
  [transform.go:transformObject].
- `adopt-existing` only accepts `always` or `never`; any other value fails validation with a
  controller-runtime *terminal* error so the reconcile is not retried
  [validate.go:ValidateAdoptExistingAnnotation].
- Validation runs over every object of every component before the revision is returned
  [validate.go:validateRenderedRevision].
- Changes to `transformYaml` or `transformObject` that are **not** driven by an API revision
  change are breaking: they mutate the content ID without the revision being updated, so the
  operator can no longer reconcile the old revision [transform.go:transformYaml].
- Unmanaged CRDs are intentionally *not* required to appear in the revision, so a CRD can be
  marked unmanaged before an upgrade that would otherwise adopt it
  [validate.go:validateRenderedRevision].

## Side Effects

- Reads each provider image's `manifests.yaml` from disk via `ProviderImageManifests.Manifests()`
  [revision.go:newRenderedComponent].
- `envsubst.Eval` expands `${VAR}` references, preferring caller substitutions and falling back
  to a built-in map (`EXP_BOOTSTRAP_FORMAT_IGNITION=true`, everything else empty)
  [transform.go:transformYaml], [transform.go:envSubstSubstitutions].
- Rewrites occurrences of the profile's `SelfImageRef` to the profile's `ImageRef` in the raw
  YAML text [transform.go:transformYaml].
- Mutates the caller-visible object set: labels are applied to the unmarshalled objects
  [transform.go:transformObject].
- No cluster access; the package never creates or patches resources.

## Verification

```sh
make unit TEST_DIRS="./pkg/revisiongenerator/..."
```
