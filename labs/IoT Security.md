# IoT Security — AWS IoT Core, MQTT & a Raspberry Pi Dictionary Attack

![AWS IoT](https://img.shields.io/badge/AWS%20IoT%20Core-Device%20Management-FF9900?logo=amazonaws&logoColor=white)
![MQTT](https://img.shields.io/badge/MQTT-Pub%2FSub-660066?logo=mqtt&logoColor=white)
![Raspberry Pi](https://img.shields.io/badge/Raspberry%20Pi%204-Ubuntu%2024.04-C51A4A?logo=raspberrypi&logoColor=white)
![Hydra](https://img.shields.io/badge/Hydra%20%2F%20Crunch-Dictionary%20Attack-black)
![X.509](https://img.shields.io/badge/X.509-Device%20Certificates-721412?logo=openssl&logoColor=white)
![Status](https://img.shields.io/badge/Status-Completed-success)

> Account-identifying values (the AWS IoT endpoint) have been redacted and a lab partner's name removed; placeholders mark where private values were used. No keys, certificates, or passwords are included.

## 🎯 Objective

Created and secured an IoT device in **AWS IoT Core**, exercised the **MQTT** publish/subscribe model, connected a physical **Raspberry Pi 4** to the cloud over TLS with X.509 certificate authentication, and then demonstrated the weak-password risk by running a **Crunch + Hydra** dictionary attack against the Pi's SSH service.

## 🧰 Tools Used

| Tool | Purpose |
|------|---------|
| **AWS IoT Core** | Created the Thing, device certificate, and IoT policy; ran the MQTT test client |
| **MQTT Test Client** | Subscribed/published to topics to demonstrate pub/sub |
| **Raspberry Pi 4 (Ubuntu 24.04)** | Physical IoT device connected to AWS over TLS |
| **AWS IoT Device SDK (Python)** | `mqtt5_x509.py` sample for certificate-authenticated pub/sub |
| **Crunch** | Generated the dictionary wordlist |
| **Hydra** | Ran the parallel SSH dictionary attack |

## 📑 Contents
1. [Creating & Securing an IoT Thing](#1-creating--securing-an-iot-thing)
2. [MQTT Publish / Subscribe](#2-mqtt-publish--subscribe)
3. [Connecting a Raspberry Pi to AWS IoT Core](#3-connecting-a-raspberry-pi-to-aws-iot-core)
4. [Dictionary Attack with Crunch & Hydra](#4-dictionary-attack-with-crunch--hydra)

---

## 1. Creating & Securing an IoT Thing

Created a Thing in AWS IoT Core, auto-generated its device certificate, and attached an IoT policy, then downloaded the credentials the device needs to connect.

- **Thing properties** are the basic settings for a device. **Thing types** group devices with similar characteristics. **Thing attributes** are key-value pairs holding extra info (device type, location). **Thing groups** organize multiple Things for easier management. **Device Shadows** store a device's current and desired state, so apps can view or update it even while the device is temporarily disconnected.
- Selected *Auto-generate a new certificate*, created an IoT policy (`group80_iot_policy`), created the Thing, and downloaded the **device certificate, public key, private key, and Root CA**.

### Analysis — certificates and policies

- **Certificates & keys authenticate the device.** The **private key** stays on the device to prove its identity, the **certificate** lets IoT Core verify the device, and the **Root CA** lets the device confirm it's really talking to the genuine IoT endpoint.
- The device uses an **X.509 certificate** — paired with its private key — to prove its identity when connecting. Its purpose is **authentication**: AWS confirms the connecting device is trusted before granting access to other IoT services.
- **IoT policies handle authorization.** Once the certificate authenticates the device, the IoT policy decides what actions it's allowed to perform.
- **IoT policies vs. IAM policies:** IoT policies control permissions for **devices** connecting via certificates; IAM policies control permissions for **users, groups, and roles**. Both can allow or deny actions, but each applies to its own kind of identity.
- The **certificate authority** builds trust by letting the device prove the certificate offered by the endpoint was issued by a real, trusted authority.

---

## 2. MQTT Publish / Subscribe

Used the AWS MQTT test client to demonstrate the publish/subscribe messaging model.

```
Subscribe to topic:   Home1/Room1/Lightbulb
Publish message:      "Lightbulb is on"
```

The subscribed client immediately received `Lightbulb is on`, showing that a published message is delivered right away — and only to clients subscribed to that topic.

### Analysis

In a **pub/sub model**, a publisher sends a message to a **topic** rather than directly to a device. Subscribed clients listen on that topic, and an **MQTT broker** receives published messages and routes them to the appropriate subscribers.

MQTT itself only provides the messaging model, so security is layered on top: **TLS** encrypts communication between device and broker, the **X.509 certificate** authenticates the device, and **IoT policies** authorize what actions it may perform.

---

## 3. Connecting a Raspberry Pi to AWS IoT Core

Set up Ubuntu 24.04 LTS on a Raspberry Pi 4 (with a lab partner), verified connectivity, and connected it to AWS IoT Core using the device SDK. *(AWS IoT endpoint redacted below.)*

```bash
ip addr                         # show network interfaces and IP addresses
ping -c 4 google.com            # test internet connectivity

# AWS IoT "Connect a device" wizard — reach the account's IoT endpoint:
ping <account-endpoint>-ats.iot.us-east-1.amazonaws.com

# After downloading/transferring and unzipping the connection kit:
chmod +x start.sh               # make the startup script executable
./start.sh                      # Pi exchanges MQTT messages with IoT Core

# Subscribe in the MQTT test client to:  sdk/test/python
nano ~/Downloads/aws-iot-device-sdk-python-v2/samples/mqtt/mqtt5_x509.py
```

### Analysis — the PubSub script

The `mqtt5_x509.py` sample uses the IoT Device SDK to open a **secure connection** between the Raspberry Pi and AWS IoT Core. It authenticates the Pi with its **certificate and private key**, while the **IoT policy** controls what the device may do. The script connects to the IoT endpoint, publishes messages to an MQTT topic, and IoT Core routes them to subscribed clients — with **TLS**, **certificate authentication**, and **IoT policies** providing encryption, identity, and access control.

---

## 4. Dictionary Attack with Crunch & Hydra

With SSH running on the Pi, demonstrated how a weak password falls to an automated dictionary attack — an authorized test against the team's own device.

```bash
sudo systemctl status ssh       # confirm SSH is running on the Pi
ip addr                         # identify the Pi's IP address

# Generate a wordlist with crunch (length 4–4, from the given character set):
crunch 4 4 teabcders -o START -b 50mib
#   -o  auto-name the output file   -b  split files past a size limit

# Run the parallel SSH dictionary attack with hydra:
hydra -l jazibrq -P ~/tttt-ssss.txt -t 4 ssh://10.10.176.18
#   -l  single username   -P  wordlist   -t 4  four parallel tasks

# Log in with the recovered credentials and confirm:
ssh jazibrq@10.10.176.18
whoami                          # confirm the logged-in user
hostname                        # confirm the host
```

### Analysis

**Hydra** is a password-cracking tool that makes repeated authentication attempts against a service. Here it was fed a username and the crunch-generated wordlist and tried SSH logins until it found the Pi's password. Hydra works across many protocols (SSH, FTP, HTTP, Telnet, SMB), which makes it useful for automating password-security tests.

**Dictionary vs. brute force:** a dictionary attack tries an existing list of likely passwords, while a brute-force attack tries every possible combination of a given length and character set. Dictionary attacks are faster against predictable, common passwords; brute force can eventually find a password no wordlist would contain. A dictionary attack is the better choice when the target likely used a predictable password; brute force fits when the length is known but the content is unpredictable.

**Mitigations:** use long, unique passwords; prefer **SSH public-key authentication**; limit the number of login attempts; disable unnecessary remote services; and enable **MFA**. In a real environment, admins typically disable password authentication entirely in favor of SSH keys, restrict port 22 with firewall rules, and add MFA to reduce the likelihood of a successful password attack.

---

## 💡 Skills Demonstrated

`AWS IoT Core` · `X.509 device certs` · `IoT vs IAM policies` · `MQTT pub/sub` · `Raspberry Pi` · `TLS` · `Crunch` · `Hydra`

- Provisioning and securing an IoT device in **AWS IoT Core** (certificate + policy)
- Explaining **authentication vs. authorization** for devices (X.509 certs vs. IoT policies) and **IoT vs. IAM** policies
- Demonstrating the **MQTT publish/subscribe** model and how TLS, certs, and policies secure it
- Connecting a physical **Raspberry Pi 4** to the cloud over TLS with the **AWS IoT Device SDK**
- Running a **Crunch + Hydra** SSH dictionary attack against an authorized target
- Explaining **dictionary vs. brute-force** attacks and the controls that defend against them (SSH keys, rate limiting, MFA, firewalling port 22)

<details>
<summary><b>📚 References (selected)</b></summary>
<br>

- Amazon Web Services. *AWS IoT Core Developer Guide* — SDK tutorials, server authentication, thing types, access-control types. docs.aws.amazon.com
- Amazon Web Services. *Managing access keys for IAM users.* docs.aws.amazon.com
- Authors, R. (2023). *Brute force vs. dictionary attack: What's the difference?* Rublon
- bitfolk. (2026). *Protecting against SSH dictionary attacks.* BitFolk
- Dhandala, N. (2026). *How to configure IoT Core certificate-based authentication.* OneUptime
- Ellingwood, J. (2022). *How to use systemctl to manage systemd services and units.* DigitalOcean
- GeeksforGeeks. *ip / ping / chmod / nano* command references.
- Kali. *Crunch* and *Hydra* tool documentation. kali.org
- SSH.com. *ssh-keygen* academy guide.
- The HiveMQ Team. (2014–2015). *MQTT Security Fundamentals* and *Publish & Subscribe — MQTT Essentials Part 2.*
- Surface, A. (2026). *Hydra glossary.* ThreatNG Security
</details>
