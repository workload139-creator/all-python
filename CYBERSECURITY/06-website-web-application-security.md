# Website & Web Application Security

Learn to assess and defend web applications you own or have written authorization to test. All hands-on exploitation practice belongs in intentionally vulnerable labs such as PortSwigger Web Security Academy or a local OWASP Juice Shop instance.

## 1. Web foundations
- HTTP/HTTPS, methods, status codes, headers, cookies, sessions and TLS certificates.
- DNS, hosting, reverse proxies, CDNs, web servers and application architecture.
- HTML, JavaScript, APIs, JSON, REST, authentication and authorization.
- Same-origin policy, CORS, CSRF tokens and browser security boundaries.

## 2. OWASP Top 10 themes
Study the current OWASP Top 10 edition and understand:
- Broken access control and IDOR.
- Cryptographic failures and sensitive-data exposure.
- Injection, including SQL injection concepts.
- Insecure design and security misconfiguration.
- Vulnerable/outdated components and software supply-chain risks.
- Identification/authentication failures and session weaknesses.
- Software/data integrity failures, logging/monitoring failures and SSRF.

For each issue: explain root cause, impact, safe reproduction in a lab, secure coding fix, logging and retest.

## 3. Defensive engineering checklist
- Enforce server-side authorization on every object/action; never trust hidden UI controls.
- Use parameterized queries/ORM safely; validate input and encode output by context.
- Use secure password hashing (Argon2id/bcrypt/scrypt via maintained libraries), MFA and rate limiting.
- Set Secure, HttpOnly and appropriate SameSite cookie attributes; rotate sessions after login/privilege changes.
- Use TLS, HSTS, CSP, clickjacking protections and appropriate security headers.
- Apply least privilege to database/service accounts; keep secrets out of source control.
- Patch frameworks/dependencies; maintain an SBOM and scan dependencies.
- Validate uploads, store them outside executable web roots, limit size/type and malware-scan where appropriate.
- Add centralized logs, alerts, backups, restore tests and an incident plan.

## 4. Testing workflow
1. Written authorization, scope, test accounts, rate limits and prohibited actions.
2. Map application roles, routes, APIs, data flows and trust boundaries.
3. Review configuration, dependencies, authentication, authorization and input/output handling.
4. Test only approved lab/staging targets; avoid destructive actions and real-user data.
5. Document request/response evidence with secrets and personal data redacted.
6. Explain business impact, reproducibility, remediation and retest results.

## 5. Tools and labs
- Browser developer tools for your own app.
- Burp Suite Community or OWASP ZAP in passive/manual mode on local labs.
- OWASP Juice Shop and WebGoat locally.
- PortSwigger Web Security Academy guided labs.
- Dependency and secret scanning tools in your own repositories.

## 6. Portfolio projects
- Build a small login/API app and add MFA-ready design, role-based access, secure cookies and audit logs.
- Threat-model a sample e-commerce app.
- Complete selected PortSwigger/OWASP labs and write sanitized reports.
- Create a security-header and dependency-review checklist for your own website.

## Interview topics
Explain authentication vs authorization, IDOR, SQL injection prevention, XSS output encoding, CSRF, SSRF, CORS, CSP, secure sessions, password hashing, TLS and how to write a useful vulnerability report.
