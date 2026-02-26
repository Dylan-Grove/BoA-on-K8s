# boa-example Helm chart

This is a starter Helm chart for local Bank of Anthos learning labs.
It intentionally deploys only the `frontend` workload with the same core runtime settings you used in this repo:

- configurable replica count
- optional worker-only scheduling via `nodeSelector`
- tracing disabled by default for local clusters (`ENABLE_TRACING=false`)
- optional mount of JWT public key from existing secret `jwt-key`

## Render

```powershell
helm template boa-lab .\Tools\Kubernetes\local\bank-of-anthos\charts\boa-example
```

## Install

```powershell
helm upgrade --install boa-lab .\Tools\Kubernetes\local\bank-of-anthos\charts\boa-example -n default
```

## Example: worker-only + scale 3

```powershell
helm upgrade --install boa-lab .\Tools\Kubernetes\local\bank-of-anthos\charts\boa-example `
  -n default `
  --set scheduling.workerOnly=true `
  --set replicaCount=3
```

## Values to know

- `replicaCount`: number of frontend pods
- `scheduling.workerOnly`: add worker node selector
- `jwt.mountPublicKey`: mount JWT public key volume (requires secret)
- `app.enableTracing`: keep `false` in local labs
