#### Ansible Automation Lab 2: End-to-End Infrastructure & Web Server Configuration

#### Project Overview

This repository contains the complete automation codebase for **Ansible Assignment 2**. Using Dockerized Ubuntu 24.04 nodes, Ansible CLI, and the Ansible Semaphore GUI, this project automates multi-server provisioning, user and package management, dynamic Jinja2 web templating, role-based orchestration, Vault secret encryption, error handling, and CI/CD integration. 

#### Infrastructure Architecture

The lab environment consists of five Docker containers connected over a custom bridge network (ansible-lab-1_ansible-net): 

Container NameInventory GroupRole & Purpose
**ansible-control**
Control NodeExecutes Ansible playbooks, ad-hoc commands, and Vault operations
**managed-node-1**
webserversWeb Server 1 running Nginx and dynamic HTML application
**managed-node-2**
webserversWeb Server 2 running Nginx and dynamic HTML application
**managed-node-3**
dbserversDatabase Server running PostgreSQL
**semaphore-ui**
Management GUIWeb UI (http://localhost:3000) for executing and monitoring playbooks

#### Repository Structure

Show Code

Hide Code

Download diagram SVG

ASCII

ansible-lab-2/
├── ansible.cfg # Default inventory, roles_path, SSH, and fork settings
├── Jenkinsfile # CI/CD pipeline for syntax validation and deployment
├── inventory/
│ └── hosts.ini # Static inventory defining webservers and dbservers
├── group_vars/
│ └── webservers.yml # Shared variables for Nginx and web application settings
├── playbooks/
│ ├── 01-connectivity.yml # Ping, hostname verification, and welcome message
│ ├── 02-facts.yml # System fact gathering (OS, IP, architecture, RAM)
│ ├── 03-users.yml # Automated Linux user creation using loops
│ ├── 04-packages.yml # Conditional package installation on Ubuntu nodes
│ ├── 05-webserver.yml # Nginx installation, Jinja2 deployment, and handlers
│ ├── 06-conditions-loops.yml # Combined conditionals, loops, users, and directories
│ ├── 07-advanced.yml # Block/rescue/always error handling, delegation, and serial rollouts
│ └── site.yml # Master orchestration playbook integrating roles and Vault
├── roles/
│ ├── common/ # Base packages (curl, vim, git, wget) and /opt/devops setup
│ ├── nginx/ # Reusable Nginx installation and service role
│ └── postgresql/ # Reusable PostgreSQL database server role
├── templates/
│ └── index.html.j2 # Dynamic Jinja2 HTML template populated with host facts
└── vault/
└── secrets.yml # AES-256 Ansible Vault encrypted database and API credentials

Use code with caution.

Copy code text to clipboard.

#### Key Ansible Concepts Implemented

- **Inventory & Configuration:** Structured host groups ([webservers], [dbservers], [production:children]) and tuned ansible.cfg defaults (forks = 10, host_key_checking = False).
- **Facts, Conditionals & Loops:** Gathered server metrics via ansible_facts, restricted tasks to Ubuntu hosts using when, and iterated over packages, users, and directories with loop.
- **Templates & Handlers:** Rendered custom per-host landing pages from templates/index.html.j2 and triggered idempotent service restarts via notify handlers.
- **Roles & Security:** Modularized configuration into common, nginx, and postgresql roles while protecting sensitive credentials inside vault/secrets.yml.
- **Resilience & Rollouts:** Implemented block/rescue/always recovery workflows, delegate_to: localhost tasks, serial: 1 rolling updates, and execution tags (install, directory, service).
- **Semaphore GUI & CI/CD:** Connected this GitHub repository to Ansible Semaphore (Ansible-Production-Automation) to execute and monitor Task Templates visually alongside a Jenkins pipeline.

#### Quick Usage

bash

# Verify inventory hierarchy and SSH connectivity

ansible-inventory -i inventory/hosts.ini --graph
ansible all -m ping

# Run individual playbooks

ansible-playbook playbooks/01-connectivity.yml
ansible-playbook playbooks/02-facts.yml
ansible-playbook playbooks/05-webserver.yml

# Run master role-based playbook with Ansible Vault

ansible-playbook playbooks/site.yml --ask-vault-pass

Use code with caution.

Copy code text to clipboard.
