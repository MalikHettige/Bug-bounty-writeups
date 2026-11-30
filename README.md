# Bug Bounty Writeups — Malik Hettige, 17
Writeups from my bug bounty hunting practice and live findings. Focus: IDOR, broken access control, authentication, business logic as foundation for now.

**View My Live Bug Bounty Hunting Reports [(Bug-bounty-reports)](https://github.com/MalikHettige/Bug-bounty-reports)**

**Highlights:**
- [JWT authentication bypass via JKU header injection](https://github.com/MalikHettige/Bug-bounty-writeups/blob/main/JWT/labs/Lab%20-%20JWT%20authentication%20bypass%20via%20jku%20header%20injection.md)
- [Username enumeration via account lock](https://github.com/MalikHettige/Bug-bounty-writeups/blob/main/authentication/labs/Lab%20-%20Username%20enumeration%20via%20account%20lock.md)
- [User role controlled by request parameter manipulation](https://github.com/MalikHettige/Bug-bounty-writeups/blob/main/access-control-idor/labs/Lab%20-%20User%20role%20controlled%20by%20request%20parameter.md)
- [Insufficient workflow validation](https://github.com/MalikHettige/Bug-bounty-writeups/blob/main/business-logic/Labs/lab%20-%20Insufficient%20Workflow%20Validation.md)
- [SSPP in query string](https://github.com/MalikHettige/Bug-bounty-writeups/blob/main/API-testing/labs/lab%20-%20Exploiting%20Server-Side%20Parameter%20Pollution%20in%20a%20Query%20String.md)
- [Web shell upload via Content-Type restriction bypass](file-upload/labs/Lab%20-%20Web%20shell%20upload%20via%20Content-Type%20restriction%20bypass.md)
- [PHP Upload Security Testing Reference](resources/php-upload-security-testing.md)
- [Manipulating the WebSocket handshake to exploit vulnerabilities](https://github.com/MalikHettige/Bug-bounty-writeups/blob/malikhettige-lab-report-loop/WebSockets/labs/Lab%20-%20Manipulating%20the%20WebSocket%20handshake%20to%20exploit%20vulnerabilities.md)
- [Forced auth profile linking](https://github.com/MalikHettige/Bug-bounty-writeups/blob/malikhettige-lab-report-loop/OAuth-2.0/labs/Lab%20-%20Forced%20OAuth%20profile%20linking.md)\
- [Stealing OAuth access tokens via an open redirect](https://github.com/MalikHettige/Bug-bounty-writeups/blob/malikhettige-lab-report-loop/OAuth-2.0/labs/lab%20-%20Stealing%20OAuth%20Access%20Tokens%20via%20an%20Open%20Redirect.md)
- [Stealing OAuth access tokens via a proxy page](https://github.com/MalikHettige/Bug-bounty-writeups/blob/malikhettige-lab-report-loop/OAuth-2.0/labs/Lab%20-%20Stealing%20OAuth%20Access%20Tokens%20via%20a%20Proxy%20Page.md) — **OAuth 2.0 learning path complete**
- [Basic password reset poisoning](https://github.com/MalikHettige/Bug-bounty-writeups/blob/malikhettige-lab-report-loop/host-header-attacks/labs/Lab%20-%20Basic%20password%20reset%20poisoning%20via%20Host%20header%20injection.md)
- [Admin access via Scanning non-standard data structures](https://github.com/MalikHettige/Bug-bounty-writeups/blob/malikhettige-lab-report-loop/essential%20skills/Scanning%20non-standard%20data%20structures.md)

---
## What's in here
- Mainly [portswigger-labs](https://github.com/MalikHettige/Bug-bounty-writeups/tree/main/portswigger-labs) — PortSwigger Web Security Academy writeups, organized by vulnerability category.
- [Hack The Box Academy](https://github.com/MalikHettige/Bug-bounty-writeups/tree/main/hack-the-box-academy) — Academy module notes and hands-on labs.
- `tryhackme/` — Web Fundamentals and web security learning notes.
- `pentesterlab/` — PentesterLab exercise writeups and notes.
- `overthewire/` — Linux and command-line challenge writeups.
- `burp-suite-certified-practitioner/` — Exam preparation notes, labs, and methodology.
- [bug-hunter-skill-progression/](https://github.com/MalikHettige/Bug-bounty-writeups/tree/main/bug-hunter-skill-progression) — Personal roadmap, checklists, and progress tracking.
- `random-lessons/` — Security concepts, research notes, and miscellaneous documentation.
- `writeup-template.md` — Standard template used for documenting writeups.
- `README.md` — Repository overview and structure.
- `LICENSE` — MIT License for this repository.
- `.gitignore` — Excludes unnecessary files from version control.
  
## Vulnerability Focus (the foundation)
- [Business Logic](https://github.com/MalikHettige/Bug-bounty-writeups/tree/main/business-logic)
- [Authentication](https://github.com/MalikHettige/Bug-bounty-writeups/tree/main/authentication)
- [Access Control (keep warm)](https://github.com/MalikHettige/Bug-bounty-writeups/tree/main/access-control-idor)
- [Classic Request Smuggling (do this before the CRLF paper)](https://portswigger.net/web-security/request-smuggling)

# Learning paths from PortSwigger, tiered

| Priority | Path | Why it matters here |
| --- | --- | --- |
| P0 | HTTP Request Smuggling | Direct foundation under CRLF desync |
| P0 | Authentication | Session/identity mechanics under Stage 2 |
| P0 | Business logic vulnerabilities | Stage 5 |
| P0 | Server-side template injection | Direct foundation under blind SSTI/RCE |
| P1 | [File upload vulnerabilities](file-upload/) | Understand validation, storage, and execution risks in upload workflows |
| P1 | SQL injection, especially the blind techniques | This is the actual intellectual root of both the SSTI paper and the ORM-Leak exfil technique — error-based/boolean-based oracle-hunting is one skill applied twice |
| P1 | Server-side prototype pollution | RCE fallback path |
| P1 | OAuth authentication | Identity-flow foundation that transfers conceptually toward SAML, even though SAML itself isn't in Academy |
| P1 | JWT | Token/identity foundation, connects to my existing playbook material |
| P2 | Web cache poisoning | Pairs naturally with smuggling |
| P2 | SSRF | Cloud/internal pivoting — matches interests I've already shown |
| P2 | Insecure deserialization | General "reach RCE through object handling" pattern, complements the RCE course already in my Notion |

## Platforms
- Bugcrowd  (active from January 2027)
- HackerOne (active from January 2027)
- Intigriti (active from January 2027)

## Contact
- X: [My X handle](https://x.com/MalikHettige)
- Email: Malikdishan09@gmail.com
