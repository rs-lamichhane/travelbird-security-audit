# TravelBird Web Security Audit

This repository contains the findings of a comprehensive offensive and defensive security audit conducted on the TravelBird web platform, completed as part of the CMM523 module.

> **Note on Academic Integrity:** The full technical report and raw exploitation evidence are kept private to comply with university policies regarding coursework and plagiarism. This repository serves as a high-level overview of the vulnerabilities discovered and remediation strategies proposed.

## Project Scope

The audit involved identifying vulnerabilities, exploiting them in a controlled environment, and formulating robust remediation strategies. 

## Key Findings & Exploitations
1. **SQL Injection (SQLi):** Successfully bypassed authentication using payload manipulation (`' OR 1=1;--`). Demonstrated data exfiltration capabilities.
2. **Cross-Site Scripting (XSS):** Executed persistent XSS attacks via the comment submission functionality, demonstrating session hijacking potential.

## Remediation Strategies
The report details specific defensive measures designed to secure the platform:
* **For SQLi:** Implementation of parameterized queries (Prepared Statements) using PDO to neutralize malicious inputs.
* **For XSS:** Implementation of strict output encoding (e.g., `htmlspecialchars()`) and Content Security Policy (CSP) headers to prevent unauthorized script execution.

## Contents
* `reports/CMM523_Rabins_Final_Report.pdf`: The full technical audit report detailing the attack vectors, evidence of exploitation, and code-level remediation advice.
