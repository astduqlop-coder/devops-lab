# devops-lab

Idempotent, multi-distro Ansible automation for provisioning host firewalls, Docker Engine, and container-hardened deployments of [syspulse](https://github.com/astduqlop-coder/syspulse) across Ubuntu LTS and Rocky Linux nodes.

## Lab Topology

```mermaid
flowchart LR
    CTRL["WSL 2 Control Node: Ubuntu 26.04.1 LTS + Ansible"] --> NET["Hyper-V Lab Subnet: 10.10.20.0/24"]
    NET --> UBUNTU["srvubuntu01: 10.10.20.11 - Ubuntu 26.04.1 LTS"]
    NET --> ROCKY["srvrocky01: 10.10.20.12 - Rocky Linux 10.3"]
```

| Node | Inventory Group | Private IP | OS | Security & Runtime Stack |
| :--- | :--- | :--- | :--- | :--- |
| `srvubuntu01` | `ubuntu_servers` | `10.10.20.11` | Ubuntu 26.04.1 LTS | `ufw` (deny incoming, `22/tcp`, `8000/tcp` from `10.10.20.0/24`), Docker CE (`deb822_repository`) |
| `srvrocky01` | `rocky_servers` | `10.10.20.12` | Rocky Linux 10.3 | `firewalld` (SSH + rich rule `8000/tcp` from `10.10.20.0/24`), SELinux `Enforcing`, Docker CE (`nftables`) |

## Multi-Distro Technical Decisions

| Concern | Ubuntu (`Debian` family) | Rocky Linux (`RedHat` family) | Rationale & Verification |
| :--- | :--- | :--- | :--- |
| **Host Firewall** | `community.general.ufw`: allows `22/tcp`, allows `8000/tcp` (`syspulse_port`) from `10.10.20.0/24` (`lab_subnet`), default incoming `deny`, default outgoing `allow`. | `ansible.posix.firewalld`: enables `ssh` (`offline: true`), starts `firewalld`, adds rich rule `rule family="ipv4" source address="10.10.20.0/24" port port="8000" protocol="tcp" accept`. | Restricts telemetry port `8000/tcp` strictly to `lab_subnet` (`10.10.20.0/24`) while preserving SSH access before enabling the firewall. |
| **SELinux & Volume Labeling** | Not enforced; `/opt/syspulse/host-os-release` is mounted as `:ro`. | `getenforce` runs with `changed_when: false` and `check_mode: false`, followed by `ansible.builtin.assert` requiring `Enforcing`; mount appends `:ro,Z` via conditional Jinja expression. | Ensures `--check` mode succeeds without skipping runtime verification while giving the container private SELinux relabeling (`:ro,Z`) without weakening SELinux. |
| **Docker CE on EL10** | Standard `docker-ce` installation via `deb822_repository`. | Installs `docker-ce` from CentOS repo (`$releasever/$basearch`), writes `{"firewall-backend": "nftables"}` in `/etc/docker/daemon.json` (`distribution_major_version >= 10`), sets `net.ipv4.ip_forward = "1"` in `/etc/sysctl.d/99-docker-ip-forward.conf`. | Aligns Docker container networking with EL10 native `nftables` and ensures IPv4 forwarding is persisted and reloaded. |
| **GPG Key Integrity** | Downloads `https://download.docker.com/linux/ubuntu/gpg` to `/etc/apt/keyrings/docker.asc` via `ansible.builtin.get_url` verified with `checksum: "{{ docker_ubuntu_gpg_checksum }}"` (`sha256:1500c1f56fa9e26b9b8f42452a553675796ade0807cdce11975eb98170b3a570`). | Configures `yum_repository` with `gpgcheck: true` and official CentOS GPG key. | Prevents unverified repository keys and ensures reproducible apt keyring provisioning. |
| **Idempotency & Check Mode** | `update_cache: "{{ docker_apt_repo.changed }}"`, dynamic `docker_user` (`ansible_user \| default(ansible_facts['env']['SUDO_USER'] \| default(''), true)`), `when: not ansible_check_mode` on runtime container health checks. | Same dynamic `docker_user` and `when: not ansible_check_mode` guards on `docker inspect` and `ansible.builtin.uri` `/health` checks. | Achieves `changed=0` on repeated runs and clean `--check --diff` dry-runs without hardcoded local usernames. |

## Reproducible Setup & Deployment

### 1. Install Required Ansible Collections

```bash
ansible-galaxy collection install -r ansible/requirements.yml
```

This installs `community.docker`, `community.general`, and `ansible.posix`.

### 2. Configure SSH Access (`~/.ssh/config`)

Define generic SSH host aliases matching `ansible/inventory/hosts.yml`:

```sshconfig
Host srvubuntu01
    HostName 10.10.20.11
    User <ssh_user>
    IdentityFile <ssh_key_path>
    IdentitiesOnly yes

Host srvrocky01
    HostName 10.10.20.12
    User <ssh_user>
    IdentityFile <ssh_key_path>
    IdentitiesOnly yes
```

### 3. Verify Connectivity & Bootstrap Nodes

`ansible.cfg` preconfigures `inventory = ./ansible/inventory/hosts.yml` and `roles_path = ./ansible/roles`:

```bash
ansible all -m ping
ansible-playbook ansible/playbooks/bootstrap.yml
```

### 4. Validate & Deploy `syspulse`

Run syntax validation and dry-run (`--check --diff`) before applying:

```bash
ansible-playbook --syntax-check ansible/playbooks/deploy-syspulse.yml
ansible-playbook --check --diff ansible/playbooks/deploy-syspulse.yml
ansible-playbook ansible/playbooks/deploy-syspulse.yml
```

Default variables in `ansible/inventory/group_vars/all.yml` deploy `ghcr.io/astduqlop-coder/syspulse:latest` to `/opt/syspulse` on port `8000` (`SYSPULSE_ENV=prod`, `SYSPULSE_NODE_LABEL=<inventory_hostname>`, `pull: missing`) with `read_only: true`, `tmpfs: [/tmp]`, `cap_drop: [ALL]`, and `no-new-privileges:true`.

## Post-Deployment Verification

### Endpoint Health Checks (from Control Node)

```bash
curl -fsS http://10.10.20.11:8000/health
curl -fsS http://10.10.20.12:8000/health
```

### Container Hardening Inspection

Verify `syspulse` runtime hardening flags and health status on both nodes:

```bash
ansible all -b -m command -a "docker inspect --format '{{.State.Health.Status}} | User={{.Config.User}} | ReadOnly={{.HostConfig.ReadonlyRootfs}} | CapDrop={{.HostConfig.CapDrop}} | SecOpt={{.HostConfig.SecurityOpt}}' syspulse"
```

### SELinux & Host Firewall Checks

```bash
# Rocky Linux: verify SELinux Enforcing and firewalld rules
ssh srvrocky01 "getenforce && sudo firewall-cmd --list-all"

# Ubuntu: verify ufw rules
ssh srvubuntu01 "sudo ufw status verbose"
```

## Related Documentation

- Application repository and CI/CD pipeline: [syspulse](https://github.com/astduqlop-coder/syspulse)
- Current laboratory state log: [docs/LAB_STATE.md](docs/LAB_STATE.md)
