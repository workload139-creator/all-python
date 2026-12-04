# Ethical Hacking / CEH Master Track — Foundations to Professional Practice

This track teaches ethical security assessment in a controlled, authorized environment. “Master” means demonstrable competence—not a promise of certification or a shortcut to unauthorized access.\n\n**English support:** Learn technical words in [CEH & Cybersecurity English Vocabulary](11-ceh-english-vocabulary.md), with Hindi meanings and examples. For general speaking, grammar, reading and writing, use the separate [English Learning Academy](../ENGLISH/README.md).

## 0. Ethics, law, scope and safety — mandatory first
- Written authorization, rules of engagement, scope, exclusions, test window and emergency contacts.
- Difference between asset owner, tester, client and third party.
- Data minimization, privacy, evidence protection, safe storage and deletion.
- Stop-work conditions, incident escalation and responsible disclosure.
- Never test public systems, accounts, Wi-Fi, college networks or another person's device without explicit written permission.
- No stealth, persistence, credential theft, malware deployment, destructive testing or real-world exploitation instructions in this curriculum.

## 1. Security foundations
- CIA triad: confidentiality, integrity, availability.
- Authentication, authorization, accounting; MFA and least privilege.
- Threat, vulnerability, exploit, risk, impact, likelihood and control.
- Security policies, asset inventory, attack surface and threat modeling.
- Cryptography basics: hashing vs encryption, symmetric/asymmetric keys, TLS, certificates, password storage.
- Secure configuration, patching, backups and defense in depth.

## 2. Ethical hacking methodology
1. Pre-engagement: authorization, scope, objectives and rules.
2. Reconnaissance: understand approved assets and publicly documented information.
3. Discovery: identify in-scope hosts and exposed services in a lab.
4. Enumeration: understand service metadata and configuration.
5. Vulnerability assessment: map findings to versions/configurations and validate safely.
6. Controlled validation: demonstrate impact using non-destructive proof in a deliberately vulnerable lab.
7. Reporting: evidence, severity, business impact, reproducibility and remediation.
8. Retest: verify fixes and close findings.

## 3. Reconnaissance and asset discovery
- Passive vs active reconnaissance; legal/ethical boundaries.
- DNS, domain records, certificate transparency and public company information.
- Asset inventory and attack-surface documentation.
- Distinguish confirmed facts from assumptions; avoid collecting personal data unnecessarily.
- Lab exercise: create an inventory for a fictional domain and your own local lab.

## 4. Network discovery and service assessment
- TCP/UDP, ports, service banners, filtering and firewall behavior.
- Nmap concepts: target scope, host discovery, port states, service detection, output files and rate limits.
- Wireshark/tcpdump packet interpretation.
- False positives, version uncertainty and safe validation.
- Lab: scan only an intentionally vulnerable VM on a host-only network; explain each finding and its defensive fix.

## 5. System security assessment
- Linux and Windows account/security fundamentals.
- File permissions, services, patch level, event logs and secure baselines.
- Common misconfigurations and how defenders remediate them.
- Password policy and offline password-audit concepts using self-generated sample hashes only.
- Lab: harden a VM, compare configuration before/after and record evidence.

## 6. Web application security
- HTTP requests/responses, cookies, sessions, authentication and access control.
- OWASP Top 10 concepts: broken access control, cryptographic failures, injection, insecure design, security misconfiguration, vulnerable components, authentication failures, integrity failures, logging/monitoring failures and SSRF.
- Input validation, output encoding, parameterized queries, CSRF defenses, secure session settings.
- Burp Suite Community and OWASP ZAP in local training apps.
- Labs: PortSwigger Web Security Academy and local OWASP Juice Shop. Do not test live sites without written permission.

## 7. Wireless and mobile security concepts
- Wi-Fi architecture, WPA2/WPA3, encryption, guest isolation and secure router configuration.
- Bluetooth/mobile threat models, app permissions, secure updates and device backups.
- Defensive assessment of your own router and devices only. No attacks on neighboring networks.

## 8. Cloud, identity and enterprise security
- Shared responsibility model, IAM, roles, MFA, secrets management.
- Cloud network boundaries, security groups, storage permissions and audit logs.
- Active Directory concepts: domain, users, groups, policies, authentication and tiered administration.
- Endpoint protection, SIEM, alert triage and incident response.
- Lab: use a local mock environment or cloud free-tier sandbox within its rules; never enumerate unrelated tenants.

## 9. Vulnerability management and reporting
- CVE, CVSS, vendor advisories, asset criticality and risk prioritization.
- Validate findings; do not equate scanner output with confirmed compromise.
- Report structure: executive summary, scope, methodology, limitations, finding, evidence, risk, remediation and retest.
- Clear remediation: patch, configuration change, segmentation, monitoring or compensating control.
- Communicate uncertainty and avoid overstating impact.

## 10. Advanced professional skills
- Threat modeling and secure architecture review.
- Incident response lifecycle and forensic evidence integrity.
- Purple-team collaboration: map defensive detections to safe test cases.
- Security automation concepts; scripting is optional and belongs to a separate programming track.
- Professional communication, ethics, documentation and continuous learning.

## Recommended tools and what they are for
| Tool | Learning purpose | Safe boundary |
|---|---|---|
| Nmap | Lab asset/service discovery | Only owned or explicitly scoped targets |
| Wireshark / tcpdump | Packet analysis | Own traffic or approved captures |
| Burp Suite Community | Web request inspection | Local training apps / authorized scope |
| OWASP ZAP | Web app security testing | Local training apps / authorized scope |
| Greenbone/OpenVAS | Vulnerability assessment | Isolated lab targets |
| Nikto | Web server configuration checks | Local lab / written scope |
| John the Ripper / Hashcat | Password-audit concepts | Self-generated sample hashes only |
| Autopsy | Digital forensics learning | Sample images or authorized evidence |
| CyberChef | Safe data transformation and decoding | Only data you are authorized to process |
| Metasploit | Understand framework concepts in a guided isolated lab | No public or third-party targets; no persistence/destructive payloads |

## Practical capstone
Create an isolated lab with one tester VM and one intentionally vulnerable target VM. Define scope in writing. Inventory the target, inspect permitted services, review a local training web app, validate a small number of non-destructive findings, harden the target, retest, and submit a professional report. Include screenshots/logs with secrets and personal data removed.

## CEH certification preparation
- Use EC-Council's current official CEH objectives, training and exam policies as the authoritative exam reference.
- Build a topic checklist against the current official blueprint; objectives and exam policies can change.
- Do not use leaked questions, dumps or pirated courseware.
- This independent track is not official EC-Council training and does not award CEH certification.
Official information: https://www.eccouncil.org/train-certify/certified-ethical-hacker-ceh/
