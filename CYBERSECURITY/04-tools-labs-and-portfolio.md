# Cybersecurity Tools, Safe Labs, Exercises and Portfolio

## Build an isolated home lab
Minimum practical setup:
- Computer with virtualization support and enough free disk/RAM for two small VMs.
- VirtualBox or VMware; use snapshots.
- One Linux/Kali tester VM and one intentionally vulnerable training target (for example OWASP Juice Shop in a local container/VM).
- Network mode: host-only or internal network for vulnerable targets. Do not expose them to the internet or use bridged networking.
- Keep host OS and hypervisor updated. Do not store real passwords or personal files in lab VMs.

## Tool map
### Networking
- Cisco Packet Tracer: simulated switching/routing.
- Wireshark: protocol analysis.
- tcpdump: command-line packet capture.
- dig / nslookup: DNS troubleshooting.
- ip / ss / ping / traceroute: host networking and diagnostics.

### Linux and system administration
- Ubuntu/Debian VM: learn Linux before Kali.
- Kali Linux: security testing distribution.
- UFW: host firewall basics.
- journalctl: system logs.
- OpenSSH: secure remote administration of your own machines.

### Security assessment
- Nmap: authorized asset/service discovery.
- Burp Suite Community and OWASP ZAP: local web security labs.
- Greenbone/OpenVAS: lab vulnerability management.
- Autopsy: forensic analysis of sample evidence.
- CyberChef: data encoding/decoding and transformation.
- John the Ripper / Hashcat: offline audit of hashes you generated yourself.

## 12-week starter lab plan
| Week | Study and lab | Evidence to save |
|---:|---|---|
| 1 | OSI/TCP-IP, draw a LAN | Network diagram + glossary |
| 2 | IPv4 and subnetting drills | 20 solved subnet problems |
| 3 | DNS, DHCP, TCP/UDP | Protocol notes |
| 4 | Packet Tracer topology | Simulator file + screenshots |
| 5 | Linux filesystem and commands | Command notebook |
| 6 | Users, permissions, services, logs | Linux hardening checklist |
| 7 | Kali VM setup and snapshots | Lab diagram + setup notes |
| 8 | Wireshark sample capture | Annotated packet explanation |
| 9 | Nmap against local lab target | Scope + sanitized output + remediation |
| 10 | OWASP Juice Shop local lab | Finding + secure coding recommendation |
| 11 | Vulnerability management and retest | Before/after evidence |
| 12 | Capstone report and presentation | Final report + lessons learned |

## Portfolio checklist
- [ ] Network diagram and subnetting workbook.
- [ ] Linux administration and hardening guide.
- [ ] Isolated lab topology and safety statement.
- [ ] Wireshark protocol analysis.
- [ ] Authorized vulnerability assessment report.
- [ ] OWASP Juice Shop lab report with fixes.
- [ ] Retest evidence showing remediation.
- [ ] One-page executive summary understandable to a non-technical reader.

## Professional report template
1. Title, date and author.
2. Written authorization and exact scope (do not publish sensitive details).
3. Executive summary.
4. Methodology and tools/versions.
5. Findings: title, affected lab asset, severity, evidence, impact and limitations.
6. Recommended remediation and references.
7. Retest result.
8. Appendix with sanitized logs/screenshots.

## Rules that must never be skipped
- Written permission first.
- Stay inside exact scope and test window.
- Use training targets, not random public systems.
- Do not collect, publish or retain other people's credentials or private data.
- Do not disrupt availability or change/delete data.
- Stop immediately if an unexpected real system or sensitive data appears.
- Report responsibly and preserve evidence safely.
