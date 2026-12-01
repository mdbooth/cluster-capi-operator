# Common Command Options

## Overview

Shared command-line bootstrapping for the manager-building binaries in this repository
(`capi-operator`, `capi-installer`, `capi-controllers`, `machine-api-migration`,
`crd-compatibility-checker`, `crd-compatibility-checker-operator`). A single call to
`InitOperatorConfig` parses flags, builds a logger, resolves the cluster-wide TLS
security profile, and returns a controller-runtime `ctrl.Options` plus a manager
constructor, so all managers share the same namespace flags, leader election settings,
health probes, metrics/diagnostics serving, and TLS posture.

The two payload-tooling binaries, `upgradeable-payload-images-extractor` and
`upgradeable-compatibility-requirements`, are not covered: they are built by `make build`
but hand their arguments to their own packages and never call `InitOperatorConfig`
[../../cmd/upgradeable-payload-images-extractor/main.go:main],
[../../cmd/upgradeable-compatibility-requirements/main.go:main].

## Interface

- `OperatorConfig` — resolved configuration common to all managers: `CAPINamespace`, `MAPINamespace`, `OperatorNamespace`, `TLSOptions []func(*tls.Config)` (applied to the metrics server and to webhooks) [commonoptions.go:OperatorConfig]
- `InitOperatorConfig(ctx, cfg *rest.Config, scheme *runtime.Scheme, managerName, defaultManagerNamespace string, extraFlags *flag.FlagSet) (logr.Logger, OperatorConfig, ctrl.Options, func(context.Context, context.CancelFunc, ctrl.Options) (ctrl.Manager, error), error)` [commonoptions.go:InitOperatorConfig]
- `LeaseDuration`, `RenewDeadline`, `RetryPeriod` — default leader election timings (137s / 107s / 26s) [commonoptions.go:LeaseDuration]
- Flags registered by `InitOperatorConfig`: `--capi-namespace`, `--mapi-namespace`, `--operator-namespace`, `--health-addr` (default `:9440`), `--logtostderr`, `--tls-curve-preferences`, the Cluster API manager options `--tls-min-version`, `--tls-cipher-suites`, `--diagnostics-address` (default `:8443`) and `--insecure-diagnostics`, the klog textlogger flags `-v` and `--vmodule`, plus the leader election flags [commonoptions.go:InitOperatorConfig]
- The returned `ctrl.Options.Metrics` is the metrics/diagnostics server configuration built from those flags: secure serving with authentication and authorization by default, plain HTTP without authn/authz under `--insecure-diagnostics` [commonoptions.go:InitOperatorConfig]
- `initManager(cfg, securityProfileWatcher)` — returns the manager constructor handed back to callers [commonoptions.go:initManager]
- `resolveTLSProfile(ctx, cfg, scheme, log) (configv1.TLSProfileSpec, func(manager.Manager, context.CancelFunc) error, error)` [tls.go:resolveTLSProfile]

## Invariants

- Flags are parsed from `os.Args[1:]`; only one `InitOperatorConfig` call per process is meaningful [commonoptions.go:InitOperatorConfig].
- Namespace flag defaults come from `controllers.DefaultCAPINamespace`, `controllers.DefaultMAPINamespace`, `controllers.DefaultOperatorNamespace` [commonoptions.go:InitOperatorConfig].
- The leader election resource is named `<managerName>-leader` and lives in `defaultManagerNamespace`; `LeaderElectionReleaseOnCancel` is always `true` [commonoptions.go:InitOperatorConfig].
- Cluster TLS profile values are only applied as *fallbacks*: `--tls-min-version`, `--tls-cipher-suites` and `--tls-curve-preferences` win when explicitly set, detected via `pflagset.Changed` [commonoptions.go:InitOperatorConfig].
- The `SecurityProfileWatcher` is always built from the *raw* cluster profile spec, while the spec returned to callers honours `spec.tlsAdherence`; when the cluster profile must not be honoured the library-go default profile is returned instead [tls.go:resolveTLSProfile].
- Both `flag` and `pflag` are used, with the Go `flag` set added into the `pflag` set; `--logtostderr` is wired to `klog.LogToStderr` and the textlogger configuration registers its own `-v`/`--vmodule` flags on the Go set [commonoptions.go:InitOperatorConfig].
- TLS minimum version and cipher suites are carried in `capiflags.ManagerOptions`, not on `ctrl.Options`: `capiflags.GetManagerOptions` turns them, and the curve preferences, into the option functions that become both the diagnostics server TLS options and `OperatorConfig.TLSOptions` [commonoptions.go:InitOperatorConfig].
- Health endpoint `health` and ready endpoint `check` are both `healthz.Ping` [commonoptions.go:initManager].
- Any flag parse or TLS resolution failure returns a zero-value `OperatorConfig` and a `nil` manager constructor, so callers must check the error before use [commonoptions.go:InitOperatorConfig].

## Side Effects

- Mutates process-global logging state: `klog.LogToStderr`, `ctrl.SetLogger` [commonoptions.go:InitOperatorConfig].
- The manager serves the diagnostics listener on `--diagnostics-address`; while secure serving is enabled that endpoint also exposes pprof handlers under `/debug/pprof/` and the log-level endpoint `/debug/flags/v` [commonoptions.go:InitOperatorConfig].
- Logs the resolved cluster TLS profile, the effective operator TLS minimum version/ciphers and the curve preferences at startup [commonoptions.go:InitOperatorConfig].
- Creates a temporary API client and reads the `APIServer` singleton named `cluster` from the cluster [tls.go:resolveTLSProfile].
- The returned manager constructor creates the manager, registers health/ready checks, and installs the security profile watcher on it [commonoptions.go:initManager].
- A TLS profile or TLS adherence policy change calls the manager's `cancel`, restarting the process [tls.go:resolveTLSProfile].

## Verification

```sh
make unit TEST_DIRS="./pkg/commoncmdoptions/..."
```
