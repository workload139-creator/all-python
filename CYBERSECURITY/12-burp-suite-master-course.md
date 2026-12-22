# Burp Suite Master Course — Basic to Advanced (Hindi + English)

> **Separate track:** This course is only about Burp Suite and web application security testing. It does not combine Python programming or the CEH syllabus.
>
> **Practice boundary:** Use Burp only with applications you own, intentionally vulnerable training apps, or targets for which you have explicit written permission. Start with localhost. Do not run password guessing, destructive tests, or high-volume Intruder attacks against a public production login. Never test real users' accounts or data.

## Course goals

By the end, you should be able to configure Burp Suite, understand HTTP(S), capture and inspect traffic, modify requests safely, test common web security controls in a lab, assess APIs, document evidence, explain risk, and verify fixes.

This is an independent study guide, not official PortSwigger training and not a certification or job guarantee. Burp features differ between Community and Professional editions and may change between versions.

## How to study

For every lesson:
1. Read the Hindi explanation and English vocabulary.
2. Perform the practical only in the stated local lab.
3. Write down the request, response, observation, and result.
4. Complete the exercise without copying blindly.
5. Retest after applying a fix.

Recommended pace: 4–6 study sessions per week, 45–90 minutes each. Do not move to exploitation concepts until you can explain the HTTP request and response involved.

## Complete roadmap

| Part | Modules | Coverage |
|---|---:|---|
| A — Foundation | 1–5 | Burp setup, HTTP, HTTPS, browser, scope |
| B — Core tools | 6–12 | Proxy, history, Inspector, Repeater, Decoder, Comparer, Intruder |
| C — Web security | 13–20 | Authentication, authorization, input handling, common vulnerabilities |
| D — API and advanced | 21–27 | REST, GraphQL concepts, WebSockets, CORS, SSRF concepts, business logic |
| E — Professional workflow | 28–31 | Extensions, automation, reporting, retesting, capstone |

---

# PART A — FOUNDATION

## Module 1 — Burp Suite introduction

### What is Burp Suite?

Burp Suite is a web application security testing platform. Its proxy can sit between a browser and a web application so an authorized tester can inspect requests and responses.

**Hindi:** Burp Suite वेबसाइट और web application की सुरक्षा जाँचने वाले tools का समूह है। Proxy browser और server के बीच आने-जाने वाले web messages को देखने और नियंत्रित तरीके से जाँचने में मदद करता है।

### Important words

| English | Hindi meaning | Easy explanation |
|---|---|---|
| Web application | वेब एप्लिकेशन | Browser में चलने वाली website/app |
| Proxy | मध्यस्थ / प्रतिनिधि सर्वर | दो systems के बीच traffic आगे भेजने वाला माध्यम |
| Intercept | बीच में रोककर देखना | Request को आगे भेजने से पहले inspect करना |
| Request | अनुरोध | Client द्वारा server को भेजा message |
| Response | जवाब | Server द्वारा client को भेजा message |
| Client | अनुरोध भेजने वाला | आमतौर पर browser या mobile app |
| Server | सर्वर | Request process करके जवाब देने वाला system |
| Vulnerability | सुरक्षा कमजोरी | ऐसी गलती जिसका दुरुपयोग हो सकता है |
| Scope | परीक्षण की सीमा | किन systems पर testing की अनुमति है |

### Burp editions

- **Community Edition:** Manual testing और core learning के लिए उपयोगी; कुछ automated features सीमित या unavailable हो सकते हैं।
- **Professional Edition:** Additional scanning, automation और productivity features देता है; paid license की जरूरत होती है.
- Feature availability हमेशा installed version की official documentation में verify करें।

### Practical 1

1. Kali Applications menu में Burp Suite खोजें।
2. Open करें; Temporary project और Use Burp defaults चुनें, यदि ये विकल्प दिखें।
3. Burp dashboard खुलने दें।
4. Proxy settings में listener की स्थिति देखें। Common local listener `127.0.0.1:8080` होता है, लेकिन अपने setup में verify करें।
5. Burp के built-in browser को खोलें।

Terminal checks:

