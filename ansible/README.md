# Ansible Docker installation

This folder contains everything needed to install Docker (CE + Compose) on the hosts listed in `inventory/hosts`, using the [geerlingguy.docker](https://galaxy.ansible.com/geerlingguy/docker) role.

## Prerequisites

- Run Ansible from your **gateway** machine (e.g. `ubuntu@vm-gateway`).
- SSH access from gateway to all target hosts as `ubuntu` (or set `ansible_user` in the inventory).
- If you use an SSH key, uncomment and set `ansible_ssh_private_key_file` in `inventory/hosts`.

## One-time setup

Install the required role:

```bash
cd ansible
ansible-galaxy install -r requirements.yml
```

## Run the playbook

From the **ansible** directory:

```bash
cd ansible
ansible-playbook install-docker.yml
```

Check which hosts will be targeted (no changes applied):

```bash
ansible docker_hosts -m ping
```

## Inventory

Hosts are in `inventory/hosts` (same IPs as in project `ips.txt`). Edit that file to add/remove hosts or change `ansible_user` / SSH key.

## What gets installed

- Docker CE (engine, CLI)
- Docker Compose (plugin)
- The user you run Ansible as is added to the `docker` group so they can run `docker` without `sudo` (after re-login or `newgrp docker`).
