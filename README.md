# Node.js App Deployment with Ansible (Nginx Reverse Proxy)

This repository contains:
1. **A sample Node.js application** (with a simple HTML view)
2. **An Ansible playbook** to deploy the app and configure Nginx as a reverse proxy

---
## 📈What It Does
  - **Installs Node.js and NPM**
  
  - **Installs Nginx**
  
  - **Deploys the Node.js app**
  
  - **Configures Nginx as a reverse proxy to forward HTTP requests to the Node.js app**

---

## ⚙️Requirements
- **Control Machine:**  
  - Ansible 2.9+  
  - SSH access to target server(s)
- **Target Machine:**  
  - Ubuntu/Debian (modify tasks for other OS if needed)

---

## 🚀Usage

1. **Install dependencies for Ansible control node:**
   ```bash
   sudo apt update
   sudo apt install ansible -y

2. **Edit the inventory file (inventory)**

     Example:
   ```bash
    [web]
    your_server_ip ansible_user=ubuntu

3. **Run the playbook:**

   ```bash
    ansible-playbook -i inventory playbook.yaml

---

## 🌐Verify Deployment

 - After running the playbook, open a browser and go to:
          
          http://<your_server_ip>
          
 - You should see the sample HTML page served by the Node.js app behind Nginx.

---
## 👤Author

   - **Mohamed Abdullah** : [Github](https://github.com/Mohamed-Elghzaly/)
