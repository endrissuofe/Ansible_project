
# 🧰 Ansible Hands-on Project: Setting Up Ansible on a Linux Server

## 📘 Introduction
Ansible is a powerful open-source automation tool used to configure systems, deploy applications, and orchestrate IT infrastructure.  
In this hands-on project, I set up **Ansible** on a Linux control node, configured **SSH key-based authentication**, and verified connectivity to target machines.  
This setup forms the foundation for automating server management tasks using Ansible.

---

## 🎯 Objectives
- Install and configure Ansible on a Linux control node.  
- Establish secure SSH communication with target machines.  
- Create and manage an Ansible inventory file.  
- Verify connectivity using Ansible ad-hoc commands.

---


---

## 🗂️ Project Tasks Overview
| Task | Description |
|------|--------------|
| **Task 1** | Install Ansible on the Control Node |
| **Task 2** | Configure SSH Key-Based Authentication |
| **Task 3** | Create an Inventory File |
| **Task 4** | Test Ansible Connectivity |
| **Task 5** | Run Simple Ansible Ad-Hoc Commands |

---

## 🧱 Task 1 – Install Ansible on the Control Node

### Step 1: Update the package repository
```bash
sudo apt update
````

![update](img/update.png)

### Step 2: Install Ansible

```bash
sudo apt install ansible -y
```

![install](img/install.png)

### Step 3: Verify installation

```bash
ansible --version
```

![verify](img/verify.png)

---

## 🔐 Task 2 – Configure SSH Key-Based Authentication

### Step 1: Generate SSH key pair on the control node

```bash
ssh-keygen
```

Press **Enter** to accept the default path and passphrase.
![ssh-keygen](img/ssh-keygen.png)

### Step 2: Copy the public key to target machine(s)

```bash
ssh-copy-id username@target_ip
```

![copykey](img/copykey.png)

### Step 3: Test passwordless SSH access

```bash
ssh username@target_ip
```

If successful, you’ll be logged in without being prompted for a password.
![ssh-test](img/ssh-test.png)

---

## 🧾 Task 3 – Create an Inventory File

### Step 1: Create a directory for Ansible configuration

```bash
mkdir -p ~/ansible
cd ~/ansible
```

### Step 2: Create an inventory file

```bash
nano inventory
```

### Step 3: Add target machine details

Example:

```ini
[webservers]
192.168.1.10
192.168.1.11
```

![inventory](img/inventory.png)

Save and close the file.

---

## 🔍 Task 4 – Test Ansible Connectivity

Use the `ping` module to test communication with all hosts:

```bash
ansible all -i inventory -m ping
```

Expected output:

```bash
192.168.1.10 | SUCCESS => {
    "changed": false,
    "ping": "pong"
}
```

![ping](img/ping.png)

---

## ⚙️ Task 5 – Run Simple Ansible Ad-Hoc Commands

### Check system uptime

```bash
ansible all -i inventory -m command -a "uptime"
```

![uptime](img/uptime.png)

### Check disk usage

```bash
ansible all -i inventory -m command -a "df -h"
```

![diskusage](img/diskusage.png)

---

## ✅ Conclusion

This project demonstrated how to:

* Install and configure Ansible on a control node.
* Set up secure SSH key-based authentication.
* Create and manage an inventory file.
* Test connectivity and execute simple Ansible commands.

With this foundation in place, I am now prepared to move into more advanced Ansible topics such as **writing playbooks**, **role-based automation**, and **infrastructure orchestration**.

---

## 📸 Image Directory

All screenshots used in this documentation are stored in the `img` folder.

```
img/
│── update.png
│── install.png
│── verify.png
│── ssh-keygen.png
│── copykey.png
│── ssh-test.png
│── inventory.png
│── ping.png
│── uptime.png
│── diskusage.png
```

---

**Author:** Drix
**Learning Track:** DevOps Hands-on Projects
**Platform:** AWS Free Tier / Local VM Environment
```
