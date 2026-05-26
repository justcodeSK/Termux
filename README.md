# Termux Beginner Guide

## What is Termux?

Termux is a Linux terminal emulator for Android that allows you to:
- Run Linux commands
- Install packages
- Use Git & GitHub
- Run Python scripts
- Use Bash scripting
- Install cybersecurity tools
- Create development environments

---

# Installation

Recommended source:
- F-Droid (latest version)

After installing, open Termux and run:

```bash
pkg update && pkg upgrade
```

---

# Basic Commands

## File & Directory Commands

| Command | Description |
|---|---|
| `ls` | List files |
| `ls -la` | Detailed file list |
| `pwd` | Show current path |
| `cd folder` | Change directory |
| `cd ..` | Go back one folder |
| `mkdir test` | Create folder |
| `rm file.txt` | Delete file |
| `rm -rf folder` | Delete folder |
| `cp file1 file2` | Copy file |
| `mv old new` | Rename/move file |
| `clear` | Clear terminal |
| `history` | Show previous commands |

---

# Storage Access

Allow Termux to access Android storage:

```bash
termux-setup-storage
```

Important paths:

```bash
~/storage/downloads
~/storage/shared
/storage/emulated/0
```

---

# Package Management

## Install Packages

```bash
pkg install python
```

Install multiple packages:

```bash
pkg install git python nano vim curl wget
```

## Search Packages

```bash
pkg search python
```

## Remove Packages

```bash
pkg uninstall python
```

## Update Packages

```bash
pkg update && pkg upgrade
```

---

# Git & GitHub

## Install Git

```bash
pkg install git
```

## Clone Repository

```bash
git clone https://github.com/user/repo.git
```

## Enter Repository

```bash
cd repo
```

## Git Status

```bash
git status
```

## Git Pull

```bash
git pull
```

---

# Python in Termux

## Install Python

```bash
pkg install python
```

## Check Version

```bash
python --version
```

## Create Python File

```bash
nano test.py
```

Example:

```python
print("Hello World")
```

Run:

```bash
python test.py
```

---

# Pip Commands

## Install Library

```bash
pip install requests
```

## Install Requirements

```bash
pip install -r requirements.txt
```

## Upgrade Pip

```bash
pip install --upgrade pip
```

---

# Nano Editor

## Open File

```bash
nano file.txt
```

## Save
- CTRL + O
- Press ENTER

## Exit
- CTRL + X

---

# Bash Scripting

## Create Script

```bash
nano hello.sh
```

Example:

```bash
#!/data/data/com.termux/files/usr/bin/bash

echo "Hello from Termux"
```

Run:

```bash
bash hello.sh
```

Make executable:

```bash
chmod +x hello.sh
./hello.sh
```

---

# Networking Commands

| Command | Description |
|---|---|
| `ping google.com` | Check connectivity |
| `ifconfig` | Network info |
| `netstat` | Network connections |
| `traceroute google.com` | Trace route |
| `nslookup google.com` | DNS lookup |

Install tools:

```bash
pkg install net-tools dnsutils traceroute
```

---

# Cybersecurity Tools

## Install Nmap

```bash
pkg install nmap
```

Scan:

```bash
nmap 192.168.1.1
```

## Install Hydra

```bash
pkg install hydra
```

## Install SQLMap

```bash
pkg install sqlmap
```

## Install Tcpdump

```bash
pkg install tcpdump
```

---

# SSH Usage

## Install OpenSSH

```bash
pkg install openssh
```

## Start SSH Server

```bash
sshd
```

## Check IP

```bash
ifconfig
```

Connect from PC:

```bash
ssh username@phone_ip
```

---

# Useful Linux Commands

| Command | Description |
|---|---|
| `whoami` | Current user |
| `uname -a` | System info |
| `top` | Running processes |
| `ps aux` | Process list |
| `kill PID` | Kill process |
| `chmod` | Change permissions |

---

# Useful Tools

Install useful utilities:

```bash
pkg install wget curl unzip zip tar
```

---

# Running Flask

Install Flask:

```bash
pip install flask
```

Run app:

```bash
python app.py
```

Open browser:

```text
http://127.0.0.1:5000
```

---

# Running Django

Install Django:

```bash
pip install django
```

Create project:

```bash
django-admin startproject myproject
```

Run server:

```bash
python manage.py runserver
```

---

# Common Errors

## Permission Denied

Fix:

```bash
chmod +x file.sh
```

## Command Not Found

Install missing package:

```bash
pkg install package_name
```

## Storage Permission Missing

Run:

```bash
termux-setup-storage
```

---

# Important Notes

- Some Linux tools need root access
- Android limits low-level networking
- GUI apps usually do not work
- Some cybersecurity tools may partially work

---

# Recommended Learning

Learn:
- Linux basics
- Bash scripting
- Python automation
- Git/GitHub
- Networking fundamentals

---

# Useful Resources

## Official Sources
- https://github.com/termux/termux-app
- https://wiki.termux.com/wiki/Main_Page

## Linux Learning
- https://linuxjourney.com/

## Bash Scripting
- https://ryanstutorials.net/bash-scripting-tutorial/

---

# Example Beginner Workflow

```bash
pkg update && pkg upgrade

pkg install git python nano

git clone https://github.com/user/project.git

cd project

pip install -r requirements.txt

python main.py
```

---

# Final Notes

Termux is one of the best Android tools for:
- Linux practice
- Python learning
- GitHub projects
- Cybersecurity learning
- Networking practice
- Automation scripting

It is lightweight but very powerful.
