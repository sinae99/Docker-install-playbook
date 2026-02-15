# Ansible Docker installation

This folder installs Docker CE on the hosts in `inventory/hosts` using the **official install script** from [get.docker.com](https://get.docker.com) (same as `curl -fsSL https://get.docker.com | sh`).

## Prerequisites

- Run Ansible from your **gateway** machine (e.g. `ubuntu@vm-gateway`).
- SSH access from gateway to all target hosts as `ubuntu` (or set `ansible_user` in the inventory).
- If you use an SSH key, uncomment and set `ansible_ssh_private_key_file` in `inventory/hosts`.

## Run the playbook

No Galaxy roles needed. From the **ansible** directory:

```bash
cd ansible
ansible-playbook install-docker.yml
```

Check connectivity first (no changes applied):

```bash
ansible docker_hosts -m ping
```

## Inventory

Hosts are in `inventory/hosts` (same IPs as in project `ips.txt`). Edit that file to add/remove hosts or change `ansible_user` / SSH key.

## What gets installed

- Docker CE (engine, CLI, containerd) via the official script.
- The user you run Ansible as is added to the `docker` group (use `newgrp docker` or re-login to run `docker` without `sudo`).
