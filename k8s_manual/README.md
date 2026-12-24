# Kubernetes (CKA) Cluster Setup Guide

A step-by-step guide to bootstrapping a 3-node Kubernetes cluster (1 Master, 2 Workers) on fresh cloned Ubuntu 26 VMs using `kubeadm`, `containerd`, and **Cilium CNI** (Kubernetes `v1.38`).

## Cluster Topology

| Role | Hostname | IP Address |
| :--- | :--- | :--- |
| **Master** | `master01` | `172.16.152.222` |
| **Worker 1** | `node01` | `172.16.152.221` |
| **Worker 2** | `node02` | `172.16.152.220` |

---

## 1. Post-Clone VM Preparation (All Nodes)

### Copy SSH Public Key
Enable passwordless SSH access from your admin machine to each node:
```bash
sudo ssh-copy-id -i /home/teng/.ssh/id_ed25519.pub teng@172.16.152.x
```

### Update MAC Address & Static IP
Update the MAC address if cloned, then configure a static IP in `/etc/netplan/00-installer-config.yaml`:

```bash
sudo sed -i 's/macaddress:.*/macaddress: 00:0c:29:xx:xx:xx/g' /etc/netplan/00-installer-config.yaml
sudo nano /etc/netplan/00-installer-config.yaml
```

Example Netplan configuration (adjust `addresses` per node):
```yaml
network:
  version: 2
  ethernets:
    ens33:
      dhcp4: false
      addresses:
        - 172.16.152.221/24
      routes:
        - to: default
          via: 172.16.152.254
      nameservers:
        addresses:
          - 8.8.8.8
          - 1.1.1.1
```

Apply network changes:
```bash
sudo netplan apply
sudo networkctl renew ens33
```

### Reset Machine ID
Ensure each cloned VM has a unique `machine-id`:
```bash
ls -l /etc/machine-id /var/lib/dbus/machine-id
sudo truncate -s 0 /etc/machine-id
sudo rm -f /var/lib/dbus/machine-id
sudo systemd-machine-id-setup
sudo ln -sf /etc/machine-id /var/lib/dbus/machine-id
```

### Set Hostname
Set the unique hostname on each node (`master01`, `node01`, `node02`):
```bash
sudo hostnamectl set-hostname master01
sudo cat /etc/hostname
sudo cat /etc/hosts
```

Ensure `preserve_hostname` is set to `true` in `/etc/cloud/cloud.cfg` so reboots do not revert the hostname:
```yaml
preserve_hostname: true
```

---

## 2. Kubernetes Prerequisites (All Nodes)

### Configure Sysctl & Kernel Modules
```bash
cat <<EOF | sudo tee /etc/modules-load.d/k8s.conf
overlay
br_netfilter
EOF

sudo modprobe overlay
sudo modprobe br_netfilter

cat <<EOF | sudo tee /etc/sysctl.d/k8s.conf
net.bridge.bridge-nf-call-iptables  = 1
net.bridge.bridge-nf-call-ip6tables = 1
net.ipv4.ip_forward                 = 1
EOF

sudo sysctl --system
```

### Disable Swap
```bash
sudo swapoff -a
sudo sed -i '/ swap / s/^/#/' /etc/fstab
```

### Configure Firewall (UFW)
Install UFW on all nodes:
```bash
sudo apt update && sudo apt install ufw -y
```

**On Master Node (`master01`):**
```bash
sudo ufw allow 22/tcp
sudo ufw allow 6443/tcp
sudo ufw allow 2379:2380/tcp
sudo ufw allow 10250/tcp
sudo ufw allow 10257/tcp
sudo ufw allow 10259/tcp
sudo ufw enable
```

**On Worker Nodes (`node01`, `node02`):**
```bash
sudo ufw allow 22/tcp
sudo ufw allow 10250/tcp
sudo ufw allow 10256/tcp
sudo ufw allow 30000:32767/tcp
sudo ufw allow 30000:32767/udp
sudo ufw enable
```

---

## 3. Install Container Runtime & Kubernetes Packages (All Nodes)