```bash
which burpsuite
burpsuite
```

यदि command न मिले, तो पहले package availability जाँचें:

```bash
apt policy burpsuite
```

Random shell scripts से installation न करें। Kali package manager या PortSwigger की official download page उपयोग करें।

**Exercise:** बताओ Burp Proxy क्या करता है और Community Edition तथा Professional Edition में मुख्य अंतर क्या है।

## Module 2 — HTTP fundamentals

HTTP browser और server के बीच communication protocol है।

### Request के मुख्य भाग

- **Method:** Client क्या action माँग रहा है।
- **Path:** कौन-सा resource माँगा जा रहा है।
- **Headers:** Request के साथ metadata.
- **Body:** Form data या JSON जैसी मुख्य सामग्री।

Example (सिर्फ illustrative):

```http
GET / HTTP/1.1
Host: 127.0.0.1:5000
Accept: text/html
```

### Common methods

| Method | Hindi meaning | सामान्य उपयोग |
|---|---|---|
| GET | प्राप्त करना | Page/data पढ़ना |
| POST | भेजना/submit करना | Form submit या resource बनाना |
| PUT | पूरा बदलना | Resource replace करना |
| PATCH | आंशिक बदलाव | Resource का कुछ हिस्सा बदलना |
| DELETE | हटाना | Resource delete करना |
| HEAD | केवल headers माँगना | Metadata देखना |
| OPTIONS | उपलब्ध options पूछना | Supported methods/CORS preflight |

Method का नाम अकेले security तय नहीं करता; server-side authorization हमेशा जरूरी है।

### Common status codes

| Code | Meaning | हिंदी में |
|---|---|---|
| 200 | OK | Request सफल |
| 201 | Created | नया resource बना |
| 204 | No Content | सफल, पर body नहीं |
| 301 | Moved Permanently | स्थायी redirect |
| 302 | Found | अस्थायी redirect |
| 400 | Bad Request | Request गलत |
| 401 | Unauthorized | Authentication चाहिए/असफल |
| 403 | Forbidden | अनुमति नहीं |
| 404 | Not Found | Resource नहीं मिला |
| 405 | Method Not Allowed | Method की अनुमति नहीं |
| 429 | Too Many Requests | बहुत अधिक requests |
| 500 | Internal Server Error | Server में आंतरिक त्रुटि |
| 502 | Bad Gateway | Gateway/upstream समस्या |
| 503 | Service Unavailable | Service अस्थायी रूप से उपलब्ध नहीं |

### Practical 2 — Read a harmless request

अपने local demo page को Burp Browser में खोलें। HTTP history में request चुनकर method, path, status, Host और Content-Type देखें। किसी वास्तविक login form में credentials submit न करें।

**Exercise:** 301 और 302 में अंतर अपने शब्दों में लिखो। 401 और 403 एक जैसे क्यों नहीं हैं?

## Module 3 — HTTPS, TLS and certificates

- **HTTPS:** HTTP communication को TLS से सुरक्षित करता है।
- **TLS:** Network पर data की confidentiality और integrity देने वाला protocol.
- **Certificate:** Server की identity से जुड़ा digital प्रमाणपत्र।
- **Certificate Authority (CA):** Certificates जारी/validate करने वाली trusted संस्था।
- **Certificate trust:** Browser यह जाँचता है कि certificate trusted chain से आया है और सही host के लिए है।

Burp HTTPS traffic inspect करने के लिए अपने testing browser में Burp CA certificate trust करवाता है। इसे केवल dedicated Burp browser/profile या isolated lab में करें। अपने सामान्य browser/system trust store में अनावश्यक रूप से CA install न करें। Testing पूरी होने पर lab profile/certificate हटाएँ।

**Practical:** Burp Browser में local HTTPS training app खोलें और certificate details देखें। Unknown certificate warning को बिना समझे bypass न करें।

## Module 4 — Burp configuration and browser setup

1. Burp start करें।
2. Proxy listener verify करें।
3. शुरुआती अभ्यास के लिए Burp Browser उपयोग करें।
4. Proxy → Intercept में interception on/off समझें।
5. Proxy → HTTP history में requests देखें।
6. Target → Scope में केवल lab host शामिल करें।

