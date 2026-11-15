# Lab 02: Phishing — Spear Phishing Campaign, Threat Analysis & Email Authentication

![Phishing](https://img.shields.io/badge/Focus-Social%20Engineering-red)
![Apache](https://img.shields.io/badge/Apache2-HTTPS%20%2F%20TLS-D22128?logo=apache&logoColor=white)
![OpenSSL](https://img.shields.io/badge/OpenSSL-Self--Signed%20Certs-721412?logo=openssl&logoColor=white)
![DMARC](https://img.shields.io/badge/Email%20Auth-DMARC%20%2F%20DKIM%20%2F%20SPF-0A66C2)
![Ubuntu](https://img.shields.io/badge/Ubuntu-Linux-E95420?logo=ubuntu&logoColor=white)
![Status](https://img.shields.io/badge/Status-Completed-success)

> **Course:** CNIT 27000 (Purdue University) · Authorized security-awareness exercise in an isolated lab VM.
> Company names and branding have been redacted throughout; a generic placeholder is used for the client organization.

---

## 🎯 Objective

This section covers an authorized spear phishing simulation run against a fictional client company inside an isolated lab environment. The team built a credential-harvesting site that mirrored the company's employee login portal, drafted a spear phishing email to direct employees to it, analyzed three real-world phishing campaigns from government threat intelligence to build an employee awareness presentation, and evaluated the email-authentication posture (DMARC/DKIM/SPF) of four public domains.

> ⚠️ **Ethics & scope.** This was performed only against a fictional organization in a closed lab VM for a university course, the way internal security teams run authorized phishing simulations to find vulnerable users before real attackers do. Identifying branding and the lookalike domain have been redacted or defanged so this write-up cannot be reused as a live lure.

## 🧰 Tools Used

| Tool | Purpose |
|------|---------|
| **Apache2** | Hosted the simulated portal; SSL module + virtual host for HTTPS on port 443 |
| **OpenSSL** | Generated a self-signed TLS certificate and private key |
| **Firefox** | Viewed the target portal and the served simulation page |
| **dmarcian DMARC Inspector** | Looked up live DMARC records for four public domains |
| **Linux CLI** | `systemctl`, `mkdir`, `nano`, `chmod`, `a2enmod`, `a2ensite` |

## 🖥️ Environment
Ubuntu Linux VM (`cyberstudent@CNIT270-Spring-2026`), served on the VM's lab IP `44.65.10.75`.

## 📑 Contents
1. [Created a Phishing Campaign](#1-created-a-phishing-campaign)
2. [Non-Standard Phishing Attacks](#2-non-standard-phishing-attacks)
3. [Protections Against Phishing](#3-protections-against-phishing)

---

## 1. Created a Phishing Campaign

In this section, the team created a spear phishing campaign targeting employees of the company in order to assess user susceptibility to credential harvesting attacks. A fraudulent website was constructed to mirror the visual appearance of the legitimate employee login portal, and a phishing email was drafted to direct employees to that site. Spear phishing campaigns of this type are used by security teams to identify vulnerable users before real attackers do, allowing organizations to improve training and reconsider insider threat risk. The methods used to construct and serve the fraudulent site are documented below in repeatable steps, along with the phishing email draft and an analysis of its effectiveness.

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

**Why the email is effective.** The phishing email was designed to be effective against trained users by incorporating several defining characteristics of spear phishing messages. First, the sender domain was crafted closely to mimic the legitimate company domain while appearing plausible as an IT security notification subdomain, which is a lookalike domain technique commonly used in spear phishing to pass initial visual inspection. Second, the email invoked authority by presenting itself as someone from the IT security team, a trusted internal department. Third, it employed urgency and fear by threatening permanent account suspension and HR escalation if the recipient did not act within 24 hours, which is a tactic designed to override careful deliberation and push the target toward immediate action. Fourth, the link was accompanied by language describing it as a "secure employee verification portal", exploiting the tendency of users to associate security terminology with legitimacy. Together, these elements create a message that would compel even a security-aware employee to consider clicking the link before verifying through external unverified channels, which is precisely the behavior a real attacker would seek to exploit.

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

| Started the Apache web server | Verified the Apache web server is running |
|:---:|:---:|
| ![apache start](images/01-apache-start.png) | ![apache status](images/02-apache-status.png) |

To create the simulated phishing website, the team first started and verified the Apache2 web server on the virtual machine and confirmed it was active. A new directory was created inside the Apache web root at `/var/www/html`. The team then navigated to the legitimate employee login portal in Firefox, opened the full HTML source code using Ctrl+U, selected all with Ctrl+A, and copied it with Ctrl+C. A new `index.html` file was created inside the site directory, and the copied source code was pasted in and saved. The company logo was saved from the legitimate site and moved into the directory. Directory and file permissions were configured using `chmod 755` on the directory and `chmod 644` on both files to allow Apache to serve them correctly. After restarting Apache, the simulated site displayed the same visual appearance as the legitimate employee login portal, making it a convincing credential harvesting page.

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

| Created a self-signed certificate and private key | SSL virtual host for the HTTPS connection |
|:---:|:---:|
| ![cert](images/04-selfsigned-cert.png) | ![vhost](images/05-apache-ssl-vhost.png) |

| Browser security warning (self-signed cert) | Simulation page served over HTTPS |
|:---:|:---:|
| ![warning](images/06-cert-warning.png) | ![https page](images/07-cloned-login-https.png) |

To serve the fraudulent website over HTTPS, the team enabled the Apache SSL module and generated a self-signed TLS certificate and private key using OpenSSL, specifying the VM's IP address as the Common Name. An SSL-enabled virtual host configuration file was created, enabled, and Apache was reloaded. The site was then accessible over HTTPS, and the browser displayed the padlock icon and the `https://` protocol in the address bar, confirming the site was being served over an encrypted connection.

> 💡 **Key security-awareness point.** Users are commonly trained to look for the padlock icon as a sign of a trustworthy site, but a self-signed certificate produces that same visual indicator on a completely fraudulent page, making HTTPS alone an unreliable indicator of legitimacy.

---

## 2. Non-Standard Phishing Attacks

In this section, the team examined three documented phishing campaigns drawn from recent government and cybersecurity threat intelligence sources to identify novel and effective strategies that subvert even careful users' defenses. Based on this analysis, an educational presentation was created for employees to raise awareness of both generalized phishing indicators and these more sophisticated attack methods. The audience included non-technical employees, such as those in accounting, sales, receptionists, and other support roles, who may not have a background in cybersecurity but remain high-value targets for social engineering attacks. All three campaigns were selected from recent FBI and government advisories due to their documented real-world impact.

### First Analysis — FBI Account Takeover via Financial Institution Impersonation

The first phishing campaign examined was the FBI Account Takeover via Financial Institution Impersonation, documented in a November 2025 FBI Public Service Announcement. This campaign was effective for several reasons. First, the attackers impersonated trusted institutions, specifically banks and law enforcement, which are organizations that people are conditioned to respond to immediately and without question. Second, the campaign used a two-person scam structure in which a fake bank representative handed the victim off to a fake law enforcement officer, layering authority figures to prevent the victim from becoming suspicious at any single point of contact. Third, the attackers used SEO positioning to purchase fraudulent search engine advertisements so that their phishing sites appeared at the top of results when victims searched for their bank, bypassing the need to get a victim to click a link in an email at all. The campaign resulted in more than 5,100 complaints and losses exceeding $262 million since January 2025 alone, demonstrating its broad reach and financial impact.

**Mitigate / recognize:** employees should bookmark the banking website directly rather than searching for it, hang up immediately on any unsolicited call claiming to be from their bank or law enforcement, and call back using a number sourced independently from the institution's official website. Any unsolicited request for MFA codes, OTPs, or account credentials is an automatic red flag, since legitimate financial institutions never request these over the phone.

### Second Analysis — CISA Impersonation Scam

The second phishing campaign examined was the CISA Impersonation Scam, reported by TechRadar following a CISA warning issued in June 2024. This campaign was effective because the attackers used the real names and titles of actual CISA government employees, making the impersonation extremely difficult to detect through surface-level verification. The campaign also exploited the psychological concept of authority since CISA is a cybersecurity agency, so victims were less likely to question instructions coming from someone claiming to represent it. Additionally, the attackers demanded secrecy, instructing victims not to discuss the situation with family members or colleagues, which prevented victims from seeking a second opinion that might have exposed the scam. The use of physical couriers to collect gold and precious metals rather than wire transfers made financial recovery nearly impossible, since physical assets are far harder to trace and reverse than electronic transactions.

**Mitigate / recognize:** no government agency, including CISA, will ever contact someone with a request to wire money, purchase gold, or keep a conversation secret. Any caller who demands urgency, instructs them to buy physical assets, or tells them to keep the conversation private is an immediate indicator of fraud — hang up and call the agency directly using a number from its official website to verify.

### Third Analysis — Government Official Impersonation for Permit Scams

The third phishing campaign examined was the Government Official Impersonation for Permit Scams, documented in an FBI Public Service Announcement dated March 2026. This campaign was particularly effective because it leveraged publicly available permit records to target victims who had active land-use permit applications, meaning the emails contained the victim's real property address, actual case numbers, and correct official names, which are details that made the communication appear entirely legitimate. The professional formatting and government imagery used in the emails further increased believability, and the timing of the emails was sent while applications were actively being processed, meaning victims were already expecting correspondence from government officials. The use of fake domains such as `@usa.com` instead of official `.gov` addresses was subtle enough that non-technical recipients were unlikely to notice the discrepancy. The campaign demanded payment via wire transfer, peer-to-peer apps, or cryptocurrency, all of which are irreversible once sent.

**Mitigate / recognize:** employees involved in property or business permitting should verify all payment requests by calling the relevant government office directly using a number from the official city or county website, never from the email itself. Any emailed invoice demanding wire, P2P, or crypto payment — especially one with no phone contact information — is a red flag, and employees should confirm that any email domain ends in `.gov` before taking any action.

<details>
<summary><b>📊 Employee Phishing Awareness Presentation</b></summary>
<br>

![Title](images/08-slide-title.png)
![Checklist](images/09-slide-email-checklist.png)
![Campaign 1](images/10-slide-campaign1-fbi.png)
![Campaign 2](images/11-slide-campaign2-cisa.png)
![Campaign 3](images/12-slide-campaign3-permit.png)
![Stay safe](images/13-slide-stay-safe.png)
![Report](images/14-slide-report.png)
</details>

---

## 3. Protections Against Phishing

In this section, the team summarized the three primary email authentication frameworks used to protect organizational domains against phishing (DMARC, DKIM, SPF) and investigated the DMARC policies of four domains using the dmarcian.com inspector tool. Understanding these frameworks is essential for a SOC team because their presence or absence on a domain directly determines how exploitable that domain is as a phishing vector.

| Framework | Acronym | How it protects |
|-----------|---------|-----------------|
| **DMARC** | Domain-based Message Authentication, Reporting & Conformance | Lets domain owners instruct receiving mail servers to quarantine or reject fraudulent email, blocking phishing and spoofing attacks |
| **DKIM** | DomainKeys Identified Mail | Adds a cryptographic, domain-level digital signature to messages, protecting email integrity and preventing impersonation of a legitimate domain |
| **SPF** | Sender Policy Framework | Lets domain owners define which mail servers are authorized to send email on their behalf, preventing email spoofing |

<sub>Table 2: Protection Against Phishing</sub>

### DMARC Investigation Results

| Domain Tested | Policy | What the policy does |
|---------------|--------|----------------------|
| **purdue.edu** | `p=quarantine` | Failed-authentication email is treated as suspicious and delivered to spam, then reported to the domain owner for review |
| **in.gov** | `p=none` | No action taken on the receiver's side; used only for monitoring and data collection, so all messages are delivered regardless of authentication result |
| **army.mil** | `p=reject` | The strictest policy — receivers refuse to accept email that fails the DMARC check |
| **yahoo.com** | `p=reject; pct=100` | Rejects email that fails the DMARC check; non-compliant email is not delivered |

<sub>Table 3: DMARC Investigation Results</sub>

### Analysis — attacker vs. defender perspective

The implications of a domain lacking a DMARC policy differ significantly depending on the perspective of the observer. **From an attacker's standpoint,** the absence of a DMARC policy on a target domain represents a significant exploitation opportunity. Without DMARC enforcement, an attacker can craft emails that appear to originate from a legitimate domain and distribute them to employees, partners, or customers with a high probability of delivery. Because receiving mail servers have no policy instruction to act on failed authentication checks, spoofed messages may pass through standard filters and reach the inbox. This enables highly convincing phishing campaigns that leverage the established trust and reputation of the targeted organization's domain. Attackers can research a domain's DMARC status using publicly available tools such as the dmarcian Inspector, meaning domains without a policy are easily identified as soft targets before an attack is even launched.

**From the perspective of a security professional** working for the domain owner, the absence of a DMARC policy represents a critical and remediable gap in email security posture. The recommended approach is to begin with a `p=none` policy, which enables passive monitoring and generates reports identifying all sources sending email in the domain's name without affecting delivery. This intelligence allows the security team to identify legitimate sending sources that need to be authenticated via SPF and DKIM before the policy is tightened. Once legitimate sources are confirmed, the policy can be escalated to `p=quarantine`, routing suspicious messages to spam for review, and ultimately to `p=reject`, which blocks unauthenticated emails before they reach any recipient. A fully enforced `p=reject` policy substantially reduces the domain's exploitability as a phishing vector, as demonstrated by army.mil and yahoo.com both using `p=reject` to protect their domains from spoofing.

---

## 💡 Skills Demonstrated

- Planning and documenting an **authorized spear phishing simulation** end to end
- Deconstructing a spear phishing lure by **social-engineering technique** (lookalike domain, authority, urgency, security-terminology trust)
- Standing up and securing a site with **Apache2**, the **SSL module**, a **self-signed OpenSSL certificate**, and an SSL **virtual host**
- Explaining why **HTTPS / the padlock is not proof of legitimacy**
- Analyzing **real-world threat intelligence** (FBI & CISA advisories) and translating it into non-technical employee awareness training
- Reading and interpreting **DMARC / DKIM / SPF** records and reasoning about them from both attacker and defender perspectives

<details>
<summary><b>📚 References (selected)</b></summary>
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
