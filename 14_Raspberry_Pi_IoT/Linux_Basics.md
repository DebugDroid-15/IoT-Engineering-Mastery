# 🐧 Linux Basics for Raspberry Pi

## Introduction

Linux is the operating system that powers Raspberry Pi. Understanding Linux commands is essential for managing files, installing software, running programs, and controlling IoT applications.

---

# Linux File System Structure

Common directories:

```
/
├── home       → User files
├── boot       → Boot files
├── etc        → System configuration
├── usr        → Applications and tools
├── var        → Logs and temporary data
└── dev        → Hardware devices
```

---

# Terminal Basics

The Linux terminal allows users to interact with the operating system using commands.

Example:

```bash
username@raspberrypi:~ $
```

---

# Navigation Commands

## Display Current Directory

```bash
pwd
```

Output:

```
/home/pi
```

---

## List Files

```bash
ls
```

Advanced options:

```bash
ls -l
ls -a
```

---

## Change Directory

```bash
cd folder_name
```

Go back:

```bash
cd ..
```

Go to home:

```bash
cd ~
```

---

# File Operations

## Create a File

```bash
touch file.txt
```

---

## Create Directory

```bash
mkdir project
```

---

## Copy Files

```bash
cp source.txt destination.txt
```

---

## Move or Rename

```bash
mv old.txt new.txt
```

---

## Delete Files

```bash
rm file.txt
```

Delete directory:

```bash
rm -r folder_name
```

---

# Viewing File Contents

Display text:

```bash
cat file.txt
```

Edit using Nano:

```bash
nano file.txt
```

Save:

```
CTRL + O
```

Exit:

```
CTRL + X
```

---

# System Management Commands

Check system information:

```bash
uname -a
```

Check memory:

```bash
free -h
```

Check storage:

```bash
df -h
```

Check running processes:

```bash
top
```

---

# Package Management

Update package list:

```bash
sudo apt update
```

Upgrade packages:

```bash
sudo apt upgrade
```

Install software:

```bash
sudo apt install package_name
```

Remove software:

```bash
sudo apt remove package_name
```

---

# Network Commands

Find IP address:

```bash
hostname -I
```

Test internet:

```bash
ping google.com
```

SSH connection:

```bash
ssh username@IP_ADDRESS
```

---

# Running Python Programs

Create a file:

```bash
nano main.py
```

Run:

```bash
python3 main.py
```

---

# File Permissions

Linux uses:

- Read (r)
- Write (w)
- Execute (x)

Example:

```
-rwxr-xr-x
```

Change permissions:

```bash
chmod +x file.py
```

---

# Process Management

Stop a process:

```bash
CTRL + C
```

Find process:

```bash
ps aux
```

Terminate process:

```bash
kill process_ID
```

---

# Automating Tasks with Cron

Open scheduler:

```bash
crontab -e
```

Example:

```
0 8 * * * python3 /home/pi/script.py
```

Runs a script every day at 8 AM.

---

# Linux Security Tips

- Use strong passwords.
- Disable unnecessary services.
- Update software regularly.
- Use SSH keys.
- Avoid running everything as root.

---

# Raspberry Pi IoT Workflow

```
Sensor
   |
GPIO
   |
Python Script
   |
Data Processing
   |
Cloud Server
   |
Dashboard
```

---

# Summary

Linux knowledge allows IoT engineers to manage Raspberry Pi systems efficiently. Mastering the terminal, files, networking, and package management is essential for developing reliable IoT applications.