Common local-only target example: `http://127.0.0.1:5000`.

**Scope** का मतलब है testing की अनुमति वाली सीमा। Scope में केवल वही host/path रखें जो आपके नियंत्रण में है। Scope set करना permission का substitute नहीं है।

## Module 5 — Target, site map and scope

- **Target:** वह application/host जिसे आप test कर रहे हैं।
- **Site map:** Burp द्वारा देखे गए application paths/resources का map.
- **In-scope:** लिखित अनुमति के अंतर्गत आने वाले assets.
- **Out-of-scope:** जिन्हें test नहीं करना है।

Practical:
1. Local training app खोलें।
2. Target tab में site map देखें।
3. केवल localhost host को scope में जोड़ें।
4. Scope के बाहर traffic को test न करें।
5. Notes में allowed host, allowed paths और test window लिखें।

**Exercise:** अपने lab के लिए एक छोटा scope statement लिखें।

---

# PART B — BURP CORE TOOLS

## Module 6 — Proxy and Intercept

Proxy browser और server के बीच traffic inspect करने देता है।

- **Intercept on:** Request को आगे भेजने से पहले रोकता है।
- **Forward:** रोकी गई request को आगे भेजता है।
- **Drop:** Request को भेजे बिना छोड़ देता है।
- **Intercept off:** Requests को सामान्य रूप से pass होने देता है।
- **HTTP history:** पहले देखे गए requests/responses की सूची।

Practical:
1. Local demo app खोलें।
2. Intercept on करें।
3. केवल harmless page request observe करें।
4. Request line और headers पढ़ें।
5. Forward दबाएँ।
6. Intercept off करें और HTTP history में वही request खोजें।

**Common mistake:** Intercept on छोड़ देने से browser “hang” लगता है। ऐसा हो तो Burp में Forward करें या Intercept off करें।

## Module 7 — HTTP history and Inspector

HTTP history में request/response का record मिलता है। Inspector parameters, cookies, headers और body को readable sections में दिखाता है।

Vocabulary:
- **Parameter:** Request में भेजी गई key/value जानकारी — पैरामीटर।
- **Query string:** URL में `?` के बाद की जानकारी।
- **Cookie:** Browser में रखा छोटा data item।
- **JSON:** Structured data format.
- **Content-Type:** Body का format बताने वाला header.

Practical: Local demo app के harmless GET request में query string और headers पहचानें। किसी दूसरे user का data access करने की कोशिश न करें।

## Module 8 — Repeater

Repeater request को manually modify करके दोबारा भेजने का tool है।

Practical:
1. Local lab की harmless GET request को Repeater में भेजें।
2. एक harmless header, जैसे `Accept-Language`, बदलें।
3. Send दबाएँ।
4. Response status और body compare करें।
5. Original value वापस रखें।

Repeater का उद्देश्य request/response को समझना है। Authorization के बिना IDs बदलकर दूसरे users का data देखने की कोशिश न करें।

## Module 9 — Decoder

Decoder data को encode/decode करने और transform करने में मदद करता है।

| Format | अर्थ |
|---|---|
| URL encoding | URL में special characters को represent करना |
| Base64 | Binary/text data को text form में represent करना; encryption नहीं |
| HTML entities | HTML में reserved characters लिखने का तरीका |
| Hex | Base-16 representation |

Practical examples:

```text
Original: hello world
URL encoded: hello%20world
```

Base64 केवल encoding है, password protection या encryption नहीं। Secrets को online decoder websites में paste न करें।

## Module 10 — Comparer

Comparer दो requests या responses में अंतर देखने के लिए है।

Practical:
1. Local page की दो harmless responses save करें।
2. दोनों को Comparer में भेजें।
3. Words/bytes comparison देखें।
4. अंतर को note करें।

Use case: Fix से पहले और बाद की response तुलना।

## Module 11 — Intruder fundamentals

Intruder parameters पर controlled, repeatable test values भेजने में मदद करता है। Community और Professional editions में speed/features अलग हो सकते हैं।

