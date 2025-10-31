# Ansible: Windows IIS + Linux Nginx Config Management

Demonstrates **Infrastructure as Code (IaC)** using Ansible to:
- Deploy and harden **IIS** on Windows Server
- Deploy **Nginx** on RHEL/CentOS
- Enforce config drift detection

## Inventory
inventory/hosts.ini

## Playbooks
- 'site-windows.yml' -> IIS + URL Rewrite
- 'site-linux.yml' -> Nginx + SSL

## Run
ansible-playbook -i inventory/hosts.ini site-windows.yml

Built by Victor Chen-RHCSA-Bridging to SRE

### ansible.cfg
[defaults]
inventory = inventory/hosts.ini
roles_path = roles