### Install & Configure `containerd`
```bash
sudo apt update
sudo apt install containerd -y

sudo mkdir -p /etc/containerd
containerd config default | sudo tee /etc/containerd/config.toml

# Enable SystemdCgroup
sudo sed -i 's/SystemdCgroup = false/SystemdCgroup = true/' /etc/containerd/config.toml
grep -i "SystemdCgroup" /etc/containerd/config.toml

sudo systemctl restart containerd
sudo systemctl enable containerd
```

### Install `kubelet`, `kubeadm`, and `kubectl` (`v1.38`)
```bash
sudo apt-get install -y apt-transport-https ca-certificates curl gpg
sudo mkdir -p -m 755 /etc/apt/keyrings

curl -fsSL https://pkgs.k8s.io/core:/stable:/v1.38/deb/Release.key | sudo gpg --dearmor -o /etc/apt/keyrings/kubernetes-apt-keyring.gpg
echo 'deb [signed-by=/etc/apt/keyrings/kubernetes-apt-keyring.gpg] https://pkgs.k8s.io/core:/stable:/v1.38/deb/ /' | sudo tee /etc/apt/sources.list.d/kubernetes.list

sudo apt-get update
sudo apt-get install -y kubelet kubeadm kubectl

# Prevent accidental upgrades
sudo apt-mark hold kubelet kubeadm kubectl
sudo systemctl enable --now kubelet
```

---

## 4. Initialize Cluster & Networking

### Initialize Control Plane (Master Node Only)
```bash
sudo kubeadm init \
  --apiserver-advertise-address=172.16.152.222 \
  --pod-network-cidr=10.200.0.0/16
```

Configure `kubectl` for your regular user:
```bash
mkdir -p \$HOME/.kube
sudo cp -i /etc/kubernetes/admin.conf \$HOME/.kube/config
sudo chown \$(id -u):(id -g) HOME/.kube/config
```

### Install Cilium CNI (Master Node Only)
```bash
ARCH=\$(dpkg --print-architecture)
VER=\$(curl -s https://raw.githubusercontent.com/cilium/cilium-cli/main/stable.txt)
curl -LO "https://github.com{ARCH}.tar.gz"
sudo tar -C /usr/local/bin -xzf "cilium-linux-\${ARCH}.tar.gz"
rm "cilium-linux-\${ARCH}.tar.gz"

cilium install
cilium status --wait
```

### Join Worker Nodes
Generate a join command on `master01`:
```bash
kubeadm token create --print-join-command
```
Run the resulting `kubeadm join ...` output with `sudo` on `node01` and `node02`, then verify:
```bash
kubectl get nodes
kubectl get pods -A
```

---

## 5. Remote Admin & Node Operations

### Manage Cluster from Admin PC
```bash
# Copy kubeconfig
sudo scp teng@172.16.152.222:/home/teng/.kube/config ~/.kube/config

# Install matching kubectl v1.38.0 client
curl -LO "https://dl.k8s.io/release/v1.38.0/bin/linux/amd64/kubectl"
sudo install -o root -g root -m 0755 kubectl /usr/local/bin/kubectl
rm kubectl
```

### Drain & Uncordon a Node
```bash
kubectl drain node02 --delete-emptydir-data --force --ignore-daemonsets
kubectl describe nodes node02
kubectl uncordon node02
```

---

## 6. Troubleshooting & Cluster Reset

If `kubeadm init` fails (e.g., wrong `--apiserver-advertise-address` IP), inspect port bindings or perform a clean reset:

```bash
# Debug etcd/API server port bindings
sudo kubeadm init --v=5 2>&1 | grep -i -E '2379|2380|bind|listen'

# Full reset
sudo kubeadm reset -f
sudo systemctl stop kubelet
sudo rm -rf /etc/kubernetes/ /var/lib/etcd/ \$HOME/.kube /etc/cni/net.d
sudo iptables -F && sudo iptables -t nat -F && sudo iptables -t mangle -F && sudo iptables -X
```