Core concepts:
- **Payload:** Test value — परीक्षण मान।
- **Position:** वह जगह जहाँ test value रखी जाती है।
- **Attack type:** Values को किस तरह combine करना है।
- **Rate limit:** Requests की गति/संख्या पर सीमा।
- **Throttle:** Testing की गति घटाना।

Safe practice:
- केवल local intentionally vulnerable lab.
- बहुत छोटी dummy payload list.
- एक request at a time या low rate.
- कोई real username/password list नहीं।
- Public login, third-party service या production account पर password guessing नहीं।

Exercise: Local echo/demo endpoint पर harmless values की तुलना करें और response length/status record करें। Intruder का उपयोग login brute force के लिए न करें।

## Module 12 — Other useful tools

- **Sequencer:** Tokens की randomness का statistical assessment; test tokens केवल lab से लें।
- **Logger:** Burp activity/request logs देखने में मदद करता है।
- **Organizer:** Interesting requests को save/organize करने में मदद कर सकता है (version-dependent).
- **Search:** Captured messages में text खोजता है।
- **Inspector:** Structured request/response fields inspect करता है।
- **Dashboard:** Tasks और findings का overview.

हर tool का नाम, purpose और एक safe use case अपनी notebook में लिखें।

---

# PART C — WEB APPLICATION SECURITY TESTING

> इस भाग में vulnerabilities की अवधारणा, lab-only validation और fixes सिखाए जाते हैं। किसी public website पर exploit payloads चलाने के बजाय intentionally vulnerable training application या अपनी isolated staging copy का उपयोग करें।

## Module 13 — Authentication testing

**Authentication (प्रमाणीकरण):** यह जाँचना कि user कौन है।

जाँच के सुरक्षित प्रश्न:
- क्या login failure पर generic error दिया जाता है?
- क्या login के बाद session ID rotate होती है?
- क्या logout के बाद पुराना session invalid होता है?
- क्या password reset token expire होता है?
- क्या MFA (Multi-Factor Authentication) लागू है जहाँ जरूरी है?
- क्या login endpoint पर rate limiting और monitoring है?

Fixes: Strong password hashing (Argon2/bcrypt/PBKDF2 as appropriate), MFA, rate limiting, secure reset tokens, session rotation, generic errors, alerting.

## Module 14 — Authorization and IDOR

**Authorization (अनुमति नियंत्रण):** Login user कौन-सा action कर सकता है।

**IDOR (Insecure Direct Object Reference):** Server object identifier पर भरोसा करता है लेकिन यह verify नहीं करता कि current user उस object का owner/authorized viewer है।

Lab approach:
1. दो dummy users और दो dummy records बनाएँ।
2. User A को केवल A का record दिखना चाहिए।
3. User B को केवल B का record दिखना चाहिए।
4. Server-side authorization rule और automated tests verify करें।
5. Test के बाद data reset करें।

Fix: हर object access पर server-side ownership/permission check. केवल hidden button या unpredictable ID पर्याप्त नहीं।

## Module 15 — SQL injection concepts and defenses

**SQL Injection:** जब untrusted input SQL query की structure बदल सकता है।

Burp में lab request/response observe करके root cause समझें; production databases पर destructive payloads न चलाएँ।

Fix:
- Parameterized queries / prepared statements.
- ORM का सुरक्षित उपयोग.
- Least-privilege database account.
- Generic client errors; detailed errors server logs में.
- Input validation as an additional layer, not a replacement for parameterization.

## Module 16 — Cross-Site Scripting (XSS)

**XSS:** Application untrusted content को unsafe तरीके से browser में render करती है।

Types:
- **Reflected XSS:** Input उसी response में लौटता है।
- **Stored XSS:** Unsafe content server पर store होकर बाद में दिखता है।
- **DOM-based XSS:** Client-side JavaScript unsafe DOM operation करती है।

Fix:
- Context-aware output encoding.
- Safe templating.
- Avoid unsafe DOM sinks.
- Content Security Policy (CSP) as defense-in-depth.
- Rich text के लिए maintained sanitizer.

