# Linux OS Hardening

![Linux Hardening](https://img.shields.io/badge/Focus-OS%20Hardening-2E7D32)
![UFW](https://img.shields.io/badge/UFW-Firewall-EF6C00)
![SSH](https://img.shields.io/badge/SSH-Hardened-431C5D)
![Apache](https://img.shields.io/badge/Apache2%20%2F%20PHP-Hardened-D22128?logo=apache&logoColor=white)
![AIDE](https://img.shields.io/badge/AIDE-File%20Integrity-555555)
![Ubuntu](https://img.shields.io/badge/Ubuntu-22.04%20LTS-E95420?logo=ubuntu&logoColor=white)
![Status](https://img.shields.io/badge/Status-Completed-success)

## 🎯 Objective

Hardened an Ubuntu 22.04 server end to end: scanned for vulnerabilities with **Nmap**, built and applied a Linux hardening checklist, removed unauthorized accounts, configured a **UFW** firewall and password policy, secured **SSH, Apache2, PHP, and MySQL**, set up **AIDE** file-integrity monitoring, and ran before/after scans to confirm the reduced attack surface — ending with a security baseline document.

## 🧰 Tools Used

| Tool | Purpose |
|------|---------|
| **Nmap** | Baseline + post-hardening vulnerability scans |
| **UFW** | Host firewall (default-deny inbound) |
| **OpenSSH (`sshd`)** | Hardened remote-access configuration |
| **Apache2 / PHP** | Reduced information disclosure and web attack surface |
| **MySQL** | `mysql_secure_installation`, bound to localhost |
| **AIDE** | File-integrity baseline and change detection |
| **Netplan / systemctl / ss / UFW / getent** | Network, service, port, and account management |

## 📑 Contents
1. [Baseline & Reconnaissance](#1-baseline--reconnaissance)
2. [Remove Unneeded Services & Patch](#2-remove-unneeded-services--patch)
3. [User Accounts & Password Policy](#3-user-accounts--password-policy)
4. [Firewall (UFW)](#4-firewall-ufw)
5. [SSH Hardening](#5-ssh-hardening)
6. [Apache2 & PHP Hardening](#6-apache2--php-hardening)
7. [MySQL Hardening](#7-mysql-hardening)
8. [File Integrity Monitoring (AIDE)](#8-file-integrity-monitoring-aide)
9. [Re-Scan & Security Baseline](#9-re-scan--security-baseline)

---

## 1. Baseline & Reconnaissance

Configured the VM's network with Netplan, recorded system info, and scanned the host to find its starting attack surface before changing anything.

```bash
# Network configuration
sudo nano /etc/netplan/50-cloud-init.yaml     # static IP, gateway, DNS
sudo netplan generate && sudo netplan apply
ip -br addr ; resolvectl status               # verify link + DNS

# System and service inventory
cat /etc/os-release ; uname -r ; whoami
sudo systemctl list-units --type=service --state=running   # running services
sudo ss -tulpn                                             # listening TCP/UDP ports

# Nmap baseline (saved to file)
sudo nmap -sV -sC -p- 44.67.80.17 -oN initial_scan.txt            # all ports, versions, default scripts
sudo nmap -sV --script vuln -p 22,80,3306 44.67.80.17 -oN initial_vuln.txt
```

### Analysis

The baseline scan found **three open TCP ports**: **21 (FTP)**, **22 (SSH, OpenSSH 8.9p1)**, and **80 (HTTP, Apache 2.4.52)**. The most significant was **FTP** — it allowed **anonymous logins** and had a **writable upload directory**, letting unauthorized users upload files with no valid credentials. FTP wasn't required by the lab, so it was slated for removal, and the vuln scan flagged issues in SSH and Apache to be addressed by patching and hardening.

---

## 2. Remove Unneeded Services & Patch

Reduced the attack surface by removing the unneeded FTP service, then patched the OS. *(The more services running, the more routes an attacker has in.)*

```bash
sudo systemctl disable --now vsftpd      # stop + disable FTP
sudo apt purge vsftpd                    # remove the package
sudo ss -tulpn                           # verify port 21 is gone

sudo apt update && sudo apt upgrade      # install all available security patches
```

### Analysis

FTP's anonymous, writable upload directory was a real risk, and since it wasn't required, disabling and purging it closed port 21 and shrank the attack surface. Patching with `apt` then repaired known vulnerabilities in outdated packages that an attacker could otherwise exploit.

---

## 3. User Accounts & Password Policy

Reviewed every account, removed unauthorized users, reset weak default passwords, and enforced a stronger password policy.

```bash
getent passwd                            # review all system/user accounts
sudo userdel joe_mal                     # remove unauthorized account
sudo userdel cnit271_user1               # remove unauthorized account

sudo passwd cnit271vvm                   # reset weak default passwords (authorized users)
sudo passwd valid_user

grep pam_pwquality /etc/pam.d/common-password     # confirm pwquality is enabled
sudo nano /etc/security/pwquality.conf            # 14-char minimum + character complexity
```

### Analysis

The account review found **two unauthorized users** — `joe_mal` and `cnit271_user1` — among the human accounts, when only `cnit271vvm` and `valid_user` should exist; both were deleted and the removal verified. The default passwords were easily guessable and vulnerable to brute force, so they were reset, and the policy was raised to a **14-character minimum with multiple character types** to make accounts far harder to crack.

---

## 4. Firewall (UFW)

Configured a default-deny inbound firewall, permitting only the required services.

```bash
sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw allow 22/tcp                    # SSH
sudo ufw allow 80/tcp                    # Apache HTTP
sudo ufw enable
sudo ufw status verbose                  # verify the rules
```

### Analysis

The firewall controls all traffic entering and leaving the machine. Denying inbound by default while allowing only ports **22 (SSH)** and **80 (HTTP)** means everything else is blocked, closing off unused ports and reducing the attack surface for network-based attacks.

---

## 5. SSH Hardening

Tightened the SSH daemon to reduce remote-access risk.

```bash
sudo nano /etc/ssh/sshd_config.d/lab-hardening.conf
#   PermitRootLogin no        — no direct root login
#   MaxAuthTries <low>         — fewer authentication attempts
#   X11Forwarding no           — disable X11 forwarding
#   AllowUsers <authorized>    — restrict to permitted users
sudo sshd -t                             # test the config syntax
sudo systemctl restart ssh               # apply
```

### Analysis

SSH is useful for remote work but adds attack vectors — without hardening, the host is exposed to brute force and unauthorized admin access. Disabling direct root login, lowering the max authentication attempts, and disabling X11 forwarding reduce that risk. Since some remote users are legitimate, a poorly configured SSH could hide a backdoor that admins wouldn't notice until too late. (`sudo sshd -T` shows the effective configuration.)

---

## 6. Apache2 & PHP Hardening

Reduced web-server information disclosure and locked down risky PHP settings.

```bash
sudo apt install apache2 php libapache2-mod-php php-mysql

sudo nano /etc/apache2/conf-available/security.conf
#   ServerSignature Off · ServerTokens Prod · TraceEnable Off
sudo nano /etc/apache2/conf-available/lab-hardening.conf
#   Options -Indexes   — disable directory listing
sudo a2enconf lab-hardening
sudo systemctl reload apache2

sudo nano /etc/php/8.1/apache2/php.ini
#   display_errors = Off · expose_php = Off
sudo apache2ctl configtest               # verify Apache config syntax
```

### Analysis

Apache and PHP can leak server information and expose critical files when misconfigured. Turning off directory listings, suppressing the server signature and HTTP TRACE, and preventing PHP errors from rendering publicly all reduce data leakage and the web application's attack surface. `apache2ctl configtest` confirms the changes don't introduce syntax errors.

---

## 7. MySQL Hardening

Secured the database installation and restricted it to local connections.

```bash
sudo apt install mysql-server
sudo mysql_secure_installation           # strong auth, remove test DB/anon users, etc.
```

### Analysis

MySQL can hold sensitive application data, and weak credentials plus remote access make that data easy to expose. `mysql_secure_installation` strengthens authentication, and the service was bound to **127.0.0.1** so it listens only on localhost rather than accepting remote connections — greatly reducing the risk of unauthorized database access.

---

## 8. File Integrity Monitoring (AIDE)

Installed AIDE to build a baseline of file hashes and detect unauthorized changes.

```bash
sudo apt install aide aide-common
sudo aideinit                            # build the initial integrity (hash) database = baseline
sudo aide --config /etc/aide/aide.conf --check   # compare current files against the baseline
```

### Analysis

An attacker who gains access often alters critical files — config files and executables. AIDE records a **baseline of file hashes** and compares future scans against it, surfacing unexpected changes. The check reported **7 added** and **11 changed** entries; some result from normal system use, but any unexpected change is worth investigating — which is exactly what AIDE is for.

---

## 9. Re-Scan & Security Baseline

Re-ran the Nmap scans to confirm the hardening worked, then documented the final state.

```bash
sudo nmap -sV -sC -p- 44.67.80.17 -oN final_scan.txt
sudo nmap -sV --script vuln -p 22,80,3306 44.67.80.17 -oN final_vuln.txt
```

The final scan showed **only ports 22 and 80 open** and **FTP gone**, confirming the unnecessary port 21 was removed and the attack surface reduced. Remaining OpenSSH/Apache findings were mitigated through the hardening settings above.

### Security Baseline Document

| Item | State |
|------|-------|
| Operating System | Ubuntu 22.04.5 LTS |
| Kernel | 6.8.0-107-generic |
| Firewall | Deny incoming, allow outgoing, permit ports 22 & 80 |
| SSH | Installed, active, hardened (no root login, fewer attempts, no X11) |
| Apache2 / PHP | Installed, active, information disclosure + directory listing disabled |
| MySQL | Installed, active, bound to localhost via secure installation |
| FTP | Removed |
| Password Policy | 14-character minimum + complexity |
| File Integrity | AIDE installed and tested against baseline |

---

## 💡 Skills Demonstrated

`Nmap` · `UFW` · `SSH hardening` · `Apache/PHP hardening` · `MySQL hardening` · `AIDE` · `account auditing` · `baseline documentation`

- Running **before/after Nmap** scans to measure and verify attack-surface reduction
- **Removing unneeded services** (FTP) and patching the OS
- **Auditing accounts** with `getent` and removing unauthorized users
- Enforcing a **password policy** (14-char minimum + complexity) via `pwquality`
- Configuring a **default-deny UFW firewall**
- Hardening **SSH** (no root login, reduced auth attempts, no X11 forwarding)
- Reducing **Apache/PHP** information disclosure and disabling directory listing
- Securing **MySQL** (localhost-only, `mysql_secure_installation`)
- Setting up **AIDE** file-integrity monitoring and producing a **security baseline document**

<details>
<summary><b>📚 References (selected)</b></summary>
<br>

- *APT command in Linux.* (2019). Linuxize
- Canonical. *a2enconf / a2disconf.* Ubuntu Manpages
- Chamberlain, R. (2025). *AIDE — file integrity monitoring for system security.* DEV Community
- Red Hat. (2024). *Checking integrity with AIDE — Security Hardening (RHEL 8).*
- GeeksforGeeks. *sudo / uname / cat / grep / ss / getent / userdel / passwd / ufw / nmap* command references.
- Dhandala, N. (2026). *How to harden MySQL server security.* OneUptime
- *Netplan CLI.* (2026). Netplan docs
- *sshd(8) / systemctl(1) / resolvectl(1) — Linux manual pages.* man7.org
</details>
