# Infrastructure

Reproducible Ubuntu server configuration, independent of the workstation
installer. Run Ansible from Ubuntu itself (or another Linux controller).

## Files

- playbooks/ubuntu-server.yml: SSH, Tailscale and systemd power management.
- inventory/hosts.example.yml: safe public configuration for the local Ubuntu machine.
- .gitignore: excludes local inventories and common secret files within this folder.

## Deploy on an Ubuntu laptop

From the repository root:

```bash
sudo apt update
sudo apt install -y ansible
cd infrastructure
ansible-playbook -i inventory/hosts.example.yml playbooks/ubuntu-server.yml --syntax-check
ansible-playbook -i inventory/hosts.example.yml playbooks/ubuntu-server.yml --ask-become-pass
```

Then reboot once, reconnect to SSH, and test with the lid closed. If Tailscale
is not yet authenticated, run sudo tailscale up and sign in interactively.

The playbook does not change existing SSH keys, SSH authentication policy,
Tailscale identity, Wi-Fi credentials or firewall settings.

## Variables

| Variable | Default | Effect |
| --- | --- | --- |
| always_on | true | Disable systemd sleep and ignore lid close, including on battery. |
| install_ssh | true | Install and enable OpenSSH. |
| install_tailscale | true | Install and enable Tailscale. |

Setting either installation variable to false skips management; it does not
remove or disable an existing service. To customize settings, copy
inventory/hosts.example.yml to inventory/hosts.local.yml, edit it, and use
that file with the -i option. Do not commit it.

For remote automation from Linux, change the private inventory's localhost
entry to a host alias and set ansible_host, ansible_user and
ansible_connection: ssh. Use your existing SSH agent or key, not a password
in the inventory.

## Restore normal sleep policy

```bash
ansible-playbook -i inventory/hosts.example.yml playbooks/ubuntu-server.yml -e always_on=false --ask-become-pass
sudo reboot
```

This removes only the two power-policy files managed by this playbook.
It does not undo prior independent changes to Ubuntu's power settings.

## Portable operation

Connect to a saved Wi-Fi network, Ethernet, or your phone's hotspot.
Ensure the network profile can autoconnect without a logged-in user.
Tailscale reconnects when internet service returns. Keep the laptop
ventilated and use a compatible charger. Do not run it in a bag or hot car.
When the battery is empty or the laptop is shut down, SSH is unavailable.

## Security

This repository may be public. Keep private SSH keys, passphrases, API
tokens and real deployment inventories off Git. Use a password manager
or encrypted Ansible Vault values where appropriate. Git ignore rules
do not protect secrets already committed or added with git add -f.
