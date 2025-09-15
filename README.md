# Ansible & Docker Project

## Project Overview

This project demonstrates how to automate the deployment of Docker applications on AWS EC2 using **Terraform** and **Ansible**. The workflow provisions an EC2 instance with Terraform, connects to it via Ansible, installs Docker and Docker Compose, copies a `docker-compose.yaml` file, and finally starts the containers.

### Technologies Used

- **Ansible**
- **AWS (EC2)**
- **Docker & Docker Compose**
- **Terraform**
- **Linux (Amazon Linux 2)**

---

## Steps Completed

### 1. Provision EC2 Instance with Terraform

Initialize and apply Terraform configuration from `main.tf`:

```bash
terraform init
terraform apply --auto-approve
```

Terraform output provides the public IP of the EC2 instance, which will be used in the Ansible inventory.

---

### 2. Configure Ansible Inventory File

The `hosts` inventory file is updated with the EC2 public IP:

```ini
[docker_server]
18.225.209.47 ansible_ssh_private_key_file=~/.ssh/id_ed25519 ansible_user=ec2-user
```

---

### 3. System Information Commands

Run basic checks on the EC2 instance:

```bash
[ec2-user@ip-10-0-10-243 ~]$ uname -s
Linux

[ec2-user@ip-10-0-10-243 ~]$ uname -m
x86_64
```

- `uname -s` → Prints the operating system name.
- `uname -m` → Prints the system hardware architecture.

---

### 4. Ansible Playbook

The playbook installs Docker and Docker Compose, copies a `docker-compose.yaml` file to the server, and starts the defined containers. Unlike earlier projects that used Ubuntu droplets, this project uses **Amazon Linux**, so package installation differs.

---

## Nana’s Final Remarks

- **Ubuntu vs Amazon Linux**: Previous Ansible demos used Ubuntu droplets, but EC2 instances use Amazon Linux. Installing packages differs between the two distributions.
- **Automation**: Everything is automated through Terraform (EC2 provisioning) and Ansible (Docker installation and container startup). No manual server configuration is required.
- **Next Steps**: While this part uses the `command` module for Docker tasks, Part 2 of the project introduces the `community.docker` Ansible collection for better state management.

---

## How It Works (Summary)

1. Use Terraform to spin up an EC2 instance.
2. Configure Ansible to connect to the instance via SSH.
3. Run the Ansible playbook to:

   - Install Docker and Docker Compose.
   - Copy `docker-compose.yaml` to the EC2 server.
   - Start containers with Docker Compose.

This workflow demonstrates **Infrastructure as Code** (IaC) principles by combining **Terraform** for infrastructure provisioning and **Ansible** for configuration management and application deployment.

---

## Commands Recap

```bash
terraform init
terraform apply --auto-approve

ansible-playbook -i hosts playbook.yaml
```

---

## Repository Information

- **Repo Name**: `ansible-docker`
- **Description**: Automating Docker application deployment on AWS EC2 using Terraform and Ansible.
