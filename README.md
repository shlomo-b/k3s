# K3s Deployment with Ansible

This repository contains instructions and configurations for deploying Kubernetes K3s cluster using Ansible.

## References

- [Techno Tim's k3s-ansible Repository](https://github.com/techno-tim/k3s-ansible)
- [YouTube Tutorial](https://www.youtube.com/watch?v=CbkEWcUZ7zM)

## Requirements

### Hardware
- Minimum 3 VMs:
  - 1 Master Node
  - 1 Worker Nodes
  - 1 Ansible Server (for deploying k3s)

### System Preparation
1. Update and upgrade all VM machines
   ```bash
   sudo apt update && sudo apt upgrade -y
   ```

2. Install Ansible on all VMs
   - Follow [official Ansible documentation](https://docs.ansible.com/ansible/latest/installation_guide/installation_distros.html)

3. User Configuration:
   - Create the same user on all VMs
   - Add the user to sudo group and grant full permissions:
     ```bash
     sudo usermod -aG sudo username
     echo "username ALL=(ALL) NOPASSWD: ALL" | sudo tee /etc/sudoers.d/username
     In case of:
     Permission Error: k3s.yaml access denied:
     WARN[0000] Unable to read /etc/rancher/k3s/k3s.yaml, please start server with --write-kubeconfig-mode or --write-kubeconfig-group to modify kube config permissions 
      error: error loading config file "/etc/rancher/k3s/k3s.yaml": open /etc/rancher/k3s/k3s.yaml: permission denied
      options:
      sudo k3s server --write-kubeconfig-mode=644
      or
      sudo chown "username" /etc/rancher/k3s/k3s.yaml
      This will give you permission to run kubectl commands without using sudo.
     ```

4. Update NTP time on all VMs:
   ```bash
   sudo timedatectl set-ntp off
   sudo timedatectl set-time "YYYY-MM-DD HH:MM:SS"
   sudo timedatectl set-timezone "Region/City"
   sudo systemctl restart systemd-timesyncd
   sudo timedatectl set-ntp on
   ```

5. Set hostname for all VMs
   ```bash
   sudo hostnamectl set-hostname <hostname>
   ```

6. Install required library on Ansible server:
   ```bash
   sudo pip3 install netaddr
   ```
## 7. Communications

Ensure that the necessary rules and policies for routing are properly configured when the virtual machines (VMs) are not within the same network.



## Deployment Steps

### 1. Create SSH Key on Ansible Server

Create SSH key for password-less authentication:
```bash
ssh-keygen -b 2048 -t rsa
```

Verify the key creation:
```bash
cd ~/.ssh
ls
```
You should see `id_rsa` (private key) and `id_rsa.pub` (public key)

### 2. Copy SSH Public Key to All VMs

Create/update authorized_keys file on each target VM:
```bash
cd ~/.ssh/
# Create the authorized_keys file if it doesn't exist
touch authorized_keys
# Add the public key from the Ansible server to the authorized_keys file
# The content of id_rsa.pub from the Ansible server should be added here
```

Verify connection from Ansible server to VMs without password:
```bash
ssh -i ~/.ssh/id_rsa username@VM_IP_ADDRESS
```

### 3. Clone the Repository

On the Ansible server:
```bash
git clone https://github.com/shlomo-b/k3s.git
```

### 4. Configure the Deployment

Edit configuration files:

#### site.yml
- Set `apiserver_endpoint` (VIP) when using multiple master nodes
- Set `k3s_version` (e.g., `v1.36.8+k3s1`)
- Used to create the cluster and to add new nodes. To upgrade existing nodes, use `upgrade.yml` (see step 9)

#### hosts.ini
- Define the IPs for master and worker nodes, on the section master and the section worker nodes

#### hosts
- Define the IPs for master and worker nodes

#### ping.yml
- edit ping.yml and update the username on remote_user
- Use for testing communication between Ansible server and nodes

### 5. Test Connectivity

Test communication from Ansible server to worker nodes:
```bash
ansible-playbook -i hosts ping.yml
```

Verify connectivity to the master node:
```bash
ansible-playbook -i hosts.ini ping.yml
```

You should see "REACHABLE" for all nodes if connectivity is successful.

### 6. Deploy K3s

Run the deployment playbook:
```bash
ansible-playbook site.yml -i hosts.ini -vvv
```

### 7. Verify Deployment

On the master node:
```bash
kubectl get nodes
```

To change the role of a node (for example, if node3 doesn't have a proper role assigned):
```bash
k3s kubectl label node node3 node-role.kubernetes.io/worker=worker
```

For detailed node information:
```bash
kubectl get nodes -o wide
```

### 8. Remove K3s

Run the reset playbook:
```bash
ansible-playbook reset.yml -i hosts.ini -vvv
```

### 9. Upgrade the Cluster

| File | Used for |
|------|----------|
| `upgrade.yml` | Upgrade the nodes that are already in the cluster |
| `site.yml` | Create the cluster, or add a new master/worker |

> Do not upgrade with `site.yml`. It can restart several masters at the same time.

`upgrade.yml` needs at least 3 masters and x86_64 nodes, and it expects Cilium in the `cilium-network-policy` namespace. It upgrades one node at a time, masters first, and stops on the first failure.

**1. Before the upgrade**

- Choose a version from the [K3s releases](https://github.com/k3s-io/k3s/releases). Go up one minor version at a time (1.36 -> 1.37 -> 1.38).
- Check that your apps support the new version (Cilium, Istio, cert-manager, external-secrets).
- Back up your databases. The etcd snapshot does not include the data inside your volumes.
- If you use the Chaos Mesh kill-pods schedule, delete the old workflow. If not, it can start again and kill pods during the upgrade. The name changes every time:
  ```bash
  kubectl get workflows.chaos-mesh.org -n chaos-mesh
  kubectl delete workflows.chaos-mesh.org <name> -n chaos-mesh
  ```

**2. Change the version in `upgrade.yml`**

```yaml
k3s_version: "v1.36.8+k3s1"
```

**3. Run the preflight**

It checks the version, the nodes, the K3s service and Cilium. Then it downloads the new version and saves an etcd snapshot. It does not restart anything.

```bash
cd my-cluster
ansible-playbook -i hosts.ini upgrade.yml --tags preflight -vvv 2>&1 | tee /tmp/k3s-preflight.log
```

**4. Run the upgrade** (only if the preflight shows `failed=0` on all nodes)

```bash
ansible-playbook -i hosts.ini upgrade.yml -vvv 2>&1 | tee /tmp/k3s-upgrade.log
```

"Drain the node" can take more than 5 minutes. If the upgrade stops, fix the problem and run the same command again. Nodes that are already upgraded are skipped.

**5. After the upgrade**

```bash
kubectl get nodes -o wide
kubectl get pods -A
```

Set the same `k3s_version` in `site.yml`, so new nodes get the same version as the cluster.

### 10. Add a New Master or Worker

> Always use `--limit` with the IP of the new machine. Without it, `site.yml` also runs on all the existing nodes.

**1. Prepare the new machine**

- Do the steps in [System Preparation](#system-preparation) and copy the SSH key to it
- Set a unique hostname
- Check the kernel with `uname -r`. Use 6.8.x, because Cilium had problems with 6.17 in this cluster

**2. Check the version**

`k3s_version` in `site.yml` must be the same as the version in `kubectl get nodes`.

**3. Add the IP to `hosts.ini`**

```ini
[master]
<FIRST-MASTER-IP>    # must stay first
<NEW-MASTER-IP>      # new master

[node]
<NEW-WORKER-IP>      # new worker
```

Keep an odd number of masters (3 or 5).

**4. Run the playbook only on the new machine**

```bash
cd my-cluster
ansible-playbook -i hosts.ini site.yml --limit <NEW-IP> -vvv
```

**5. Link the CNI folders for Cilium** (on the new machine)

```bash
sudo rm -rf /etc/cni/net.d /opt/cni/bin
sudo mkdir -p /etc/cni /opt/cni
sudo ln -s /var/lib/rancher/k3s/agent/etc/cni/net.d /etc/cni/net.d
sudo ln -s /var/lib/rancher/k3s/data/current/bin /opt/cni/bin

# On a new master:
sudo systemctl restart k3s
# On a new worker:
sudo systemctl restart k3s-node
```

Then restart Cilium on the new node, so it installs its files in the linked folders:

```bash
kubectl delete pod -n cilium-network-policy -l k8s-app=cilium --field-selector spec.nodeName=<NODE-NAME>
```

**6. Verify**

```bash
kubectl get nodes -o wide
kubectl get pods -A -o wide --field-selector spec.nodeName=<NODE-NAME>
```

The new node should be `Ready` with the same version as the others, and its pods should be `Running`.

## Notes

- The apiserver_endpoint (VIP) is necessary when using multiple master nodes for high availability
- With only one master node, a VIP is optional but useful for future scalability
- Ensure the same username is used across all VMs for consistency
- NTP synchronization is critical for proper cluster operation