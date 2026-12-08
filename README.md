# Omnissa Automate

Ansible playbook for creating Windows VDI VMs on Proxmox, joining them to Active Directory, and registering them with Omnissa Horizon.

## Requirements

- RHEL 8/9 controller
- Python 3.10+
- Ansible Core 2.17+
- Network access to the Proxmox API
- WinRM access to Windows VMs on port 5985
- A Windows template with DHCP and QEMU Guest Agent enabled
- Access to DNS and an Active Directory domain controller

## Setup

Install the required packages:

```sh
sudo dnf install -y git python3 python3-pip ansible-core
```

Install the Python libraries used by the playbook:

```sh
python3 -m pip install --target "$HOME/.local/share/omnissa-ansible" \
  proxmoxer requests pywinrm
export PYTHONPATH="$HOME/.local/share/omnissa-ansible${PYTHONPATH:+:$PYTHONPATH}"
```

Run the `export` command again in each new shell.

Clone the repository:

```sh
git clone https://github.com/Neyrrs/ansible_omnissa_support.git
cd ansible_omnissa_support
```

Install the bundled Ansible collections:

```sh
ansible-galaxy collection install -r collections/requirements.yml -p collections
```

## Configuration

Edit [vars/vars.yml](vars/vars.yml):

- Proxmox host, API account, node, storage, and Windows template
- Windows domain and Organizational Unit
- Horizon Connection Server
- Horizon Agent installer path on the Windows template

Create the encrypted credential file:

```sh
ansible-vault create vars/vault.yml
```

Use [vars/vault.example.yml](vars/vault.example.yml) as a reference. Store these credentials in `vars/vault.yml`:

- Proxmox API password
- Windows local administrator account
- Active Directory join account
- Horizon registration account

Useful Vault commands:

```sh
ansible-vault edit vars/vault.yml    # Edit credentials
ansible-vault rekey vars/vault.yml   # Change the Vault password
```

## Run

Check the playbook syntax:

```sh
ansible-playbook -i localhost, playbook.yml --syntax-check --ask-vault-pass
```

Run the playbook:

```sh
ansible-playbook -i localhost, playbook.yml --ask-vault-pass
```

Enter the Vault password, then enter the number of VDIs to create.
VDIs are processed sequentially from an in-memory queue on the Ansible
controller; the playbook does not create worker hosts.

To set the VDI count directly:

```sh
ansible-playbook -i localhost, playbook.yml --ask-vault-pass \
  -e survey_vdi_count=2
```

## Verify

- Review the VM status summary at the end of the playbook.
- Fix failed VMs before rerunning the playbook to avoid creating extra batches.
- In the Horizon Console, check **Settings > Registered Machines > Others** after successful registration.
