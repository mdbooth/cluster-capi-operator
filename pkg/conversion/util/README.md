# Conversion Utilities

## Overview

Small helper package under the conversion library. Its single function answers whether a
Cluster API `Machine` label will be propagated down to the corresponding Node by the Cluster
API controllers, and therefore whether the Machine API side is allowed to control it. Nothing
in the repository imports the package yet, so neither conversion direction consumes it
[pkg/conversion/util/util.go:IsCAPIManagedLabel].

## Interface

- `IsCAPIManagedLabel(key string) bool` - reports whether `key` is a label managed by
  Cluster API (and thus propagated to the Node) [pkg/conversion/util/util.go:IsCAPIManagedLabel]

## Invariants

- Only the DNS subdomain part of the key (everything before the first `/`) is inspected;
  the label name after the slash is ignored [pkg/conversion/util/util.go:IsCAPIManagedLabel].
- A key is reported as Cluster API managed when its subdomain is exactly
  `node-role.kubernetes.io` (`clusterv1.NodeRoleLabelPrefix`), exactly
  `node-restriction.kubernetes.io` (`clusterv1.NodeRestrictionLabelDomain`) or one of its
  subdomains, or exactly `node.cluster.x-k8s.io` (`clusterv1.ManagedNodeLabelDomain`) or
  one of its subdomains [pkg/conversion/util/util.go:IsCAPIManagedLabel].
- Subdomain matching is suffix-based with a leading dot, so a lookalike domain such as
  `evilnode.cluster.x-k8s.io.example.com` is not matched [pkg/conversion/util/util.go:IsCAPIManagedLabel].

## Side Effects

- None: the function is pure string inspection with no I/O, logging, or mutation
  [pkg/conversion/util/util.go:IsCAPIManagedLabel].

## Verification

- Run: `make unit TEST_DIRS="./pkg/conversion/..."`
- This package has no test file of its own and no importer in the repository, so the conversion
  suites do not exercise it; it is only type-checked by `make lint`, which runs the linter over
  `./...` [pkg/conversion/util/util.go:IsCAPIManagedLabel].
