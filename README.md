# Setting-up_Ansible-On_Linux_server

## Task 1: Install Ansible on the Control Node
For Ubuntu
sudo apt update
sudo apt install ansible -y

- Verify installation:
ansible --version

You should see something like:ansible [core 2.17.0]
  config file = /etc/ansible/ansible.cfg
  python version = 3.10.12

## Task 2: Configure SSH Key-Based Authentication

You need SSH access from the control node → to → managed nodes.

On the control node:

Generate a new SSH key (press Enter for defaults): ssh-keygen

Then copy the public key to each managed node: ssh-copy-id username@<managed_node_ip>

Example:ssh-copy-id ubuntu@192.168.1.20

- Test SSH access:ssh ubuntu@192.168.1.20

You should log in without entering a password.

## Task 3: Create an Inventory File

Ansible uses an inventory file to list managed nodes.

Default location: /etc/ansible/hosts
Or create your own, e.g. ~/myinventory

Example content:
[webservers]
192.168.1.20 ansible_user=ubuntu

[dbservers]
192.168.1.30 ansible_user=ubuntu

You can check your inventory: ansible-inventory -i myinventory --list

## Task 4: Test Ansible Connectivity

Use the built-in ping module to test if Ansible can connect:
ansible all -i myinventory -m ping

Expected output:
192.168.1.20 | SUCCESS => {
    "changed": false,
    "ping": "pong"
}

If you see "UNREACHABLE", double-check:

SSH access (step 2)

ansible_user in inventory

Firewall settings

## Task 5: Run a Simple Ansible Ad-Hoc Command

Example — get uptime of all hosts:
ansible all -i myinventory -m command -a "uptime"

Example — check disk usage: ansible all -i myinventory -m shell -a "df -h"

Example — create a file on remote nodes: ansible all -i myinventory -m file -a "path=/tmp/testfile.txt state=touch"

## Summary:

Task	Command / File	Description
1	sudo apt install ansible -y	Install Ansible
2	ssh-keygen, ssh-copy-id	Setup SSH keys
3	myinventory file	Define managed nodes
4	ansible all -m ping	Test connectivity
5	ansible all -m command -a "uptime"	Run a simple command