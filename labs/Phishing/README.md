# Lab 02: Phishing — Spear Phishing Campaign, Threat Analysis & Email Authentication

![Phishing](https://img.shields.io/badge/Focus-Social%20Engineering-red)
![Apache](https://img.shields.io/badge/Apache2-HTTPS%20%2F%20TLS-D22128?logo=apache&logoColor=white)
![OpenSSL](https://img.shields.io/badge/OpenSSL-Self--Signed%20Certs-721412?logo=openssl&logoColor=white)
![DMARC](https://img.shields.io/badge/Email%20Auth-DMARC%20%2F%20DKIM%20%2F%20SPF-0A66C2)
![Ubuntu](https://img.shields.io/badge/Ubuntu-Linux-E95420?logo=ubuntu&logoColor=white)
![Status](https://img.shields.io/badge/Status-Completed-success)

## 🎯 Objective

An authorized spear phishing simulation against a fictional client company in an isolated lab. The team built a credential-harvesting site mirroring the company's employee login portal and drafted an email to direct employees to it. They then analyzed three real-world phishing campaigns from government threat intelligence into an employee awareness presentation, and evaluated the email-authentication posture (DMARC/DKIM/SPF) of four public domains.

## 🧰 Tools Used

| Tool | Purpose |
|------|---------|
| **Apache2** | Hosted the simulated portal; SSL module + virtual host for HTTPS on port 443 |
| **OpenSSL** | Generated a self-signed TLS certificate and private key |
| **Firefox** | Viewed the target portal and the served simulation page |
| **dmarcian DMARC Inspector** | Looked up live DMARC records for four public domains |
| **Linux CLI** | `systemctl`, `mkdir`, `nano`, `chmod`, `a2enmod`, `a2ensite` |

## 📑 Contents
1. [Created a Phishing Campaign](#1-created-a-phishing-campaign)
2. [Non-Standard Phishing Attacks](#2-non-standard-phishing-attacks)
3. [Protections Against Phishing](#3-protections-against-phishing)

---

## 1. Created a Phishing Campaign

Created a spear phishing campaign targeting employees of the company to assess susceptibility to credential harvesting. A fraudulent website was built to mirror the legitimate employee login portal, and an email was drafted to direct employees to it. Security teams run campaigns like this to identify vulnerable users before real attackers do, improving training and insider-threat posture.

### Phishing Email Draft (defanged)

> Identifying details have been redacted and the links defanged so the draft cannot be reused.

```
From:    it-security@company-alert[.]com          (lookalike domain)
To:      Employee
Subject: URGENT: Mandatory Credential Verification – Employee Portal Access Expiring Today

Dear [Company] Employee,

  Our IT Security team has detected suspicious login activity associated with
  employee accounts on the internal portal. As a precautionary measure, all
  employee accounts have been temporarily locked pending identity verification.
  To restore your access and avoid permanent suspension of your account, you
  must verify your credentials through the secure employee verification portal
  before the end of business today. Accounts not verified within 24 hours will
  be escalated to HR for review.

  Please log in and verify your account here:
  hxxp://44.65.10.75/[company-portal]/index.html

Regards,
IT Security Team
[Company]
```

**Why the email is effective.** It combines four defining spear phishing techniques. A **lookalike domain** mimics the company domain as a plausible IT-security subdomain, and **authority** comes from posing as the trusted internal IT security team. **Urgency and fear** — threatening permanent suspension and HR escalation within 24 hours — push the target to act without deliberation. And **security-term trust**, calling the link a "secure employee verification portal," exploits the tendency to equate security terminology with legitimacy. Together these would push even a security-aware employee to click before verifying through external channels.

### Building and serving the site

```bash
# Start and verify the web server
sudo systemctl start apache2
sudo systemctl status apache2

# Create the site directory in the Apache web root, then mirror the portal
cd /var/www/html
sudo mkdir company-portal
# In Firefox: opened the legitimate portal, viewed source (Ctrl+U), selected all (Ctrl+A), copied (Ctrl+C)
sudo nano /var/www/html/company-portal/index.html     # pasted the copied source and saved
# Saved the portal logo image and placed it in the same directory

# Permissions so Apache can serve the files
sudo chmod 755 /var/www/html/company-portal
sudo chmod 644 /var/www/html/company-portal/index.html
sudo systemctl restart apache2
```

> 🖼️ *Started the Apache web server · Verified the Apache web server is running*

After starting Apache, the team copied the legitimate portal's full HTML source in Firefox (Ctrl+U → Ctrl+A → Ctrl+C) and pasted it into a new `index.html` in the site directory, adding the saved company logo. Permissions were set with `chmod 755` on the directory and `chmod 644` on the files so Apache could serve them. After restarting Apache, the simulated site matched the legitimate login portal's appearance, making it a convincing credential-harvesting page.

### Serving the site over HTTPS

```bash
# Enable the SSL module and generate a self-signed certificate + key
sudo a2enmod ssl
sudo openssl req -x509 -nodes -days 365 -newkey rsa:2048 \
     -keyout /etc/ssl/private/phishing.key -out /etc/ssl/certs/phishing.crt

# Create an SSL virtual host (<VirtualHost *:443>, SSLEngine on, cert + key paths), enable it, reload
sudo nano /etc/apache2/sites-available/company-portal-ssl.conf
sudo a2ensite company-portal-ssl.conf
systemctl reload apache2
```

> 🖼️ *Created a self-signed certificate and private key · SSL virtual host for the HTTPS connection*

> 🖼️ *Browser security warning (self-signed cert) · Simulation page served over HTTPS*

The team enabled the Apache SSL module and generated a self-signed TLS certificate and key with OpenSSL, using the VM's IP as the Common Name. An SSL virtual host was created, enabled, and Apache reloaded. The site then loaded over HTTPS, with the browser showing the padlock icon and `https://` in the address bar.

> 💡 **Key security-awareness point.** Users are commonly trained to look for the padlock icon as a sign of a trustworthy site, but a self-signed certificate produces that same visual indicator on a completely fraudulent page, making HTTPS alone an unreliable indicator of legitimacy.

---

## 2. Non-Standard Phishing Attacks

Examined three documented phishing campaigns from recent FBI and government threat intelligence that subvert even careful users, and built an awareness presentation from them for non-technical employees (accounting, sales, reception) who remain high-value social-engineering targets. All three were chosen for their documented real-world impact.

### First Analysis — FBI Account Takeover via Financial Institution Impersonation

Documented in a November 2025 FBI Public Service Announcement. Attackers impersonated trusted institutions (banks and law enforcement) that people respond to without question, and used a two-person structure — a fake bank rep handing the victim to a fake law-enforcement officer — so no single contact felt suspicious. SEO-positioned fraudulent search ads put their sites at the top of results, bypassing the email-click step entirely. The campaign produced 5,100+ complaints and losses exceeding $262 million since January 2025.

**Mitigate / recognize:** bookmark the bank's site instead of searching, and hang up on any unsolicited "bank" or "law enforcement" call, calling back on a number from the official website. Any unsolicited request for MFA codes, OTPs, or credentials is an automatic red flag — legitimate institutions never ask over the phone.

### Second Analysis — CISA Impersonation Scam

Reported by TechRadar after a June 2024 CISA warning. Attackers used the real names and titles of actual CISA employees, making the impersonation hard to detect, and leaned on authority since victims rarely question a cybersecurity agency. They demanded secrecy so victims couldn't seek a second opinion. They also used physical couriers to collect gold and precious metals instead of wire transfers, making recovery nearly impossible since physical assets are far harder to trace.

**Mitigate / recognize:** no government agency will ever ask you to wire money, buy gold, or keep a conversation secret. Demands for urgency, physical assets, or secrecy are immediate fraud indicators — hang up and verify using a number from the agency's official website.

### Third Analysis — Government Official Impersonation for Permit Scams

Documented in a March 2026 FBI Public Service Announcement. It leveraged public permit records to target people with active land-use applications, so emails carried the victim's real property address, actual case numbers, and correct official names. Professional formatting, government imagery, and timing during active processing added believability, while subtle fake domains like `@usa.com` (instead of `.gov`) went unnoticed by non-technical recipients. Payment was demanded via wire, P2P apps, or cryptocurrency — all irreversible once sent.

**Mitigate / recognize:** verify every payment request by calling the government office directly using a number from the official city or county website, never the email. An emailed invoice demanding wire, P2P, or crypto — especially with no phone contact — is a red flag; confirm the domain ends in `.gov` first.

---

## 3. Protections Against Phishing

Summarized the three email-authentication frameworks that protect a domain against phishing (DMARC, DKIM, SPF) and inspected the DMARC policies of four domains with the dmarcian Inspector. Their presence or absence directly determines how exploitable a domain is as a phishing vector.

| Framework | Acronym | How it protects |
|-----------|---------|-----------------|
| **DMARC** | Domain-based Message Authentication, Reporting & Conformance | Lets domain owners instruct receiving mail servers to quarantine or reject fraudulent email, blocking phishing and spoofing attacks |
| **DKIM** | DomainKeys Identified Mail | Adds a cryptographic, domain-level digital signature to messages, protecting email integrity and preventing impersonation of a legitimate domain |
| **SPF** | Sender Policy Framework | Lets domain owners define which mail servers are authorized to send email on their behalf, preventing email spoofing |

<sub>Table 1: Protection Against Phishing</sub>

### DMARC Investigation Results

| Domain Tested | Policy | What the policy does |
|---------------|--------|----------------------|
| **purdue.edu** | `p=quarantine` | Failed-authentication email is treated as suspicious and delivered to spam, then reported to the domain owner for review |
| **in.gov** | `p=none` | No action taken on the receiver's side; used only for monitoring and data collection, so all messages are delivered regardless of authentication result |
| **army.mil** | `p=reject` | The strictest policy — receivers refuse to accept email that fails the DMARC check |
| **yahoo.com** | `p=reject; pct=100` | Rejects email that fails the DMARC check; non-compliant email is not delivered |

<sub>Table 2: DMARC Investigation Results</sub>

### Analysis — attacker vs. defender perspective

**From an attacker's standpoint,** a domain with no DMARC policy is a significant opportunity. Without enforcement, an attacker can craft email that appears to come from the legitimate domain and deliver it to employees, partners, or customers with high success — spoofed messages pass standard filters and reach the inbox, borrowing the organization's trust. Public tools like the dmarcian Inspector make these soft targets easy to find before an attack is even launched.

**From the defender's perspective,** this is a critical but remediable gap, fixed in stages: start with `p=none` for passive monitoring that reports every source sending as the domain without affecting delivery; use that to authenticate legitimate senders via SPF and DKIM; then escalate to `p=quarantine` (route suspicious mail to spam) and finally `p=reject` (block unauthenticated email before it reaches anyone). A fully enforced `p=reject` substantially reduces exploitability, as shown by army.mil and yahoo.com.

---

## 💡 Skills Demonstrated

- Planning and documenting an **authorized spear phishing simulation** end to end
- Deconstructing a spear phishing lure by **social-engineering technique** (lookalike domain, authority, urgency, security-terminology trust)
- Standing up and securing a site with **Apache2**, the **SSL module**, a **self-signed OpenSSL certificate**, and an SSL **virtual host**
- Explaining why **HTTPS / the padlock is not proof of legitimacy**
- Analyzing **real-world threat intelligence** (FBI & CISA advisories) and translating it into non-technical employee awareness training
- Reading and interpreting **DMARC / DKIM / SPF** records and reasoning about them from both attacker and defender perspectives

<details>
<summary><b>📚 References</b></summary>
<br>

- Apache Software Foundation. (2024). *SSL/TLS Strong Encryption: How-To.* https://httpd.apache.org/docs/2.4/ssl/ssl_howto.html
- Dmarcian. (2025). *DMARC Inspector.* https://dmarcian.com/dmarc-inspector/
- Dmarcian. (2024). *DMARC Policy Modes: Quarantine vs Reject.* https://dmarcian.com/policy-modes-quarantine-vs-reject/
- Fadilpašić, S. (2024). *US government agency warns scammers are spoofing it.* TechRadar.
- Federal Bureau of Investigation. (2025). *Account takeover fraud via impersonation of financial institution support.* https://www.fbi.gov/
- Fortinet. (n.d.). *What Is DMARC? How Does DMARC Work?*
- Kosinski, M. (2025). *Spear phishing.* IBM.
- Proofpoint. (2026). *What Is DKIM?* and *What Is SPF?*
</details>
