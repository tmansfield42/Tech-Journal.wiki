# Ansible Automation Lab Journal

## Introduction
In this lab journal, we document the process of setting up Ansible for automation tasks, preparing Linux and Windows hosts for automation, and managing Ansible-specific configuration files and playbooks. In here are commands used to install Ansible on the controller, configure hosts, and necessary files for automation.

## Differences in adding users

**Ubuntu** - 

```adduser <user>```

```usermod -aG sudo <user>```

**CentOS 7 & Rocky** -

```useradd <user>```

```usermod -aG wheel <user>```


**Create users 'deployer' on all systems with the same password, I used 'ansible' for the password.**

refer to my [00-installer-config.yaml](https://github.com/tmansfield42/Tech-Journal/blob/main/SYS265/docker01/00-installer-config.yaml) file for Ubuntu setup, CentOS & Rocky just uses nmtui for network setup.


## Installing Ansible

**On controller-yourname type:**

```sudo apt install ansible sshpass python3-paramiko```

## Preparing Hosts for Automation

- ```ssh-keygen -t rsa -C "sys265"``` - **Generates an RSA keypair. Make sure to include a passphrase for this lab**

- ```ssh-copy-id user@hostname.example.com``` - **Copies the public key over to ansible1 and ansible2 machines**

- ```eval $(ssh-agent)``` - **Tests to see if ssh-agent is running, and if not, it will run it.**

- ```ssh-add -t 14400``` -  **Adds a lifetime of 14400 seconds to not have to use RSA passphrase**



### Linux Host Preparation
- Instructions for preparing Linux hosts for automation.
- Configuration steps for SSH and user setup.
- Verification of connectivity between controller and Linux hosts.

### Windows Host Preparation
- Steps to prepare Windows hosts for automation.
- Configuration requirements for WinRM and user setup.
- Ensuring connectivity between controller and Windows hosts.

## Managing Ansible Configuration Files and Playbooks

### Uploading Configuration Files
- Guidance on uploading Ansible configuration files to the controller.
- Highlighting essential configuration parameters.

### Linking Playbooks
- Instructions for uploading and linking Ansible playbooks.
- Explanation of playbook structure and syntax.
- Examples of playbook usage for common automation tasks.

## Conclusion
In this lab journal, we have documented the process of setting up Ansible for automation tasks, preparing both Linux and Windows hosts, and managing Ansible configuration files and playbooks. By following the outlined procedures, practitioners can streamline their automation workflows and effectively manage infrastructure through Ansible.
