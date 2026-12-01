# IaC Ansible: Rocky Linux 8.10 K3s

This repository defines a guarded Ansible workflow for two separate K3s environments:

- VMware: the already-existing control-plane node k3s-m1 is external and is never inventoried or modified. Only VMware w1 and w2 are managed as agents.
- KT Cloud: a new m1 server and w1/w2 agents are managed from the KT Cloud inventory.

The latest project instruction disables and stops firewalld on managed workers and KT Cloud nodes. SELinux remains Enforcing. Cloud security-group rules are outside this repository and are not changed.

## Safety boundaries

- VMware inventory contains exactly w1 and w2. VMware m1 must not be added to it.
- Every mutating node playbook checks the exact environment allowlist and expected host address. Most use serial execution and fail fast.
- K3s installation is blocked until the pinned version is explicitly confirmed. Existing non-matching installations and unowned configuration files are preserved and cause a stop.
- Duplicate machine IDs or SSH host keys are repaired only when detected within the selected environment. New host keys are read over the existing authenticated session and recorded before SSH reconnects.
- Existing controller SSH keys are reused; this project does not create or replace private keys. Public-key and token tasks suppress secret-bearing output.
- K3s tokens belong only in an Ansible Vault encrypted file. Do not add private keys, kubeconfig, tokens, passwords, cloud credentials, or secret outputs to Git.
- Network smoke checks create temporary pods and a service in a uniquely named namespace, then remove that namespace. These checks are not read-only.
- On 2026-11-29, `controller_setup.yml` and `os_bootstrap.yml` completed successfully against KT Cloud pj2 m1/w1/w2. K3s installation and OS baseline plays have not yet been run for that cluster.

## Before using it on the controller

First review this directory against the existing `/home/admin/ansible-k3s` project. Do not copy over that project or overwrite its files. The intended controller already has Rocky Linux 9.8, the `/home/admin/dev312` virtual environment, ansible-core 2.21.6, and the existing key pair at `/home/admin/.ssh/id_ed25519_ansible`. Keep those credentials outside this repository.

The controller setup playbook checks the existing venv and key pair, enforces private-key permissions, and adds a dedicated SSH config include while preserving existing config. SSH trust uses `accept-new` only for this repository's Ansible connections: the first key is recorded automatically, while a changed known key is still rejected. It may install the pinned `ansible.posix` collection if missing.

The same controller setup also creates shell aliases on `k3s-hq`:

- VMware workers use `ssh w1` and `ssh w2`.
- KT Cloud uses `ssh kt-m1`, `ssh kt-w1`, and `ssh kt-w2`, with workers routed through `kt-m1` using `ProxyJump`.

These aliases are on the Ansible Controller, not on cluster nodes. Alias creation does not install the controller key on remote nodes; the bootstrap role does that after initial SSH authentication succeeds.

## Required values before a future run

1. The normal KT Cloud inventory records the currently confirmed endpoints: m1 public IP/port `211.253.9.188:22130`, node IPs `10.28.1.130` through `10.28.1.132`, root login, and worker `ProxyJump` through `kt-m1`. The bootstrap inventory uses the current direct public SSH port mappings (`22130`–`22132`) and the existing Controller key. For new VMs, attach the matching public key at creation and update both inventories with the actual addresses and ports; never put passwords or private keys in Git.
2. Confirm the target addresses and login users in each inventory before a run. SSH first-use trust is configured only for this repository; an existing changed host key still fails closed.
3. Set `k3s_version_confirmed` to true only after confirming that the release is available and that the VMware server's existing version is compatible. The current version value is a proposed pin, not a live-verified release.
4. Create an encrypted `group_vars/vault.yml` with the existing VMware join token, the new KT Cloud cluster token, and the existing VMware server kubeconfig as `vault_vmware_kubeconfig`. Keep the vault password outside Git. Join tokens and the administrator kubeconfig are separate secrets with different purposes.
5. Install or locate the `kubectl` client in the existing controller environment. The pinned `ansible.posix` and `community.general` collections do not provide kubectl, so the verification play checks that the executable is already available and stops if it is missing; it does not install software. VMware verification restores the kubeconfig to `/home/admin/.config/k3s/vmware-kubeconfig` with directory mode `0700` and file mode `0600`. The kubeconfig is stored in Ansible Vault and restored to this fixed path for verification.
6. Confirm KT Cloud security groups allow required K3s API, node-to-node, overlay, DNS, and NodePort traffic. This project intentionally does not change cloud firewall rules.

