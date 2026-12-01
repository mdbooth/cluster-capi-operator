# Admission Policy Test Support

## Overview

Home of the helpers used to exercise the operator's ValidatingAdmissionPolicy (VAP) manifests
inside `envtest`. This directory contains **no production code**: the only Go package beneath it
is `testutils`, which is test-only and therefore intentionally has no contract file of its own
(see the exclusion in the bootstrap rules). Because the package is imported solely by Ginkgo
suites, treat every symbol below as test infrastructure, not as a runtime dependency.

Consumed by `pkg/controllers/machinesync` and `pkg/controllers/machinesetsync` suites.

## Interface

- Profile names `DefaultProfile` (`default`) and `AWSProfile` (`aws`) [testutils/util.go:DefaultProfile], [testutils/util.go:AWSProfile]
- `EnvTestWithAuditPolicy(policyYaml string, env *envtest.Environment)` — augments an `envtest.Environment` so api-server audit logging captures VAP decisions [testutils/util.go:EnvTestWithAuditPolicy]
- `MachineAPIMachineUpdateAuditPolicy`, `ClusterAPIMachineUpdateAuditPolicy` — ready-made audit policies for Machine API and Cluster API `Machine` UPDATEs [testutils/util.go:MachineAPIMachineUpdateAuditPolicy], [testutils/util.go:ClusterAPIMachineUpdateAuditPolicy]
- `LoadAdmissionPolicyProfiles() map[string][]client.Object` — loads the generated policies for both profiles [testutils/util.go:LoadAdmissionPolicyProfiles]
- Sentinel-validation helpers: `SentinelValidationExpression`, `AddSentinelValidation`, `VerifySentinelValidation`, `SetSentinelValidationLabel` [testutils/util.go:SentinelValidationExpression], [testutils/util.go:AddSentinelValidation], [testutils/util.go:VerifySentinelValidation], [testutils/util.go:SetSentinelValidationLabel]
- `UpdateVAPBindingNamespaces(binding, paramNamespace, targetNamespace)` [testutils/util.go:UpdateVAPBindingNamespaces]
- `WarningCollector` (`HandleWarningHeaderWithContext`, `Messages`, `Reset`) and `SetupClientWithWarningCollector(cfg, scheme)` [testutils/util.go:WarningCollector], [testutils/util.go:SetupClientWithWarningCollector]
- `StartVAPStatusController(ctx, cfg, scheme) (func(), error)` plus `Controller`, `NewController`, `ControllerName` (`validatingadmissionpolicy-status`) [testutils/vap_status_controller.go:StartVAPStatusController], [testutils/vap_status_controller.go:NewController], [testutils/vap_status_controller.go:ControllerName]

## Invariants

- `LoadAdmissionPolicyProfiles` resolves manifests at a path relative to the calling test binary
  (`../../../capi-operator-manifests/<profile>/manifests.yaml`), so it only works from the
  controller test packages at their current depth [testutils/util.go:LoadAdmissionPolicyProfiles].
- Only `ValidatingAdmissionPolicy` and `ValidatingAdmissionPolicyBinding` objects are returned;
  every other decoded object is dropped [testutils/util.go:LoadAdmissionPolicyProfiles].
- These helpers assert with Ginkgo (`Expect`, `By`, `Eventually`), so they require a running
  Ginkgo spec — they cannot be used from plain `go test` [testutils/util.go:LoadAdmissionPolicyProfiles],
  [testutils/util.go:VerifySentinelValidation].
- `UpdateVAPBindingNamespaces` requires `paramNamespace` to be set **iff** the binding has a
  `ParamRef`, and requires non-nil `MatchResources` and `NamespaceSelector`; violations fail the
  spec rather than returning an error [testutils/util.go:UpdateVAPBindingNamespaces].
- `AddSentinelValidation` appends to `spec.validations` and never replaces existing rules, so the
  real policy semantics stay intact while the sentinel proves the policy is enforcing
  [testutils/util.go:AddSentinelValidation].
- `StartVAPStatusController` returns a cleanup function that must be called to cancel the
  controller context [testutils/vap_status_controller.go:StartVAPStatusController].
- `WarningCollector.Messages` returns a copy under lock, so callers cannot race with the client
  warning handler [testutils/util.go:WarningCollector.Messages].
- `SetupClientWithWarningCollector` copies the `rest.Config` before installing its handler and
  never mutates the caller's config [testutils/util.go:SetupClientWithWarningCollector].

## Side Effects

- `EnvTestWithAuditPolicy` writes `audit-policy.yaml` into `os.TempDir()` and appends api-server
  flags `audit-policy-file`, `audit-log-path` (`/tmp/kube-apiserver-audit.log`),
  `audit-log-format=json`, `vmodule` and `advertise-address` to the envtest control plane
  [testutils/util.go:writeAuditPolicy], [testutils/util.go:EnvTestWithAuditPolicy].
- `LoadAdmissionPolicyProfiles` opens files on disk and registers `DeferCleanup` to close them
  [testutils/util.go:LoadAdmissionPolicyProfiles].
- `StartVAPStatusController` starts a shared informer factory and a status controller against the
  target cluster, which writes `status` on ValidatingAdmissionPolicy objects
  [testutils/vap_status_controller.go:StartVAPStatusController].
- `SetupClientWithWarningCollector` installs a warning handler on the returned client's config
  [testutils/util.go:SetupClientWithWarningCollector].
- `VerifySentinelValidation` updates the sentinel object in the cluster expecting the admission
  rejection, so the object must be mutable by the test [testutils/util.go:VerifySentinelValidation].

## Verification

```sh
make unit TEST_DIRS="./pkg/controllers/machinesync/... ./pkg/controllers/machinesetsync/..."
```
