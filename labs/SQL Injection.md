# SQL Injection — Exploiting & Defending a Vulnerable Web App

![SQL Injection](https://img.shields.io/badge/Focus-SQL%20Injection-red)
![MySQL](https://img.shields.io/badge/MySQL-Database-4479A1?logo=mysql&logoColor=white)
![PHP](https://img.shields.io/badge/PHP-Source%20Review-777BB4?logo=php&logoColor=white)
![curl](https://img.shields.io/badge/curl-CLI%20Attacks-073551?logo=curl&logoColor=white)
![Apache](https://img.shields.io/badge/LAMP-Apache%20%2F%20MySQL%20%2F%20PHP-D22128?logo=apache&logoColor=white)
![Ubuntu](https://img.shields.io/badge/Ubuntu-Linux-E95420?logo=ubuntu&logoColor=white)
![Status](https://img.shields.io/badge/Status-Completed-success)

## 🎯 Objective

Performed a penetration test against a company's employee-management website to evaluate its susceptibility to SQL injection. After logging into the MySQL database and exploring the `employees` schema, the team reviewed the site's PHP source code and crafted injection strings to log in without a password, read sensitive data, and modify records (PTO and passwords). The lab concludes by implementing prepared-statement countermeasures and re-testing to confirm the attacks no longer work.

## 🧰 Tools Used

| Tool | Purpose |
|------|---------|
| **MySQL** | Explored the `employees` database schema and verified attack results |
| **PHP (source review)** | Read `u_home.php` / `u_backend.php` to find unsanitized input |
| **Browser / web form** | Delivered injection strings through the login and profile forms |
| **curl** | Scripted the same injections directly over HTTP (`-g` for special chars) |
| **sha1sum / echo** | Generated the password hash used in the password-overwrite attack |
| **Prepared statements** | Countermeasure — separated query structure from user data |

## 📑 Contents
1. [Pen Test Report](#1-pen-test-report)
2. [Test Queries](#2-test-queries)
3. [Attack on SELECT – Login via Web Form](#3-attack-on-select--login-via-web-form)
4. [Attack on SELECT – Login via Command Line](#4-attack-on-select--login-via-command-line)
5. [Attack on SELECT – Stacked Query](#5-attack-on-select--stacked-query)
6. [Attack on UPDATE – Modifying Your Own PTO](#6-attack-on-update--modifying-your-own-pto)
7. [Attack on UPDATE – Modifying Another Employee's PTO](#7-attack-on-update--modifying-another-employees-pto)
8. [Attack on UPDATE – Changing Another Employee's Password](#8-attack-on-update--changing-another-employees-password)
9. [Countermeasure – Prepared Statements](#9-countermeasure--prepared-statements)

---

## 1. Pen Test Report

This section explains why sanitizing input matters and why it alone isn't enough to stop SQL injection, comparing how XKCD's Randall Munroe and Computerphile's Dr. Mike Pound frame the problem.

### Analysis

Sanitizing input means cleaning or filtering data before it's passed into a database query — typically by removing or escaping special characters like single quotes or semicolons that could change the query's logic. Both the XKCD illustration and the Computerphile video show the danger of *not* sanitizing: an attacker can send malicious SQL that gets inserted into the query string.

Sanitization helps, but it isn't enough on its own:
- A **blacklist-based filter** can be bypassed with creative encoding or unexpected character combinations, and developers can't account for every possible malicious input.
- **Different database systems read characters differently**, so a filter may miss injection attempts aimed at a specific engine.
- Developers often **sanitize some fields but forget others**, leaving gaps in protection.

*(A recovery point was created for the VM before testing began.)*

---

## 2. Test Queries

Navigated the MySQL backend to understand the database structure, then queried the tables, columns, and data types to see what was stored.

```sql
mysql -u root -p                 -- -u username, -p password
use employees;
SELECT table_name  FROM information_schema.tables  WHERE table_schema='employees';
SELECT column_name FROM information_schema.columns WHERE table_schema='employees';
SELECT * FROM pii;
SELECT name, salary, ssn, password, secure_room FROM pii;
```

### Analysis

The queries revealed a `pii` table holding sensitive employee information — salaries, SSNs, home addresses, passwords, and more. That data is a valuable asset for managing employee records, but also a major liability: if an attacker reached the database they could steal every employee's personal information and grant themselves access to more secure areas. Holding all of it in a **single table with no separation or access controls** means one successful attack exposes every employee at once.

---

## 3. Attack on SELECT – Login via Web Form

The PHP source showed that user input is placed into the SQL query without any sanitization, so the login form can be manipulated. Injection string used in the username field:

```sql
Trent' --
```

### Analysis

The single quote closes the username string, making the database think the input has ended, and the double dash `--` begins a SQL comment that makes the database ignore the rest of the query — removing the password check entirely. This turns `name='Trent' password='password'` into just `name='Trent'`, returning all of Trent's account information. The reconnaissance was examining the PHP source to learn how the query was built, then using SQL syntax to find which characters would break the intended structure.

**Implication:** anyone who understands basic SQL could access an employee account without knowing the password and view everyone's salaries, SSNs, and addresses — leading to data breaches, identity theft, legal liability, and loss of trust from employees and customers.

---

## 4. Attack on SELECT – Login via Command Line

The same attack delivered through `curl` instead of a browser, by setting the PHP username/password parameters directly in the URL.

```bash
ls /var/www/sqli                 # found u_home.php and the other PHP files
# First attempt — wrong path (included /sqli/), returned 404:
curl "http://company-site.com/sqli/u_home.php?username=Trent'--Password="
# Corrected path with -g (globoff) to handle the special characters:
curl -g "http://company-site.com/u_home.php?username=Trent'--+&Password="
```

### Analysis

Reviewing `u_home.php` showed the app passed input as URL parameters in the form `u_home.php?username=VALUE&Password=VALUE`, so the same `Trent' --` injection could be embedded straight into the URL. The first attempt 404'd because of the extra `sqli` subdirectory in the path; after correcting it, `-g` disabled curl's globbing parser (which would otherwise mangle the special characters), spaces were replaced with `+`, and the `--` commented out the password check.

The command line is more dangerous than the browser: an attacker can **automate and script** attacks (hundreds of injections in seconds), **chain** a successful injection with other commands via semicolons, manipulate HTTP parameters and encoding directly, and — with no browser open — stay less visible to basic monitoring. For the company, this turns a simple login page into a high-stakes entry point for total system compromise.

---

## 5. Attack on SELECT – Stacked Query

Attempted a stacked-query injection — appending a second SQL statement after a semicolon to modify a `secure_room` value.

```sql
Trent' ; UPDATE pii SET secure_room=1 WHERE name 'carol' ;--
```
```bash
# Also attempted over the CLI (URL-encoded):
curl -g "http://company-site.com/u_home.php?username=Trent'%3B+UPDATE+pii+SET+secure_room%3D1+WHERE+name%3B--&Password="
```

### Analysis

The stacked query **failed** on both the web form and the CLI. PHP's `mysqli::query()` does not set the connection flag needed to run multiple statements — the code would have to use `mysqli::multi_query()` to allow a second query. So while the site is vulnerable to **single-statement** injections, the LAMP stack happens to block a stacked second query from running.

That's a useful finding, but a fragile defense: the attacker can still *read* employee data from anywhere in the world with a scripted request and no trace on the site. The write-protection comes only from a built-in stack limitation, so the company shouldn't rely on it — it should fix the underlying vulnerability before an attacker finds a way around it.

---

## 6. Attack on UPDATE – Modifying Your Own PTO

Reviewing `/var/www/sqli/u_backend.php` showed the Edit-Profile **nickname** field is dropped directly into an `UPDATE` query with no sanitization. Logged in as Alice, the nickname field was used to change her own PTO.

```sql
-- Verify before:  SELECT name, days_pto FROM pii WHERE name='alice';
-- Log in:         alice' #
-- Nickname field injection:
alice', days_pto=99 WHERE name='alice'#
-- Verify after:   SELECT name, days_pto FROM pii WHERE name='alice';   -- days_pto = 99
```

### Analysis

The injection closes the nickname string early with a single quote, appends a comma and a new `SET` clause assigning `99` to `days_pto`, overrides the `WHERE` clause to target Alice's own record, and uses `#` to comment out the rest of the query so no syntax error occurs. The change rides along with the legitimate profile update, making it hard to distinguish from normal activity.

**Impact:** an employee could secretly raise their own PTO. Unlike a salary change, a small PTO bump is reviewed less often and easy to miss — the company ends up paying for days not worked, and once employees can edit their own records, the integrity of *all* the data is in question.

---

## 7. Attack on UPDATE – Modifying Another Employee's PTO

The same vulnerability, escalated from self-gain to sabotage — altering a *different* employee's data. Still logged in as Alice, the nickname field targeted the CEO's record (`hands`).

```sql
-- Verify before:  SELECT name, days_pto FROM pii WHERE name='hands';
-- Log in:         alice' #
-- Nickname field injection (note the WHERE now names a different user):
alice', days_pto=0 WHERE name='hands'#
-- Verify after:   SELECT name, days_pto FROM pii WHERE name='hands';   -- days_pto = 0
```

### Analysis

The mechanics are identical to the previous attack — the single quote closes the nickname, the comma adds a `SET` clause zeroing `days_pto`, and `#` comments out the rest. The key difference is that the `WHERE` clause names a **different employee**, so Alice's session silently modifies someone else's data without ever logging in as them.

**Impact:** a disgruntled or competitive employee could erase a coworker's earned vacation with no skill beyond knowing the query layout. The victim wouldn't notice until they tried to use the PTO, by which point the attacker may have already taken those dates — and beyond the individual harm, it undermines trust in HR systems and exposes the company to legal disputes.

---

## 8. Attack on UPDATE – Changing Another Employee's Password

The most damaging insider capability: using the same `UPDATE` flaw to overwrite another employee's password hash, locking them out.

```bash
# Generate the SHA-1 hash of the attacker's chosen password:
echo -n "byebyehands" | sha1sum
#   -> a80b2c5812b3cc1ddd70c67a98f3567139f6bb16
```
```sql
-- Verify before:  SELECT name, password FROM pii WHERE name='hands';
-- Nickname field injection (overwrites the target's password):
alice', Password='a80b2c5812b3cc1ddd70c67a98f3567139f6bb16' WHERE name='hands'#
-- Verify after:   SELECT name, password FROM pii WHERE name='hands';   -- hash changed
```

### Analysis

Because the site stores SHA-1 password hashes, the attacker first hashes the new password (`byebyehands`) with `echo -n … | sha1sum`, then feeds that hash into the same nickname injection — the single quote and comma close the nickname value, the new `SET` overwrites `password`, the `WHERE` retargets the CEO's record, and `#` comments out the rest. A follow-up `SELECT` confirmed the hash changed.

**Impact:** changing the owner's password locks them out of their own system, buying the attacker time to alter PTO or salary data unnoticed. Because the password is hashed, the victim has no way to know it changed until a login fails — the kind of attack that can go unnoticed for days, especially at a small business, while records are manipulated and data is stolen.

---

## 9. Countermeasure – Prepared Statements

The vulnerable PHP files were replaced with secure versions that use **prepared statements**, then the same attacks were re-run to confirm they no longer work.

```bash
# Back up the originals, then swap in the secure versions
cp /var/www/sqli/u_home.php    /var/www/sqli/u_home.php.back
cp /var/www/sqli/u_backend.php /var/www/sqli/u_backend.php.back
cp /var/www/sqli/.sh /var/www/sqli/u_home.php       # secure u_home.php
cp /var/www/sqli/.sb /var/www/sqli/u_backend.php    # secure u_backend.php

# Re-test the earlier injections — both now fail with a blank page:
#   Trent' --      (login form)
#   alice' #       (login form)
```

### Analysis

The original code built the SQL query like a sentence, dropping whatever the user typed into the middle of it — so the database had no way to tell which parts were **instructions** and which were **data**. Prepared statements fix this at the root by separating the two.

The query is sent to the database first with blank placeholders where input will go; the database compiles the query structure *before* any user data is involved. When the input is later bound to those placeholders with `bind_param()`, the database already treats those as **data-only** zones and never executes anything in them as SQL. So entering `Trent' --` on the secure site is read as one single data value that happens to contain odd characters — no user matches that exact name, and nothing is returned.

The same fix applies to the Edit-Profile form in the secure `u_backend.php`: every field gets its own placeholder and is bound separately, so `alice', days_pto=99 WHERE name='alice'#` is simply stored as a nickname and nothing else is touched. The attacks that worked before had nothing left to grab onto — the vulnerability was removed at the structural level rather than patched over.

---

## 💡 Skills Demonstrated

`SQL injection` · `MySQL enumeration` · `PHP source review` · `curl automation` · `UPDATE/SELECT exploitation` · `prepared statements`

- Enumerating a **MySQL** database via `information_schema` and identifying sensitive data exposure
- Reading **PHP source** to locate unsanitized input and craft injection strings
- Authentication bypass on `SELECT` (`Trent' --`) via web form **and** scripted **curl**
- Understanding why a **stacked query** fails under `mysqli::query()` (and why that's not a real defense)
- `UPDATE`-based data tampering — modifying **PTO** and overwriting a **password hash** for another user
- Implementing **prepared statements / `bind_param()`** and verifying the fix by re-testing

<details>
<summary><b>📚 References</b></summary>
<br>

- Acunetix. (2019). *Types of SQL Injection?*
- Aptive. (2025). *What is Stacked Queries SQL Injection?*
- Cisco. (2026). *Understanding SQL Injection.*
- GeeksforGeeks. *SQL UPDATE / ls / cp / echo / curl / SHA-1* command references.
- Khoury, N., et al. (2011). *Testing and assessing web vulnerability scanners for persistent SQL injection attacks.*
- Kiyani, M. H. (2024). *Hacking the hackers: The "cURL" command.* Medium.
- Kuwar, R. (2025). *Input Sanitization.* Medium.
- Lenaerts-Bergmans, B. (2025). *SQL Injection.* CrowdStrike.
- McCallister, E., Grance, T., & Scarfone, K. (2010). *NIST SP 800-122 — Protecting the Confidentiality of PII.*
- Muscat, I. (2019). *Prevent SQL injection vulnerabilities in PHP applications.* Acunetix.
- OWASP. *SQL Injection Prevention Cheat Sheet.*
- PortSwigger. *Using SQL Injection to Bypass Authentication* and *SQL Injection in Different Statement Types.*
- *PHP: mysqli_query() / Multiple Statements.* php.net, W3Schools.
- *Stacked Queries — SQL Injection Attacks.* sqlinjection.net.
- W3Schools. *SQL SELECT / WHERE / FROM.*
</details>
