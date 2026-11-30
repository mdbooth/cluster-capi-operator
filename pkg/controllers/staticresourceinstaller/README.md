# Static Resource Installer

## Overview

Installs a fixed set of embedded manifests once, then keeps them free of drift.
It exists so that infrastructure that must be present before any provider
reconciles — webhook configurations and their supporting objects — is applied by
the operator rather than by a separate installer job. Each asset is also watched
so an out-of-band edit is corrected.

## Interface

- `Assets`: interface abstracting an embedded filesystem, with `Asset(name)` and `ReadAssets()` - [controller.go:Assets]
- `NewStaticResourceInstallerController(assets, eventObjectReference) *staticResourceInstallerController`: constructor - [controller.go:NewStaticResourceInstallerController]
- `(*staticResourceInstallerController).SetupWithManager(ctx, mgr)`: resolves asset names, sets up watches, and registers the initial installer - [controller.go:SetupWithManager]
- `(*staticResourceInstallerController).Reconcile(ctx, req)`: applies every asset through `resourceapply.ApplyDirectly` - [controller.go:Reconcile]
- `initialResourceInstaller`: manager runnable that performs the one-off install on startup - [controller.go:initialResourceInstaller]

## Invariants

- Asset names are resolved once during setup from `ReadAssets` and joined under `assets/`, because the embedded filesystem never changes at runtime - [controller.go:SetupWithManager]
- The initial install waits for the manager's webhook server to report ready before applying anything, so webhook configurations are not installed ahead of their serving endpoint - [controller.go:initialResourceInstaller]
- `NeedLeaderElection` returns true so only the active manager performs the initial install - [controller.go:initialResourceInstaller]
- `Reconcile` is serialized by a mutex, so concurrent watch events cannot interleave applies - [controller.go:Reconcile]
- Apply errors are aggregated rather than short-circuited, so one failing asset does not hide the others - [controller.go:Reconcile]
- Every asset is watched through a predicate matching that asset's object name, which is what corrects drift after the initial installation - [controller.go:SetupWithManager]
- Only strictly-typed YAML that unmarshals into an `unstructured.Unstructured` can be watched; a malformed asset is a setup error - [controller.go:assetToObject]

## Side Effects

- Applies cluster objects through `resourceapply.ApplyDirectly` using a dedicated Kubernetes clientset - [controller.go:Reconcile]
- Emits Kubernetes events under the recorder name `static-resource-installer` in the `default` namespace - [controller.go:Reconcile]
- Registers itself as a manager runnable and creates a controller named `static-resource-installer` - [controller.go:SetupWithManager]
- Maintains an in-memory `resourceapply.ResourceCache` across reconciles - [controller.go:staticResourceInstallerController]

## Verification

- Run: `make unit TEST_DIRS="./pkg/controllers/staticresourceinstaller/..."`