Lab में harmless marker strings और approved training exercises उपयोग करें। Real users के browser/session पर कोई test न करें।

## Module 17 — CSRF and browser security

**CSRF (Cross-Site Request Forgery):** Victim के authenticated browser से अनचाहा action करवाने का जोखिम।

Defenses:
- Anti-CSRF tokens.
- SameSite cookie setting.
- Origin/Referer validation where appropriate.
- Sensitive actions पर re-authentication.
- GET request से state-changing action न करना।

## Module 18 — File upload security

Risks: Untrusted file content, unsafe file paths, executable uploads, oversized files, public exposure.

Defenses:
- Allowlist-based file type validation.
- File signature/content checks; extension alone पर भरोसा नहीं।
- Random server-side filenames.
- Uploads को web root से बाहर या isolated object storage में रखें।
- Size limits, malware scanning where appropriate, authorization checks.
- Uploaded content को executable न बनाएं।

Lab exercise: Dummy harmless text/image files के साथ expected validation rules document करें।

## Module 19 — Path traversal and input handling

**Path Traversal:** User input से application intended directory के बाहर file path access कर सकती है।

Defenses:
- User input को direct filesystem path न बनाएं।
- Fixed base directory और canonical path validation.
- Allowlist identifiers; least-privilege file permissions.
- Sensitive files web-accessible directory में न रखें।

## Module 20 — Security headers and browser controls

Headers to understand:
- Content-Security-Policy (CSP)
- Strict-Transport-Security (HSTS)
- X-Content-Type-Options
- Referrer-Policy
- Permissions-Policy
- Cache-Control (sensitive responses के लिए)

Cookies में:
- Secure
- HttpOnly
- SameSite
- उचित Path/Domain और expiry

Header होना अपने-आप पूरी सुरक्षा की guarantee नहीं। सही policy और application behavior verify करें।

---

# PART D — API AND ADVANCED TOPICS

## Module 21 — REST API testing

**API (Application Programming Interface):** अलग-अलग software components के बीच communication का interface.

Check:
- HTTP method और status code.
- JSON schema और type validation.
- Authentication और object-level authorization.
- Rate limits और pagination limits.
- Error handling और sensitive data exposure.
- CORS policy.
- Logging में secrets/PII न जाना।

Lab: अपने local API में dummy records बनाएँ और authorized roles के expected permissions लिखें। केवल अपने test accounts से validate करें।

## Module 22 — GraphQL overview

GraphQL clients को requested fields चुनने देता है। Security checks:
- Authentication and authorization at resolver/object level.
- Query depth/complexity limits.
- Rate limiting.
- Introspection policy based on deployment needs.
- Sensitive field exposure.

Burp में केवल local GraphQL training endpoint inspect करें।

## Module 23 — WebSocket security

WebSocket long-lived, two-way communication channel है।

जाँच:
- Handshake authorization.
- Origin validation.
- Per-message authorization.
- Input validation.
- Message size/rate limits.
- Session expiry and logout behavior.

हर message पर permission check जरूरी हो सकता है; केवल initial handshake पर्याप्त नहीं।

## Module 24 — CORS

**CORS (Cross-Origin Resource Sharing):** Browser policy जो नियंत्रित करती है कि कौन-से origins browser से response पढ़ सकते हैं।

Review:
- Allowed origins.
- Credentials setting.
- Wildcard usage.
- Preflight behavior.
- Server-side authorization.

CORS authentication या authorization का replacement नहीं है।

## Module 25 — SSRF concepts and defense

**SSRF (Server-Side Request Forgery):** Server attacker-controlled input के कारण unintended network destination पर request भेजता है।

Defenses:
- Destination allowlist.
- Private/internal IP ranges block करना जहाँ use case अनुमति न देता हो।
- DNS resolution और redirect re-validation.
- Egress network controls.
- Metadata service protections.
- Response content को सुरक्षित handle करना।

इस module में concept और defensive review करें; internal network scanning या cloud metadata access के live instructions शामिल नहीं हैं।

## Module 26 — Business logic testing

Business logic flaws application के workflow/rules में होती हैं।

