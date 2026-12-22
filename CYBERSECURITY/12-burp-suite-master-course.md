# Burp Suite Master Course — Zero to Advanced

**Language:** Simple Hindi + English technical vocabulary  
**Track:** Cybersecurity / Website & Web Application Security  
**Practice rule:** Use only your own local lab, intentionally vulnerable training apps, or systems covered by explicit written authorization. Do not brute-force or exploit a public production login.

## Course outcomes

By completing this course, you should be able to:
- Explain how a browser, proxy and web server exchange HTTP requests and responses.
- Configure Burp Suite Community for safe manual testing.
- Inspect requests, responses, headers, cookies, forms and API traffic.
- Use Proxy, HTTP history, Repeater, Decoder, Comparer and (where available) Intruder.
- Understand common web risks and verify fixes in a local training lab.
- Write a clear security finding with evidence, impact and remediation.

This is independent learning material, not official PortSwigger training or a certification guarantee. Burp features vary by edition and version.

## Full course roadmap

| Module | Topic | Main skills |
|---|---|---|
| 1 | Introduction and setup | Burp editions, installation, project, browser connection |
| 2 | HTTP and HTTPS foundations | Methods, status codes, headers, body, TLS, certificates |
| 3 | Proxy and Intercept | Listener, interception, forwarding, dropping, scope |
| 4 | HTTP history and Inspector | Request history, parameters, cookies, JSON |
| 5 | Repeater | Manually modify and resend safe lab requests |
| 6 | Decoder and Comparer | URL/Base64/HTML encoding, response comparison |
| 7 | Intruder fundamentals | Controlled parameter testing in a local lab; rate limits |
| 8 | Target, Scope and Site Map | Asset mapping within an authorized scope |
| 9 | Authentication and sessions | Login flow, cookies, logout, session rotation |
| 10 | Access control / IDOR | Object-level authorization checks in a demo app |
| 11 | SQL injection concepts | Root cause, safe lab validation, parameterized-query fixes |
| 12 | XSS | Reflected, stored and DOM XSS concepts; output encoding |
| 13 | CSRF and browser security | Tokens, SameSite, origin checks and defenses |
| 14 | File upload and path handling | Validation, storage, traversal defenses |
| 15 | API testing | REST, JSON, authorization and input validation |
| 16 | Advanced topics | WebSockets, CORS, SSRF concepts, business logic |
| 17 | Extensions and automation | Extensions, safe workflows, evidence capture |
| 18 | Reporting and capstone | Severity, reproducibility, remediation and retesting |

## Module 1 — Introduction and setup

### 1.1 What is Burp Suite?

**Burp Suite** is a web application security testing toolkit. Its Proxy can sit between a browser and a web application so a tester can inspect the HTTP(S) traffic that the browser sends and receives.

**Hindi meaning:** Burp Suite वेबसाइट की सुरक्षा जाँचने के लिए tools का समूह है। Proxy browser और website के बीच आने-जाने वाले web messages को देखने में मदद करता है।

Use it to understand and test your own application—not to access another person's account or data.

### 1.2 Important English words

| English word | Hindi meaning | Simple explanation |
|---|---|---|
| Web application | वेब एप्लिकेशन | Browser में चलने वाली website/app |
| Proxy | मध्यस्थ सर्वर | दो systems के बीच traffic आगे भेजने वाला माध्यम |
| Intercept | बीच में रोककर देखना | Request को भेजने से पहले inspect करना |
| Request | अनुरोध | Browser द्वारा server को भेजा गया message |
| Response | जवाब | Server द्वारा browser को भेजा गया message |
| Client | अनुरोध भेजने वाला | आमतौर पर browser या mobile app |
| Server | सर्वर | Request process करके response देने वाला system |
| Header | संदेश की जानकारी | Request/response के साथ metadata |
| Body | मुख्य सामग्री | Form data, JSON या page content |
| Cookie | ब्राउज़र में रखा छोटा data | Session या preferences जैसी जानकारी |
| Session | लॉगिन सत्र | Login के बाद user की पहचान बनाए रखने का तरीका |
| Scope | निर्धारित सीमा | कौन-से hosts/apps test करने की अनुमति है |
| Vulnerability | सुरक्षा की कमजोरी | ऐसी गलती जिसका दुरुपयोग हो सकता है |
| Remediation | सुधार | कमजोरी को ठीक करने की प्रक्रिया |

### 1.3 How traffic flows

1. User browser में अपनी local training website खोलता है.
2. Browser HTTP request बनाता है.
3. Configured proxy request को inspect करने देता है.
4. Request training server तक जाती है.
5. Server response देता है; response भी inspect किया जा सकता है.

**Simple diagram:**

`Browser → Burp Proxy → Local Training App → Burp Proxy → Browser`

