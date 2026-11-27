# Security Policy

Talonis takes the security of our software, web properties, and research tooling seriously. Because our work focuses on non-destructive Operational Technology (OT) cybersecurity validation, we hold our own repositories and infrastructure to strict responsible-disclosure and safety standards.

## Reporting a Vulnerability

**Please do not report security vulnerabilities through public GitHub issues, discussions, or pull requests.**

Instead, send a detailed report to **[security@talonis.org](mailto:security@talonis.org)** with:

* A clear description of the vulnerability and its potential impact
* The affected repository, URL, or component (e.g., `talonis.org`, `talonis-polimi/website`)
* Step-by-step reproduction instructions or a minimal proof of concept
* Any suggested remediation, if known

## Response Timeline

As a small engineering team, we commit to the following best-effort response targets:

* **Acknowledgment:** Within **72 hours** of receiving your report
* **Initial Triage & Assessment:** Within **7 business days**
* **Remediation & Disclosure:** Coordinated privately with the reporter before any public disclosure

## Scope & Safe Testing Rules

* **In Scope:** Public repositories under `github.com/talonis-polimi` and the public web property `https://talonis.org`.
* **Out of Scope:** Third-party infrastructure (GitHub, Cloudflare), social engineering, denial-of-service (DoS/DDoS) testing, and automated high-volume scanning.
* **No Live Industrial / OT Testing:** Never perform unauthorized active testing against any third-party or live industrial, energy, or OT equipment.

We will not pursue legal action against researchers who follow these guidelines in good faith, avoid accessing or modifying non-public data, and report findings promptly to `security@talonis.org`.