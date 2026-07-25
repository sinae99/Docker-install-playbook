# Docker installation via Ansible

installs Docker CE on the hosts in `inventory/hosts` using the **official install script** from [get.docker.com](https://get.docker.com)

## requisites

- SSH access from gateway to all target hosts as `ubuntu` (or set `ansible_user` in the inventory).
- If you use an SSH key, uncomment and set `ansible_ssh_private_key_file` in `inventory/hosts`.

## Run the playbook

From the **ansible** directory:

```bash
cd ansible
ansible-playbook install-docker.yml
```

Check connectivity first :

```bash
ansible docker_hosts -m ping
```

## Inventory

Hosts are in `inventory/hosts`. Edit that file to add/remove hosts or change `ansible_user` / SSH key.

## After script

```
sudo usermod -aG docker $USER
```
