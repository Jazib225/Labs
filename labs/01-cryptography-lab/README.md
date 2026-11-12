# Lab 01: Cryptolab — Applied Cryptography with OpenSSL

![OpenSSL](https://img.shields.io/badge/OpenSSL-1.1.1w-721412?logo=openssl&logoColor=white)
![Apache](https://img.shields.io/badge/Apache2-HTTPS%20%2F%20TLS-D22128?logo=apache&logoColor=white)
![John the Ripper](https://img.shields.io/badge/John%20the%20Ripper-Password%20Audit-black)
![Bash](https://img.shields.io/badge/Bash-Scripting-4EAA25?logo=gnubash&logoColor=white)
![Ubuntu](https://img.shields.io/badge/Ubuntu-Linux-E95420?logo=ubuntu&logoColor=white)
![Status](https://img.shields.io/badge/Status-Completed-success)

> **Course:** CNIT 27000 (Purdue University) · **Team:** Jazib Qureshi, Samantha Cabrera · **Completed:** March 2026

---

## 🎯 Objective

In this lab, the team was tasked with assisting in the administration of a start-up tech firm, Hands' Hardy Hardware. The work included updating the system's cryptographic libraries and comparing symmetric encryption modes, such as ECB and CFB, to demonstrate data pattern leakage. A secure webpage was also established by generating a self-signed Root CA and configuring an Apache2 Virtual Host to serve content over HTTPS on port 443. The lab concluded with a password audit using John the Ripper and verification of file integrity through the Blake2b512 algorithm.

## 🧰 Tools Used

| Tool | Purpose |
|------|---------|
| **OpenSSL 1.1.1w** | Compiled from source; used for symmetric encryption (Camellia-256, Blowfish), RSA keys, X.509 certificates, and hashing |
| **Apache2** | Virtual Host configured to serve the site over HTTPS on port 443 |
| **John the Ripper** | Password audit against unshadowed `/etc/passwd` + `/etc/shadow` |
| **Bash** | Dictionary brute-force script to decrypt a password-protected file |
| **GIMP / `dd`** | Created the BMP logo and rebuilt encrypted images with the original header |
| **Nutanix** | Recovery point before making system changes |

## 🖥️ Environment
Ubuntu Linux VM (`cyberstudent@CNIT270-Spring-2026`) hosted on Nutanix.

## 📑 Contents
1. [OpenSSL Installation](#1-openssl-installation)
2. [Modes of Operation (ECB vs. CFB)](#2-modes-of-operation-ecb-vs-cfb)
3. [Password Protected File](#3-password-protected-file)
4. [Encrypted Webpages](#4-encrypted-webpages)
5. [Cracking Passwords](#5-cracking-passwords)
6. [Salted Passwords](#6-salted-passwords)
7. [File Integrity Checking](#7-file-integrity-checking)

---

## 1. OpenSSL Installation

Before starting the encryption phase of the lab, it is essential to ensure the environment is properly configured and secure. The following steps detail the process of protecting the current system state by creating a recovery point, followed by manual installation and configuration of OpenSSL 1.1.1w from source to provide the specific cryptographic capabilities required for upcoming tasks.

**Key commands**

```bash
sudo apt update && sudo apt upgrade
sudo apt install build-essential checkinstall zlib1g-dev
cd /usr/local/src
sudo wget https://www.openssl.org/source/openssl-1.1.1w.tar.gz
sudo tar -xf openssl-1.1.1w.tar.gz          # -xf: unpack the files and then name the archive file
cd openssl-1.1.1w
sudo ./config --prefix=/usr/local/ssl --openssldir=/usr/local/ssl shared zlib
sudo make && sudo make test && sudo make install
sudo ldconfig -v                            # Configure dynamic linker run-time bindings
# Added /usr/local/ssl/bin to PATH in /etc/environment, then:
source /etc/environment
/usr/local/ssl/bin/openssl version -a       # Prints OpenSSL version information
```

| Ran the config script, allowing source code to compile | Verified that OpenSSL has been installed correctly |
|:---:|:---:|
| ![config](images/01-openssl-config.png) | ![version](images/02-openssl-version-verified.png) |

---

## 2. Modes of Operation (ECB vs. CFB)

With the custom installation of OpenSSL 1.1.1w finalized and the system environment successfully configured, the focus shifts to the practical application of cryptographic modes. To address the security concerns regarding the proposed use of Camellia-256 in Electronic Code Book (ECB) mode, a series of image processing and encryption tasks were performed. By generating a custom BMP image for Hands Hardy Hardware and applying both ECB and Cipher Feedback (CFB) modes, a visual comparison can be established to demonstrate the structural vulnerabilities of ECB mode versus the diffusion provided by CFB.

**Key commands**

```bash
# Encrypt the logo with Camellia-256 in ECB and CFB modes
/usr/local/ssl/bin/openssl enc -camellia-256 -ecb -nosalt -e -in logo.bmp -out logo_ecb.bin -k password123
/usr/local/ssl/bin/openssl enc -camellia-256 -cfb -nosalt -e -in logo.bmp -out logo_cfb.bin -k password123

# Combine the original BMP header with the encrypted data
(dd if=logo.bmp count=138 bs=1; dd if=logo_ecb.bin skip=138 bs=1) > ecb_final.bmp
(dd if=logo.bmp count=138 bs=1; dd if=logo_cfb.bin skip=138 bs=1) > cfb_final.bmp
```

| Created logo on gimp | Verified ECB encryption performed on the logo | Verified Cipher Feedback encryption performed on the logo |
|:---:|:---:|:---:|
| ![logo](images/03-gimp-logo.png) | ![ecb](images/04-ecb-encrypted-logo.png) | ![cfb](images/05-cfb-encrypted-logo.png) |

### Analysis

ECB mode is considered insecure because it encrypts identical plaintext blocks into identical ciphertext blocks. This lack of randomization causes the original structure and repeating patterns of an image to remain visible even after encryption. In contrast, CFB mode uses a chaining mechanism where each ciphertext block depends on the previous one. This process eliminates visible patterns and produces a randomized output, providing significantly stronger confidentiality by preventing structural data leakage. Therefore, CFB should be used instead of ECB because ECB leaks structural patterns and does not provide semantic security.

<details>
<summary><b>How the <code>dd</code> header-replacement command works</b></summary>
<br>

The command `(dd if=w count=y; dd if=x skip=y) > z` was used to replace the header. Both commands were split with a semicolon and start with dd, which simply stands for converting and copying a file that the user has declared. The first portion of the command states that the system should extract y blocks from the file w, essentially copying a certain number of lines from the original file w. Then, the second portion of the command makes the system copy everything from the file x, only starting after the first y blocks are declared. The skip command was used to skip a certain number of lines that the user wants to copy to limit how much the system is actually going to hold on to. The outside parentheses portion of the command tries to combine both the outputs from the first and second parts, and put it into the file z. This entire command was used in order to preserve the file header while also replacing the data portion, which came from the encrypted file.
</details>

<details>
<summary><b>📊 Presentation: Comparison of ECB and CFB Modes in Image Encryption</b></summary>
<br>

![Slide 1](images/06-slide-overview.png)
![Slide 2](images/07-slide-ecb.png)
![Slide 3](images/08-slide-cfb.png)
![Slide 4](images/09-slide-findings.png)
</details>

---

## 3. Password Protected File

Following the comparative analysis of encryption modes, this section focuses on real-world recovery scenarios involving an encrypted administrative file left by a previous administrator. To retrieve the contents of catalina.txt.secret, leveraging the known parameters of the Blowfish algorithm in Output Feedback (OFB) mode. By developing a bash script that iterates through a provided dictionary wordlist, OpenSSL can be used to systematically attempt decryption. The script's success hinges on identifying the specific dictionary word used as key, thereby restoring access to the critical data for Hands Hardy Hardware.

```bash
nano crackCatalina.sh
chmod 700 crackCatalina.sh     # Allowed just the user to run the bash script
./crackCatalina.sh
```

| Code for the script to find the passwords | Contents of decrypted file |
|:---:|:---:|
| ![script](images/10-crack-script.png) | ![decrypted](images/11-decrypted-file.png) |

---

## 4. Encrypted Webpages

The focus shifts to securing internal network communications for the intranet site www.handshardyhardware.com. To transition the web service from unencrypted HTTP to secure HTTPS, a structured Public Key Infrastructure process is implemented. This involves establishing a local Root Certificate Authority (CA), generating a 4096-bit RSA key pair, and fulfilling a Certificate Signing Request (CSR) to produce a self-signed X.509 certificate. By configuring Apache2 virtual hosts to utilize port 443 and the newly generated credentials, the site is successfully served over an encrypted connection, fulfilling the security requirements for Hands Hardy Hardware's internal operations.

**Key commands**

```bash
# Root Certificate Authority
openssl genrsa -out MyRootCA.key 4096
openssl req -x509 -new -nodes -key MyRootCA.key -sha256 -days 1024 -out MyRootCA.pem

# Server key, CSR, and CA-signed certificate
openssl genrsa -out handshardy.key 2048
openssl req -new -key handshardy.key -out handshardy.csr
openssl x509 -req -in handshardy.csr -CA MyRootCA.pem -CAkey MyRootCA.key -CAcreateserial -out handshardy.crt -days 500 -sha256

# Apache2: <VirtualHost *:443>, SSLEngine on, SSLCertificateFile, SSLCertificateKeyFile
sudo nano /etc/apache2/sites-available/handshardyhardware.conf
sudo a2enmod ssl
sudo systemctl restart apache2

# Verify the certificate
openssl x509 -in handshardy.crt -text -noout
```

| Created Root Certificate Authority | The official signed the user's request |
|:---:|:---:|
| ![root ca](images/12-root-ca.png) | ![signed](images/13-signed-cert.png) |

| Changed settings of the config file so the website can use HTTPS | Front page of the company's website |
|:---:|:---:|
| ![apache](images/14-apache-ssl-config.png) | ![site](images/16-https-site.png) |

<details>
<summary><b>More screenshots: browser warning & certificate details</b></summary>
<br>

**Accepted security risks in order to enter the website**
![warning](images/15-browser-warning.png)

**Verified all content is correct on the Certificate Signing Request and the Root CA**
![cert](images/17-cert-details.png)
</details>

### Analysis

Creation of a Root CA occurred at the moment a self-signed certificate was generated using the `openssl genrsa` command to create a private key (MyRootCA.key). The x509 flag was also used to create the Root Certificate. Use of this flag establishes certificate authority status rather than regular user status.

Generation of the Certificate Signing Request (CSR) occurred by running the `openssl req -new` command. This command used the private key (handshardy.key) and combined it with additional identifying information such as the website URL, organization name, and location. The process produced the file handshardy.csr, which contains the public key associated with the identity, but never the private key. This step allows identity verification and enables submission of a request for an official certificate.

Signing of the CSR occurred through execution of the `openssl x509 -req` command, which combined the certificate request with the Root CA authority. This process created the file handshardy.crt, which allows computers to trust the Root CA and verify that the certificate is authentic.

A browser warning appears when accessing the website because the Root CA is not pre-installed in the browser's list of trusted authorities. Browsers cannot verify a certificate unless the certificate originates from a known and audited public Certificate Authority. Resolution requires importing the Root CA into the browser's trusted certificate store. After the import, the browser displays a lock symbol next to the URL, indicating that the connection is trusted.

A self-signed Certificate Authority differs from a public Certificate Authority in the level of trust and distribution. A self-signed CA requires manual installation and approval by users or system administrators, while a public CA is automatically trusted by major browsers and operating systems. Both approaches provide the same level of encryption; however, the trust model differs. Self-signed certificates are typically used for laboratories, development environments, or internal systems, whereas public Certificate Authorities are required for services on the open internet.

---

## 5. Cracking Passwords

This section outlines the steps for auditing internal password strength through a simulated cracking attack. To evaluate the resilience of system credentials, John the Ripper is utilized to target a shadowed password file containing both simple dictionary-based and complex multi-word passwords. This process involves "unshadowing" the system files to prepare the hashes for analysis and executing a long-term audit (intended to run for at least a week) to determine which password configurations are most vulnerable.

**Key commands**

```bash
# Created 9 test users (malory, trent, alice, bob, carol, eve, walter, victor, hands), e.g.:
sudo useradd malory
echo "malory:y3st3rd4y!" | sudo chpasswd

sudo apt install john
sudo cp /etc/passwd ~/passwd.copy
sudo cp /etc/shadow ~/shadow.copy
sudo unshadow passwd.copy shadow.copy > unshadowed.txt   # Combined passwd and shadow files
john --format=crypt unshadowed.txt                       # John uses the system's crypt function
john --show unshadowed.txt                               # Retrieve the cracked passwords from the file
```

| Ran John the Ripper for 7 days | Displayed how many passwords were cracked |
|:---:|:---:|
| ![john](images/19-john-run.png) | ![show](images/20-john-show.png) |

| User | Password | Password Cracked? | Time |
|------|----------|:-----------------:|:----:|
| malory | y3st3rd4y! | No | >7 days |
| trent | t0morr0w! | No | >7 days |
| alice | redapple! | No | >7 days |
| bob | orangeorange! | No | >7 days |
| carol | greengrapes! | No | >7 days |
| eve | c0ldw4ter | No | >7 days |
| walter | w4rmw4t3r | No | >7 days |
| victor | sunnyd4y! | No | >7 days |
| hands | d3st1ny! | No | >7 days |

<sub>Table 1: Password Cracking Results using John the Ripper</sub>

### Analysis

The team executed John the Ripper to crack the unshadowed file, which was created by combining the passwd and shadow files. By utilizing the `--format=crypt` flag, the process was forced to use the traditional hashing algorithm built into the system. As the work was performed within the Virtual Machine, John was specifically chosen to leverage the performance of the CPU. The use of the crypt format bypassed the auto-detect phase–where the software typically attempts to identify several different hash types–thereby preventing a reduction in guesses per second and saving critical CPU cycles.

When the command `john --show` was executed, the results indicated that the software did not manage to crack any of the passwords. A primary reason for this outcome could be that the tool was not allotted sufficient time; while the audit ran for a full week, the search space may have been too large for the VM's CPU to process.

**John the Ripper vs. Hashcat:** The main difference between John the Ripper and Hashcat is that John is a CPU-based cracker that automatically detects hash types and utilizes a single-crack mode to guess passwords based on account metadata. Conversely, Hashcat is a GPU-based cracker designed for large-scale parallel processes, capable of handling millions of guesses per second. Regarding the resources available Hands Hardy Hardware (HaHaHa), John is the recommended tool. This is due to the VM lacking direct access to a GPU, making John the optimal choice for CPU performance. Furthermore, since the lab required a week-long execution, John offered lower power consumption and greater stability compared to the hardware-intensive nature of Hashcat.

---

## 6. Salted Passwords

Moving the initial audit, this section shifts to the underlying cryptographic mechanisms that protect stored credentials, specifically the use of salts. To observe these implications firsthand, an experiment was conducted by synchronizing all system passwords to match the cyberstudent's plain text string. By analyzing the resulting variations in the /etc/shadow file, the role of unique salts in preventing identical passwords from producing identical hashes becomes evident.

```bash
awk -F: '$3 >= 1000 {print $1}' /etc/passwd   # Identify users with UID >= 1000
sudo passwd alice                              # Repeated for every user, same password
sudo cat /etc/shadow
```

| Filtered /etc/passwd using awk to identify users with UID >= 1000 | Displayed the content of /etc/shadow |
|:---:|:---:|
| ![awk](images/21-awk-users.png) | ![shadow](images/22-shadow-salts.png) |

Every account was given the same plaintext password, **"Little Red Riding Hood"**, and every account still ended up with a different salt and a different hash:

| Username | Salt | Hash algorithm |
|----------|------|----------------|
| nobody | `uZWYyjS3Y0EDMEiuJsV9k` | yescrypt (`$y$`) |
| alice | `1mDlWgi4oC7mL1QKIZYFD` | yescrypt (`$y$`) |
| bob | `sa123SmNM1BLDrUmwGNe78` | yescrypt (`$y$`) |
| carol | `fTdLBifI1.gW/925RxufK/` | yescrypt (`$y$`) |
| eve | `L5Dwv/19VIryUArRTjAL0/` | yescrypt (`$y$`) |
| malory | `E.8pX1twSFkPSSxPbU2KB0` | yescrypt (`$y$`) |
| trent | `Nsh6uT4GFnwQmG9/G2sYV0` | yescrypt (`$y$`) |
| walter | `PlwAnMcCxwx1JNS0F0e7D/` | yescrypt (`$y$`) |
| victor | `L9vbp7WMmA.u/CVvkI5dX0` | yescrypt (`$y$`) |
| hands | `oVo1IaZ5odvWgT/LSu5Bz/` | yescrypt (`$y$`) |
| cyberstudent | `SWlCpGX1EN1N.0z3Lx2uh` | yescrypt (`$y$`) |

<sub>Table 2: Password Salting Comparison (resulting hashes shown in the screenshot above)</sub>

### Analysis

Password salts are randomly generated values that are added to a password before it is hashed. The purpose of a salt is to ensure that identical passwords do not produce identical hash values, which strengthens password security. In Linux systems, the salt value is stored as part of the hashed password entry within the /etc/shadow file.

When a user creates or updates a password, the system generates a unique random salt and combines it with the plaintext password. This combined value is then processed using a secure hashing algorithm, Yescrypt, to produce the stored hash. Because each password is paired with a different salt, even users who select the same password will have completely different hash values stored in the system. This approach helps protect against attacks such as rainbow table lookups and makes large-scale password cracking significantly more difficult. Attackers cannot rely on a single precomputed database of hashes to crack many passwords at once. As a result, an attacker must generate hashes separately for every individual account, which greatly increases the time and computational resources for large-scale attacks.

However, salting alone does not prevent brute-force or dictionary attacks. An attacker can still attempt password guesses and compute hashes dynamically to check for matches. If a password is weak, short, or commonly used, it may still be discovered despite the presence of salt. For this reason, salts are most effective when combined with strong hashing algorithms and complex, unpredictable passwords to provide stronger protection against password-cracking attempts.

---

## 7. File Integrity Checking

Expanding on system-level security, the final task addresses the growing threat of supply chain attacks by implementing file integrity verification. Because attackers often compromise trusted sources to distribute malicious code, it is critical to verify that the files remain unaltered during transit. This section outlines the steps taken with the use of the Blake2b512 hashing algorithm via OpenSSL to compare server-side hashes against locally computed values for three specific files. By analyzing these cryptographic fingerprints, any unauthorized modifications can be detected, allowing for a technical evaluation of why hash mismatches occur and the formulation of safe user-response protocols for compromised downloads.

```bash
unzip crypto_hashes.zip
cat hashes.txt                                # Expected hash values
cd crypto_hashes
openssl dgst -blake2b512 image.gif
openssl dgst -blake2b512 message.txt
openssl dgst -blake2b512 song.mp3
```

**Viewed expected hash values in hashes.txt**
![expected](images/23-expected-hashes.png)

**Computed Blake2b512 hashes for image.gif, message.txt, and song.mp3**
![image.gif](images/24-hash-image.png)
![message.txt](images/25-hash-message.png)
![song.mp3](images/26-hash-song.png)

| File | Expected hash vs. Computed hash | Match? |
|------|:-------------------------------:|:------:|
| image.gif | `c7456c3c875da3e0…` = `c7456c3c875da3e0…` | ✅ Yes |
| message.txt | `3f4eba60dc82a455…` = `3f4eba60dc82a455…` | ✅ Yes |
| song.mp3 | `a70d17445965749c…` = `a70d17445965749c…` | ✅ Yes |

<sub>Table 3: File Integrity Verification</sub>

### Analysis

The computed hash values were compared with the expected values listed in the provided hashes.txt file. Because the computed hashes matched the expected values for all three files, this confirms that the files were not modified during the download or transfer process. Even a small change to a file would produce a completely different hash value.

If the hashes had not matched, it would indicate that the file may have been corrupted, altered, or replaced with malicious content. For this reason, it's recommended to verify cryptographic hashes as it's an important step for confirming the integrity and authenticity of downloaded software and protecting against potential supply chain attacks.

---

## 💡 Skills Demonstrated

- Compiling and configuring **OpenSSL** from source and managing shared libraries / `PATH`
- Comparing block cipher modes (**ECB vs. CFB**) and explaining pattern leakage
- Writing a **Bash** dictionary attack to recover a Blowfish-OFB encrypted file
- Building a **PKI**: Root CA, CSR, CA-signed X.509 certificate, and **Apache2 HTTPS** on port 443
- Running a week-long **John the Ripper** password audit and comparing it with **Hashcat**
- Explaining **password salting** with yescrypt hashes in `/etc/shadow`
- Verifying **file integrity** with **BLAKE2b-512** to guard against supply chain attacks

<details>
<summary><b>📚 References</b></summary>
<br>

- Bino, D. (2025). *John the Ripper vs. Hashcat: Choosing the Best Password Cracking Tool.* https://redsecuretech.co.uk/blog/post/john-the-ripper-vs-hashcat-choosing-the-best-password-cracking-tool/417
- Canonical. (2019). *Ubuntu Manpage: unshadow - combines passwd and shadow files.* https://manpages.ubuntu.com/manpages/noble/man8/unshadow.8.html
- *Certificate Creation with OpenSSL | Server | MariaDB Documentation.* (2026). https://mariadb.com/docs/server/security/encryption/data-in-transit-encryption/certificate-creation-with-openssl
- GeeksforGeeks. (2018). *Block Cipher modes of Operation.* https://www.geeksforgeeks.org/ethical-hacking/block-cipher-modes-of-operation/
- GeeksforGeeks. (2020). *Practical Uses of OpenSSL command in Linux.* https://www.geeksforgeeks.org/linux-unix/practical-uses-of-openssl-command-in-linux/
- Hiks Gerganov. (2022). *Baeldung on Linux.* https://www.baeldung.com/linux/shadow-passwords
- jambit. (2026). *dd(1) - Linux manual page.* https://man7.org/linux/man-pages/man1/dd.1.html
- *John the Ripper - command line options.* (2016). https://www.openwall.com/john/doc/OPTIONS.shtml
- *John the Ripper - frequently asked questions (FAQ).* (2019). https://www.openwall.com/john/doc/FAQ.shtml
- May, W. (2015). *FIPS PUB 180-4 Secure Hash Standard (SHS).* https://doi.org/10.6028/NIST.FIPS.180-4
- *openssl-dgst - OpenSSL Documentation.* (2024). https://docs.openssl.org/3.2/man1/openssl-dgst/#options
- *openssl-enc - OpenSSL Documentation.* (2024). https://docs.openssl.org/3.3/man1/openssl-enc/
- *openssl-x509 - OpenSSL Documentation.* (2025). https://docs.openssl.org/master/man1/openssl-x509/#micro-ca-options
- Pautov, A. (2024). *Mastering John the Ripper: A Complete Guide to Password Cracking.* Medium.
- Pee2pee. (2021). *Brute forcing password on an OpenSSL encoded file.* Stack Overflow. https://stackoverflow.com/questions/66154059/brute-forcing-password-on-an-openssl-encoded-file
- r00t. (2025). *How To Install OpenSSL on Ubuntu 20.04 LTS.* https://idroot.us/install-openssl-ubuntu-20-04/
- Sata, M. (2025). *What is Salting and How It Protects Against Attacks?* https://www.authx.com/blog/what-is-salting/
- Sparshika, S. (2025). *Behind the Error: What Happens When Root Certificate Authorities Are Missing?* Medium.
- Yitzhak, T. (2024). *Understanding Digital Certificates: Self-Signed vs. CA-Signed Certificates.* Medium.
</details>
