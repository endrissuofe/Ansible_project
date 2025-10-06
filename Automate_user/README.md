# ⚙️ Ansible Hands-on Project: Automate User Creation on Linux Server

## 📘 Introduction
Managing user accounts manually on multiple Linux servers can be repetitive and time-consuming.  
In this hands-on project, I used **Ansible** to automate user creation through playbooks, ensuring consistency, efficiency, and reduced administrative overhead.

---

## 🎯 Objectives
- Install and configure Ansible on the control machine.  
- Set up SSH key-based authentication between the control and target servers.  
- Create an inventory file to define target servers.  
- Write an Ansible playbook to automate user creation.  
- Verify user creation and test SSH access.

---

## 🗂️ Project Tasks Overview
| Task | Description |
|------|--------------|
| **Task 1** | Install and Configure Ansible |
| **Task 2** | Set Up Ansible Inventory File |
| **Task 3** | Create Ansible Playbook for User Creation |
| **Task 4** | Configure Additional User Settings |
| **Task 5** | Verify User Creation and Test Login |

---

## 🧱 Task 1 – Install and Configure Ansible

### Step 1: Install Ansible on the control machine (Ubuntu)
```bash
sudo apt update
sudo apt install ansible -y
````

![install](img/install.png)

### Step 2: Verify the installation

```bash
ansible --version
```

![verify](img/verify.png)

### Step 3: Set up SSH key-based authentication

```bash
ssh-keygen
ssh-copy-id username@target_ip
```

![ssh](img/ssh.png)

---

## 🧾 Task 2 – Set Up the Ansible Inventory File

### Step 1: Create a directory and inventory file

```bash
mkdir -p ~/ansible
cd ~/ansible
nano inventory
```

### Step 2: Add target server details

```ini
[linuxservers]
192.168.1.10 ansible_user=ubuntu
```

![inventory](img/inventory.png)

---

## 🧮 Task 3 – Create an Ansible Playbook to Automate User Creation

### Step 1: Create the playbook file

```bash
nano create_users.yml
```

### Step 2: Add the following playbook content

```yaml
---
- name: Create user accounts on Linux servers
  hosts: linuxservers
  become: yes
  tasks:
    - name: Create multiple users
      user:
        name: "{{ item }}"
        state: present
      loop:
        - user1
        - user2
```

![playbook1](img/playbook1.png)

---

## 🧰 Task 4 – Configure Additional User Settings

### Step 1: Update the playbook to include group and SSH key configuration

```yaml
---
- name: Create users with SSH keys and groups
  hosts: linuxservers
  become: yes
  tasks:
    - name: Create users with group and SSH key setup
      user:
        name: "{{ item.name }}"
        state: present
        groups: "{{ item.group }}"
        shell: /bin/bash
      loop:
        - { name: "user1", group: "developers" }
        - { name: "user2", group: "admins" }

    - name: Set authorized SSH keys for users
      authorized_key:
        user: "{{ item.name }}"
        key: "{{ lookup('file', item.key) }}"
      loop:
        - { name: "user1", key: "/path/to/user1.pub" }
        - { name: "user2", key: "/path/to/user2.pub" }
```

Replace `/path/to/user1.pub` and `/path/to/user2.pub` with actual key file paths.
![playbook2](img/playbook2.png)

---

## 🧪 Task 5 – Verify User Creation and Test Login

### Step 1: Run the playbook

```bash
ansible-playbook -i inventory create_users.yml
```

![run](img/run.png)

### Step 2: Verify users were created on the target server

```bash
ssh username@target_ip
cat /etc/passwd | grep user1
```

![verifyuser](img/verifyuser.png)

### Step 3: Test SSH access for new users

```bash
ssh user1@target_ip
```

If login succeeds without error, automation worked correctly.
![sshlogin](img/sshlogin.png)

---

## ✅ Conclusion

In this project, I automated user account creation on a Linux server using Ansible.
Through a simple playbook, I created multiple users, configured groups, and set SSH keys — eliminating repetitive manual tasks.
This foundational automation can be extended to include **password policies**, **user removal**, and **centralized user management** across multiple servers.

---

## 📸 Image Directory

All screenshots used in this documentation are stored in the `img` folder.

```
img/
│── install.png
│── verify.png
│── ssh.png
│── inventory.png
│── playbook1.png
│── playbook2.png
│── run.png
│── verifyuser.png
│── sshlogin.png
```

---

**Author:** Drix
**Learning Track:** DevOps Hands-on Projects
**Platform:** AWS Free Tier / Local VM Environment
