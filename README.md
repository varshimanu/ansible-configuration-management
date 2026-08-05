# 🚀 Configuration Management using Ansible on AWS
 
## 📌 Project Overview
 
This project demonstrates Configuration Management using Ansible. An Ansible Control Node remotely configured a Managed Node over SSH without installing any agent. The playbook automatically installed Nginx, started and enabled the service, and deployed a custom HTML page.
 
---
 
## 🛠 Technologies Used
 
- Ansible
- AWS EC2
- Ubuntu Linux
- Nginx
- SSH
- Git & GitHub
 
---
 
## 📂 Project Structure
 
```text
ansible-configuration-management/
│
├── inventory
├── ansible.cfg
├── playbook.yml
├── files/
│   └── index.html
├── screenshots/
└── README.md
```
 
---
 
## 🏗️ Architecture
 
```text
                SSH
+-----------------------------+
|  Ansible Control Node       |
|      Ubuntu EC2             |
+-------------+---------------+
              |
              |
              ▼
+-----------------------------+
|     Managed Node            |
|      Ubuntu EC2             |
|  Nginx + Custom Web Page    |
+-----------------------------+
```
 
---
 
## 🚀 Features
 
- Agentless configuration management using Ansible.
- Passwordless SSH authentication.
- Automated Nginx installation.
- Automatic service startup and enablement.
- Custom web page deployment.
- Repeatable and idempotent automation.
 
---
 
## 📋 Commands Used
 
```bash
ansible --version
 
ansible webservers -m ping
 
ansible-playbook playbook.yml
```
 
---
 
## 📸 Screenshots
 
Screenshots are available in the `screenshots/` folder.
 
- Ansible Version
- Ansible Ping
- Playbook Execution
- Browser Output
- AWS EC2 Instances
 
---
 
## 🎯 Key Learnings
 
- Ansible Inventory
- Playbooks
- YAML
- SSH Automation
- Configuration Management
- Idempotency
- Remote Server Management
 
---
 
## 👩‍💻 Author
 
**Varshitha Gowda**
 
- LinkedIn: https://www.linkedin.com/in/varshitha-g-4b8255257
- GitHub: https://github.com/varshimanu
