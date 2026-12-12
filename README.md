# Web Application VAPT Assessment & Vulnerability Writeups

A structured repository of manual Web Application Vulnerability Assessment and Penetration Testing (VAPT) reports, OWASP Top 10 exploit writeups, CVSS v3.1 severity scoring, step-by-step Proof of Concepts (PoCs), and code-level remediation guidance.

## Assessment Methodology & Toolset
* **Methodology:** OWASP Web Security Testing Guide (WSTG) & OWASP Top 10
* **Tools Used:** Burp Suite (Proxy, Repeater, Intruder), Nmap, FFuf / Gobuster, SQLmap, Browser DevTools
* **Scoring Standard:** CVSS v3.1 Base & Environmental Metrics

## Executive Summary of Findings
> Full technical walkthroughs, HTTP request/response evidence, and remediation patches are documented in **[Report.md](./Report.md)**.

| ID | Vulnerability Title | OWASP Category | Severity (CVSS v3.1) | Status |
| :--- | :--- | :--- | :---: | :---: |
| **VULN-01** | SQL Injection in Authentication & Search Parameters | A03: Injection | **Critical (9.8)** | Documented in [Report.md](./Report.md) |
| **VULN-02** | Broken Object Level Authorization (IDOR) in User API | A01: Broken Access Control | **High (7.5)** | Documented in [Report.md](./Report.md) |
| **VULN-03** | Stored Cross-Site Scripting (XSS) in User Input Fields | A03: Injection | **Medium (6.1)** | Documented in [Report.md](./Report.md) |
| **VULN-04** | Missing HTTP Security Headers & Misconfiguration | A05: Security Misconfiguration | **Low (3.7)** | Documented in [Report.md](./Report.md) |

## Repository Structure
```text
VAPT-Reports-and-Writeups/
├── README.md      # Assessment overview, methodology, and findings index
├── Report.md      # Complete VAPT report with PoCs, impact analysis, and remediation
└── LICENSE        # MIT License
```

## Author
**Anushka Mitra** — Cyber Security & VAPT Analyst | Application Security & Network Forensics  
* GitHub: [@ANUSHKA1400](https://github.com)

## Disclaimer
All assessments and Proof of Concepts in this repository were conducted strictly within authorized, isolated lab environments for educational and defensive security research purposes.
