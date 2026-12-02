# OAuth 2.0 & X.509 Certificates — Secure API Access with Google Cloud

![OAuth 2.0](https://img.shields.io/badge/OAuth-2.0-0A66C2)
![X.509](https://img.shields.io/badge/X.509-Self--Signed%20Certs-721412?logo=openssl&logoColor=white)
![Google Cloud](https://img.shields.io/badge/Google%20Cloud-API%20Access-4285F4?logo=googlecloud&logoColor=white)
![Postman](https://img.shields.io/badge/Postman-API%20Client-FF6C37?logo=postman&logoColor=white)
![Status](https://img.shields.io/badge/Status-Completed-success)

> Credentials, tokens, client secrets, and personal identifiers from this lab have been redacted; placeholders mark where private values were used.

## 🎯 Objective

Generated an X.509 self-signed certificate with OpenSSL, registered and configured an OAuth 2.0 application in Google Cloud, and used the resulting access token to call the Google Sheets and OpenID Connect APIs through Postman. The lab demonstrates how bearer tokens, OAuth scopes, and the authorization-code flow work — and the security trade-offs of each.

## 🧰 Tools Used

| Tool | Purpose |
|------|---------|
| **OpenSSL** | Generated an RSA private key, a self-signed X.509 certificate, and a PKCS#12 bundle |
| **Google Cloud Console** | Registered the OAuth client and enabled the Sheets API |
| **Postman** | Ran the OAuth 2.0 flow and sent authenticated API requests |
| **Google Sheets API / OpenID Connect** | Target APIs accessed with the bearer token |

## 📑 Contents
1. [OpenSSL & the X.509 Certificate](#1-openssl--the-x509-certificate)
2. [Registering the OAuth Application](#2-registering-the-oauth-application)
3. [Getting an Access Token](#3-getting-an-access-token)
4. [Calling the Google Sheets API](#4-calling-the-google-sheets-api)
5. [Bearer Tokens & User Info](#5-bearer-tokens--user-info)

---

## 1. OpenSSL & the X.509 Certificate

Installed and configured OpenSSL (added its `bin` folder to the Windows `PATH`), then generated a private key, a self-signed certificate, and a PKCS#12 bundle.

```bash
openssl version                       # verify OpenSSL is installed and on PATH

openssl genrsa 2048 > private.key     # generate a 2048-bit RSA private key

openssl req -new -x509 -nodes -sha1 -days 1000 -key private.key > public.cer
#   -new  new request   -x509 output a certificate (not a CSR)   -nodes don't encrypt the key
#   -sha1 hash algorithm   -days 1000 validity   -key  private key used to sign

openssl pkcs12 -export -in public.cer -inkey private.key -out cert_key.p12
#   bundle the certificate + private key into one password-protected PKCS#12 file

dir private.key public.cer cert_key.p12   # verify all three files exist
```

### Analysis — the three files

- **`private.key`** holds the private cryptographic key tied to the server. It proves the identity behind the certificate and **must be kept secret** — in SSL/TLS it's what verifies the server actually owns the matching public key.
- **`public.cer`** holds the public key and identity information. During TLS the client receives this certificate, sees whose public key it is, and decides whether to trust the issuer.
- **`cert_key.p12`** is a **PKCS#12 container** that bundles the certificate *and* its matching private key together, usually password-protected, so a server can import both at once for TLS.

Within a TLS connection, the client trusts the server once it can verify the server's certificate against a trusted certificate authority; the certificate carries the server's public key, and possession of the matching private key lets the server prove its identity.

---

## 2. Registering the OAuth Application

Set up an OAuth 2.0 client so Postman could obtain tokens on behalf of a test user.

- Installed Postman and created a free account.
- Set the OAuth consent screen branding to the lab group and kept the publishing status on **Testing**.
- Added a **test user** (`<test-user>@gmail.com`, redacted) so the app — still in testing — could authorize that account.
- Created a new **OAuth Client ID** of type **Web Application** with the Postman callback URL:
  ```
  https://oauth.pstmn.io/v1/callback
  ```
- Obtained the **Client ID** and **Client Secret** (values redacted) and created a new HTTP request in Postman.

---

## 3. Getting an Access Token

Showed that the API rejects unauthenticated calls, then ran the authorization-code flow to obtain a token.

- A **GET request sent before configuring OAuth** is rejected — normally a **401 Unauthorized** (here Google returned **400 Bad Request**, treating the request as malformed) because no valid access token was attached.
- Filled in the OAuth 2.0 fields in Postman: **Auth URL, Access Token URL, Client ID, Client Secret, Callback URL, Scope,** and *Authorize using Browser*.
- Google authenticated the test user, the user granted consent, Google redirected back to Postman with an **authorization code**, and Postman exchanged it for a new **access token**.

### Analysis — authorization code vs. access token (Q3)

They are not the same. An **authorization code** is short-lived and single-use — returned once the user accepts access. An **access token** is the credential presented to the resource server to obtain protected data. A token can also be obtained *without* an authorization code through a grant type like **Client Credentials**, where the client authenticates directly.

### Analysis — front channel vs. back channel (Q4)

The **front channel** is the browser-based part of the flow — the redirect to the authorization server and back to the client. The **back channel** is direct **server-to-server** communication between the client and the authorization server, outside the user's browser, which is more secure because the token exchange happens solely between those two parties.

---

## 4. Calling the Google Sheets API

Used the access token to read a spreadsheet.

- Selected the newly issued token; Postman had exchanged the authorization code for it.
- Created a test sheet, copied its **Spreadsheet ID** (redacted) into the GET request, and requested the range `Sheet1!A1:C3`.
- The **Google Sheets API returned HTTP 200 OK** and the spreadsheet values.

> ⚠️ **Troubleshooting:** the first Sheets request returned **403 Forbidden** — the **Google Sheets API had to be enabled** in the Google Cloud Console before the project could call it.

---

## 5. Bearer Tokens & User Info

Reused the same token against a second endpoint to demonstrate bearer-token behavior.

```
GET https://openidconnect.googleapis.com/v1/userinfo
# with the OAuth access token attached → 200 OK
```

### Analysis — why the token returned user info (Q5)

The request succeeded because the app had requested **more scopes than just the spreadsheet** — also `openid`, `userinfo.profile`, and `userinfo.email`. Those extra scopes gave the token everything it needed to return the user's profile info. This is an example of **overly broad OAuth scopes**, which breaks the principle of **least privilege**.

### Analysis — why the second request worked (Q6)

Because of a key property of **bearer tokens**: a bearer token can be used as many times as the holder wants while it's still valid (typically ~1 hour). As long as requests are made before it expires, no re-login is needed — which is also why a stolen bearer token is dangerous.

### Analysis — security controls (Q7)

Two controls reduce that risk:
- **Short-lived access tokens** — limit how long a stolen token can be reused.
- **Fewer OAuth scopes** — limit what an attacker can reach if a token is compromised.

---

## 💡 Skills Demonstrated

`OpenSSL` · `X.509 / PKCS#12` · `OAuth 2.0` · `Google Cloud` · `Postman` · `bearer tokens` · `least privilege`

- Generating an **RSA private key**, a **self-signed X.509 certificate**, and a **PKCS#12** bundle with OpenSSL
- Explaining the role of the private key, public certificate, and PKCS#12 container in **TLS**
- Registering and configuring an **OAuth 2.0 client** in Google Cloud (consent screen, scopes, callback)
- Running the **authorization-code flow** and exchanging a code for an **access token** in Postman
- Calling the **Google Sheets** and **OpenID Connect** APIs with a bearer token
- Reasoning about **scopes, least privilege, bearer-token reuse,** and front- vs. back-channel security

<details>
<summary><b>📚 References (selected)</b></summary>
<br>

- *Bearer token | Token Security.* (2020). token.security
- Bhattacherji, A. (2023). *Understanding OAuth 2.0 (Part 3 — PKCE).* Medium
- GeeksforGeeks. (2020). *Practical uses of the OpenSSL command in Linux.*
- GlobalSign. (2025). *What is a PKCS#12 file?*
- IBM. (2026). *PFX/P12 vs. CRT certificate formats — best practices for SSL/TLS.*
- Lapuerta, M. (2019). *The "it's complicated" relationship between client & server.* Medium
- NHI Management Group. (2026). *Authorization code vs. access token in OAuth.*
- Obsidian Security. (2026). *Token replay attacks — detection & prevention.*
- *OpenSSL Documentation — genrsa / req / pkcs12.* openssl.org
- Awati, R. (2024). *What is a public key certificate?* TechTarget
- Solomon, S. (2023). *OAuth 2.0 scopes: How they work.* Frontegg
</details>