Rocky Linux 8.10 nodes are expected to use Python 3.9.25 at `/usr/bin/python3.9` for Ansible while leaving the system `/usr/bin/python3` default untouched. The bootstrap uses raw commands until that interpreter is available.

## Suggested staged workflow

Run from the existing controller virtual environment. The bootstrap inventory reaches nodes through their initial public SSH port mappings, configures the KT Cloud secondary NIC before private Worker routing is assumed, and installs/verifies the existing Controller key. Then switch to the normal inventory, where Workers use their private IPs through the m1 Bastion.

```bash
ansible-playbook -i inventory/ktcloud/bootstrap.ini playbooks/controller_setup.yml
ansible-playbook -i inventory/ktcloud/bootstrap.ini playbooks/os_bootstrap.yml
ansible-playbook -i inventory/ktcloud/hosts.ini playbooks/os_bootstrap.yml
ansible-playbook -i inventory/ktcloud/hosts.ini playbooks/node_identity.yml
ansible-playbook -i inventory/ktcloud/hosts.ini playbooks/os_baseline.yml
ansible-playbook -i inventory/ktcloud/hosts.ini playbooks/k3s_server.yml --ask-vault-pass
ansible-playbook -i inventory/ktcloud/hosts.ini playbooks/k3s_agent.yml --ask-vault-pass
ansible-playbook -i inventory/ktcloud/hosts.ini playbooks/cluster_verify_ktcloud.yml
```

Run commands from the repository root so `ansible.cfg` relative paths resolve consistently.

For the one-time VMware kubeconfig import, the repository owner should use their approved m1 access method to copy `/etc/rancher/k3s/k3s.yaml` to `/home/admin/.config/k3s/vmware-kubeconfig.bootstrap` on the controller, with the directory mode `0700` and file mode `0600`.

Do not send the file contents to a terminal, chat, or log. If using SSH, redirect the remote `sudo cat /etc/rancher/k3s/k3s.yaml` output directly to that protected local file; first verify the approved SSH alias, username, and access route.

Update the copied kubeconfig's API server address to the existing VMware API endpoint if it still points to localhost, without displaying credential fields.

Use `ansible-vault edit group_vars/vault.yml` to add the file contents under `vault_vmware_kubeconfig: |` with correct YAML indentation. Save and close the editor, then delete the temporary plaintext copy. This operation is intentionally not performed by this workflow and must not be automated by connecting to m1.

The encrypted Vault value is restored to the fixed protected path whenever verification runs. The VMware verification only reads Kubernetes node and pod state; network smoke tests are disabled for this playbook because they create temporary workloads. VMware worker installation still uses the separate vaulted join token.

```bash
ansible-playbook -i inventory/vmware/hosts.ini playbooks/controller_setup.yml
ansible-playbook -i inventory/vmware/hosts.ini playbooks/os_bootstrap.yml
ansible-playbook -i inventory/vmware/hosts.ini playbooks/node_identity.yml
ansible-playbook -i inventory/vmware/hosts.ini playbooks/os_baseline.yml
ansible-playbook -i inventory/vmware/hosts.ini playbooks/k3s_agent.yml --ask-vault-pass
ansible-playbook -i inventory/vmware/hosts.ini playbooks/cluster_verify_vmware.yml --ask-vault-pass
```

The shared `group_vars/all.yml`, `group_vars/k3s_agents.yml`, and `group_vars/k3s_servers.yml` are stored under `playbooks/group_vars/`, where Ansible's `host_group_vars` plugin discovers them for playbooks in this directory. Environment-specific values stay under each inventory's `group_vars/` and remain separate.

