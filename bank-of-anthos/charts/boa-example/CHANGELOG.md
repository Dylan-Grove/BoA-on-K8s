# Changelog

## 2026-02-23

- Added example Helm chart `charts/boa-example` for local Bank of Anthos labs.
- Included templates for:
  - `ServiceAccount`
  - required frontend `ConfigMap` resources
  - `Service`
  - `Deployment`
- Added configurable values for:
  - `replicaCount`
  - worker-only node scheduling
  - tracing toggle (`ENABLE_TRACING`)
  - JWT public key secret mount
- Added chart usage documentation in `charts/boa-example/README.md`.
