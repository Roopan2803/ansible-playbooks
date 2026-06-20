# Ansible Playbooks

## Overview
Automated server configuration using Ansible playbooks to install and configure Apache web server and MySQL database server on AWS EC2 instances.

## Tools Used
- Ansible
- AWS EC2
- Apache2
- MySQL

## Project Structure
- inventory.ini - Host inventory file
- webserver.yml - Main playbook
- screenshots - AWS and Ansible screenshots

## What This Playbook Does

### Web Server
- Updates apt cache
- Installs Apache2
- Starts and enables Apache service
- Deploys custom index.html

### DB Server
- Updates apt cache
- Installs MySQL
- Starts and enables MySQL service

## How to Run
ansible all -i inventory.ini -m ping
ansible-playbook -i inventory.ini webserver.yml