Examples to reason about in a dummy app:
- Coupon twice apply हो सकता है?
- User अपनी role सीमा से बाहर action कर सकता है?
- Order/payment state गलत क्रम में बदल सकता है?
- Concurrent actions से duplicate credit बन सकता है?

Method:
1. Expected workflow लिखें।
2. Allowed state transitions लिखें।
3. Dummy test users/data बनाएं।
4. प्रत्येक transition की server-side authorization जाँचें।
5. Fix के बाद regression test करें।

## Module 27 — Race conditions and request sequencing

**Race condition:** दो या अधिक operations के timing/order से unexpected result होना।

Lab-only approach:
- Dummy balance/stock records.
- Expected invariant पहले लिखें (उदाहरण: stock negative नहीं होना चाहिए).
- Controlled test environment.
- Logs और database state compare करें.
- Fix: database transactions, atomic updates, unique constraints, idempotency keys, locking as appropriate.

Production payment/wallet systems पर बिना formal test window और rollback plan के concurrency tests न करें।

---

# PART E — PROFESSIONAL WORKFLOW

## Module 28 — Extensions and BApp Store

Extensions Burp में additional functionality जोड़ते हैं।

Safe extension practices:
- Official BApp Store या trusted source.
- Publisher, permissions, source and reviews check करें।
- कम से कम extensions रखें।
- Sensitive traffic third-party extensions को भेजने से पहले data handling समझें।
- Extension को पहले lab में test करें।
- Version compatibility verify करें।

## Module 29 — Scan workflow and automation

Automated scanning केवल authorized targets पर और agreed test window में करें। Professional edition में scanner capabilities उपलब्ध हो सकती हैं; Community edition में workflow अलग होगा।

Before scan:
- Written authorization.
- Exact scope.
- Excluded paths/actions.
- Rate limits and safe scan settings.
- Backup/rollback and contact person.
- No real user data or destructive actions.

After scan:
- Findings manually validate करें।
- False positives remove करें।
- Evidence sanitize करें।
- Fix owner और due date assign करें।

## Module 30 — Reporting and severity

A professional finding should include:

1. **Title:** छोटी और स्पष्ट समस्या।
2. **Asset:** प्रभावित host/path (authorized scope only).
3. **Summary:** समस्या क्या है।
4. **Impact:** वास्तविक नुकसान क्या हो सकता है।
5. **Evidence:** Sanitized request/response या screenshot.
6. **Reproduction:** Safe, minimal steps.
7. **Severity:** Risk के आधार पर; अनुमान को तथ्य न बताएं।
8. **Remediation:** Developer के लिए fix.
9. **Retest:** Fix के बाद result.

Never include passwords, session cookies, API keys, personal information or live secrets in reports.

## Module 31 — Capstone: Local demo application security review

### Goal

एक isolated local training app की end-to-end manual security review करना और professional report बनाना।

### Tasks

- [ ] Burp listener और Burp Browser verify करें।
- [ ] Local host को scope में जोड़ें।
- [ ] HTTP history से normal navigation document करें।
- [ ] Repeater से harmless header change observe करें।
- [ ] Dummy accounts के authentication/session rules review करें।
- [ ] Two-user authorization test design करें।
- [ ] Cookie flags और security headers inspect करें।
- [ ] API JSON validation और error behavior review करें।
- [ ] कम से कम तीन remediation recommendations लिखें।
- [ ] Fix के बाद retest evidence जोड़ें।

### Deliverables

- Scope and authorization note.
- Sanitized request/response evidence.
- Findings table with severity and impact.
- Remediation checklist.
- Retest summary.

---

# Troubleshooting

| Problem | Possible reason | Safe first check |
|---|---|---|
| Browser request hangs | Intercept is on | Proxy → Intercept में Forward या Intercept off |
| No traffic in HTTP history | Browser proxy not configured | Burp Browser से local page खोलें |
| HTTPS certificate warning | Burp CA not trusted by that browser | Dedicated Burp Browser/certificate setup verify करें |
| Listener unavailable | Port already in use or listener stopped | Proxy listener settings देखें |
| Site not loading | Wrong host/port or local server stopped | Local app status और URL check करें |
| Too much traffic | Scope too broad | Scope को केवल local lab तक सीमित करें |
| Burp slow | VM RAM/CPU low or too much history | VM resources और project history manage करें |

