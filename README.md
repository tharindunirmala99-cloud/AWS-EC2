
# 🚀 AWS EC2 + Nginx + GitHub (Full DevOps Setup Guide)

This project demonstrates a complete end-to-end workflow of:

- Launching an AWS EC2 instance
- Configuring a Linux web server (Nginx)
- Managing SSH access from Windows
- Fixing AWS networking issues (Security Groups, port access)
- Integrating GitHub with EC2 using HTTPS and SSH
- Resolving authentication issues (403, publickey errors)
- Downloading files from EC2 using SCP

---

# ☁️ 1. AWS EC2 Instance Creation

## Step 1: Launch EC2 Instance
- Go to AWS EC2 Dashboard
- Click **Launch Instance**
- Select:
  - AMI: Amazon Linux 2023
  - Instance Type: t2.micro (Free Tier)
- Create instance

---

## Step 2: Key Pair Creation
- Create or download key pair: `Test.pem`
- This file is required for SSH access

---

## Step 3: Security Group Configuration

Add inbound rules:

| Type  | Port | Source        |
|------|------|--------------|
| SSH  | 22   | My IP (or 0.0.0.0/0 for testing) |
| HTTP | 80   | 0.0.0.0/0 |

---

## Step 4: Networking Requirements
Ensure:
- Instance is in a **public subnet**
- Route table includes:
```

0.0.0.0/0 → Internet Gateway

````

---

# 🔐 2. SSH Access from Windows

Use PowerShell or Git Bash:

```bash
ssh -i "C:\Users\ASUS\OneDrive\Desktop\AWS\Test.pem" ec2-user@<PUBLIC-IP>
````

---

## ❗ Common Issue: SSH Timeout

If you get:

```
Connection timed out (port 22)
```

### Causes:

* Security Group missing SSH rule
* Wrong public IP
* Instance not in public subnet

---

# 🌐 3. Installing and Running Nginx

## Install Nginx

```bash
sudo dnf install -y nginx
```

## Start service

```bash
sudo systemctl start nginx
sudo systemctl enable nginx
```

## Check status

```bash
sudo systemctl status nginx
```

---

## Test locally

```bash
curl http://localhost
```

Expected output:

* Nginx welcome page HTML

---

## Access from browser

```
http://<EC2-PUBLIC-IP>
```

---

# 📂 4. Project Directory Setup

```bash
mkdir AWS-EC2
cd AWS-EC2
```

---

# 🔧 5. Git Installation & Setup

```bash
sudo dnf install -y git
git config --global user.name "Your Name"
git config --global user.email "your-email@example.com"
```

---

# 🌐 6. GitHub Integration (HTTPS Setup - Initial)

Initial remote:

```bash
git remote -v
```

Example:

```
https://github.com/username/AWS-EC2.git
```

---

## ❌ Issue: GitHub Authentication Failed (403)

### Problem:

```
Permission denied (403)
Password authentication not supported
```

### Cause:

* GitHub no longer supports password authentication

---

# 🔐 7. Fix: Switch to SSH Authentication (Recommended)

## Step 1: Change remote URL

```bash
git remote set-url origin git@github.com:username/AWS-EC2.git
```

---

## Step 2: Generate SSH key

```bash
ssh-keygen -t ed25519 -C "ec2-github"
```

Press ENTER for default location.

---

## Step 3: Start SSH agent

```bash
eval "$(ssh-agent -s)"
ssh-add ~/.ssh/id_ed25519
```

---

## Step 4: Copy public key

```bash
cat ~/.ssh/id_ed25519.pub
```

---

## Step 5: Add to GitHub

Go to:

```
https://github.com/settings/keys
```

* Add new SSH key
* Paste key
* Save

---

## Step 6: Test connection

```bash
ssh -T git@github.com
```

Expected:

```
Hi username! You've successfully authenticated
```

---

## Step 7: Push code

```bash
git add .
git commit -m "EC2 setup with Nginx"
git push origin main
```

---

# 📤 8. SCP File Download (EC2 → Local Machine)

From Windows PowerShell:

```bash
scp -i "C:\Users\ASUS\OneDrive\Desktop\AWS\Test.pem" -r ec2-user@<PUBLIC-IP>:/home/ec2-user/AWS-EC2 .
```

---

## ❌ Issue: SCP Connection Timeout

### Error:

```
ssh: connect to host port 22 failed (timeout)
```

### Cause:

* Security Group missing SSH rule (port 22)
* Wrong public IP
* Network ACL blocking

---

# ⚠️ Key AWS Issues Encountered

## 1. Port 22 blocked

* Fixed via Security Group

## 2. GitHub 403 error

* Fixed by switching HTTPS → SSH

## 3. Public IP not reachable

* Caused by AWS networking or SG misconfiguration

---

# 🧠 Final Architecture

```
Local Machine (Windows)
        ↓ SSH / SCP
AWS EC2 Instance (Amazon Linux 2023)
        ↓
Nginx Web Server (Port 80)
        ↓
GitHub Repository (SSH-based version control)
```

---

# 🚀 Key Learnings

* AWS EC2 provisioning
* Linux server management
* Nginx deployment
* Security Groups & networking
* SSH authentication (EC2 ↔ GitHub)
* Git workflow (HTTPS vs SSH)
* SCP file transfer
* Troubleshooting AWS connectivity issues

---

# 👨‍💻 Tharindu Godage

Created as part of AWS + DevOps hands-on learning project.


