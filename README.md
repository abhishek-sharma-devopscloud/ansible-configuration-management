# Ansible Configuration Management

A practical Ansible project that configures Linux web servers consistently. It uses an inventory, reusable role, variables, templates, handlers, and a validation playbook to install and configure Nginx.

## What this project demonstrates

- Inventory-based server management
- SSH connectivity to managed Linux hosts
- Reusable Ansible roles
- Variables and Jinja2 templates
- Idempotent package and service management
- Handlers to restart Nginx only when configuration changes
- Syntax checks and deployment verification

## Architecture

```text
Ansible Control Node
        |
        | SSH
        v
Linux Managed Host(s)
        |
        +-- Install Nginx
        +-- Deploy Nginx configuration
        +-- Deploy website page
        +-- Enable and start service
```

## Prerequisites

Control node:
- Linux, macOS, or WSL
- Python 3
- Ansible Core

Managed nodes:
- Supported Linux distribution using `apt` or `dnf`
- SSH access
- A user with sudo privileges

Install Ansible on an Ubuntu/Debian control node:

```bash
sudo apt update
sudo apt install -y ansible
ansible --version
```

## Configure inventory

Copy the example inventory and edit it:

```bash
cp inventory/hosts.ini.example inventory/hosts.ini
```

Update the host address and SSH user:

```ini
[webservers]
web1 ansible_host=192.0.2.10 ansible_user=ec2-user
```

Use your real private IP or DNS name. Do not commit private keys, passwords, or production inventory details.

Check SSH and Ansible connectivity:

```bash
ansible webservers -i inventory/hosts.ini -m ping
```

If the host uses a non-default SSH key, configure it in your local SSH agent or add `ansible_ssh_private_key_file` to your untracked local inventory.

## Run the playbook

```bash
ansible-playbook -i inventory/hosts.ini site.yml --syntax-check
ansible-playbook -i inventory/hosts.ini site.yml --check
ansible-playbook -i inventory/hosts.ini site.yml
```

The check mode is a preview and may not predict every change. Run the playbook normally to apply configuration.

Verify Nginx:

```bash
ansible webservers -i inventory/hosts.ini -b -m command -a "systemctl is-active nginx"
curl http://YOUR_SERVER_IP
```

## Project structure

```text
.
├── ansible.cfg
├── inventory/
│   └── hosts.ini.example
├── group_vars/
│   └── webservers.yml
├── site.yml
└── roles/
    └── webserver/
        ├── defaults/main.yml
        ├── handlers/main.yml
        ├── tasks/main.yml
        ├── templates/index.html.j2
        └── templates/nginx.conf.j2
```

## Customization

Edit `group_vars/webservers.yml` to change the site title or listen port. The role selects `apt` on Debian-family systems and `dnf` on Red Hat-family systems.

## Troubleshooting

- **UNREACHABLE:** Check host address, SSH username, security group/firewall, and SSH key.
- **Permission denied:** Confirm SSH access and sudo permissions.
- **Package manager failure:** Confirm the managed host OS is supported and package repositories are reachable.
- **Nginx config test fails:** Inspect the rendered configuration and run `sudo nginx -t` on the managed host.
- **Port unavailable:** Check whether another service is already using the configured port.

## Production considerations

- Use Ansible Vault or an approved secret manager for sensitive variables.
- Restrict SSH access and use least-privilege sudo where possible.
- Test changes in staging before production.
- Pin and test Ansible collection versions for larger environments.
- Keep inventories environment-specific and out of source control when they contain sensitive infrastructure details.

## Scope

This repository is a reusable starter lab. It has not been run against your AWS account or servers. Replace the example inventory with your own managed Linux host before executing it.
