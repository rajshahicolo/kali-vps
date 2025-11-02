# Kali Linux Setup on Debian VPS

This guide explains how to set up the **kali-vps** repository on a Debian VPS.

---

## Prerequisites

- Debian 11 (Bullseye) or Debian 12 (Bookworm) VPS
- Root access (or a user with sudo privileges)
- Basic knowledge of Linux command line

---

## Installation Steps

### 1. SSH into your VPS

```bash
ssh root@your-vps-ip
````

---

### 2. Update the system

```bash
apt update && apt upgrade -y
```

---

### 3. Install required dependencies

```bash
apt install -y git curl wget sudo
```

---

### 4. Clone the kali-vps repository

```bash
git clone https://github.com/rajshahicolo/kali-vps.git
cd kali-vps
```

---

### 5. Make the install script executable and run it

```bash
chmod +x install.sh
./install.sh
```

> Note: If the script name is different, adjust the command accordingly. Check the script before running.

---

### 6. Reboot the VPS (if required)

```bash
reboot
```

---

### 7. Verify installation

After reboot, log in and check if Kali tools are installed:

```bash
nmap --version
msfconsole
```

---

For the **best dedicated or VPS server**, visit [rajshahicolo.com](https://rajshahicolo.com)


