Web Application Vulnerability Assessment & Penetration Testing (VAPT) Report

**Target System:** OWASP Juice Shop (v14.x)  
**Assessment Type:** Grey-Box Web Application Penetration Test  
**Assessor:** Anushka Mitra ([@ANUSHKA1400](https://github.com/ANUSHKA1400))  
**Methodology:** OWASP Top 10 (2021) & PTES (Penetration Testing Execution Standard)  
**Status:** Completed  

---

## 1. Executive Summary

A comprehensive Vulnerability Assessment and Penetration Testing (VAPT) engagement was conducted against **OWASP Juice Shop**. The objective was to identify security weaknesses, evaluate threat risks using the **CVSS v3.1** framework, and provide actionable remediation guidance.

During the assessment, multiple high- and critical-severity vulnerabilities were identified, including **SQL Injection (Auth Bypass)**, **Insecure Direct Object Reference (IDOR)**, and **Cross-Site Scripting (XSS)**.

---

## 2. Vulnerability Summary Matrix

| Vulnerability ID | Vulnerability Title | Affected Endpoint | Severity | CVSS v3.1 Score | Status |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **VULN-01** | SQL Injection (Authentication Bypass) | `/rest/user/login` | **CRITICAL** | `9.8` | Open |
| **VULN-02** | Insecure Direct Object Reference (IDOR) | `/rest/basket/{id}` | **HIGH** | `7.5` | Open |
| **VULN-03** | Reflected / DOM-based Cross-Site Scripting | `/rest/products/search` | **MEDIUM** | `6.1` | Open |
| **VULN-04** | Missing Security Headers & Misconfiguration | Global HTTP Headers | **LOW** | `3.7` | Open |

---

## 3. Detailed Vulnerability Findings

### VULN-01: SQL Injection — Authentication Bypass

* **Severity:** **CRITICAL** (CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H — **9.8**)
* **OWASP Category:** A03:2021 – Injection
* **Vulnerable Endpoint:** `POST /rest/user/login`
* **Vulnerable Parameter:** `email`

#### Description
The user authentication endpoint fails to properly sanitize user-supplied input prior to incorporating it into backend SQL queries. An unauthenticated attacker can inject arbitrary SQL payloads to alter the query logic and bypass authentication without valid credentials.

#### Steps to Reproduce
1. Intercept the HTTP POST request to `/rest/user/login` using **Burp Suite**.
2. Modify the JSON payload in the request body as follows:
   {
     "email": "' OR 1=1--",
     "password": "password123"
   }
   ---

### VULN-02: Insecure Direct Object Reference (IDOR) — Unauthorized Basket Access

* **Severity:** **HIGH** (CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:N/A:N — **7.5**)
* **OWASP Category:** A01:2021 – Broken Access Control
* **Vulnerable Endpoint:** `GET /rest/basket/{basketId}`
* **Vulnerable Parameter:** `{basketId}` (URL Path Segment)

#### Description
The application relies on user-supplied integer identifiers to retrieve shopping basket details. It fails to enforce server-side access control checks to verify whether the authenticated user requesting the resource actually owns the target `basketId`. Consequently, an authenticated attacker can access sensitive cart information and transaction items belonging to other users.

#### Steps to Reproduce
1. Log in to OWASP Juice Shop as a standard user (`User A`).
2. Add any item to the shopping cart and navigate to the cart page (`/#/basket`).
3. Intercept the outbound HTTP request using **Burp Suite Proxy**:
   ```http
   GET /rest/basket/1 HTTP/1.1
   Host: localhost:3000
   Authorization: Bearer <User_A_JWT_Token>
Send the request to Burp Repeater and modify the path parameter from /rest/basket/1 to /rest/basket/2.
Observe the server response returning an HTTP 200 OK status containing the item list and pricing details for User B's shopping cart.
Proof of Concept (PoC)
// Request: GET /rest/basket/2
// Response: 200 OK
{
  "status": "success",
  "data": {
    "id": 2,
    "UserId": 2,
    "Products": [
      {
        "id": 1,
        "name": "Apple Juice (1000ml)",
        "price": 1.99,
        "BasketItem": { "quantity": 3 }
      }
    ]
  }
}
---

### VULN-03: Reflected / DOM-based Cross-Site Scripting (XSS)

* **Severity:** **MEDIUM** (CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L/A:N — **6.1**)
* **OWASP Category:** A03:2021 – Injection
* **Vulnerable Endpoint:** `/rest/products/search`
* **Vulnerable Parameter:** `q`

#### Description
The search endpoint captures user input via the `q` query parameter and dynamically renders it in the DOM without proper HTML entity encoding or context-aware sanitization. An attacker can construct a malicious link containing JavaScript payloads that execute within the browser session of any user opening the URL.

#### Steps to Reproduce
1. Navigate to the search endpoint in your browser:
   `http://localhost:3000/#/search?q=<iframe src="javascript:alert(document.cookie)">`
2. Alternatively, enter `<iframe src="javascript:alert(1)">` into the main search field.
3. Observe the client-side JavaScript execution popping up an alert box inside the browser DOM.

#### Proof of Concept (PoC)
Payload: <iframe src="javascript:alert(1)">
Execution Context: Client-side DOM reflection inside Angular innerHTML directive.

### VULN-04: Missing HTTP Security Headers & Security Misconfiguration

* **Severity:** **LOW** (CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:L/I:N/A:N — **3.7**)
* **OWASP Category:** A05:2021 – Security Misconfiguration
* **Vulnerable Endpoint:** Global HTTP Response Headers

#### Description
The target application fails to return essential HTTP security hardening headers, including `X-Frame-Options`, `Strict-Transport-Security` (HSTS), and `X-Content-Type-Options`. This increases vulnerability to clickjacking and MIME-sniffing exploits.

#### Steps to Reproduce
1. Intercept any standard HTTP response from the application using **Burp Suite**.
2. Inspect the HTTP response headers.
3. Verify the absence of security hardening flags:
   * `X-Frame-Options`
   * `Content-Security-Policy`
   * `Strict-Transport-Security`
   * `X-Content-Type-Options`

#### Remediation & Prevention
Configure server middleware (such as `helmet` for Express/Node.js) to enforce default security headers:

X-Frame-Options: DENY
X-Content-Type-Options: nosniff
Strict-Transport-Security: max-age=31536000; includeSubDomains
Content-Security-Policy: default-src 'self';
---
## 5. Conclusion & Remediation Roadmap

1. **Immediate Remediation:** Implement prepared SQL statements for **VULN-01** and enforce server-side user validation for **VULN-02**.
2. **Defensive Hardening:** Deploy global response headers via `helmet` and encode dynamic DOM outputs to fix **VULN-03** and **VULN-04**.
3. **Verification Testing:** Perform a follow-up scan using Burp Suite to confirm all findings are remediated.
