# manifests-gen

## Overview

Standalone transformer that converts upstream Cluster API provider manifests
(plain kustomize output) into the OpenShift-compatible form the operator
installs. Given a kustomize directory, it renders the resources, rewrites the
OpenShift-hostile parts (cert-manager → service-ca, resource limits, image
registry assumptions, cluster-scoped leftovers), adds
`ValidatingAdmissionPolicy` guards for infrastructure cluster resources, and
writes one *profile directory* containing `manifests.yaml` plus `metadata.yaml`
(optionally `manifests-summary.yaml`).

The tool has two consumers, in order of importance:

1. **Forked Cluster API provider repositories** — the primary usage. Each fork
   vendors the tool as a Go module under `openshift/tools/` and runs it from an
   `ocp-manifests` target in `openshift/Makefile` with the working directory set
   to `openshift/tools`; rebasebot regenerates and commits the result on every
   rebase [`../hack/rebasebot-hook-scripts/generate-ocp-manifests.sh:main`]. The
   provider-side wiring is part of the provider contract, documented in
   [`../docs/provider-contract.md:Invoking manifests-gen`].
2. **This repository itself** — the operator's own `default` and `aws` profiles,
   generated from `ocp-manifests-input/` and `admission-policies/`
   [`../Makefile:ocp-manifests`].

## Interface

### Consumer wiring (provider forks — primary usage)

Every provider fork follows the same shape. The pieces below are the contract;
anything a provider adds on top is provider-specific kustomize input.

- **Directory layout**: `openshift/` holds `Makefile`, `kustomization.yaml`,
  `provider-version.mk` and the generated `capi-operator-manifests/`;
  `openshift/tools/` is a *separate Go module* (`go.mod`, `go.sum`, `tools.go`,
  `vendor/`) whose only purpose is to pin and vendor this tool.
- **Acquisition**: the tools module requires
  `github.com/openshift/cluster-capi-operator/manifests-gen` at a Go
  pseudo-version, and a build-tagged blank import in `tools.go` keeps it in the
  module graph. It is then executed as
  `cd tools && go run ./vendor/github.com/openshift/cluster-capi-operator/manifests-gen/`
  — that is, the **committed vendor tree runs, not the module cache**, so the
  vendored copy is the effective version. Building `tools/bin/manifests-gen` and
  running that binary is equivalent as long as the working directory is still
  `openshift/tools`.
- **Working directory**: `openshift/tools`, always. Every path flag is resolved
  against the process working directory [`manifests-gen/main.go:kustomize-dir`],
  so the provider values are `--manifests-path ../capi-operator-manifests` (a
  sibling of `tools/`) and `--kustomize-dir ../../openshift` (two levels up).
  `--kustomize-dir=openshift` is *wrong* from this directory.
