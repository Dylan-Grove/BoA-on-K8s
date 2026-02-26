Vagrant.configure("2") do |config|
  config.vm.box = "generic/ubuntu2204"

  # Keep startup memory conservative on Hyper-V; higher values can fail
  # import on some hosts because the base box dynamic-memory defaults conflict.
  node_definitions = [
    { name: "kube-master", cpus: 2, memory: 3072 },
    { name: "kube-worker-1", cpus: 2, memory: 2048 },
    { name: "kube-worker-2", cpus: 2, memory: 2048 },
    { name: "kube-worker-3", cpus: 2, memory: 2048 }
  ]

  install_script = <<-SHELL
    set -e
    export DEBIAN_FRONTEND=noninteractive

    apt-get update
    apt-get install -y apt-transport-https ca-certificates curl gnupg lsb-release software-properties-common

    install -m 0755 -d /etc/apt/keyrings

    if [ ! -f /etc/apt/keyrings/kubernetes-apt-keyring.gpg ]; then
      curl -fsSL https://pkgs.k8s.io/core:/stable:/v1.30/deb/Release.key | gpg --dearmor -o /etc/apt/keyrings/kubernetes-apt-keyring.gpg
      chmod a+r /etc/apt/keyrings/kubernetes-apt-keyring.gpg
    fi
    echo "deb [signed-by=/etc/apt/keyrings/kubernetes-apt-keyring.gpg] https://pkgs.k8s.io/core:/stable:/v1.30/deb/ /" > /etc/apt/sources.list.d/kubernetes.list

    apt-get update
    apt-get install -y containerd docker.io kubelet kubeadm kubectl
    apt-mark hold kubelet kubeadm kubectl

    # Configure containerd for Kubernetes CRI (required by kubeadm/kubelet).
    mkdir -p /etc/containerd
    containerd config default > /etc/containerd/config.toml
    sed -i '/disabled_plugins = \["cri"\]/d' /etc/containerd/config.toml
    sed -i 's/SystemdCgroup = false/SystemdCgroup = true/' /etc/containerd/config.toml

    # Kubernetes CNI prerequisites (required by flannel and kube-proxy).
    cat >/etc/modules-load.d/k8s.conf <<'EOF'
br_netfilter
overlay
EOF
    modprobe br_netfilter || true
    modprobe overlay || true
    cat >/etc/sysctl.d/99-kubernetes-cri.conf <<'EOF'
net.bridge.bridge-nf-call-iptables = 1
net.bridge.bridge-nf-call-ip6tables = 1
net.ipv4.ip_forward = 1
EOF
    sysctl --system >/dev/null || true

    swapoff -a
    sed -i.bak '/ swap / s/^/#/' /etc/fstab

    # kube-proxy is usually managed as a pod in a real cluster.
    # For lab prep, place the binary on each box without creating a cluster.
    KPROXY_VERSION="$(kubectl version --client --output=yaml | awk '/gitVersion/ {print $2}' | tr -d '"')"
    if [ -z "$KPROXY_VERSION" ]; then
      KPROXY_VERSION="v1.30.0"
    fi
    if [ ! -x /usr/local/bin/kube-proxy ]; then
      curl -fsSLo /usr/local/bin/kube-proxy "https://dl.k8s.io/release/${KPROXY_VERSION}/bin/linux/amd64/kube-proxy"
      chmod +x /usr/local/bin/kube-proxy
    fi

    systemctl enable containerd
    systemctl start containerd
    systemctl enable docker
    systemctl restart docker || true
    systemctl enable kubelet
    systemctl restart kubelet || true
  SHELL

  node_definitions.each do |node|
    config.vm.define node[:name] do |machine|
      machine.vm.hostname = node[:name]

      machine.vm.provider "hyperv" do |hv|
        hv.vmname = node[:name]
        hv.cpus = node[:cpus]
        hv.memory = node[:memory]
        hv.maxmemory = node[:memory]
      end

      machine.vm.provision "shell", inline: install_script
    end
  end
end
