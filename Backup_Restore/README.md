# 💾 Ansible Hands-on Project: Backup and Restore Files on a Linux Server

## 📘 Introduction
Data backup and restoration are critical for maintaining business continuity and data safety.  
In this hands-on project, I used **Ansible** to automate the process of backing up and restoring files on a Linux server.  
This approach eliminates manual effort, ensures consistency, and enables easy scaling across multiple systems.

---

## 🎯 Objectives
- Install and configure Ansible on the control node.  
- Set up an inventory file for target servers.  
- Create playbooks to automate file backup and restoration.  
- Verify backup and restore functionality.
---

## 🗂️ Project Tasks Overview
| Task | Description |
|------|--------------|
| **Task 1** | Install and Configure Ansible |
| **Task 2** | Set Up Ansible Inventory File |
| **Task 3** | Create Ansible Playbook for File Backup |
| **Task 4** | Create Ansible Playbook for File Restoration |
| **Task 5** | Test Backup and Restore Functionality |

---

## 🧱 Task 1 – Install and Configure Ansible

### Step 1: Install Ansible on the control machine
```bash
sudo apt update
sudo apt install ansible -y
```

![install](img/install.png)

### Step 2: Verify the installation
```bash
ansible --version
```

![verify](img/verify.png)

### Step 3: Set up SSH key-based authentication
```bash
ssh-keygen -t ed25519
ssh-copy-id ubuntu@192.168.1.10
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
192.168.1.10 ansible_user=ubuntu ansible_ssh_private_key_file=~/.ssh/id_ed25519
```

![inventory](img/inventory.png)

---

## 📦 Task 3 – Create an Ansible Playbook to Back Up Files

### Step 1: Create a playbook file for backup
```bash
nano backup_files.yml
```

### Step 2: Add the following playbook content
```yaml
---
- name: Backup files from target servers
  hosts: linuxservers
  become: yes
  vars:
    source_path: /path/to/files  # Replace with the directory you want to back up
    backup_path: /backup
  tasks:
    - name: Ensure backup directory exists
      file:
        path: "{{ backup_path }}"
        state: directory
        mode: '0755'

    - name: Create timestamped backup archive
      archive:
        path: "{{ source_path }}/*"
        dest: "{{ backup_path }}/backup_{{ ansible_date_time.date }}_{{ ansible_date_time.time }}.tar.gz"
        format: gz
```

Replace `/path/to/files` with the directory you want to back up (e.g., `/home/ubuntu/documents`).  
This playbook creates a timestamped compressed archive of the source directory in the backup location on the target server.

![backup](img/backup.png)

---

## ♻️ Task 4 – Create an Ansible Playbook to Restore Files

### Step 1: Create a playbook file for restoration
```bash
nano restore_files.yml
```

### Step 2: Add the following playbook content
```yaml
---
- name: Restore files to original location
  hosts: linuxservers
  become: yes
  vars:
    backup_archive: /backup/backup_YYYY-MM-DD_HH-MM-SS.tar.gz  # Replace with the actual backup file path
    restore_path: /path/to/files  # Replace with the original directory location
  tasks:
    - name: Ensure restore directory exists
      file:
        path: "{{ restore_path }}"
        state: directory
        mode: '0755'

    - name: Restore files from backup archive
      unarchive:
        src: "{{ backup_archive }}"
        dest: "{{ restore_path }}"
        remote_src: yes
        creates: "{{ restore_path }}/restored_file.txt"  # Optional: Replace with a known file to avoid re-running
```

Replace `/path/to/files` with the original directory location and update `backup_archive` with the full path to your specific backup file (e.g., `/backup/backup_2025-10-06_14-30-00.tar.gz`).

![restore](img/restore.png)

---

## 🧪 Task 5 – Test the Backup and Restore Functionality

### Step 1: Run the backup playbook
```bash
ansible-playbook -i inventory backup_files.yml
```

![run-backup](img/run-backup.png)

### Step 2: Verify backup directory on the target server
```bash
ls -la /backup
```

![verify-backup](img/verify-backup.png)

### Step 3: Run the restore playbook
```bash
ansible-playbook -i inventory restore_files.yml
```

![run-restore](img/run-restore.png)

### Step 4: Verify restored files in the original location
```bash
ls -la /path/to/files
```

![verify-restore](img/verify-restore.png)

---

## ✅ Conclusion

In this project, I automated **file backup and restoration** using Ansible.  
By creating reusable playbooks with timestamped archives, I ensured that backups can be performed consistently and restored easily when needed.  
This setup can be expanded to handle multiple servers, **scheduled backups** (e.g., via cron), or enhanced with **compression, encryption, or version control** for production-grade reliability.

---

## 📸 Image Directory

All screenshots used in this documentation are stored in the `img` folder.

```
img/
│── install.png
│── verify.png
│── ssh.png
│── inventory.png
│── backup.png
│── restore.png
│── run-backup.png
│── verify-backup.png
│── run-restore.png
│── verify-restore.png
```

---

**Author:** Drix  
**Learning Track:** DevOps Hands-on Projects  
**Platform:** AWS Free Tier / Local VM Environment