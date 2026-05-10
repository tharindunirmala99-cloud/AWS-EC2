# 🚀 AWS EC2 Deployment & GitHub Integration Guide

This project demonstrates how to launch an AWS EC2 instance, set up a web server (Nginx), configure secure SSH access, and integrate the instance with GitHub for version control and deployment.

---

# 📌 1. Launching an EC2 Instance (AWS Setup)

## Step 1: Create EC2 Instance
1. Log in to AWS Management Console
2. Navigate to **EC2 Dashboard**
3. Click **Launch Instance**
4. Configure:
   - Name: `My Web Server`
   - AMI: **Amazon Linux 2023**
   - Instance Type: `t2.micro` (Free Tier eligible)

## Step 2: Create Key Pair
- Create or select a key pair
- Download `.pem` file (e.g., `Test.pem`)
- This is required for SSH access

## Step 3: Configure Security Group
Add inbound rules:

| Type  | Port | Source        |
|------|------|--------------|
| SSH  | 22   | My IP        |
| HTTP | 80   | 0.0.0.0/0    |

## Step 4: Launch Instance
- Start EC2 instance
- Copy Public IPv4 address

---

# 🔐 2. Connecting to EC2 via SSH (Windows)

Use PowerShell or Git Bash:

```bash
ssh -i "C:\path\to\Test.pem" ec2-user@<PUBLIC-IP>
