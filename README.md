# Kubernetes Hyper-V Vagrant Lab

This lab creates 4 Ubuntu VMs on Hyper-V:

- `kube-master` (control-plane box for future setup)
- `kube-worker-1`
- `kube-worker-2`
- `kube-worker-3`

Each VM is provisioned with:

- Docker (`docker.io`) and `containerd` (Ubuntu packages)
- containerd configured for Kubernetes CRI v1 (`SystemdCgroup=true`)
- `kubelet`
- `kubectl` and `kubeadm` (for future cluster bootstrap)
- `kube-proxy` binary at `/usr/local/bin/kube-proxy`

The VMs are **not connected as a Kubernetes cluster** yet. This lab intentionally does not run `kubeadm init` or `kubeadm join`.

## Prerequisites

- Windows with Hyper-V enabled
- Vagrant installed
- Hyper-V external switch available in Hyper-V Manager (if Vagrant prompts for one)

## Usage

From this folder:

```powershell
vagrant validate
vagrant up --provider=hyperv
```

Check status:

```powershell
vagrant status
```

SSH to a box:

```powershell
vagrant ssh kube-master
```

Destroy when done:

```powershell
vagrant destroy -f
```
