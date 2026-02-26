# Changelog

## 2026-02-23

- Added `Vagrantfile` for a simple Hyper-V Kubernetes lab with:
  - 1 master VM: `kube-master`
  - 3 worker VMs: `kube-worker-1`, `kube-worker-2`, `kube-worker-3`
- Added provisioning for Docker (`docker-ce`, `containerd`), `kubelet`, `kubeadm`, and `kubectl` on all boxes.
- Added install of `kube-proxy` binary to `/usr/local/bin/kube-proxy` on all boxes.
- Confirmed no cluster wiring/bootstrap is done (`kubeadm init` and `kubeadm join` are intentionally omitted).
- Added usage documentation in `README.md`.
- Tuned Hyper-V VM startup memory to avoid `Maximum memory value is less than required minimum memory value` on import:
  - `kube-master`: 3072 MB
  - workers: 2048 MB each
- Set Hyper-V `maxmemory` equal to `memory` for each VM to avoid Hyper-V import failing with invalid dynamic-memory bounds.
- Updated VM provisioning to configure containerd for Kubernetes CRI:
  - generate `/etc/containerd/config.toml`
  - ensure CRI plugin is not disabled
  - set `SystemdCgroup = true`
  - prevents kubeadm preflight error: `unknown service runtime.v1.RuntimeService`
- Replaced Docker CE runtime packages with Ubuntu packages for kubeadm compatibility:
  - install `containerd` + `docker.io` instead of `containerd.io` + `docker-ce`
  - avoids CRI API mismatch seen with containerd 2.x in this lab
- Added Kubernetes CNI kernel prerequisites to provisioning for all nodes:
  - load `br_netfilter` and `overlay` modules at boot
  - set `net.bridge.bridge-nf-call-iptables=1`
  - set `net.bridge.bridge-nf-call-ip6tables=1`
  - set `net.ipv4.ip_forward=1`
  - fixes flannel crash loop (`bridge-nf-call-iptables` missing)