A proxy does not automatically make a website vulnerable. It is an observation and testing point.

### 1.4 Install and launch on Kali Linux

Open Kali's Applications menu and search for **Burp Suite**. If it is installed, launch it from there. You may also try:

```bash
burpsuite
```

If the command is missing, check package availability before installing:

```bash
which burpsuite
apt policy burpsuite
```

Do not run random installation scripts from untrusted websites. Prefer Kali's package manager or the official PortSwigger download page.

Official documentation:
- [PortSwigger — Burp Suite documentation](https://portswigger.net/burp/documentation)
- [Download Burp Suite](https://portswigger.net/burp/releases)

### 1.5 Start a temporary project

In Burp:
1. Choose **Temporary project** if the edition presents that option.
2. Choose **Use Burp defaults**.
3. Start Burp.
4. Open **Proxy** and find **Proxy settings** / **Proxy listeners**. The common local listener is `127.0.0.1:8080`; verify it is running rather than assuming.
5. Use Burp's built-in browser for the simplest first exercise. This avoids changing your normal browser settings.

### 1.6 First safe practical

Goal: observe a harmless request to a local demo page.

1. Start a local practice app that you own, or use a deliberately vulnerable training app in an isolated VM/container.
2. In Burp, open **Proxy → Intercept**.
3. Keep interception **off** initially and open the local demo page in Burp's browser.
4. Open **Proxy → HTTP history**.
5. Select the request for your local demo page.
6. Inspect the method, URL, status code, headers and response.
7. Do not submit real passwords or personal data in this exercise.

**What to record:**
- Request method (for example, GET)
- Path (for example, /)
- Response status (for example, 200)
- One request header and one response header
- One sentence describing what you learned

### 1.7 Key concept: request vs response

Example request (illustrative only):

```http
GET / HTTP/1.1
Host: 127.0.0.1:5000
Accept: text/html
```

Example response (illustrative only):

```http
HTTP/1.1 200 OK
Content-Type: text/html
```

- `GET` asks the server to retrieve a resource.
- `200 OK` means the request was successfully handled.
- `Host` identifies the target host for the HTTP request.
- `Content-Type` describes the response body's media type.

### 1.8 Check your understanding

1. Proxy का हिंदी अर्थ क्या है?
2. Request कौन भेजता है—browser या server?
3. Response कौन भेजता है?
4. Burp HTTP history में क्या दिखाता है?
5. Testing से पहले Scope तय करना क्यों जरूरी है?

**Answers:** 1. मध्यस्थ सर्वर/माध्यम. 2. Browser/client. 3. Server. 4. देखे गए HTTP requests और responses. 5. ताकि testing केवल अनुमति वाले systems तक सीमित रहे.

### 1.9 Homework

- [ ] Burp Suite खोलो.
- [ ] Proxy listener की स्थिति देखो.
- [ ] Burp Browser से अपनी local demo app खोलो.
- [ ] HTTP history में एक GET request चुनो.
- [ ] Method, path, status और दो headers अपनी notebook में लिखो.
- [ ] कोई public login, third-party website या real user account test मत करो.

**Next lesson:** HTTP/HTTPS foundations — methods, status codes, headers, cookies, TLS और certificates को आसान हिंदी में समझना.

## Course glossary — quick revision

- **Authentication (प्रमाणीकरण):** जाँचना कि user कौन है.
- **Authorization (अनुमति नियंत्रण):** तय करना कि user क्या कर सकता है.
- **Encryption (कूटलेखन):** data को unreadable रूप में बदलना ताकि सही key के बिना पढ़ना कठिन हो.
- **TLS certificate (TLS प्रमाणपत्र):** server की identity और secure connection setup में उपयोग होने वाला digital certificate.
- **Evidence (सबूत):** finding को support करने वाला sanitized request/response या screenshot.
- **Retest (दोबारा जाँच):** fix के बाद vulnerability फिर से जाँचना.

## Progress tracker

- [ ] Module 1 — Introduction and setup
- [ ] Module 2 — HTTP and HTTPS foundations
- [ ] Module 3 — Proxy and Intercept
- [ ] Module 4 — HTTP history and Inspector
- [ ] Module 5 — Repeater
- [ ] Module 6 — Decoder and Comparer
- [ ] Module 7 — Intruder fundamentals
- [ ] Module 8 — Target, Scope and Site Map
- [ ] Module 9 — Authentication and sessions
- [ ] Module 10 — Access control / IDOR
- [ ] Module 11 — SQL injection concepts and defenses
- [ ] Module 12 — XSS and output encoding
- [ ] Module 13 — CSRF and browser security
- [ ] Module 14 — File upload and path handling
- [ ] Module 15 — API testing
- [ ] Module 16 — Advanced topics
- [ ] Module 17 — Extensions and automation
- [ ] Module 18 — Reporting and capstone
