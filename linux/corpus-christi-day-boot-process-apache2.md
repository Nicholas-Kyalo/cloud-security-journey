# Corpus Christi Sunday, had fun with Linux Boot Process + Introduction to Apache2

**Date:** 2026-06-07
**Phase:** Foundation — Linux fundamentals
**Topics:** Boot sequence · systemd · Apache2 web server · service management

---

## Part 1 — The Linux Boot Process

### Just kept asking myself What happens between the time you press the power button and seeing the login prompt
### Well, this is how I understand it
### These are the sequence of steps that occur until the OS is fully loaded and ready to use

```
POWER ON
    │
    ▼
BIOS / UEFI (Firmware)
    • Hardware POST (Power-On Self-Test) — checks RAM, CPU, disks
    • BIOS: legacy, 16-bit, uses MBR
    • UEFI: modern, 64-bit, uses GPT, supports Secure Boot
    │
    ▼
MBR or GPT (first sector of the disk)
    • MBR: 512 bytes. Contains bootloader stub + partition table
    • GPT: modern replacement why?, supports larger disks
    │
    ▼
GRUB2 (Grand Unified Bootloader)
    • Config file: /boot/grub/grub.cfg
    • Presents OS selection menu (if multiple OS installed)
    • Loads the Linux kernel into RAM
    • Security note: GRUB can be password-protected
    │
    ▼
Linux Kernel (/boot/vmlinuz-...)
    • Decompresses itself into RAM
    • Detects and initialises hardware (CPU, memory, devices)
    • Mounts initramfs as temporary root filesystem
    │
    ▼
initramfs (Initial RAM Filesystem)
    • Temporary filesystem loaded entirely in RAM
    • Contains drivers needed to mount the REAL root filesystem
    • Once real root is mounted, initramfs is discarded
    │
    ▼
systemd (PID 1 — the first real process)
    • Reads its target (default.target — usually multi-user or graphical)
    • Starts all services in parallel (faster than old SysV init)
    • Manages the entire service lifecycle from boot to shutdown
    │
    ▼
LOGIN PROMPT
```

### These are the locations of the Key files in the boot process

| File / Location 
| `/boot/grub/grub.cfg` | GRUB configuration |
| `/etc/default/grub` |
| `/boot/vmlinuz-*` | The compressed Linux kernel |
| `/boot/initrd.img-*` | The initramfs image |
| `/etc/systemd/system/` | Custom systemd service files |
| `/lib/systemd/system/` | System-provided service files |

### Troubleshooting and startup issues, open your terminal, here are Commands to inspect the boot process

```bash
# See the default boot target (graphical.target or multi-user.target)
systemctl get-default

# List all active systemd units
systemctl list-units --type=service --state=running

# Read boot logs from this session
journalctl -b

# Read boot logs from the previous boot session
journalctl -b -1

# See how long each service took to start during boot
systemd-analyze blame

# Full boot timing breakdown
systemd-analyze critical-chain

# Kernel messages from boot (hardware detection)
dmesg | head -50
dmesg | grep -i error
```

### systemd targets — replacements for runlevels

| Old Runlevel | systemd Target | What it means |
|-------------|---------------|---------------|
| 0 | poweroff.target | Shut down |
| 1 | rescue.target | Single user mode |
| 3 | multi-user.target | Command line, no GUI |
| 5 | graphical.target | Full desktop |
| 6 | reboot.target | Reboot |

```bash
# Check current target
systemctl get-default

# Change default target
sudo systemctl set-default multi-user.target

# Switch to a target right now (temporary)
sudo systemctl isolate rescue.target
```

### First of all, how is security integrated in the boot process?
- **GRUB password** — prevents attackers with physical access from booting into rescue mode
- **Secure Boot** — UEFI feature that only loads signed bootloaders/kernels
- **Boot logs** — `journalctl -b` shows exactly what started at boot — detect rogue services
- **initramfs tampering** — a compromised initramfs can give an attacker root before the OS loads
- **Rootkits** — malware that hides inside the boot chain to survive reboots

---

## Part 2 — Introduction to Apache2

### What is  Apache2? I may ask, what do offensive security guys go after while targeting our services?
I understand Apache HTTP Server (Apache2) as the most widely deployed open-source web server in the world.
It receives HTTP/HTTPS requests and serves files, runs applications, or acts as a reverse proxy.
In simple terms, this is how I understand it;
Apache2 is a program that listens for incoming web requests on port 80 (HTTP) or 443 (HTTPS).
It processes those requests then returns the web content, it can be a file, image or HTML
At sometime I'll need to manage configurations for databases, or monitoring some services 
Here's my new friend to check whether the service is running
sudo systemctl status apache2

### With apache2, I won't panic when checking HTTPS configurations
### Checking firewalls and which ports are open
### I'm happy that with apache2 I can monitor who accesses what and who can restart and modify services

### Installing and managing Apache2

```bash
# Install Apache2
sudo apt update && sudo apt install apache2 -y

# Check the version
apache2 -v

# Service management
sudo systemctl start apache2       # start
sudo systemctl stop apache2        # stop
sudo systemctl restart apache2     # restart (brief downtime) perform auto-healing
sudo systemctl reload apache2      # reload config (no downtime)
sudo systemctl enable apache2      # start automatically on boot
sudo systemctl disable apache2     # do not start on boot
sudo systemctl status apache2      # check if running

# Verify it is listening on port 80
ss -tulnp | grep apache2
```

