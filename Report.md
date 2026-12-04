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
