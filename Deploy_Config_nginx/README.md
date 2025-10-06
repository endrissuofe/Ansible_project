# 🌐 Ansible Hands-on Project: Deploy and Configure Nginx Web Server

## 📘 Introduction
**Nginx** is a high-performance web server used for serving static content, load balancing, and reverse proxying.  
In this hands-on project, I automated the **deployment and configuration of Nginx** using Ansible, eliminating the need for repetitive manual setup on multiple servers.

---

## 🎯 Objectives
- Install and configure Ansible on the control machine.  
- Define target servers using an inventory file.  
- Write Ansible playbooks to install and configure Nginx.  
- Verify Nginx deployment and access the custom website.

---

## 🧩 Prerequisites
- A Linux control node (Ubuntu recommended).  
- One or more Linux target servers.  
- SSH connectivity between the control and target servers.  
- Basic knowledge of Ansible and YAML syntax.

---

## 🗂️ Project Tasks Overview
| Task | Description |
|------|--------------|
| **Task 1** | Install and Configure Ansible |
| **Task 2** | Set Up Ansible Inventory File |
| **Task 3** | Create Ansible Playbook to Install Nginx |
| **Task 4** | Configure Custom Nginx Website |
| **Task 5** | Verify Nginx Deployment |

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

### Step 1: Create a working directory and inventory file

```bash
mkdir -p ~/ansible
cd ~/ansible
nano inventory
```

### Step 2: Add target server details

```ini
[webservers]
192.168.1.10 ansible_user=ubuntu
```

![inventory](img/inventory.png)

---

## 🧮 Task 3 – Create an Ansible Playbook to Install Nginx

### Step 1: Create the playbook file

```bash
nano install_nginx.yml
```

### Step 2: Add the following playbook content

```yaml
---
- name: Install and start Nginx
  hosts: webservers
  become: yes
  tasks:
    - name: Install Nginx
      apt:
        name: nginx
        state: present
        update_cache: yes

    - name: Ensure Nginx is running
      service:
        name: nginx
        state: started
        enabled: yes
```

Save and close the file.
![playbook1](img/playbook1.png)

---

## 🧰 Task 4 – Configure a Custom Nginx Website Using Ansible

### Step 1: Create the website configuration playbook

```bash
nano configure_website.yml
```

### Step 2: Add the following playbook content

```yaml
---
- name: Configure custom Nginx website
  hosts: webservers
  become: yes
  tasks:
    - name: Create web root directory
      file:
        path: /var/www/my_website
        state: directory

    - name: Create custom index.html
      copy:
        dest: /var/www/my_website/index.html
        content: |
          <html>
          <head><title>Welcome to My Automated Nginx Site</title></head>
          <body><h1>Deployed with Ansible 🚀</h1></body>
          </html>

    - name: Configure Nginx to serve the website
      copy:
        dest: /etc/nginx/sites-available/my_website
        content: |
          server {
              listen 80;
              server_name _;
              root /var/www/my_website;
              index index.html;
          }

    - name: Enable the new site
      file:
        src: /etc/nginx/sites-available/my_website
        dest: /etc/nginx/sites-enabled/my_website
        state: link

    - name: Remove default site
      file:
        path: /etc/nginx/sites-enabled/default
        state: absent

    - name: Restart Nginx
      service:
        name: nginx
        state: restarted
```

![playbook2](img/playbook2.png)

---

## 🧪 Task 5 – Verify the Nginx Deployment

### Step 1: Run both playbooks

```bash
ansible-playbook -i inventory install_nginx.yml
ansible-playbook -i inventory configure_website.yml
```

![run](img/run.png)

### Step 2: Verify Nginx is running

```bash
sudo systemctl status nginx
```

![status](img/status.png)

### Step 3: Open the target server IP in a browser

Visit:

```
http://<target_server_ip>
```

You should see the custom **“Deployed with Ansible 🚀”** page.
![browser](img/browser.png)

---

## ✅ Conclusion

In this project, I automated the deployment and configuration of the **Nginx web server** using Ansible.
By creating reusable playbooks, I was able to install Nginx, configure a custom website, and verify the setup automatically.
This approach simplifies managing multiple web servers and lays the foundation for **automated application deployment and scaling**.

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
│── status.png
│── browser.png
```

---

**Author:** Drix
**Learning Track:** DevOps Hands-on Projects
**Platform:** AWS Free Tier / Local VM Environment

```
