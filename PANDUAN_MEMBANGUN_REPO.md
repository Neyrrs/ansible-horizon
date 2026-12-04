# Guide to Building the Automation Repository

A short guide to developing Ansible automation that creates Windows VMs on
Proxmox, joins them to Active Directory, and registers the Horizon Agent.
Adapt the steps and components to your environment; do not copy credentials or
example infrastructure details.

## Development workflow

### 1. Define the automation's goals and boundaries

Specify the desired outcome, process sequence, required inputs, and failure
handling. In this repository, the workflow provisions VMs, waits for
connectivity, joins the domain, registers Horizon, and reports the status of
each VM.

### 2. Confirm the environment prerequisites

Prepare an Ansible controller, a Windows template, QEMU Guest Agent, DHCP,
connectivity to the Proxmox API and WinRM, VM access to DNS and a domain
controller, and the Horizon Agent installer.

### 3. Set up the structure and dependencies

Organize the repository for Ansible configuration, playbooks, variables,
documentation, and reusable roles. Record the required Ansible, collection,
and Python library versions, and choose installation sources according to
environment policy.

For example, on a Fedora/RHEL-family controller, install the system packages
and check the versions:

```sh
sudo dnf install -y ansible-core python3 python3-pip
python3 --version
ansible --version
```

This project requires Python 3.10 or later, `ansible-core` 2.17 or later, and
the Python libraries `proxmoxer>=2.3`, `requests`, and `pywinrm`. If the OS
packages do not meet the version requirements, install the dependencies in a
user-owned directory instead of changing the system Python:

```sh
python3 -m pip install --target "$HOME/.local/share/omnissa-ansible" \
  'ansible-core>=2.17' 'proxmoxer>=2.3' requests pywinrm
export PYTHONPATH="$HOME/.local/share/omnissa-ansible${PYTHONPATH:+:$PYTHONPATH}"
export PATH="$HOME/.local/share/omnissa-ansible/bin:$PATH"
ansible --version
```

Run both `export` commands again in each new shell used for this project.
All Python libraries must be available to the Python interpreter used by
Ansible.

### 4. Install the Ansible collections

From the repository root, install the required collections. The three
collections (`community.proxmox`, `microsoft.ad`, and `ansible.windows`) are
installed offline from archives in [vendor/](vendor/). The extracted files go
under `collections/ansible_collections/`, which Git ignores.

```sh
ansible-galaxy collection install -r collections/requirements.yml -p collections
```

### 5. Separate configuration from secrets

Keep environment settings in variables that are easy to customize. Store
passwords and other credentials with Ansible Vault. Example configuration
files should contain variable names and placeholder values only.

### 6. Develop automation by responsibility

Separate provisioning, domain joining, and Horizon registration. Make sure
each stage checks its prerequisites, can be safely rerun, and reports a clear
status. Run Horizon registration only after the domain join succeeds.

### 7. Orchestrate and validate the workflow

Use the playbook to control the process sequence. Check the syntax and
configuration, then test with a small number of VMs in a safe environment.
Verify the results in Proxmox, Windows, Active Directory, and Horizon before
running a larger batch.

From the repository root, the following commands validate and run the
playbook:

```sh
ansible-playbook -i localhost, playbook.yml --syntax-check --ask-vault-pass
ansible-playbook -i localhost, playbook.yml --ask-vault-pass
```

The comma after `localhost` is required. The playbook prompts for the vault
password and the number of VMs. To specify the number of VMs on the command
line, add `-e survey_vdi_count=2` to the second command.

### 8. Review the results and document changes

Review the status summary for each VM and understand the cause of any failure
before retrying. A new run can create additional VMs. Update the README and
workflow documentation when behavior or prerequisites change. Before saving
changes to Git, make sure no plaintext secrets are included.

## Repository-specific setup

### Configure Proxmox, Windows, and Active Directory

- In [vars/vars.yml](vars/vars.yml), set the Proxmox API address and account,
  node, storage, and Windows template name. The API account needs permission to
  clone and start VMs and to read guest status and network information. Set
  `proxmox_parallelism` to control the maximum number of VMs processed
  concurrently. Adjust `forks` in [ansible.cfg](ansible.cfg) as well if you
  need a limit higher than 5.
- Set `ad_dns_server`, `ad_domain`, and `ad_ou` for your environment. You can
  add values to `vars/vars.yml` to override the role defaults.
- Prepare the Windows template with QEMU Guest Agent enabled in Windows and in
  the Proxmox VM configuration. Enable DHCP on the Windows network adapter so
  each cloned VM obtains an IPv4 address automatically. The controller needs
  access to the Proxmox API and WinRM on the VM (HTTP port 5985 with NTLM).
  VMs need access to DNS and the domain controller.
- The playbook checks for an IPv4 address after the VM starts, retrying up to
  60 times with a 5-second delay. Set `proxmox_dhcp_retries` and
  `proxmox_dhcp_retry_delay` in `vars/vars.yml` if needed.

### Set up credentials with Ansible Vault

See [vars/vault.example.yml](vars/vault.example.yml) for the variable names.
The vault must contain the Proxmox API account password, the local Windows
administrator account password used for WinRM, and an Active Directory
account authorized to join computers to the target OU.

To edit an existing vault, enter its current vault password:

```sh
ansible-vault edit vars/vault.yml
```

If `vars/vault.yml` does not exist, create it with
`ansible-vault create vars/vault.yml`, then add the variables shown in the
example. Store credentials only in the encrypted file.

### Register VDIs with the Horizon Connection Server

Registration runs after a VDI successfully joins Active Directory. Set the
server name and installer path in the Windows template through `vars/vars.yml`:

```yaml
horizon_connection_server: horizon.example.local
horizon_agent_installer_path: 'C:\Installers\Horizon-Agent.exe'
```

Set `horizon_registration_user` in `vars/vars.yml` to a domain account
authorized to register the agent with Horizon. Store
`horizon_registration_password` in `vars/vault.yml`.

The `join_horizon` role runs the installer locally on each VDI in unmanaged
mode through `ansible.windows`, which is included in the collection
requirements. Prepare the template with the installer file and make sure
Windows is not already registered with Horizon.

The `registration_submitted` status means the installer completed. Check the
VDI under **Settings → Registered Machines → Others** in the Horizon Console
before adding it to a manual desktop pool.

[Omnissa documentation](https://docs.omnissa.com/Desktops-and-Applications-in-Horizon-V2606/InstallHorizonAgentonaNonvSphereMachine/)
