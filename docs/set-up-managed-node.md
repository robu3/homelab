# How to Set Up an Ansible Managed Node

## 1. Install Python

Ansible executes tasks by executing small Python scripts to the managed node.

Therefore, we need to ensure that Python is installed on the managed node:

```sh
sudo apt update && sudo apt install -y python3
```

## 2. Create a Dedicated Automation User

It is a best practice to create a dedicated user on the managed node for automation tasks:

```sh
sudo useradd -m -s /bin/bash ansible
sudo passwd ansible
```

## 3. Configure Passwordless Sudo Permissions

Since Ansible often needs root privileges to install packages or modify system files, configure the ansible user to use `sudo` without prompting for a password:

```sh
# Open the sudoers configuration
sudo visudo
```
Add the following line at the very end of the file, then save and exit:

```
ansible ALL=(ALL) NOPASSWD:ALL
```

## 4. Set Up SSH Key-Based Authentication

Ansible connects to managed nodes securely via SSH. You must copy your Control Node's public SSH key over to the Managed Node.On your Control Node, if you haven't already generated an SSH key pair, run:

```sh
bashssh-keygen -t ed25519
```

Then copy the public key to the managed node:

```sh
bashssh-copy-id ansible@<managed_node_ip>
```
(Enter the password you created for the ansible user in Step 2).