The encrypted vault remains at repository-root `group_vars/vault.yml` and is loaded explicitly by the server, agent, and VMware verification plays.

The combined `vmware.yml` and `ktcloud.yml` entry points run their respective stages in order for nodes that already accept the dedicated key. A fresh KT Cloud deployment must use the staged bootstrap flow first, because its initial connection uses the image-provided login key. Staged commands are recommended for review between changes.

Both installation paths change node state; VMware verification is read-only against the cluster API. Do not run installations until all placeholders, tokens, host fingerprints, release confirmation, and network prerequisites have been reviewed.

The optional reboot recovery playbook reboots one node at a time and requires the explicit extra variable `reboot_recovery_authorized=true`. Use it only after a separate maintenance approval:

```bash
ansible-playbook -i inventory/ktcloud/hosts.ini playbooks/reboot_verify.yml -e reboot_recovery_authorized=true
```

## VMware w1-only staged execution

Run from the repository root in the existing controller virtual environment. `--limit w1` restricts all remote play targets to w1; identity facts are compared among selected hosts only.

The pre-install check requires the existing K3s API to be reachable from the worker. Then run the separate controller-side cluster verification after configuring the kubeconfig in Ansible Vault. It reads Kubernetes state, and network smoke resources are disabled by default.

Agent join and cluster reads use the existing m1 API endpoint without managing m1 over SSH or changing its OS, K3s configuration, or workloads.

```bash
ansible-playbook -i inventory/vmware/hosts.ini playbooks/vmware.yml --limit w1 --ask-vault-pass
ansible-playbook -i inventory/vmware/hosts.ini playbooks/cluster_verify_vmware.yml --ask-vault-pass
```

K3s agent installation does not require a kubeconfig. The separate verification command does. Network smoke tests remain disabled by default. Failed joins may leave local agent files or a Kubernetes Node object; removal is a separate recovery operation.

## Local validation

On the controller, install the pinned collection and parse the inventories before any execution:

```bash
ansible-galaxy collection install -r collections/requirements.yml
ansible-inventory -i inventory/vmware/hosts.ini --playbook-dir playbooks --graph
ansible-inventory -i inventory/ktcloud/bootstrap.ini --playbook-dir playbooks --graph
ansible-inventory -i inventory/ktcloud/hosts.ini --playbook-dir playbooks --graph
```

For `ansible-inventory`, pass `--playbook-dir playbooks` so the shared group variables beside the playbooks are loaded too.

To inspect only the non-secret values needed for the VMware worker run:

```bash
ansible-inventory -i inventory/vmware/hosts.ini --playbook-dir playbooks --host w1 | python3 -c 'import json,sys; d=json.load(sys.stdin); keys=("controller_venv_path","target_environment","k3s_service_name","k3s_node_role","k3s_server_url"); print(json.dumps({k:d.get(k) for k in keys}, indent=2))'
```

Then run syntax checks for each playbook using the matching inventory. For example:

```bash
ansible-playbook -i inventory/vmware/hosts.ini playbooks/vmware.yml --syntax-check
ansible-playbook -i inventory/ktcloud/bootstrap.ini playbooks/os_bootstrap.yml --syntax-check
ansible-playbook -i inventory/ktcloud/hosts.ini playbooks/ktcloud.yml --syntax-check
```

These checks do not contact or modify managed nodes.

On `k3s-hq`, run Ansible from `/home/admin/IaC` with the existing `/home/admin/dev312` environment. Shared variables such as `controller_venv_path` load from `playbooks/group_vars/` for playbook runs. When using `ansible-inventory`, pass `--playbook-dir playbooks` to load those same variables.

The VMware worker playbooks have not been run; previous read-only checks found their identities and service state still require review. For KT Cloud, the 2026-11-29 bootstrap run succeeded on all three nodes. The full K3s flow remains pending; m1 was previously observed with SELinux Disabled, which the OS baseline deliberately rejects.

Changes should be reviewed locally and then committed/pushed manually by the repository owner. Never commit secret files.