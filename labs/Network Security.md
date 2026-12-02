# Network Security — Traffic Analysis, Eavesdropping, Tunneling & DoS

![Wireshark](https://img.shields.io/badge/Wireshark-Packet%20Analysis-1679A7?logo=wireshark&logoColor=white)
![Nmap](https://img.shields.io/badge/Nmap-Scanning%20%2F%20OS%20Detection-4682B4)
![SSH](https://img.shields.io/badge/SSH-ed25519%20Keys-431C5D)
![hping3](https://img.shields.io/badge/hping3-TCP%20RST%20Spoofing-black)
![Apache](https://img.shields.io/badge/Apache2-Slowloris%20DoS-D22128?logo=apache&logoColor=white)
![Ubuntu](https://img.shields.io/badge/Ubuntu-Linux-E95420?logo=ubuntu&logoColor=white)
![Status](https://img.shields.io/badge/Status-Completed-success)

## 🎯 Objective

Built a network security testing environment to analyze transport- and application-layer vulnerabilities. The team used Wireshark and Nmap to capture and filter ARP, DNS, and HTTPS traffic; compared Telnet vs. SSH security; performed SSH port forwarding to encrypt plaintext HTTP; simulated TCP RST attacks to disrupt active sessions; implemented SSH key-based authentication; and simulated a denial-of-service attack to test server resilience.

## 🧰 Tools Used

| Tool | Purpose |
|------|---------|
| **Wireshark** | Capture, filter, and analyze traffic (ARP, DNS, HTTPS, Telnet, SSH) |
| **Nmap** | TCP SYN / UDP port scanning and OS detection |
| **Telnet / SSH** | Compare plaintext vs. encrypted remote access |
| **PuTTY** | SSH local port forwarding tunnel |
| **hping3** | Craft and send spoofed TCP RST packets |
| **ssh-keygen / ssh-copy-id** | Key-based (ed25519) SSH authentication |
| **Slowloris / curl** | Low-and-slow DoS against Apache + baseline testing |

## 📑 Contents
1. [Wireshark & Nmap](#1-wireshark--nmap)
2. [Eavesdropping Attacks – Telnet](#2-eavesdropping-attacks--telnet)
3. [Eavesdropping Attacks – SSH](#3-eavesdropping-attacks--ssh)
4. [SSH Port Forwarding](#4-ssh-port-forwarding)
5. [TCP RST Attack](#5-tcp-rst-attack)
6. [Secured SSH](#6-secured-ssh)
7. [Extra Credit – Slow Loris](#7-extra-credit--slow-loris)

---

## 1. Wireshark & Nmap

Wireshark and Nmap were used to capture, filter, and analyze network traffic to identify vulnerabilities and understand network behavior, forming the foundation for the later experiments.

```bash
sudo wireshark                       # capture/analyze traffic with admin privileges
# Capture filter (before capture):  arp        — run in promiscuous and non-promiscuous mode
# Display filters (after capture):
dns
tcp.port == 443
sudo nmap -sS -O -p- 44.65.0.39      # -sS TCP SYN scan · -O OS detection · -p- all ports
ip.addr == 44.65.0.39
sudo nmap -sU -O 44.65.0.39          # -sU UDP scan · -O OS detection
```

### Analysis

- **ARP monitoring** detects ARP spoofing, where an attacker associates their MAC with a legitimate IP to intercept traffic. Multiple MAC addresses claiming the same IP reveal a MiTM attack, and watching ARP also surfaces unauthorized hardware and IP conflicts that can cause a Denial-of-Service for services like Telnet or SSH.
- **DNS traffic** can expose Command and Control (C2) callbacks — repeated queries to obscure or random domains let defenders locate compromised machines and block the attacker's infrastructure before data is stolen.
- **Capture vs. display filters:** a capture filter is applied *before* packets are collected (restricts what Wireshark records — preferable when traffic is high or disk/memory is limited), while a display filter is applied *after* capture (isolates protocols/IPs without recapturing — preferable for exploratory analysis and troubleshooting).
- **Promiscuous vs. non-promiscuous:** promiscuous mode passes all packets the interface sees; non-promiscuous passes only packets addressed to its own MAC. The difference was minimal here because the lab uses a virtual **switch** (not a hub) — **port mirroring (SPAN)** would be needed for the attacker VM to capture traffic between other hosts.
- **TCP vs. UDP scanning:** a SYN scan (`-sS`) is faster and more reliable (open ports answer `SYN-ACK`, closed ports answer `RST`). UDP is connectionless — open ports stay silent (nmap waits for a timeout) and closed ports return an ICMP message that is rate-limited to one per second, so UDP scans take far longer.
- **OS detection:** nmap's top guess was an **HP P2000 G3 NAS** at ~89% certainty. It isn't 100% because nmap needs both an open and a closed TCP port, and the thousands of **filtered** ports hide the RST responses it needs.
- **Open ports:** **22 (SSH)**, **80 (HTTP)**, and **3306 (MySQL)**. The MySQL port is expected since web apps on port 80 commonly use a backend database to store user data.

---

## 2. Eavesdropping Attacks – Telnet

This section shows how sensitive data like login credentials can be intercepted by an unauthorized user monitoring network traffic, demonstrating why plaintext protocols like Telnet are dangerous.

```bash
sudo wireshark
ip addr                 # verify the victim VM address
telnet 44.65.11.9       # unencrypted connection to the remote host
tcp.port == 23          # Wireshark display filter for Telnet
# Right-click → Follow → TCP Stream
```

### Analysis

- **Ports:** 23 (Telnet, the listening service) and an ephemeral high port (54538) randomly assigned by the attacker OS for return traffic; a new connection generates a new ephemeral port.
- **~184 packets** for a simple login because Telnet is **character-at-a-time** — each keystroke is its own packet, echoed back by the server.
- **No encryption or PKI:** Telnet has no server authentication, no Root of Trust, and sends data as ASCII over raw TCP, so it travels in human-readable form.
- **Credentials recovered:** `cyberstudent` / `Little Red Riding Hood`, found simply by applying the Telnet filter and following the TCP stream — the characters appear twice because the server echoes each input back to the screen.

---

## 3. Eavesdropping Attacks – SSH

The same eavesdropping steps were repeated against SSH to contrast its encryption and hashing with the plaintext Telnet results.

```bash
ssh alice@44.65.11.9    # encrypted connection to the target
tcp.port == 22          # Wireshark display filter for SSH
# Right-click → Follow → TCP Stream
```

### Analysis

- **Ports:** 22 (SSH) and an ephemeral port (52408) for the session's return traffic.
- **~354 packets** to establish the connection and log in; once exchanged, credentials were bundled into larger encrypted packets.
- **Cryptography observed:** **Diffie-Hellman** key exchange (establishes a shared secret over an insecure channel), **SHA-256** for integrity/message authentication (the receiver recalculates each packet's hash to detect tampering), and **ChaCha20-Poly1305** as the symmetric cipher (OpenSSH 9.6p1 negotiates modern stream ciphers).
- **Result:** the credentials **cannot** be recovered — following the TCP stream returns only unreadable ciphertext. The transition from plaintext handshake to encrypted session is absolute.

---

## 4. SSH Port Forwarding

A local port forwarding tunnel was configured to redirect traffic from a local port on the attacker VM to a service on the target VM — using SSH as a proxy to protect plaintext protocols.

```bash
netstat -ao                       # list active connections + owning PID (-a all, -o PID)
# PuTTY → Connection → SSH → Tunnel:
#   Source port: 7777   Destination: 44.65.0.100:80   → Add
#   Host: 44.65.11.9    → Open
http://localhost:7777             # reach the internal web page through the tunnel
tcp.port == 22                    # Wireshark filter on VM B
```

### Analysis

- Wireshark sees only **encrypted SSH on port 22** — PuTTY wraps the browser's HTTP request in an SSH packet, so an outside observer sees a standard SSH session.
- **No traffic on port 7777** — it's a local-only entry point on the physical machine; PuTTY intercepts it, encrypts it, and retransmits as port 22.
- **Security implications:** port forwarding adds confidentiality to insecure protocols (HTTP, Telnet) and can **bypass firewalls**, since firewalls block ports like 80 but allow port 22 for administration — an attacker can tunnel blocked traffic through SSH. Legitimate uses include reaching internal resources through a **jump box**.
- **Jump server:** an intermediary that bridges networks in different security zones, authenticating users and funneling audited traffic so internal systems are never directly exposed to the internet.
- **Malware abuse:** an attacker on a compromised machine can configure a **reverse SSH tunnel** that connects outbound to an attacker-controlled server, bypassing inbound firewall rules and creating a persistent, encrypted backdoor disguised as normal SSH.
- **Detection:** because SSH encrypts everything after the handshake (invisible to Suricata/Snort), tunnels are flagged by **data volume** (unusually large flows), **connection duration** (reverse tunnels stay open long while sending little data), and **packet size** (SSH-in-SSH packets are noticeably larger).

---

## 5. TCP RST Attack

A TCP RST attack was conducted to see how established connections can be disrupted at the transport layer, and what conditions are required to terminate active sessions.

```bash
telnet 44.65.11.9
sudo apt install hping3                       # crafts/sends custom TCP/IP packets
# Spoofed RST against the Telnet session:
sudo hping3 -R -a 44.65.10.75 -s 33564 -p 23 --setseq 261 -c 1 44.65.11.9
ssh cyberstudent@44.65.10.75
# Spoofed RST against the SSH session:
sudo hping3 -R -a 44.65.10.75 -s 40552 -p 22 --setseq 3704 -c 1 44.65.11.9
#   -R set RST flag · -a spoof source IP · -s source port · -p dest port · --setseq sequence · -c 1 one packet
```

### Analysis

- The attack exploits the **stateless nature of the RST flag** — a reset is a one-way directive needing no 3-way handshake, so a valid-looking packet makes the target's network stack tear the connection down immediately.
- It **works on SSH** because SSH still rides on TCP, which has an **unencrypted header**. The attacker reads the source port and next sequence number from Wireshark, then spoofs a RST — the OS processes the TCP header before SSH can decrypt anything, so it honors the reset and kills the session.
- The attack **succeeded on both Telnet and SSH** because both rely on a TCP header that routers and operating systems must read in the clear; the reset is honored before any encryption applies.

---

## 6. Secured SSH

SSH was hardened with key-based authentication to reduce reliance on passwords and mitigate common network risks.

```bash
sudo nano /etc/ssh/sshd_config       # disable port forwarding in the SSH config
sudo systemctl restart ssh           # apply the change
ssh-keygen -t ed25519                # generate an ed25519 key pair
ssh-copy-id alice@44.65.11.9         # install the public key on the server
ssh alice@44.65.11.9                 # log in with no password
```

### Analysis

- **Key-based auth is stronger than passwords:** SSH keys are cryptographically far stronger than any memorable password — brute-forcing even an outdated 1024-bit RSA key would take longer than the age of the universe.
- The **private key is never sent** over the network; the server only receives cryptographic proof that the user holds the key, so an attacker intercepting the connection can't steal it. Passwords, by contrast, are transmitted at login and can be captured, reused, or brute-forced.
- The **passphrase** is never sent to the server — it only unlocks the private key stored locally, combining something you *have* (the key) with something you *know* (the passphrase).

---

## 7. Extra Credit – Slow Loris

A Slow Loris attack was tested against the Apache web server. Unlike the TCP attacks above, it ties up the server's connection threads with incomplete HTTP requests until no new connections can be made.

```bash
curl http://44.65.11.9                               # baseline — full site HTML returned
git clone https://github.com/gkbrk/slowloris.git
cd slowloris
python3 slowloris.py 44.65.11.9                      # attack (socket count 150)
# Wireshark: ip.addr == 44.65.11.9 && tcp.port == 80
curl --max-time 10 http://44.65.11.9                 # probe server during the attack
ps aux | grep apache2                                # inspect Apache threads (VM B)
cat /etc/apache2/mods-enabled/mpm_prefork.conf       # check MaxRequestWorkers
```

### Analysis

- **Baseline:** `curl` returned the full site HTML (navbar, login form, footer), confirming the server was operational before the attack.
- **Thread limit:** `ps aux` and the `MaxRequestWorkers` directive in `mpm_prefork.conf` confirmed Apache accepts a maximum of **150 simultaneous threads**.
- **Partially successful:** during the extended attack the browser could not connect to `44.65.11.9`, showing a load error — Slow Loris filled all 150 threads with incomplete HTTP requests and blocked new connections.
- **Conclusion:** even a small number of sockets let a low-and-slow DoS take down a default-configured Apache server. Mitigation: enable **`mod_reqtimeout`** to close incomplete connections before they exhaust server resources.

---

## 💡 Skills Demonstrated

`Wireshark` · `Nmap` · `Telnet vs SSH` · `SSH tunneling` · `hping3` · `ed25519 keys` · `Slowloris DoS`

- Packet capture and analysis with **Wireshark** (ARP, DNS, HTTPS, Telnet, SSH), including capture vs. display filters and promiscuous mode
- Network and OS enumeration with **Nmap** (TCP SYN scan, UDP scan, OS detection)
- Demonstrating **plaintext (Telnet) vs. encrypted (SSH)** credential exposure
- Reading SSH internals: **Diffie-Hellman**, **SHA-256**, **ChaCha20-Poly1305**
- **SSH local port forwarding / tunneling**, its firewall-bypass risks, and how to detect it
- Transport-layer disruption via spoofed **TCP RST** packets with **hping3**
- Hardening SSH with **ed25519 key-based authentication**
- Low-and-slow **Slowloris DoS** against Apache and mitigation with `mod_reqtimeout`

<details>
<summary><b>📚 References</b></summary>
<br>

- Admin, D. (2026). *Wireshark Filters: Display Filters vs Capture Filters.* wireshark.com
- Ali, M. (2025). *TCP resets (TCP RST): Everything you need to know.* LogicMonitor
- Amoany, E. (2022). *How to configure key-based authentication for SSH.* Red Hat
- Bakale, A. (2025). *TCP vs UDP: Key Differences.* PyNet Labs
- Baranwal, V. (2025). *SSH Port Forwarding: Local, Remote, and Dynamic Explained.* DigitalOcean
- *ChaCha20-Poly1305.* (2023). Libsodium Documentation
- Cooper, S. (2025). *What is Port Mirroring? The Ultimate Guide.* Comparitech
- Dhivya. (2025). *Detecting SSH tunnels.* Trisul Network Analytics
- Heaton, R. (2020). *How does a TCP Reset Attack work?*
- Lenaerts-Bergmans, B. (2022). *What is ARP Spoofing?* CrowdStrike
- Lyon, G. (2019). *Port Scanning Techniques / OS detection.* Nmap Network Scanning
- May, W. (2015). *FIPS PUB 180-4 Secure Hash Standard (SHS).* NIST
- Palo Alto Networks. (2026). *What Is DNS Tunneling?*
- Sanfilippo, S. (2010). *hping3(8) — Linux man page.*
- *Slowloris DDoS Attack: Definition, Damage & Defense.* (2025). Okta
- SSH. (n.d.). *Public Key authentication* and *SSH Tunneling.* ssh.com
- *ssh-keygen(1) / ssh-copy-id(1) — Linux manual pages.*
- *Understand Secure Shell Packet Exchange.* (2025). Cisco
- Wagner, L. (2020). *What is SHA-256?* Boot.dev
</details>