Do not disable TLS validation globally to “fix” a lab certificate issue.

# English–Hindi glossary

| Term | Hindi meaning | Easy meaning |
|---|---|---|
| Authentication | प्रमाणीकरण | User कौन है, यह जाँचना |
| Authorization | अनुमति नियंत्रण | User क्या कर सकता है |
| Session | लॉगिन सत्र | Login state बनाए रखना |
| Token | पहचान/सुरक्षा टोकन | Request या session से जुड़ा value |
| Payload | परीक्षण मान / डेटा | Tool द्वारा भेजा गया input |
| Endpoint | API का पता | API का specific URL/path |
| Parameter | पैरामीटर | Input की key/value |
| Header | संदेश metadata | Request/response की अतिरिक्त जानकारी |
| Body | मुख्य सामग्री | Message का data |
| Scope | परीक्षण सीमा | अनुमत assets की सीमा |
| Evidence | सबूत | Finding को support करने वाला data |
| Impact | प्रभाव | समस्या से होने वाला नुकसान |
| Remediation | सुधार | समस्या ठीक करने का तरीका |
| Retest | दोबारा जाँच | Fix के बाद फिर test करना |
| False positive | गलत चेतावनी | Tool ने issue बताया, पर असल में vulnerability नहीं |
| Rate limiting | अनुरोध सीमा | एक समय में requests सीमित करना |
| Encoding | रूपांतरण | Data को दूसरे representation में बदलना |
| Encryption | कूटलेखन | Key के बिना data पढ़ना कठिन बनाना |
| Integrity | अखंडता | Data में अनधिकृत बदलाव न होना |
| Confidentiality | गोपनीयता | Data केवल authorized लोगों को मिले |
| Availability | उपलब्धता | Service जरूरत पर काम करे |

# Progress tracker

- [ ] 01 — Burp introduction and setup
- [ ] 02 — HTTP fundamentals
- [ ] 03 — HTTPS, TLS and certificates
- [ ] 04 — Configuration and browser setup
- [ ] 05 — Target, site map and scope
- [ ] 06 — Proxy and Intercept
- [ ] 07 — HTTP history and Inspector
- [ ] 08 — Repeater
- [ ] 09 — Decoder
- [ ] 10 — Comparer
- [ ] 11 — Intruder fundamentals
- [ ] 12 — Other useful tools
- [ ] 13 — Authentication testing
- [ ] 14 — Authorization and IDOR
- [ ] 15 — SQL injection concepts and defenses
- [ ] 16 — XSS
- [ ] 17 — CSRF and browser security
- [ ] 18 — File upload security
- [ ] 19 — Path traversal and input handling
- [ ] 20 — Security headers and browser controls
- [ ] 21 — REST API testing
- [ ] 22 — GraphQL overview
- [ ] 23 — WebSocket security
- [ ] 24 — CORS
- [ ] 25 — SSRF concepts and defense
- [ ] 26 — Business logic testing
- [ ] 27 — Race conditions and request sequencing
- [ ] 28 — Extensions and BApp Store
- [ ] 29 — Scan workflow and automation
- [ ] 30 — Reporting and severity
- [ ] 31 — Local demo capstone

# Official learning resources

- [PortSwigger Web Security Academy](https://portswigger.net/web-security) — free web security lessons and authorized interactive labs.
- [Burp Suite Documentation](https://portswigger.net/burp/documentation) — official tool documentation.
- [Burp Suite Downloads](https://portswigger.net/burp/releases) — official releases.
- [OWASP Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/) — structured web testing methodology.
- [OWASP Application Security Verification Standard](https://owasp.org/www-project-application-security-verification-standard/) — application security requirements and verification guidance.

**Course rule:** Learn the tool, understand the protocol, verify only in authorized labs, explain the finding, fix it, and retest. Never treat a tool alert as proof until manually validated.