### I tested whether it is working
```bash
# On my browser, I visited http://localhost
# Was wondering why do I only see Ubuntu Apache2 default page

# from terminal I tested this command:
curl -I http://localhost
# It returned: HTTP/1.1 200 OK
```

### Apache2 directory structure

```
/etc/apache2/                    ← main configuration directory
├── apache2.conf                 ← global configuration
├── ports.conf                   ← which ports Apache listens on (80, 443)
├── sites-available/             ← all virtual host config files
│   └── 000-default.conf         ← default site (active)
├── sites-enabled/               ← symlinks to active sites
│   └── 000-default.conf -> ../sites-available/000-default.conf
├── mods-available/              ← all available modules
├── mods-enabled/                ← symlinks to active modules
├── conf-available/              ← additional config snippets
└── conf-enabled/                ← active config snippets

/var/www/html/                   ← default web root (where files are served from)
└── index.html                   ← the default Ubuntu Apache2 page

/var/log/apache2/                ← log files
├── access.log                   ← every request (IP, method, URL, status, size)
└── error.log                    ← errors, warnings, denied requests
```

### Reading Apache2 logs — my first real log analysis

```bash
# This is how I viewed live requests in real time
sudo tail -f /var/log/apache2/access.log

# This, I saw only the last 20 requests
sudo tail -20 /var/log/apache2/access.log

# I wanted to view detailed error logs, it was perfect
sudo cat /var/log/apache2/error.log

# This was my confusing command even to just type it. 
# I learned I could Count requests by IP address (who is hitting the server most)
sudo awk '{print $1}' /var/log/apache2/access.log | sort | uniq -c | sort -rn | head -10

# To Count requests by HTTP status code
sudo awk '{print $9}' /var/log/apache2/access.log | sort | uniq -c | sort -rn
```

### Access log format — read every field
```
192.168.1.10 - - [25/Jan/2025:14:30:01 +0300] "GET /index.html HTTP/1.1" 200 3452
│             │   │                             │                          │   │
│             │   │                             │                          │   └─ bytes sent
│             │   │                             │                          └─ status code
│             │   │                             └─ request (method + URL + protocol)
│             │   └─ timestamp
│             └─ ident / auth (usually -)
└─ client IP address
```

### Virtual hosts — serving multiple websites from one server

```bash
# View the default virtual host config
sudo cat /etc/apache2/sites-available/000-default.conf

# Enable a site
sudo a2ensite mysitename.conf
sudo systemctl reload apache2

# Disable a site
sudo a2dissite 000-default.conf
sudo systemctl reload apache2

# Enable a module
sudo a2enmod rewrite
sudo systemctl restart apache2
```

### Basic security hardening — do this on every Apache2 install

```bash
# 1. Hide Apache version from HTTP headers
sudo nano /etc/apache2/conf-available/security.conf
# Set these two lines:
# ServerTokens Prod
# ServerSignature Off
# Then: sudo systemctl restart apache2

# 2. Disable directory listing (prevents attackers from browsing your files)
# In your site config, ensure:
# Options -Indexes

# 3. Check what modules are enabled (attack surface)
sudo apache2ctl -M | sort

# 4. Test your configuration before reloading
sudo apache2ctl configtest
# Should say: Syntax OK
```

### As a security philosopher, this is how I understand Security relevance of Apache2
- **Access logs** = first data source for detecting web attacks (SQLi, XSS, path traversal)
- **Error logs** = detect misconfigurations being probed
- **Server version exposure** = attackers use version to find CVEs — always hide it
- **Directory listing** = exposed file structure is an information disclosure vulnerability
- **Modules** = each enabled module is attack surface — disable what you do not use
- **Virtual host misconfiguration** = wrong DocumentRoot = data exposure

---

## I can't even remember how many times I have opened my Ubuntu terminal just to run these commands

```bash
# This made me feel like I can handle troubleshooting
# But at least I can do Boot process inspection
systemctl get-default
systemctl list-units --type=service --state=running
journalctl -b | tail -30
systemd-analyze blame | head -10

# Really had fun with Apache2, this was exciting
sudo apt install apache2 -y
sudo systemctl status apache2
sudo systemctl enable apache2
apache2 -v
curl -I http://localhost
sudo tail -f /var/log/apache2/access.log
cat /etc/apache2/sites-available/000-default.conf
```

---

## What confused me today
You want to tell me sysvinit started services one by one? What about when I need to restart my machine?
That would take ages. That's why systemd was adopted for systems that require rapid startups
## What clicked today
The systemd adoption made sense because, services run parallel and also improved boot speed
## These are the commands I interected with  a lot
# To query status
sudo systemctl status apache2
# To start service
sudo systemctl start apache2
# To stop service
sudo systemctl stop apache2
# To restart service
sudo systemctl restart apache2

## For now I have understanding of:
- What started at boot (systemd) to detect rogue services after a compromise
- Apache2 logs to detect web attacks against customer-facing services
- Apache2 misconfigurations that expose data (directory listing, version headers)
