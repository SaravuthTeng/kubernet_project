# Kubernetes Ansible Automation (`k8s_ansible`)

Automated OS preparation, SSH hardening, and `kubeadm` cluster deployment with **Cilium CNI** for a 3-node Ubuntu Kubernetes home lab.

## Cluster Architecture

| Role | Hostname | Static IP | Subnet / Gateway | Pod CIDR |
| :--- | :--- | :--- | :--- | :--- |
| **Control Plane** | `master01` | `192.168.79.100` | `192.168.79.0/24` (`GW: 192.168.79.2`) | `10.244.0.0/16` |
| **Worker Node** | `node01` | `192.168.79.120` | `192.168.79.0/24` (`GW: 192.168.79.2`) | `10.244.0.0/16` |
| **Worker Node** | `node02` | `192.168.79.121` | `192.168.79.0/24` (`GW: 192.168.79.2`) | `10.244.0.0/16` |

## Directory Structure

```text
k8s_ansible/
├── ansible.cfg                 # Project defaults (inventory, host_key_checking, silent interpreter)
├── inventory                   # Permanent static IP inventory
├── inventory_init_setup        # Initial DHCP inventory for newly cloned VMs
├── README.md                   # Ansible setup and execution guide
├── 01-setup-k8s-nodes.yml      # Resets machine-id, sets hostnames, /etc/hosts, and static IPs
├── 02-setup-ssh-keys.yml       # Distributes SSH keys and disables password login
├── 03-k8s-prerequisites.yml    # Disables swap, configures sysctl, installs containerd & kubeadm (v1.37)
└── 04-k8s-init-cluster.yml     # Initializes master01, installs Cilium CNI, and joins worker nodes
```

## Execution Order

All commands below assume you are inside `~/k8s_project/k8s_ansible` (where `ansible.cfg` sets `./inventory` and `host_key_checking = False` automatically).

### 1. Bootstrap Cloned VMs (`01-setup-k8s-nodes.yml`)
Resets cloned `/etc/machine-id` values, updates hostnames and `/etc/hosts`, configures static Netplan networking, and reboots all nodes onto their static IPs:

```bash
ansible-playbook -i inventory_init_setup 01-setup-k8s-nodes.yml
```

### 2. Harden SSH Access (`02-setup-ssh-keys.yml`)
Pushes the `devops` Ed25519 public key to all nodes, generates local node keypairs, and disables SSH password authentication:

```bash
ansible-playbook 02-setup-ssh-keys.yml -K
```

### 3. Install Kubernetes Prerequisites (`03-k8s-prerequisites.yml`)
Disables swap, loads `overlay` and `br_netfilter` kernel modules, configures `sysctl` forwarding, and installs `containerd`, `kubelet`, `kubeadm`, and `kubectl` (`v1.37`):

```bash
ansible-playbook 03-k8s-prerequisites.yml
```

### 4. Initialize Cluster & Install Cilium CNI (`04-k8s-init-cluster.yml`)
Initializes the control plane on `master01`, deploys Cilium CNI (`10.244.0.0/16`), and joins `node01` and `node02`:

```bash
ansible-playbook 04-k8s-init-cluster.yml
```

### 5. Verify Cluster Health
Check Cilium status and confirm all nodes are `Ready`:

```bash
ssh teng@192.168.79.100 "cilium status --wait && kubectl get nodes -o wide"
```