- **The kustomize overlay** at `openshift/kustomization.yaml` must reference this
  module's kustomize `Component` and the upstream provider base, and must
  rewrite every container image (see [The kustomize Component](#the-kustomize-component)
  and the registry invariant below). The canonical example is in
  [`../docs/provider-contract.md:Invoking manifests-gen`].
- **Provider version**: `--attribute version` is fed from
  `openshift/provider-version.mk`, which rebasebot writes from the upstream
  release tag [`../hack/rebasebot-hook-scripts/generate-ocp-manifests.sh:main`].
  A rebase that bumps the provider but does not regenerate leaves `metadata.yaml`
  stale and the provider's verify target red.
- **Updating the pinned tool**: providers call a local `update-manifests-gen`
  target that re-floats the requirement to `@main` and re-vendors; rebasebot
  invokes it via [`../hack/rebasebot-hook-scripts/update-ocp-manifests-gen.sh:main`].
  Because the target floats rather than pins a tag, the vendored snapshot is
  routinely behind this module and may lack recently added flags — that is the
  normal state, not a bug.
- **Verification**: providers regenerate and diff
  (`verify-ocp-manifests` → `ocp-manifests` + `verify-diff.sh`), which fails on
  any changed or untracked file in the worktree. Their root `make verify` does
  not include it, and no provider CI config in-tree runs it, so generation is
  normally driven by rebasebot and by an external job.

The OpenShift provider forks that consume the tool this way are
`cluster-api` (the `core` provider bundle: `--attribute type=core`,
`--install-order 10`, `--protect-cluster-resource cluster`) and
`cluster-api-provider-aws`, `-azure`, `-gcp`, `-ibmcloud`, `-nutanix`,
`-openstack`, `-vsphere` (`--attribute type=infrastructure`,
`--install-order 20`, one platform each — `PowerVS` for `-ibmcloud` — and
`--protect-cluster-resource` set to that provider's cluster CRD singular, e.g.
`awscluster` or `ibmpowervscluster`). `cluster-api` and
`cluster-api-provider-aws` are also the only two that wire the embedded
transformers and pass `--manifests-summary`; the remaining providers rely on the
`--protect-cluster-resource` protection policy instead of excluding CRDs.

### In-tree usage (this repository — secondary)

- `make manifests-gen` builds the binary into `bin/` from in-tree source
  [`../Makefile:manifests-gen`].
- `make ocp-manifests` runs it twice from the *repository root* (not
  `openshift/tools`): profile `default` over `./ocp-manifests-input/default` with
  `--preserve-resource-requests`, `--install-order 30` and a `--self-image-ref`,
  and profile `aws` over `./admission-policies/aws` with `--platform AWS`
  [`../Makefile:ocp-manifests`]. This is the only consumer that uses
  `--profile-name` to produce more than one profile.
- The outputs in `capi-operator-manifests/` are committed, diff-verified by
  `make verify-ocp-manifests` through the `verify-%` pattern
  [`../Makefile:verify-%`], and shipped in the operator image
  [`../Dockerfile.rhel:capi-operator-manifests`]. The operator then reads them
  back as ordinary provider profiles
  [`../pkg/providerimages/providerimages.go:ScanProviderImages`].

### Command line

All path flags are resolved against the process working directory, so the same
command line means different directories depending on where it is run from;
see [Consumer wiring](#consumer-wiring-provider-forks--primary-usage) for the
provider-specific values.

| Flag | Required | Default | Effect |
| --- | --- | --- | --- |
| `--manifests-path` | yes | — | Output root; each profile is written to `<manifests-path>/<profile-name>/` [`manifests-gen/main.go:manifests-path`] |
| `--profile-name` | no | `default` | Profile subdirectory name, e.g. `featuregate-foo`; only the in-tree consumer uses values other than `default` [`manifests-gen/main.go:profile-name`] |
| `--kustomize-dir` | yes | — | Directory containing the `kustomization.yaml` to render, relative to the working directory [`manifests-gen/main.go:kustomize-dir`] |
| `--name` | yes | — | Provider name, e.g. `cluster-api-provider-aws`; written to `metadata.yaml` [`manifests-gen/main.go:name`] |
| `--platform` | no | — | OpenShift platform type; must be one of `allowedPlatformTypes`; written to `metadata.yaml` as `ocpPlatform` [`manifests-gen/main.go:platform`] |
| `--protect-cluster-resource` | no | — | Singular name of the cluster resource this provider owns, e.g. `awscluster`; selects the CRD that gets a deletion-protection `ValidatingAdmissionPolicy`. When unset, auto-detects [`manifests-gen/main.go:protect-cluster-resource`] |
| `--self-image-ref` | no | — | Image reference substituted with the provider release image at install time [`manifests-gen/main.go:self-image-ref`] |
| `--install-order` | no | `0` | Lower values install first; written to `metadata.yaml` as `installOrder` and used to order revisions [`manifests-gen/main.go:install-order`] |
| `--preserve-resource-requests` | no | `false` | Keep declared CPU/memory requests instead of replacing them with the defaults [`manifests-gen/main.go:preserve-resource-requests`] |
| `--manifests-summary` | no | `false` | Also emit `manifests-summary.yaml` [`manifests-gen/main.go:manifests-summary`] |
| `--attribute` | no | — | `key=value` provider attribute; repeatable, collected into a map and written to `metadata.yaml`; informational only [`manifests-gen/main.go:attributeFlags`] |

### Pipeline (in execution order)

- `generateManifests` — orchestrates the run and writes all outputs [`manifests-gen/generate.go:generateManifests`]
- `generateKustomizeResources` — renders `--kustomize-dir` with kustomize and converts every resource to `*unstructured.Unstructured` [`manifests-gen/generate.go:generateKustomizeResources`]
- `processObjects` — the transformation switch, keyed on API group then kind [`manifests-gen/customizations.go:processObjects`]
- `findWebhookServiceSecretName` — maps webhook service name → cert secret name via `Certificate` → `cert-manager.io/inject-ca-from` annotations [`manifests-gen/customizations.go:findWebhookServiceSecretName`]
- `customizeDeployment` — Deployment rewrite (priority class, proxy annotation, resources, image registry check) [`manifests-gen/customizations.go:customizeDeployment`]
- `resourceRequests` — default/merge CPU+memory requests [`manifests-gen/customizations.go:resourceRequests`]
- `replaceCertManagerAnnotations` — `cert-manager.io/inject-ca-from` → `service.beta.openshift.io/inject-cabundle: "true"` [`manifests-gen/customizations.go:replaceCertManagerAnnotations`]
- `replaceCertMangerServiceSecret` — adds `service.beta.openshift.io/serving-cert-secret-name` [`manifests-gen/customizations.go:replaceCertMangerServiceSecret`]
- `generateInfraClusterProtectionPolicy` — builds the `ValidatingAdmissionPolicy` + binding pair [`manifests-gen/customizations.go:generateInfraClusterProtectionPolicy`]
- `handleAggregateClusterRole` — suppresses `rules` on aggregate ClusterRoles [`manifests-gen/customizations.go:handleAggregateClusterRole`]
- `writeManifests`, `writeMetadata`, `writeManifestsSummary` — output writers [`manifests-gen/generate.go:writeManifests`]
- `getKind`, `getGroup`, `convert`, `mustConvert` — scheme helpers [`manifests-gen/util.go:convert`]

### Outputs

| Path | Content |
| --- | --- |
| `<manifests-path>/<profile-name>/manifests.yaml` | `---`-separated resources, mode `0600` [`manifests-gen/generate.go:manifestsFilename`] |
| `<manifests-path>/<profile-name>/metadata.yaml` | `providermetadata.ProviderMetadata` [`manifests-gen/generate.go:metadataFilename`] |
| `<manifests-path>/<profile-name>/manifests-summary.yaml` | Only with `--manifests-summary`; sorted `kind`/`apiVersion`/`namespace`/`name` list [`manifests-gen/generate.go:manifestsSummaryFilename`] |

The profile directory is created if absent and existing files are truncated, but
stale files are **not** pruned, so consumers commit the output and verify it by
diff rather than trusting the directory contents. `${...}` placeholders that the
input kustomization contributes (for example `${TLS_MIN_VERSION}` in provider
overlays) are emitted verbatim; they are substituted later by the operator's
revision generator.

`metadata.yaml` is what the operator keys on: `name`, `ocpPlatform` (empty means
platform-independent), `installOrder`, `selfImageRef`, and opaque `attributes`
[`manifests-gen/providermetadata/metadata.go:ProviderMetadata`,
`manifests-gen/providermetadata/metadata.go:MatchesPlatform`]. Revisions are
sorted by `installOrder` before they are applied
[`../pkg/controllers/revision/revision_controller.go:Reconcile`].

### The kustomize Component

`kustomization.yaml` and `kustomize-values.yaml` in this directory are a
kustomize `Component` that consumers include from their own overlay
[`manifests-gen/kustomization.yaml:replacements`]. They are part of the
published contract, not internal files: `go mod vendor` copies them into the
consumer's `openshift/tools/vendor/...`, and the consumer's
`openshift/kustomization.yaml` references that vendored path as a component.

The component namespaces every namespaced object to `openshift-cluster-api`,
scopes webhook `namespaceSelector`s, forces `imagePullPolicy: IfNotPresent`,
marks Secrets `local-config` so they are not emitted, and adds the `required-scc`
and workload-management pod annotations. Its values come from
[`manifests-gen/kustomize-values.yaml:local-config`], a local-only ConfigMap so
kustomize never emits it.

A consumer that does not vendor this module must substitute the component path
dynamically (for example via `go list -m -f '{{.Dir}}'`), but every provider fork
vendors it.

### Files in this directory

- `main.go` — flags, validation, scheme registration, transform YAML `embed` [`manifests-gen/main.go:embed`]
- `generate.go` — kustomize invocation and output writers
- `customizations.go` — resource transformations
- `util.go` — object helpers
- `customizations_test.go` — table-driven tests for the transformations
- `kustomization.yaml`, `kustomize-values.yaml` — the consumer-facing kustomize `Component`
- `transformers/exclude-resources.yaml`, `transformers/rename-resources.yaml` — optional kustomize transformers embedded via `//go:embed transformers/*.yaml` so `go mod vendor` copies them into consumer repos [`manifests-gen/main.go:embed`]
- [providermetadata](./providermetadata/README.md) — the `metadata.yaml` schema shared with the operator

### Embedded transformers (`transformers/`)

Both files are ConfigMaps annotated `config.kubernetes.io/function` that kustomize
runs as a pinned starlark KRM container — so generation requires a container
runtime and network access. Each one is a no-op unless the resource list it
receives also contains a config ConfigMap, supplied by the provider overlay:

| Transformer | Config ConfigMap | `data` key | Line format |
| --- | --- | --- | --- |
| `exclude-resources.yaml` | `exclude-resources-config` | `excludeCRDs` | `plural.group`, e.g. `machinepools.cluster.x-k8s.io` [`manifests-gen/transformers/exclude-resources.yaml:parse_exclude_crds`] |
| `rename-resources.yaml` | `rename-resources-config` | `renameResources` | `apiGroup/Kind/oldName=newName`, e.g. `rbac.authorization.k8s.io/ClusterRole/manager-role=openshift-manager-role` [`manifests-gen/transformers/rename-resources.yaml:parse_renames`] |

- `exclude-resources` drops the named CRDs, then cascades the removal into
  webhook configurations (a configuration whose webhooks all reference excluded
  resources is removed) and into `ClusterRole` rules
  [`manifests-gen/transformers/exclude-resources.yaml:find_config`].
- `rename-resources` renames matching objects and rewrites references to them:
  `roleRef.name` in `ClusterRoleBinding`/`RoleBinding`, `ServiceAccount`
  subjects, and `clientConfig.service.name` in webhook configurations
  [`manifests-gen/transformers/rename-resources.yaml:find_config`].
- The config ConfigMap stays in the resource list, and `processObjects` does not
  drop core-group `ConfigMap`s, so the provider must mark the config
  `config.kubernetes.io/local-config: "true"` to keep it out of the emitted
  `manifests.yaml` [`manifests-gen/customizations.go:processObjects`,
  `manifests-gen/kustomize-values.yaml:local-config`].
- Both transformers are optional: `cluster-api` and `cluster-api-provider-aws`
  use them (aws to drop 20 CRDs and rename its manager role), the other provider
  forks do not.

## Invariants

- `--kustomize-dir`, `--manifests-path`, and `--name` are mandatory; missing
  values are joined into one error and the process exits 1
  [`manifests-gen/main.go:validateFlags`].
- `--platform` must be a member of `allowedPlatformTypes`; any other value is
  rejected before any work happens [`manifests-gen/main.go:allowedPlatformTypes`].
- `--manifests-path` and `--kustomize-dir` are always interpreted relative to the
  process working directory, never relative to the binary or the overlay
  [`manifests-gen/main.go:kustomize-dir`]. Provider forks therefore depend on
  being invoked with `openshift/tools` as cwd.
- A consumer's `openshift/kustomization.yaml` must include this module's
  `Component`; without it the rendered objects keep the provider's own namespace
  and lack the pull-policy, SCC and webhook-scoping changes
  [`manifests-gen/kustomization.yaml:replacements`].
- Every container image must resolve to registry `registry.ci.openshift.org`,
  otherwise the run fails: other images would not be substituted at install time
  [`manifests-gen/customizations.go:expectedRegistry`]. This is why every provider
  overlay carries an `images:` rewrite.
- Container resource **limits are always cleared**; requests default to `10m`
  CPU / `50Mi` memory unless `--preserve-resource-requests` merges the declared
  requests over those defaults [`manifests-gen/customizations.go:resourceRequests`].
- `priorityClassName: system-cluster-critical` is forced on every Deployment, and
  `terminationMessagePolicy: FallbackToLogsOnError` on every container
  [`manifests-gen/customizations.go:customizeDeployment`].
- The proxy-injection annotation `capi-operator.openshift.io/inject-proxy` is
  added to the pod template only when absent *and* a container is literally named
  `manager`; providers with other container names must set it upstream
  [`manifests-gen/customizations.go:proxyInjectAnnotation`].
- Emitted resource set is filtered, not merely rewritten:
  `Namespace` objects and `Secret`s without a `-kubeconfig` suffix are dropped,
  and the whole `cert-manager.io` group is dropped
  [`manifests-gen/customizations.go:processObjects`].
- A `ClusterRole` carrying both `aggregationRule` and non-empty `rules` is a hard
  error, because the aggregation controller would overwrite `rules` and create a
  reconciliation loop with boxcutter; an empty `rules` field is suppressed with a
  stderr warning [`manifests-gen/customizations.go:handleAggregateClusterRole`].
- The protection policy is generated when either `--protect-cluster-resource`
  equals the CRD's singular name, or the flag is unset and the CRD is in group
  `infrastructure.cluster.x-k8s.io` with a plural name ending in `clusters`
  [`manifests-gen/customizations.go:processObjects`].
- Generated policies are named `openshift-cluster-api-protect-<singular>`, use
  `FailurePolicy: Fail`, deny `DELETE` when
  `oldObject.metadata.name == params.status.infrastructureName`, take
  `config.openshift.io/v1 Infrastructure/cluster` as their param, and bind only
  to namespace `openshift-cluster-api` [`manifests-gen/customizations.go:generateInfraClusterProtectionPolicy`].
- The emitted `ValidatingAdmissionPolicy` must have its `status` field stripped,
  and both policy and binding must have GVK set from the scheme before
  serialization [`manifests-gen/customizations.go:stripStatus`].
- kustomize runs with plugin restrictions lifted and KRM containers executed as
  the current user (`AsCurrentUser`), which is required for nested rootless
  podman in OpenShift CI [`manifests-gen/generate.go:generateKustomizeResources`].
- Output files are truncated on open (`O_TRUNC`), so a rerun is deterministic; the
  summary is sorted before writing to keep diffs stable
  [`manifests-gen/generate.go:writeManifestsSummary`].
- `metadata.yaml` is produced only from flags; there is no provider-supplied
  metadata input file [`manifests-gen/generate.go:writeMetadata`].

## Side Effects

- Creates `<manifests-path>/<profile-name>` with mode `0755`
  [`manifests-gen/generate.go:generateManifests`].
- Writes/truncates `manifests.yaml`, `metadata.yaml`, and optionally
  `manifests-summary.yaml`, all mode `0600`; files from earlier runs that are no
  longer produced are left untouched.
- Executes kustomize against the on-disk filesystem, including container-based
  KRM function plugins, so generation touches the network and the container
  runtime [`manifests-gen/generate.go:generateKustomizeResources`].
- Panics (not error-returns) on scheme conversion failures:
  `mustConvert`, `stripStatus`, `setTypeMetadataFromScheme`
  [`manifests-gen/util.go:mustConvert`, `manifests-gen/customizations.go:setTypeMetadataFromScheme`].
- Emits progress lines to stdout (`Processing provider …`) and the
  aggregate-ClusterRole warning to stderr
  [`manifests-gen/customizations.go:handleAggregateClusterRole`].

## Verification

Transformations are covered by table-driven Go tests in this package:

```bash
make build                                            # builds bin/manifests-gen
make unit TEST_DIRS="./manifests-gen/..."             # customizations_test.go
```

The in-tree profiles are exercised end to end by `make ocp-manifests`, which
runs `./bin/manifests-gen` twice (a `default` profile and an `aws` platform
profile) over `ocp-manifests-input/` and `admission-policies/aws` into
`capi-operator-manifests/`, and by `make verify-ocp-manifests`, which regenerates
and then asserts the worktree is unchanged
[`../Makefile:ocp-manifests`, `../Makefile:verify-%`].

Provider forks verify their own output the same way — regenerate, then diff —
in their `openshift/Makefile`; that check is not part of their root `make verify`,
so stale provider manifests are caught by the rebasebot hook or the downstream CI
job rather than locally.
