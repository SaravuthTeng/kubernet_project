# Kubernetes Home Lab Infrastructure (`k8s_project`)

Automated provisioning and configuration for a 3-node Ubuntu Kubernetes cluster using Ansible.

## Cluster Architecture

| Role | Hostname | Static IP | Subnet / Gateway | User |
| :--- | :--- | :--- | :--- | :--- |
| **Control Plane** | `master01` | `192.168.79.100` | `192.168.79.0/24` (`GW: 192.168.79.1`) | `teng` |
| **Worker Node** | `node01` | `192.168.79.120` | `192.168.79.0/24` (`GW: 192.168.79.1`) | `teng` |
| **Worker Node** | `node02` | `192.168.79.121` | `192.168.79.0/24` (`GW: 192.168.79.1`) | `teng` |

## Directory Structure

```text
k8s_project/
├── .gitignore                      # Ignores keys, kubeconfig, secrets, and Ansible retry files
├── README.md                       # Project documentation
└── k8s_ansible/
    ├── inventory                   # Ansible host inventory and group variables
    ├── inventory_init_setup        # Ansible host inventory and group variables in DHCP mode
    ├── README.md                   # Ansible documentation
    ├── setup-k8s-nodes.yml         # Configures static IPs, hostnames, /etc/hosts, and machine-ids
    └── setup-ssh-keys.yml          # Deploys SSH keys and disables SSH password authentication
```

## Quick Start

### 1. Verify Cluster Connectivity
Test passwordless SSH connectivity across all nodes from the `devops` control machine:

```bash
cd k8s_ansible
ansible -i inventory k8s_cluster -m ping
```

### 2. Bootstrap Cloned VMs (`setup-k8s-nodes.yml`)
Resets cloned `/etc/machine-id` values, updates hostnames and `/etc/hosts`, configures static Netplan networking, and reboots all nodes cleanly:

```bash
ANSIBLE_HOST_KEY_CHECKING=False ansible-playbook -i inventory_init_setup setup-k8s-nodes.yml
```

### 3. Harden SSH Access (`setup-ssh-keys.yml`)
Distributes the `devops` Ed25519 public key to all nodes, generates local node keypairs, and disables SSH password login:

```bash
ansible-playbook -i inventory setup-ssh-keys.yml -K
```
