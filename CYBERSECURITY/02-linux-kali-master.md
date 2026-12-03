# Linux + Kali Linux Master — Zero to Advanced

Kali Linux Debian-based security testing distribution hai. Pehle normal Linux seekho; phir Kali. Kali ko daily personal computer ka replacement samajhkar install karna zaroori nahi—VM use karo.

## Part A — Linux fundamentals
### 1. Linux environment
- Kernel, distribution, shell, terminal, desktop environment.
- Filesystem hierarchy: /, /home, /etc, /var, /tmp, /usr, /opt.
- Terminal navigation: pwd, ls, cd, tree, clear.
- Files: touch, cat, less, head, tail, cp, mv, mkdir, rm.
- Search: find, grep, locate; pipes and redirection.

### 2. Users, permissions and processes
- Users/groups, id, whoami, passwd, groups.
- Read/write/execute permissions, chmod, chown, umask, sudo.
- Processes: ps, top, htop, kill, jobs and signals.
- Services: systemctl, journalctl; logs under /var/log.
- Packages: apt update, apt install, apt remove; repositories and updates.
- Storage: df, du, lsblk, mounts; archives tar, zip, unzip.

### 3. Shell and system administration
- Bash variables, quoting, environment variables, exit codes.
- Shell pipes, &&, ||, globbing, command history.
- Text processing: cut, sort, uniq, awk, sed (basic).
- SSH administration on systems you own; key-based authentication.
- Cron and scheduled maintenance; backups and restore checks.
- Firewall basics with UFW; secure service configuration.
- Package verification, updates and minimal services.

**Practice:** install Ubuntu or Debian in a VM, create a standard user, set permissions on a practice folder, inspect logs, install/update a package, and document each command.

## Part B — Kali Linux setup
- Read official Kali installation documentation first.
- Prefer VirtualBox/VMware virtual machine; take a clean snapshot.
- Use official images and verify downloads/checksums/signatures as documented.
- Configure NAT networking initially; use host-only/internal networks for isolated labs.
- Update safely; understand metapackages and avoid installing every tool.
- Keep lab snapshots and never bridge a vulnerable target to a public network.
- Learn Kali menu, terminal, documentation and tool categories.
Official guide: https://www.kali.org/docs/installation/

## Part C — Kali tool literacy (authorized lab use only)
- Information gathering: WHOIS/DNS lookup tools and public documentation.
- Network discovery: Nmap for your own lab subnet; understand host discovery, ports, service/version detection, output and limitations.
- Packet analysis: Wireshark and tcpdump.
- Web testing: Burp Suite Community and OWASP ZAP against local training apps.
- Vulnerability assessment: Greenbone/OpenVAS in a lab; validate findings manually.
- Password auditing: John the Ripper and Hashcat only with sample hashes you created or have explicit permission to audit. Never target real accounts.
- Forensics: Autopsy, Volatility concepts, file hashes with sha256sum.
- Wireless security: learn standards and secure configuration; use only your own test access point and permitted lab hardware.
- Documentation: save tool versions, scope, timestamps, output and remediation.
This is tool literacy, not a command cookbook for breaking into third-party systems. Learn each tool's official documentation, safe mode, scope controls and output interpretation.

## Part D — Hardening and operations
- Secure user accounts, SSH, firewall, updates and backups.
- Minimize attack surface; remove unused services.
- Monitor authentication logs and system events.
- File integrity and basic incident response.
- Virtualization snapshots, isolated networks and safe evidence handling.

## Projects
1. Linux command-line notebook with 50 explained commands.
2. Build a secure Linux VM checklist and apply it.
3. Configure a local web server and firewall; verify only intended access.
4. Analyze a provided/sample packet capture.
5. Run an authorized scan against your intentionally vulnerable local VM and write a remediation report.

**Mastery check:** navigate Linux confidently, manage users/services/logs, explain permissions, maintain Kali safely, choose appropriate tools and interpret their results.
