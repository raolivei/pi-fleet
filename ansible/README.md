# Ansible Configuration for Raspberry Pi Fleet

This directory contains Ansible playbooks and inventory for managing Raspberry Pi nodes in the eldertree cluster.

## Prerequisites

1. **Install Ansible**:

   ```bash
   # macOS
   brew install ansible

   # Linux
   sudo apt-get install ansible
   # or
   pip3 install ansible
   ```

2. **SSH Access**: SSH keys are configured via Raspberry Pi Imager when creating the SD card:
   - Use Raspberry Pi Imager to create bootable SD cards
   - Enable SSH and configure username (`raolivei`)
   - Add your SSH public key in Imager settings
   - The SD card will have generic hostname "node-x" - Ansible will convert it to proper node-X.eldertree.local
   - **Password fallback**: If SSH keys aren't working, you can use password authentication:
     ```bash
     # Set password via environment variable (never commit passwords to git)
     export env_target_password='your-password-here'
     ansible-playbook playbooks/setup-system.yml --ask-pass
     ```
     See [Password Management](#password-management) section for secure options.

3. **Node Discovery** (for fresh SD card boots):
   - When a new node boots with hostname "node-x" and gets an IP via DHCP, use the discovery playbook:
     ```bash
     # Discover node via mDNS/DNS (node-x.local)
     ansible-playbook playbooks/discover-nodes.yml
     
     # Then setup the discovered node (specify which node number it should be)
     ansible-playbook playbooks/setup-system.yml --limit node-x-discovered -e "inventory_hostname=node-2"
     ```
   - The discovery playbook will find the node's IP via mDNS (`.local` domain) or DNS
   - After discovery, you can add it to the inventory with the correct IP and node number

## Directory Structure

```
ansible/
├── ansible.cfg              # Ansible configuration
├── inventory/
│   └── hosts.yml            # Inventory file with host definitions
├── playbooks/
│   ├── discover-nodes.yml              # Discover nodes via hostname (node-x.local) for fresh SD boots
│   ├── configure-user.yml              # User configuration playbook (legacy)
│   ├── setup-system.yml                # Complete system setup playbook
│   ├── setup-all-nodes.yml             # Master playbook for all nodes (system + monitoring + SSH)
│   ├── install-k3s.yml                 # k3s cluster installation playbook
│   ├── install-k3s-worker.yml         # k3s worker node installation playbook
│   ├── bootstrap-flux.yml              # FluxCD GitOps bootstrap playbook
│   ├── setup-eldertree.yml             # Master playbook for control plane (orchestrates all steps)
│   ├── setup-terminal-monitoring.yml   # Terminal monitoring tools setup
│   ├── configure-dns.yml               # DNS configuration (/etc/hosts)
│   └── manage-secrets.yml              # Secret management in Vault
└── README.md                # This file
```

## Adding New Nodes to the Cluster

**📖 Complete Guide**: See [ADD_NODE_COMPLETE.md](../docs/ADD_NODE_COMPLETE.md) for the complete step-by-step process.

**⭐ Quick Setup**: Use the master playbook `setup-new-node.yml` for automated setup of new worker nodes:

```bash
# Example: Setting up node-3
cd ansible
ansible-playbook playbooks/setup-new-node.yml \
  --limit node-3 \
  -e "wlan0_ip=192.168.2.83" \
  -e "eth0_ip=10.0.0.4" \
  --ask-pass --ask-become-pass
```

**IP Address Pattern:**
- wlan0: `192.168.2.XX` where XX = 86 - node_number (node-1=86, node-1=85, node-2=84, node-3=83)
- eth0: `10.0.0.N` where N = node_number (node-1=1, node-1=2, node-2=3, node-3=4)
- `k3s_token` is optional - the playbook will retrieve it from node-1 automatically if omitted

The master playbook handles:
1. System configuration (hostname, network, packages, SSH, firewall)
2. NVMe boot setup (if NVMe detected) - includes emergency mode prevention
3. Gigabit network configuration (eth0)
4. k3s worker installation
5. k3s gigabit network configuration
6. SSH keys setup for node-to-node communication
7. Terminal monitoring tools (btop, tmux, neofetch)
8. Longhorn prerequisites (open-iscsi)

**Quick Reference**: The pattern established with node-1 and node-1:
- **Management IP**: On `wlan0` via NetworkManager/DHCP (e.g., `192.168.2.85`)
- **Gigabit IP**: On `eth0` via NetworkManager (e.g., `10.0.0.2`)
- **Boot**: From NVMe (SD card removed after setup)
- **Hostname**: `node-X.eldertree.local`

## Inventory

The inventory file (`inventory/hosts.yml`) defines the Raspberry Pi hosts:

- **node-1**: Control plane node (192.168.2.86)
- **node-1**: Worker node (192.168.2.85)

### IP Assignment Pattern

**CRITICAL**: All nodes use a consistent IP pattern:
- **Management IPs** (wlan0):
  - node-1 = `192.168.2.86`
  - node-1 = `192.168.2.85`
  - node-2 = `192.168.2.84` (future)
  - node-N = `192.168.2.8(6-N)` (where N is the node number)

- **Gigabit IPs** (eth0):
  - node-1 = `10.0.0.1`
  - node-1 = `10.0.0.2`
  - node-2 = `10.0.0.3` (future)
  - node-N = `10.0.0.N` (where N is the node number)

See [Node IP Assignment Documentation](../docs/NODE_IP_ASSIGNMENT.md) for details.

### Updating Inventory

To add new hosts, edit `inventory/hosts.yml`:

```yaml
raspberry_pi:
  hosts:
    node-1:
      ansible_host: 192.168.2.80  # 192.168.2.80 + 0
      ansible_user: raolivei
    node-1:
      ansible_host: 192.168.2.81  # 192.168.2.80 + 1
      ansible_user: raolivei
    node-2:
      ansible_host: 192.168.2.82  # 192.168.2.80 + 2
      ansible_user: raolivei
```

## Playbooks

### Discover Nodes (`playbooks/discover-nodes.yml`) - **For Fresh SD Card Boots**

Discovers nodes via hostname (`node-x.local` or `node-x`) using mDNS/DNS. Useful when:
- A fresh SD card boots with generic hostname "node-x"
- The node gets an IP via DHCP that you don't know yet
- You want to automatically find the node's IP before adding it to inventory

**Usage**:

```bash
cd ansible

# Discover node-x via mDNS/DNS
ansible-playbook playbooks/discover-nodes.yml

# Output will show the discovered IP, then you can:
# 1. Add it to inventory/hosts.yml with the correct node number
# 2. Or run setup directly on the discovered node:
ansible-playbook playbooks/setup-system.yml --limit node-x-discovered -e "inventory_hostname=node-2"
```

**How it works**:
1. Tries to resolve `node-x.local` via mDNS (multicast DNS)
2. Falls back to regular DNS lookup for `node-x`
3. Tests SSH connectivity to discovered IP
4. Adds discovered node to `discovered_nodes` group dynamically
5. You can then target it with `--limit node-x-discovered`

**Requirements**:
- Node must be booted and on the network
- mDNS/Bonjour must be working (usually automatic on macOS/Linux)
- SSH must be accessible on the discovered IP

### Setup System (`playbooks/setup-system.yml`) - **Recommended for Fresh Install**

Complete system setup playbook that configures:

- **User Management**: Verifies `raolivei` user exists (created via Raspberry Pi Imager)
- **Hostname**: Automatically converts generic "node-x" hostname from SD card to proper FQDN (`node-X.eldertree.local`) - **CRITICAL**: Never use just "eldertree"
- **Network**: Configures static IP based on node number (node-1 = 192.168.2.80, node-1 = 192.168.2.81, etc.)
- **Bluetooth**: Enables and starts Bluetooth service
- **Backup Mount**: Configures `/mnt/backup` with `nofail` option
- **SSH**: Ensures SSH service is running (keys configured via Raspberry Pi Imager)
- **System Packages**: Installs essential packages (curl, git, bluez, etc.)
- **System Optimization**: Configures cgroups, timezone, NTP
- **Cleanup**: Automatically removes diagnostic files after successful setup

**Usage**:

```bash
cd ansible

# Option 1: Use helper script (recommended)
./setup-node-1.sh  # For node-1
# Or manually:
ansible-playbook playbooks/setup-system.yml --limit node-1 --ask-pass --ask-become-pass -e "static_ip_override=192.168.2.80"

# Option 2: Run on all nodes
ansible-playbook playbooks/setup-system.yml
```

**Note**: 
- User and SSH keys should be configured via Raspberry Pi Imager before running this playbook
- The playbook now **safely detects existing configuration** and only makes changes when needed
- Network configuration is preserved if already working correctly

**Password Authentication** (fallback if SSH keys aren't working):
```bash
# Option 1: Set password via environment variable (recommended for one-time use)
export env_target_password='your-password-here'
ansible-playbook playbooks/setup-system.yml --ask-pass --ask-become-pass

# Option 2: Use Ansible Vault (recommended for repeated use)
# See Password Management section below
```

**To target specific host**:

```bash
ansible-playbook playbooks/setup-system.yml --limit node-1 --ask-pass --ask-become-pass
```

**Dry run (check mode)**:

```bash
ansible-playbook playbooks/setup-system.yml --check
```

**Variables** (can be overridden):

```yaml
# CRITICAL: Hostname MUST be FQDN (node-X.eldertree.local), never just "eldertree"
hostname_override: "node-1.eldertree.local"  # Defaults to inventory_hostname + '.eldertree.local'
static_ip_override: "192.168.2.80"  # Auto-calculated: 192.168.2.80 + node_number, set to "" for DHCP
backup_device: "/dev/sdb1"
backup_mount: "/mnt/backup"
```

### Install k3s (`playbooks/install-k3s.yml`)

Install k3s lightweight Kubernetes cluster on Raspberry Pi. This playbook handles the complete k3s installation including system prerequisites, the kernel command line, and kubeconfig retrieval.

**Features**:

- Installs the K3s release pinned in `k3s_version` (`group_vars/all.yml`), and stops if it is empty or not a release tag
- Checks if k3s is already installed (idempotent)
- Keeps `cgroup_memory=1 cgroup_enable=memory` in `/boot/firmware/cmdline.txt`, removes the stale cgroup v1 switch, and checks for cgroup v2 with the memory controller
- Installs k3s control plane with cluster-init mode
- Installs k9s CLI tool (optional)
- Retrieves and configures kubeconfig locally
- Saves node token for worker node joins

**Usage**:

```bash
cd ansible
ansible-playbook playbooks/install-k3s.yml --ask-pass --ask-become-pass
```

**Variables** (can be overridden):

```yaml
k3s_version: "v1.35.0+k3s1" # From group_vars/all.yml (required)
k3s_token: "" # Auto-generated if empty
k3s_hostname: "node-1.eldertree.local" # Hostname for TLS SAN (must be FQDN)
kubeconfig_path: "~/.kube/config-eldertree" # Local path to save kubeconfig
k3s_install_k9s: true # Install k9s CLI tool
```

**Example with custom variables**:

```bash
ansible-playbook playbooks/install-k3s.yml \
  --ask-pass --ask-become-pass \
  -e k3s_version="v1.36.7+k3s1" \
  -e k3s_hostname="my-cluster"
```

**Note**: This playbook reboots the Pi only when the running kernel lacks `cgroup_memory=1 cgroup_enable=memory`, then waits for it to come back. To clean the command line of running nodes without a reboot, run `playbooks/fix-k3s-boot-cmdline.yml` (with `--check --diff` first).

### Upgrade k3s (`playbooks/upgrade-k3s.yml`)

Rolling K3s upgrade of the servers (embedded etcd). It swaps the `k3s` binary and leaves the systemd unit, its env file and `/etc/rancher/k3s/config.yaml` alone, so per-node flags survive. It doesn't update the OS or reboot.

**Before anything changes**, on every targeted server:

- `k3s.service` is active and runs `/usr/local/bin/k3s`.
- The version change is supported: the same minor version or the next one. A downgrade needs `-e k3s_upgrade_allow_downgrade=true` and must stay within the minor version.
- If every node already runs the target, the run stops here and changes nothing.
- At least 20% is free under `/var/lib/rancher/k3s`.
- The controller downloads `k3s-arm64` and etcd's `etcdctl`, both checked against the published sha256 sums, and installs `etcdctl` on the nodes.
- Every etcd member is a started voter and healthy (`etcdctl endpoint health --cluster`).
- Each server takes an etcd snapshot named `pre-upgrade-<version>-…`, copied to `~/eldertree-backups/etcd-snapshots/<node>/`. The copies are 0600 in 0700 directories, because a snapshot holds every Secret.

**Then one server at a time** (`serial: 1`, any failure stops the run):

1. Cordon the node. It is drained only with `-e k3s_upgrade_drain=true`, since restarting K3s doesn't stop running pods.
2. Keep the old binary in `/var/lib/rancher/k3s/binary-backups/`, install the new one and restart `k3s`.
3. Wait for the new process, `/readyz`, the node Ready at the target kubelet version and every etcd member healthy.
4. Uncordon the node, run the `vault-auto-unseal` CronJob as a Job, and wait until every running Vault pod is Ready and unsealed, with one active. Readiness matters: a Vault pod on a node that stopped reporting keeps its old `vault-sealed` label, but Kubernetes marks it not Ready.

If the run stops, fix the cause and run it again: servers already at the target are skipped. A stop between steps 1 and 4 leaves that server cordoned, and a rerun keeps it cordoned because it can't tell that cordon from one you made. Uncordon it yourself once it is healthy, for example `kubectl uncordon node-2.eldertree.local`.

**Usage**:

```bash
cd ansible

# Bump k3s_version in group_vars/all.yml in its own PR, then:
ansible-playbook playbooks/upgrade-k3s.yml --check   # dry run
ansible-playbook playbooks/upgrade-k3s.yml           # every server, in inventory order
ansible-playbook playbooks/upgrade-k3s.yml --limit node-2,node-3

# One-off target without editing group_vars
ansible-playbook playbooks/upgrade-k3s.yml -e k3s_target_version=v1.35.11+k3s1
```

`--check` downloads and verifies the release on the controller, installs the pinned `etcdctl` on the nodes and runs the read-only checks. It takes no snapshot and changes nothing else on the nodes.

**Variables** (can be overridden):

```yaml
k3s_target_version: "{{ k3s_version }}"  # From group_vars/all.yml
k3s_upgrade_drain: false  # Cordon only
k3s_upgrade_drain_timeout: 300
k3s_upgrade_stage_airgap_images: false  # Copy k3s-airgap-images-arm64.tar.zst before the restart
k3s_upgrade_allow_downgrade: false  # Rollback within a minor version
k3s_upgrade_vault_gate: true
k3s_upgrade_min_free_percent: 20
k3s_upgrade_wait_retries: 60  # Each wait gives up after retries x k3s_upgrade_wait_delay (10s)
k3s_upgrade_snapshot_dir: "~/eldertree-backups/etcd-snapshots"
etcdctl_version: v3.6.14  # From group_vars/all.yml, shared with security-update.yml
```

**Rollback**:

- **Within a minor version** (for example v1.35.11 back to v1.35.0): rerun with `-e k3s_target_version=v1.35.0+k3s1 -e k3s_upgrade_allow_downgrade=true`.
- **Across a minor version:** Kubernetes doesn't support minor downgrades, so restore the pre-upgrade snapshot:
  1. Stop `k3s` on every server.
  2. On one server, run the previous binary with `k3s server --cluster-reset --cluster-reset-restore-path=<snapshot>`. The path is local to that server: use its own copy in `/var/lib/rancher/k3s/server/db/snapshots/`, or copy the controller's copy back first.
  3. On the other servers, move `/var/lib/rancher/k3s/server/db` aside and start `k3s` so they rejoin.

  The restore needs the cluster token from `/var/lib/rancher/k3s/server/token`, so keep a copy outside the cluster.

**Related playbooks**:

| Playbook | Purpose | When to Use |
|----------|---------|-------------|
| `security-update.yml` | Rolling OS and firmware update with reboot, gated on etcd, the node and Vault. It doesn't touch K3s and refuses the old K3s options. | Monthly maintenance windows |
| `upgrade-k3s.yml` | Rolling K3s upgrade, without OS updates or a reboot | Kubernetes version upgrades |

### Security update (`playbooks/security-update.yml`)

Rolling OS and firmware update. It runs `apt dist-upgrade`, stages any Raspberry Pi EEPROM update, and reboots a node when `/var/run/reboot-required` exists. It doesn't touch K3s: use `upgrade-k3s.yml` for that.

Every node is a K3s server with an embedded etcd member, so a reboot takes one member down. The next node is touched only once that member is back and healthy, so at most one of the three members is ever down. Every check runs on the node itself, with `k3s kubectl` and with `etcdctl` against `127.0.0.1`. Nothing goes through the VIP, which drops when etcd loses quorum.

**Before anything changes**, on every targeted node:

- The removed K3s options (`k3s_target_version`, `skip_k3s_upgrade`) are not set.
- `k3s.service` is active and runs `/usr/local/bin/k3s`.
- At least `min_disk_space_mb` (1024 MB) is free on `/`.
- The controller downloads `etcdctl`, checks its sha256 and installs it on the nodes. This is `tasks/etcdctl-install.yml`, shared with `upgrade-k3s.yml`.
- Every etcd member is a started voter and healthy.

**Then one node at a time** (`serial: 1`, any failure stops the run):

1. Check that every etcd member is a started, healthy voter and that etcd has at least three members, so one reboot keeps quorum. Check that every running Vault pod is Ready and unsealed, with one active.
2. Cordon the node. It is drained only with `-e security_update_drain=true`, and a drain that fails or times out stops the run.
3. Run `apt dist-upgrade`, stage any EEPROM update and clean up. The EEPROM steps are best effort: a failure there is shown but doesn't stop the run.
4. Reboot if `/var/run/reboot-required` exists, unless `-e skip_reboot=true`.
5. Wait for `k3s.service`, `/readyz`, the node Ready since this boot and every etcd member healthy. The node counts as Ready only once the API also reports the node's current boot ID (`/proc/sys/kernel/random/boot_id`), so a Ready status from before the reboot doesn't count. These waits run even when nothing rebooted, and a wait that runs out stops the run.
6. Uncordon the node. After a reboot, run the `vault-auto-unseal` CronJob as a Job and wait until every running Vault pod is Ready and unsealed, with one active.

If the run stops, fix the cause and run it again. Nodes that are already up to date are checked and cordoned again, but they have nothing to install and don't reboot. A stop after the cordon and before the uncordon leaves that node cordoned, and a rerun keeps it cordoned because it can't tell that cordon from one you made. Uncordon it yourself once it is healthy, for example `kubectl uncordon node-2.eldertree.local`.

**When it stops on purpose**:

- **Vault isn't healthy.** Taking down another Vault pod could leave Vault without a raft quorum, so every running Vault pod must be Ready and unsealed, with one active. The check reads each pod's Ready condition as well as its labels: a Vault pod on a node that stopped reporting keeps its old `vault-sealed` label, but Kubernetes marks it not Ready. A Vault pod also comes back sealed after its node reboots and stays sealed until the next hourly `vault-auto-unseal` run. For example, node-1 rebooted at 01:41 UTC on 2026-12-06 after a freeze, and vault-2 stayed sealed until the 02:00 run (#327). A run started in that window stops before the first node. `-e security_update_vault_gate=false` skips both Vault checks.
- **etcd has fewer than three members**, for example after node-1 leaves etcd (#347). Each reboot of node-2 or node-3 then loses quorum and takes the Kubernetes API down until the node is back. Pass `-e security_update_allow_quorum_loss=true` to accept that.
- **A node runs no K3s server**, for example node-1 before it rejoins (#346). The pre-flight checks fail on it, so leave it out with `--limit node-2,node-3`.
- **The opt-in drain can't finish.** On 2026-12-06 both `external-dns` PodDisruptionBudgets allowed 0 disruptions, and so did `vault` while vault-2 was sealed. A drain of a node that runs those pods times out and stops the run.

**Usage**:

```bash
cd ansible
ansible-playbook playbooks/security-update.yml --check   # dry run
ansible-playbook playbooks/security-update.yml           # every node, in inventory order
ansible-playbook playbooks/security-update.yml --limit node-3
ansible-playbook playbooks/security-update.yml -e skip_reboot=true
```

`--check` installs the pinned `etcdctl` on the nodes (the read-only etcd checks need it) and runs every read-only check: etcd, Vault, `/readyz` and the node's Ready state. apt only simulates the upgrade. Nothing is cordoned, drained, upgraded or rebooted.

**Variables** (can be overridden):

```yaml
min_disk_space_mb: 1024
reboot_timeout: 300  # Seconds
skip_reboot: false
security_update_drain: false  # Cordon only
security_update_drain_timeout: 300
security_update_allow_quorum_loss: false  # Allow a run with fewer than three etcd members
security_update_vault_gate: true
security_update_wait_retries: 60  # Each wait gives up after retries x security_update_wait_delay (10s)
etcdctl_version: v3.6.14  # From group_vars/all.yml, shared with upgrade-k3s.yml
```

### Bootstrap FluxCD (`playbooks/bootstrap-flux.yml`)

Bootstrap FluxCD GitOps on the eldertree cluster. This playbook is idempotent and will skip bootstrap if FluxCD is already installed.

**Features**:

- Checks if FluxCD is already bootstrapped (idempotent)
- Verifies kubeconfig exists before proceeding
- Installs Flux CLI locally if not present
- Bootstraps FluxCD with GitHub repository sync
- Verifies installation after bootstrap

**Usage**:

```bash
cd ansible
ansible-playbook playbooks/bootstrap-flux.yml \
  -e bootstrap_flux=true \
  -e kubeconfig_path=~/.kube/config-eldertree
```

**Variables** (can be overridden):

```yaml
bootstrap_flux: true # Enable/disable bootstrap
kubeconfig_path: "~/.kube/config-eldertree" # Path to kubeconfig
flux_github_owner: "raolivei" # GitHub owner
flux_github_repo: "raolivei" # GitHub repository
flux_github_branch: "main" # Git branch
flux_github_path: "clusters/eldertree" # Path in repository
flux_github_personal: true # Use personal GitHub token
```

**Example with custom variables**:

```bash
ansible-playbook playbooks/bootstrap-flux.yml \
  -e bootstrap_flux=true \
  -e flux_github_owner=myorg \
  -e flux_github_repo=myrepo
```

**Note**: This playbook runs on `localhost` and requires Flux CLI to be installed locally. The kubeconfig must exist before running this playbook (k3s must be installed first).

### Setup Eldertree (`playbooks/setup-eldertree.yml`)

Master playbook that orchestrates the complete eldertree cluster setup. This playbook includes system configuration, k3s installation, and optional FluxCD bootstrap.

**Usage**:

```bash
cd ansible
ansible-playbook playbooks/setup-eldertree.yml \
  -e bootstrap_flux=true
```

**Variables**:

All variables from `setup-system.yml` plus:

- `bootstrap_flux`: Boolean to enable/disable FluxCD bootstrap (default: false)
- `kubeconfig_path`: Path to kubeconfig file (default: `~/.kube/config-eldertree`)

**Workflow**:

1. Runs `setup-system.yml` for system configuration
2. Runs `install-k3s.yml` for k3s cluster installation
3. Optionally runs `bootstrap-flux.yml` if `bootstrap_flux=true`

**Recommended**: Use the `setup-eldertree.sh` script instead, which properly orchestrates all steps.

### Setup All Nodes (`playbooks/setup-all-nodes.yml`) - **Recommended for All Nodes**

Master playbook that configures all nodes in the `raspberry_pi` group (node-1, node-1, eldertree, etc.) with:

- System packages (htop, vim, curl, git, etc.)
- Terminal monitoring tools (btop, tmux, neofetch)
- SSH key configuration
- User setup

**Features**:

- Works on all nodes automatically (uses `inventory_hostname` for hostname)
- DHCP by default (can override with `static_ip` for specific nodes)
- Idempotent (safe to run multiple times)

**Usage**:

```bash
# Run on all nodes
cd ansible
ansible-playbook playbooks/setup-all-nodes.yml

# Run on specific node(s)
ansible-playbook playbooks/setup-all-nodes.yml --limit node-1
ansible-playbook playbooks/setup-all-nodes.yml --limit node-1,node-1

# Override hostname or static IP for specific node
ansible-playbook playbooks/setup-all-nodes.yml --limit node-1 -e static_ip=192.168.2.86
```

**After installation**:

- System info will automatically display when you SSH/login
- Run `btop` for interactive system monitoring
- Run `neofetch` for system info with ASCII art
- All essential packages installed

**Note**: k3s installation is separate:

- Control plane: Use `install-k3s.yml` or `setup-eldertree.yml`
- Worker nodes: Use `install-k3s-worker.yml` with k3s_token

### Setup Terminal Monitoring (`playbooks/setup-terminal-monitoring.yml`)

Installs and configures terminal-based monitoring tools that display system information on login.

**Features**:

- **btop**: Modern, colorful terminal-based system monitor (replacement for htop)
- **neofetch**: System information with ASCII art
- **tmux**: Terminal multiplexer for persistent sessions
- **Login Banner**: Custom system info script that displays on SSH/login
- **Raspberry Pi Metrics**: CPU temperature, voltage, throttling status

**What it does**:

- Installs `btop`, `neofetch`, and `tmux` packages
- Creates `~/.system-info.sh` script with system metrics
- Configures `.bashrc` to display system info on login (interactive shells only)
- Shows: hostname, uptime, CPU temp, load, memory, disk, IP, Kubernetes status

**Usage**:

```bash
cd ansible
ansible-playbook playbooks/setup-terminal-monitoring.yml --ask-pass --ask-become-pass
```

**To target specific host**:

```bash
ansible-playbook playbooks/setup-terminal-monitoring.yml --limit node-1 --ask-pass --ask-become-pass
```

**After installation**:

- System info will automatically display when you SSH/login
- Run `btop` for interactive system monitoring
- Run `neofetch` for system info with ASCII art
- Run `htop` for classic process monitor (already installed)

**Variables**:

Uses the same `target_user` variable as other playbooks (defaults to `raolivei`).

### Configure DNS (`playbooks/configure-dns.yml`)

Configure DNS for eldertree cluster services. This playbook manages local DNS configuration via `/etc/hosts` entries.

**Features**:

- Adds DNS entries for cluster services (\*.eldertree.local)
- Supports Pi-hole DNS (recommended) or /etc/hosts fallback
- Idempotent (won't duplicate entries)

**Usage**:

```bash
cd ansible
ansible-playbook playbooks/configure-dns.yml \
  -e configure_hosts_file=true \
  -e eldertree_ip=192.168.2.83
```

**Variables**:

- `eldertree_ip`: Cluster IP address (default: 192.168.2.83)
- `configure_hosts_file`: Enable /etc/hosts configuration (default: false)
- `services`: List of services to configure (default: predefined list)

**Note**: For better automation, use the convenience script: `./scripts/setup/setup-dns.sh`

### Manage Secrets (`playbooks/manage-secrets.yml`)

Manage secrets in Vault. This playbook provides a declarative way to store secrets in Vault.

**Features**:

- Store multiple secrets in a single run
- Idempotent secret management
- Works with External Secrets Operator

**Usage**:

```bash
cd ansible
ansible-playbook playbooks/manage-secrets.yml \
  -e 'secrets=[
    {path: "secret/pi-fleet/terraform/cloudflare-api-token", data: {api-token: "YOUR_TOKEN"}},
    {path: "secret/pi-fleet/external-dns/cloudflare-api-token", data: {api-token: "YOUR_TOKEN"}}
  ]'
```

**Variables**:

- `kubeconfig_path`: Path to kubeconfig (default: ~/.kube/config-eldertree)
- `vault_namespace`: Vault namespace (default: vault)
- `secrets`: List of secrets to store (see example above)

**Note**: For convenience, use the wrapper script: `./scripts/secrets/store-cloudflare-token.sh YOUR_TOKEN`

### Configure User (`playbooks/configure-user.yml`)

Legacy playbook - use `setup-system.yml` instead for fresh installs.

Creates and configures the `raolivei` user with:

- Admin privileges (sudo access)
- Password: Set via Ansible Vault (see Password Management section)
- Passwordless sudo
- Proper home directory setup

**Usage**:

```bash
cd ansible
ansible-playbook playbooks/configure-user.yml
```

**To target specific host**:

```bash
ansible-playbook playbooks/configure-user.yml --limit node-1
```

**Dry run (check mode)**:

```bash
ansible-playbook playbooks/configure-user.yml --check
```

## Password Management

### ⚠️ Security: Passwords Must Not Be Committed to Git

**NEVER commit passwords to git repositories.** All passwords must be managed via Ansible Vault or environment variables.

### Setting the Password

The password for `raolivei` is hashed using SHA-512 at runtime using Ansible's `password_hash` filter. The password can be set using one of these methods:

1. **Option 1: Use Ansible Vault** (recommended):

   ```bash
   # Create encrypted variables file
   ansible-vault create group_vars/raspberry_pi/vault.yml
   ```

   Add to vault file:

   ```yaml
   vault_target_password: "YourSecurePassword123!"
   ```

   The playbook automatically uses `vault_target_password` if available.

   Run playbook with vault:

   ```bash
   ansible-playbook playbooks/setup-system.yml --ask-vault-pass
   ```

2. **Option 2: Use Environment Variable**:

   ```bash
   export env_target_password="YourSecurePassword123!"
   ansible-playbook playbooks/setup-system.yml
   ```

3. **Option 3: Use Ansible Vault Encrypt String** (for inventory):

   ```bash
   ansible-vault encrypt_string 'YourSecurePassword123!' --name 'ansible_password'
   ```

   Add the encrypted string to `inventory/hosts.yml`:

   ```yaml
   ansible_password: !vault |
     $ANSIBLE_VAULT;1.1;AES256
     ...
   ```

   Update playbook to use vault variable:

   ```yaml
   vars:
     target_password: "{{ vault_target_password }}"
   ```

   Run with vault password:

   ```bash
   ansible-playbook playbooks/configure-user.yml --ask-vault-pass
   ```

4. **Option 3: Use command-line variable**:
   ```bash
   ansible-playbook playbooks/configure-user.yml \
     -e "target_password=NewPassword123!"
   ```

### Generating Password Hash Manually

If you need to generate a password hash manually:

```bash
# Using Python
python3 -c "import crypt; print(crypt.crypt('YourPassword', crypt.mksalt(crypt.METHOD_SHA512)))"

# Using Ansible
ansible localhost -m debug -a "msg={{ 'YourPassword' | password_hash('sha512') }}"
```

## Complete Setup Workflow

For a complete eldertree cluster setup, use the automated script:

```bash
cd pi-fleet
./scripts/setup/setup-eldertree.sh
```

This script orchestrates:

1. **Ansible** - System configuration (`setup-system.yml`)
2. **Ansible** - k3s cluster installation (`install-k3s.yml`)
3. **Ansible** - FluxCD bootstrap (`bootstrap-flux.yml`)

The script is idempotent and can be run multiple times safely.

### Manual Step-by-Step Setup

If you prefer manual control:

**For all nodes (node-1, node-1)**:

```bash
# 1. Setup all nodes (system packages, btop, SSH keys)
cd ansible
ansible-playbook playbooks/setup-all-nodes.yml

# 2. Install k3s control plane (on node-1 only)
ansible-playbook playbooks/install-k3s.yml --limit node-1

# 3. Install k3s worker nodes (on node-1)
# First get the token from control plane:
# ssh raolivei@node-1 "sudo cat /var/lib/rancher/k3s/server/node-token"
ansible-playbook playbooks/install-k3s-worker.yml \
  --limit node-1 \
  -e k3s_token=YOUR_TOKEN_HERE \
  -e k3s_server_url=https://node-1:6443

# 4. Bootstrap FluxCD (optional, on control plane)
ansible-playbook playbooks/bootstrap-flux.yml -e bootstrap_flux=true
```

**For control plane only (node-1)**:

```bash
# 1. System configuration
cd ansible
ansible-playbook playbooks/setup-system.yml --ask-pass --ask-become-pass

# 2. Install k3s
ansible-playbook playbooks/install-k3s.yml --ask-pass --ask-become-pass

# 3. Bootstrap FluxCD (optional)
ansible-playbook playbooks/bootstrap-flux.yml -e bootstrap_flux=true
```

## Running Playbooks

### Basic Usage

```bash
cd ansible
ansible-playbook playbooks/setup-system.yml --ask-pass --ask-become-pass
```

### Common Options

- **Check mode (dry run)**: `--check`
- **Verbose output**: `-v`, `-vv`, `-vvv`
- **Limit to specific hosts**: `--limit eldertree`
- **Ask for sudo password**: `--ask-become-pass`
- **Ask for vault password**: `--ask-vault-pass`
- **Extra variables**: `-e "var=value"`

### Examples

```bash
# Dry run to see what would change
ansible-playbook playbooks/configure-user.yml --check

# Verbose output
ansible-playbook playbooks/configure-user.yml -vv

# Run only on node-1
ansible-playbook playbooks/configure-user.yml --limit node-1

# Run with custom password
ansible-playbook playbooks/configure-user.yml \
  -e "target_password=NewPassword123!"
```

## SSH Configuration

### Using SSH Keys (Recommended)

1. Generate SSH key if you don't have one:

   ```bash
   ssh-keygen -t ed25519 -C "your_email@example.com"
   ```

2. Copy public key to Raspberry Pi:

   ```bash
   ssh-copy-id pi@192.168.2.83
   ```

3. Test connection:
   ```bash
   ssh pi@192.168.2.83
   ```

### Using Password Authentication

If using password authentication, you can:

1. **Set in inventory** (less secure):

   ```yaml
   ansible_password: "your-password"
   ```

2. **Use --ask-pass flag**:
   ```bash
   ansible-playbook playbooks/configure-user.yml --ask-pass
   ```

## Troubleshooting

### Connection Issues

- **Host key checking**: Disabled in `ansible.cfg` for convenience. Re-enable for production.
- **SSH timeout**: Increase timeout in `ansible.cfg`:
  ```ini
  [ssh_connection]
  timeout = 30
  ```

### Permission Issues

- Ensure the connecting user (`pi`) has sudo access
- Use `--ask-become-pass` if sudo requires password

### Testing Connection

Test connectivity to hosts:

```bash
ansible all -m ping
```

Test with specific user:

```bash
ansible all -m ping -u pi
```

### FluxCD Bootstrap Issues

- **Kubeconfig not found**: Ensure Ansible playbook `install-k3s.yml` has been run to install k3s and generate kubeconfig
- **Flux CLI not found**: Install with `brew install fluxcd/tap/flux`
- **GitHub token**: Ensure GitHub token is configured for Flux bootstrap (check `~/.config/gh/` or set `GITHUB_TOKEN`)
- **Already bootstrapped**: Playbook will skip bootstrap if FluxCD is already installed (idempotent)

### k3s Installation Issues

- **Ansible fails**: Check SSH connectivity and credentials
- **k3s not ready**: Check k3s service on Pi: `ssh pi@<IP> 'sudo systemctl status k3s'`
- **Cgroup errors**: The playbook will automatically configure cgroups and reboot if needed
- **Kubeconfig missing**: Re-run `install-k3s.yml` to regenerate kubeconfig
- **Reboot required**: If cgroups are updated, the Pi will reboot automatically. The playbook waits for it to come back online.

## Password Management

The default password for `raolivei@node-x` is set via Raspberry Pi Imager. To use password authentication securely:

### Option 1: Environment Variable (One-time Use, No File Written)

```bash
# Method A: Use helper script (sets password without writing to file)
source ansible/set-password.sh
ansible-playbook playbooks/setup-system.yml --ask-pass --ask-become-pass

# Method B: Set manually (temporary, not persisted)
export env_target_password='your-password-here'
ansible-playbook playbooks/setup-system.yml --ask-pass --ask-become-pass
```

**Note**: The helper script (`set-password.sh`) contains the password but is gitignored. It sets the environment variable temporarily without writing to any persistent file.

### Option 2: Ansible Vault (Recommended for Repeated Use)

1. Create an encrypted vault file:
   ```bash
   ansible-vault create ansible/group_vars/raspberry_pi/vault.yml
   ```

2. Add the password:
   ```yaml
   vault_target_password: 'your-password-here'
   ```

3. Use the vault file:
   ```bash
   ansible-playbook playbooks/setup-system.yml --ask-vault-pass
   ```

### Option 3: Local Secrets File (Gitignored)

1. Copy the example file:
   ```bash
   cp ansible/.env.secrets.example ansible/.env.secrets
   ```

2. Edit `ansible/.env.secrets` and add your password:
   ```bash
   env_target_password='your-password-here'
   ```

3. Source before running playbooks:
   ```bash
   source ansible/.env.secrets
   ansible-playbook playbooks/setup-system.yml --ask-pass
   ```

**Security Best Practices:**
- ✅ **Never commit passwords to git**
- ✅ Prefer SSH keys over passwords (configured via Raspberry Pi Imager)
- ✅ Use Ansible Vault for production environments
- ✅ Rotate passwords after initial setup

## Security Considerations

1. **Password Storage**: See [Password Management](#password-management) section above for secure options
2. **SSH Keys**: Prefer SSH key authentication over passwords (configured via Raspberry Pi Imager)
3. **Host Key Checking**: Re-enable in production environments
4. **Sudo Access**: The playbook configures passwordless sudo. Consider requiring passwords for production:
   ```yaml
   line: "{{ target_user }} ALL=(ALL) ALL"
   ```

## Adding New Playbooks

To add a new playbook:

1. Create file in `playbooks/` directory
2. Follow Ansible best practices
3. Update this README with usage instructions
4. Test with `--check` first

Example structure:

```yaml
---
- name: Description of playbook
  hosts: raspberry_pi
  become: yes
  tasks:
    - name: Task description
      # ... task configuration
```
