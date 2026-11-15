# Cryptolab — Applied Cryptography with OpenSSL

![OpenSSL](https://img.shields.io/badge/OpenSSL-1.1.1w-721412?logo=openssl&logoColor=white)
![Apache](https://img.shields.io/badge/Apache2-HTTPS%20%2F%20TLS-D22128?logo=apache&logoColor=white)
![John the Ripper](https://img.shields.io/badge/John%20the%20Ripper-Password%20Audit-black)
![Bash](https://img.shields.io/badge/Bash-Scripting-4EAA25?logo=gnubash&logoColor=white)
![Ubuntu](https://img.shields.io/badge/Ubuntu-Linux-E95420?logo=ubuntu&logoColor=white)
![Status](https://img.shields.io/badge/Status-Completed-success)

## 🎯 Objective

In this lab, the team was tasked with assisting in the administration of a start-up tech firm. The work included updating the system's cryptographic libraries and comparing symmetric encryption modes, such as ECB and CFB, to demonstrate data pattern leakage. A secure webpage was also established by generating a self-signed Root CA and configuring an Apache2 Virtual Host to serve content over HTTPS on port 443. The lab concluded with a password audit using John the Ripper and verification of file integrity through the Blake2b512 algorithm.

## 🧰 Tools Used

| Tool | Purpose |
|------|---------|
| **OpenSSL 1.1.1w** | Compiled from source; used for symmetric encryption (Camellia-256, Blowfish), RSA keys, X.509 certificates, and hashing |
| **Apache2** | Virtual Host configured to serve the site over HTTPS on port 443 |
| **John the Ripper** | Password audit against unshadowed `/etc/passwd` + `/etc/shadow` |
| **Bash** | Dictionary brute-force script to decrypt a password-protected file |
| **GIMP / `dd`** | Created the BMP logo and rebuilt encrypted images with the original header |
| **Nutanix** | Recovery point before making system changes |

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

Created a recovery point, then manually installed and configured OpenSSL 1.1.1w from source to provide the specific cryptographic capabilities required for upcoming tasks.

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

> 🖼️ *Ran the config script, allowing source code to compile · Verified that OpenSSL has been installed correctly*

---

## 2. Modes of Operation (ECB vs. CFB)

To address the security concern around using Camellia-256 in Electronic Code Book (ECB) mode, a custom BMP company logo was encrypted in both ECB and Cipher Feedback (CFB) modes to visually demonstrate the structural vulnerabilities of ECB versus the diffusion provided by CFB.

**Key commands**

```bash
# Encrypt the logo with Camellia-256 in ECB and CFB modes
/usr/local/ssl/bin/openssl enc -camellia-256 -ecb -nosalt -e -in logo.bmp -out logo_ecb.bin -k password123
/usr/local/ssl/bin/openssl enc -camellia-256 -cfb -nosalt -e -in logo.bmp -out logo_cfb.bin -k password123

# Combine the original BMP header with the encrypted data
(dd if=logo.bmp count=138 bs=1; dd if=logo_ecb.bin skip=138 bs=1) > ecb_final.bmp
(dd if=logo.bmp count=138 bs=1; dd if=logo_cfb.bin skip=138 bs=1) > cfb_final.bmp
```

> 🖼️ *Created logo on gimp · Verified ECB encryption performed on the logo · Verified Cipher Feedback encryption performed on the logo*

### Analysis

ECB mode is insecure because it encrypts identical plaintext blocks into identical ciphertext blocks, so the original structure and repeating patterns of an image remain visible even after encryption. CFB mode uses a chaining mechanism where each ciphertext block depends on the previous one, eliminating visible patterns and producing a randomized output. Therefore, CFB should be used instead of ECB because ECB leaks structural patterns and does not provide semantic security.

<details>
<summary><b>How the <code>dd</code> header-replacement command works</b></summary>
<br>

The command `(dd if=w count=y; dd if=x skip=y) > z` was used to replace the header. Both commands were split with a semicolon and start with dd, which simply stands for converting and copying a file that the user has declared. The first portion of the command states that the system should extract y blocks from the file w, essentially copying a certain number of lines from the original file w. Then, the second portion of the command makes the system copy everything from the file x, only starting after the first y blocks are declared. The skip command was used to skip a certain number of lines that the user wants to copy to limit how much the system is actually going to hold on to. The outside parentheses portion of the command tries to combine both the outputs from the first and second parts, and put it into the file z. This entire command was used in order to preserve the file header while also replacing the data portion, which came from the encrypted file.
</details>

---

## 3. Password Protected File

Recovered the contents of catalina.txt.secret, left encrypted by a previous administrator using Blowfish in Output Feedback (OFB) mode, with a bash script that iterates through a dictionary wordlist and uses OpenSSL to attempt decryption until the correct key is identified.

```bash
nano crackCatalina.sh
chmod 700 crackCatalina.sh     # Allowed just the user to run the bash script
./crackCatalina.sh
```

> 🖼️ *Code for the script to find the passwords · Contents of decrypted file*

---

## 4. Encrypted Webpages

To move the company's intranet site from HTTP to HTTPS, a Public Key Infrastructure process was implemented: a local Root Certificate Authority (CA), a 4096-bit RSA key pair, and a Certificate Signing Request (CSR) producing a self-signed X.509 certificate. Apache2 virtual hosts were then configured on port 443 to serve the site over an encrypted connection.

**Key commands**

```bash
# Root Certificate Authority
openssl genrsa -out MyRootCA.key 4096
openssl req -x509 -new -nodes -key MyRootCA.key -sha256 -days 1024 -out MyRootCA.pem

# Server key, CSR, and CA-signed certificate
openssl genrsa -out server.key 2048
openssl req -new -key server.key -out server.csr
openssl x509 -req -in server.csr -CA MyRootCA.pem -CAkey MyRootCA.key -CAcreateserial -out server.crt -days 500 -sha256

# Apache2: <VirtualHost *:443>, SSLEngine on, SSLCertificateFile, SSLCertificateKeyFile
sudo nano /etc/apache2/sites-available/company-site.conf
sudo a2enmod ssl
sudo systemctl restart apache2

# Verify the certificate
openssl x509 -in server.crt -text -noout
```

> 🖼️ *Created Root Certificate Authority · The official signed the user's request*

> 🖼️ *Changed settings of the config file so the website can use HTTPS · Front page of the company's website served over HTTPS*

### Analysis

The Root CA was created when a self-signed certificate was generated with `openssl genrsa` to make the private key (MyRootCA.key), the x509 flag establishing certificate-authority status. The CSR was generated with `openssl req -new`, combining the private key (server.key) with identifying information to produce server.csr, which contains the public key but never the private key. Signing the CSR with `openssl x509 -req` combined it with the Root CA authority to create server.crt, letting computers trust the Root CA and verify the certificate is authentic.

A browser warning appears because the Root CA is not pre-installed in the browser's trusted authorities; importing it into the trusted store resolves this and displays the lock symbol. A self-signed CA requires manual installation and approval, whereas a public CA is trusted automatically by major browsers and operating systems — both provide the same encryption, but self-signed certs suit labs and internal systems while public CAs are required on the open internet.

---

## 5. Cracking Passwords

Audited internal password strength by running John the Ripper against an unshadowed password file of both simple dictionary-based and complex multi-word passwords — a long-term audit (intended to run at least a week) to determine which configurations are most vulnerable.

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

> 🖼️ *Ran John the Ripper for 7 days · Displayed how many passwords were cracked*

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

The `--format=crypt` flag forced the system's traditional hashing algorithm and bypassed the auto-detect phase, saving CPU cycles; running inside a VM, John was chosen to leverage the CPU. `john --show` indicated none of the passwords were cracked — most likely because the search space was too large for the VM's CPU within the week it ran.

**John the Ripper vs. Hashcat:** John is a CPU-based cracker that auto-detects hash types and uses a single-crack mode based on account metadata, while Hashcat is GPU-based for large-scale parallel cracking. With no GPU on the VM, John is the recommended tool here — better CPU performance, lower power consumption, and greater stability over a week-long run than the hardware-intensive Hashcat.

---

## 6. Salted Passwords

To show how unique salts prevent identical passwords from producing identical hashes, every system account was set to the same plaintext password and the resulting /etc/shadow entries were compared.

```bash
awk -F: '$3 >= 1000 {print $1}' /etc/passwd   # Identify users with UID >= 1000
sudo passwd alice                              # Repeated for every user, same password
sudo cat /etc/shadow
```

> 🖼️ *Filtered /etc/passwd using awk to identify users with UID >= 1000 · Displayed the content of /etc/shadow*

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

A salt is a random value added to a password before hashing so that identical passwords do not produce identical hashes; in Linux it is stored as part of the hashed entry in /etc/shadow. On each password change, the system pairs a unique random salt with the plaintext and hashes it with yescrypt, so even identical passwords yield completely different hashes. This defeats rainbow-table lookups and forces attackers to crack each account separately, greatly increasing the time and compute required.

However, salting alone does not prevent brute-force or dictionary attacks — a weak, short, or commonly used password can still be discovered. Salts are most effective combined with strong hashing algorithms and complex, unpredictable passwords.

---

## 7. File Integrity Checking

To defend against supply chain attacks, file integrity was verified by computing BLAKE2b-512 hashes with OpenSSL and comparing them against the expected values for three files, so any unauthorized modification could be detected.

```bash
unzip crypto_hashes.zip
cat hashes.txt                                # Expected hash values
cd crypto_hashes
openssl dgst -blake2b512 image.gif
openssl dgst -blake2b512 message.txt
openssl dgst -blake2b512 song.mp3
```

**Viewed expected hash values in hashes.txt**

**Computed Blake2b512 hashes for image.gif, message.txt, and song.mp3**

| File | Expected hash vs. Computed hash | Match? |
|------|:-------------------------------:|:------:|
| image.gif | `c7456c3c875da3e0…` = `c7456c3c875da3e0…` | ✅ Yes |
| message.txt | `3f4eba60dc82a455…` = `3f4eba60dc82a455…` | ✅ Yes |
| song.mp3 | `a70d17445965749c…` = `a70d17445965749c…` | ✅ Yes |

<sub>Table 3: File Integrity Verification</sub>

### Analysis

All three computed hashes matched the expected values in hashes.txt, confirming the files were not modified during download or transfer — even a small change would produce a completely different hash. A mismatch would indicate corruption, alteration, or malicious replacement, which is why verifying cryptographic hashes is an important step for confirming the integrity and authenticity of downloaded software and protecting against supply chain attacks.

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
