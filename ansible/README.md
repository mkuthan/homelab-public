# Ansible

This repository contains over 50 roles and 30 playbooks to manage my homelab infrastructure.

## Ansible installation

Install Ansible:

```bash
pipx install --include-deps ansible ansible-lint
```

Update Ansible:

```bash
pipx upgrade --include-injected ansible ansible-lint
```

Install extra Python dependencies:

```bash
pipx inject ansible requests netaddr proxmoxer
```

Install Ansible roles:

```bash
ansible-galaxy install -r requirements.yml 
```

Update Ansible roles:

```bash
ansible-galaxy install -r requirements.yml  --force
```

## Ansible setup

All sensitive data is configured as environment variables.
See `.env.default` files for a list of required variables.
Run `mise trust` once per directory after cloning.

All host and group variables are encrypted with Ansible vault, password file is `.vault`.

## Ansible commands

Show inventory:

```bash
ansible-inventory --graph
```

Full upgrade of LXC containers (backup, apt, Docker, cleanup):

```bash
ansible-playbook playbooks/lxc_full_upgrade.yml -l [host]
ansible-playbook playbooks/lxc_full_upgrade.yml -e lxc_update_all=true
```

Apt upgrade LXC containers:

```bash
ansible-playbook playbooks/lxc_apt_upgrade.yml
```

Recreate Docker containers with latest images (single service playbook):

```bash
ansible-playbook -e docker_pull=always [playbook]
```

Prune unused Docker images, containers, networks and builder cache:

```bash
ansible-playbook playbooks/lxc_docker_prune.yml
```

Execute remote command:

```bash
ansible [pattern] -a [command]
```

Lint Ansible playbooks:

```bash
ansible-lint
```
