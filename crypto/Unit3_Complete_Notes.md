# UNIT 3 — COMPLETE NOTES (Cryptography & Network Security)

## Software Vulnerabilities + Security at Application / Transport / Network Layers

> **How to read this file:** Top-down. Each section starts with **intuition** (the human reason this exists), then the **mechanics** (how it works under the hood), then a **worked example or attack story**, then **mitigations** and **exam takeaways**. Unit 3 is mostly *conceptual* — way less math than Units 1 & 2 — so we lean hard on analogies and real-world incidents.

---

## TABLE OF CONTENTS

0. [The Big Picture of Unit 3](#0-the-big-picture-of-unit-3)
1. [Network Security — Core Concepts](#1-network-security--core-concepts)
2. [Key Components & Tools (Firewalls, IDS/IPS, VPN, etc.)](#2-key-components--tools)
3. [Common Threats](#3-common-threats)
4. [Software Vulnerabilities — Overview](#4-software-vulnerabilities--overview)
5. [Buffer Overflow](#5-buffer-overflow)
6. [SQL Injection](#6-sql-injection)
7. [Cross-Site Scripting (XSS)](#7-cross-site-scripting-xss)
8. [Zero-Day Exploits](#8-zero-day-exploits)
9. [Weak Authentication & Password Management](#9-weak-authentication--password-management)
10. [Layer-by-Layer Security: The OSI Lens](#10-layer-by-layer-security-the-osi-lens)
11. [Application Layer Security](#11-application-layer-security)
12. [Transport Layer Security (TLS/SSL)](#12-transport-layer-security-tlsssl)
13. [Network Layer Security (IPsec / VPN)](#13-network-layer-security-ipsec--vpn)
14. [Master Cheat Sheet](#14-master-cheat-sheet)

---

## 0. THE BIG PICTURE OF UNIT 3

Units 1 & 2 were **theoretical foundations** (math + cryptosystems). Unit 3 is **practical security** — **what actually goes wrong in real systems and how we patch it**.

Two halves of this unit:

| Half | Focus | Key Question |
|---|---|---|
| **A. Software Vulnerabilities** (PDF 1) | Bugs in code attackers exploit | "What goes wrong INSIDE applications?" |
| **B. Layered Security** (PDF 2) | Where to add encryption / authentication | "WHERE do we add protection on the network stack?" |

The unifying idea: a network is a stack of layers (App → Transport → Network → Link → Physical). At every layer there are different threats, so different defenses. **You can't protect a system with TLS alone if the app code is vulnerable to SQLi.** Layered defense = defense-in-depth.

> **Intuition for Unit 3:** Think of a castle. Cryptography (Units 1&2) is the strength of the lock. Unit 3 is everything *else* — guards on every wall (firewalls), patrols watching for sneaky climbers (IDS), making sure each gate's hinges aren't rotten (no buffer overflows), training the guards not to fall for "I'm a delivery man" tricks (phishing).

---

## 1. NETWORK SECURITY — CORE CONCEPTS

### 1.1 Definition

**Network security** = the practice of protecting computer networks and the data that flows over them from **unauthorized access, misuse, modification, or disruption**.

### 1.2 The Five Core Objectives (CIA + AN)

These are the goals every security control is trying to achieve. Memorize the acronym **C-I-A-A-N**.

| Goal | What it means | Plain-English example |
|---|---|---|
| **Confidentiality** | Only authorized parties read sensitive data | Your bank balance isn't visible to your roommate sniffing the Wi-Fi |
| **Integrity** | Data isn't tampered with in transit or storage | An attacker can't change the recipient on your wire-transfer |
| **Availability** | Legitimate users can access resources when they need them | The website doesn't go down due to a DoS flood |
| **Authentication** | Verifying who someone claims to be | Login proves you are the account owner |
| **Non-Repudiation** | Signer can't later deny they did the action | You can't claim "I didn't sign that contract" if you digitally signed it |

> **Intuition:** Confidentiality is about *secrecy*. Integrity is about *trustworthiness of content*. Availability is about *uptime*. Authentication is about *identity*. Non-repudiation is about *accountability*. **Every threat in this unit attacks one or more of these.**

The classic triad is **CIA**. The "AN" extension is what cryptographic signatures (Unit 2) buy you on top.

### 1.3 Why each goal matters individually

- A leaked password file violates **Confidentiality**.
- A man-in-the-middle changing a transaction amount violates **Integrity**.
- A DDoS flood violates **Availability**.
- An impostor logging into your email violates **Authentication**.
- "I never signed that" lawsuit relies on poor **Non-Repudiation**.

A real-world breach usually violates several at once. Equifax 2017: confidentiality (data stolen) + authentication (admin creds reused).

---

## 2. KEY COMPONENTS & TOOLS

These are the "gadgets" of network security. Each addresses a specific layer of defense.

### 2.1 Firewalls

**What:** A device or software that **filters network traffic** based on a rule set ("allow port 443 outbound, block port 23 inbound").

**Intuition:** A bouncer at the club door. They have a guest list. Anyone not on it is turned away.

**Types:**
- **Packet-filter firewall** — inspects header (IP, port, protocol). Stateless, fast.
- **Stateful firewall** — remembers active connections. Allows "return traffic" only if it matches a connection the inside host initiated.
- **Application-layer firewall (WAF — Web Application Firewall)** — understands HTTP, can block specific payloads (e.g., SQLi attempts).
- **Next-Gen Firewall (NGFW)** — combines packet filtering, deep packet inspection, IDS/IPS, and threat intelligence.

### 2.2 Intrusion Detection / Prevention Systems (IDS / IPS)

**What:** Continuous monitoring tools that examine traffic for **suspicious activity**.
- **IDS (Detection):** *alerts* when it sees a known attack signature or weird behavior. Passive.
- **IPS (Prevention):** *also blocks* the malicious traffic. Active.

**Two detection approaches:**
- **Signature-based:** matches known attack patterns (like antivirus). Cannot catch novel attacks.
- **Anomaly-based:** learns what "normal" traffic looks like, flags deviations. Higher false positives but catches new threats.

**Intuition:** A firewall is the bouncer at the door. An IDS/IPS is the security camera + guard inside the club watching for trouble.

### 2.3 Virtual Private Networks (VPN)

**What:** Creates an **encrypted tunnel** between two endpoints over the public internet, making remote traffic look as if it came from inside the corporate network.

**Two architectures:**
- **Site-to-Site VPN** — connects two networks (e.g., branch office to HQ).
- **Remote-Access VPN** — connects an individual user's laptop to a corporate network.

**How:** Usually built on **IPsec** (network layer) or **TLS** (transport layer, e.g., OpenVPN, WireGuard).

**Intuition:** Imagine taking a public bus, but you and your friend are inside an opaque, soundproof box. The bus driver still knows you're going somewhere, but doesn't know what you're saying or what's in your bag.

### 2.4 Encryption Protocols

**What:** Standardized ways to apply cryptography to communications.

| Protocol | Layer | Purpose |
|---|---|---|
| **TLS/SSL** | Transport | Secures HTTP, SMTP, FTP, etc. (Powers HTTPS) |
| **SSH** | Application/Transport | Secure remote shell, file transfer (SFTP) |
| **IPsec** | Network | Secures IP packets — used in VPNs |
| **S/MIME, PGP** | Application | Secures email |

### 2.5 Network Segmentation

**What:** Dividing a network into smaller isolated zones (VLANs, subnets, DMZs) so a breach in one zone doesn't compromise the whole.

**Intuition:** Submarines have watertight compartments. If one floods, the rest still work. Without compartments, one hole sinks the ship.

**Real example:** Target's 2013 breach — attackers got in through HVAC vendor credentials. Because the HVAC network and payment network weren't segmented, attackers reached point-of-sale systems and stole 40 million card numbers.

---

## 3. COMMON THREATS

### 3.1 Malware & Ransomware

**Malware** = umbrella term for any malicious software (viruses, worms, trojans, spyware, rootkits).

**Ransomware** = a specific type that encrypts your files and demands payment for the decryption key.

**Real example:** WannaCry (2017) — exploited a Windows SMB vulnerability ("EternalBlue"), encrypted files on hundreds of thousands of machines worldwide including UK's National Health Service, demanded $300 in Bitcoin.

### 3.2 Phishing & Social Engineering

**What:** Tricking *humans* (not computers) into giving up credentials or running malware.

**Variants:**
- **Phishing** — mass-scale fake emails ("Your account is suspended! Click here.")
- **Spear phishing** — targeted at one specific person (e.g., a CFO)
- **Whaling** — spear phishing aimed at executives
- **Smishing** — SMS phishing
- **Vishing** — voice/phone phishing

> **Intuition:** No firewall stops a CEO who voluntarily types her password into a fake "Microsoft 365 login" page. The weakest link in security is almost always human.

### 3.3 Denial-of-Service (DoS) & Distributed DoS (DDoS)

**What:** Overwhelming a target with traffic so legitimate users can't use it.

- **DoS** = one source flooding the target.
- **DDoS** = thousands of compromised machines (a **botnet**) flooding simultaneously.

**Real example:** Mirai botnet (2016) — turned thousands of IoT devices (cameras, routers) into a botnet and took down DNS provider Dyn, knocking out Twitter, Reddit, Netflix for the East Coast.

**Mitigations:** Rate limiting, traffic scrubbing services (Cloudflare, AWS Shield), anycast DNS.

### 3.4 Man-in-the-Middle (MitM) Attacks

**What:** Attacker secretly relays and possibly alters communication between two parties who think they're talking directly.

**How it happens:**
- ARP spoofing on a LAN.
- Rogue Wi-Fi access points (the "Free_Airport_WiFi" honeytrap).
- DNS hijacking.
- Compromised certificates.

**Why TLS prevents this:** TLS uses **certificates signed by trusted CAs** to verify the server's identity, and a key exchange that the MitM cannot replicate without breaking the cryptography.

### 3.5 Best Practices (defense)

- Patch management (apply security updates quickly).
- Multi-factor authentication (MFA).
- Continuous logging & monitoring.
- User awareness training.
- Principle of least privilege (give users the minimum access they need).
- Zero-trust architecture (never trust, always verify, even inside the network).

---

## 4. SOFTWARE VULNERABILITIES — OVERVIEW

### 4.1 Definition

**Software vulnerability** = a flaw, weakness, or bug in software that can be **exploited by attackers** to cause unintended behavior — most often: unauthorized access, data theft, or full system compromise.

### 4.2 The vulnerability lifecycle

```
Bug introduced (developer mistake)
        ↓
Discovered (by researcher OR attacker)
        ↓
Disclosed (responsibly to vendor, OR irresponsibly to the public/black market)
        ↓
Patch released by vendor
        ↓
Patch deployed by users (often slow → "patch gap")
        ↓
Vulnerability "closed" (in theory)
```

If an attacker finds the bug **before** the vendor → **zero-day exploit** (Section 8).

### 4.3 Common categories (the syllabus's "big five")

1. **Buffer Overflow** — memory-safety bugs in C/C++ code (Section 5)
2. **SQL Injection** — unsanitized input alters database queries (Section 6)
3. **Cross-Site Scripting (XSS)** — malicious scripts in web pages (Section 7)
4. **Zero-Day Exploits** — unpatched, unknown vulnerabilities (Section 8)
5. **Weak Authentication & Password Management** — bad credential practices (Section 9)

### 4.4 Impact of an exploited vulnerability

- **Data Breaches** — leakage of personal/organizational data (e.g., Equifax 2017: 147M records).
- **Denial-of-Service** — exploit crashes or hangs the system.
- **Malware Injection** — attacker plants ransomware, spyware, backdoors.
- **Privilege Escalation** — attacker becomes root/admin.
- **Lateral Movement** — attacker uses a foothold to attack other systems.

---

## 5. BUFFER OVERFLOW

### 5.1 The intuitive picture

You have a row of **10 mailboxes** labeled `0` through `9`. Someone delivers a package addressed to mailbox 15 — but you don't check, so you cram it into mailbox 11, then 12, etc., overwriting whatever was there. If mailbox 11 happens to hold "the address to forward all my mail to," and the attacker controls what gets written, they can redirect your entire mailbox.

That's exactly what a buffer overflow does in memory. A fixed-size array (the "mailboxes") gets overrun, and adjacent memory — which might contain **a return address pointing to where the program should jump next** — gets overwritten with attacker-controlled data.

### 5.2 The technical picture

A **buffer** is a contiguous chunk of memory of a fixed size. In low-level languages (C, C++) the programmer allocates a buffer and is responsible for not writing past the end of it. If they don't check input length, an attacker can supply oversized input that **spills past the buffer** into:

1. **Adjacent local variables** → corrupts data, may change program logic.
2. **The saved stack frame pointer** → may crash the program.
3. **The return address of the function** → 🎯 **the prize.** Whoever controls the return address controls where the CPU jumps when the function returns.

### 5.3 Stack-smashing in detail

```
Stack frame layout (grows downward in memory):

┌──────────────────────────┐ ← higher addresses
│   Function arguments     │
│   Return address  ←──────┼── overwrite this and you control execution
│   Saved frame pointer    │
│   Local variable buffer  │ ← you write INTO here
│   ...                    │
└──────────────────────────┘ ← lower addresses (stack grows down)
```

Writing past the buffer pushes data UP (toward higher addresses), eventually clobbering the return address.

Classic exploit: attacker provides input shaped like:
```
[ NOP-NOP-NOP-...-NOP | shellcode | new return address ]
```
where `new return address` points back into the buffer where `shellcode` now lives. The function returns → CPU jumps to attacker's shellcode → attacker gets a shell.

### 5.4 The vulnerable C++ example (from PDF)

```cpp
#include <iostream>
#include <cstring>
using namespace std;
int main() {
    char buffer[10];                  // fixed-size buffer
    cout << "Enter your name: ";
    cin >> buffer;                    // ⚠️ unsafe input — no bounds check
    cout << "Hello " << buffer << endl;
    return 0;
}
```

- Buffer holds **9 characters + null terminator**. Anything longer overwrites adjacent memory.
- `cin >> buffer` doesn't enforce a length limit.
- A 30-character input causes silent memory corruption that may corrupt nearby variables, crash the program, or give the attacker control of execution.

### 5.5 Famous incident: The Morris Worm (1988)

- Released by Cornell grad student **Robert Tappan Morris**.
- Exploited a buffer overflow in `fingerd` (a Unix daemon).
- Spread out of control, infected ~6,000 of the ~60,000 Internet-connected machines.
- Caused major slowdowns / outages; estimated cost \$100K–\$10M.
- Morris was the first person convicted under the U.S. Computer Fraud and Abuse Act.
- This event made buffer overflows a household name in security.

### 5.6 Mitigations

| Mitigation | What it does |
|---|---|
| **Input validation & bounds checking** | The simplest fix: check input length before copying |
| **Safe functions** | Use `fgets()` / `strncpy()` instead of `gets()` / `strcpy()` |
| **Stack canaries** | A magic random value placed before the return address. Function-epilogue checks it; if changed, the program aborts (stops the exploit) |
| **ASLR (Address Space Layout Randomization)** | Randomizes where the stack/heap/libraries live, so the attacker can't reliably predict the address to jump to |
| **DEP / NX bit (Data Execution Prevention)** | Marks the stack as non-executable; even if attacker writes shellcode, CPU refuses to run code from data pages |
| **Memory-safe languages** | Rust, Go, Java, Python — bounds-check at runtime. Modern systems prefer these for security-critical code |

> **Intuition: stack canary.** Like a "tripwire" hidden in the wall just before the alarm panel. The canary is set to a random value before each function call. If a buffer overflow corrupts the return address, it almost certainly corrupts the canary too. Before returning, the function checks the canary — if it doesn't match the saved value, the program crashes safely.

### 5.7 Exam Takeaways

- Buffer overflow = writing more data than a fixed buffer can hold, corrupting adjacent memory (esp. return address).
- Classic in C/C++; impossible in memory-safe languages (Java, Python, Rust).
- Real impact: arbitrary code execution, system crashes (Morris Worm).
- Mitigations: bounds checking, safe functions (`fgets` over `gets`), stack canaries, ASLR, DEP.

---

## 6. SQL INJECTION

### 6.1 The intuitive picture

You're at a café and the cashier says: "Tell me your order and I'll write it on the chit." You say: "One latte. AND ALSO, GIVE THE CUSTOMER FREE PASTRIES." The cashier dutifully writes the whole sentence on the chit and the kitchen, reading it as instructions, complies.

That's SQL Injection. The application takes user input and stitches it directly into a SQL command, but doesn't separate "what is data" from "what is code." Attacker sneaks SQL syntax into a field meant for plain data.

### 6.2 The vulnerable code pattern

```javascript
// Naive (vulnerable) login check
sql = "SELECT * FROM users WHERE username='" + username + "' AND password='" + password + "';"
db.execute(sql)
```

If username is `admin` and password is `123`, the query is:
```sql
SELECT * FROM users WHERE username='admin' AND password='123';
```

But what if the attacker types **password = `' OR '1'='1`**? The query becomes:
```sql
SELECT * FROM users WHERE username='admin' AND password='' OR '1'='1';
```

Because `'1'='1'` is always true, the WHERE clause is satisfied, the query returns *all rows*, and the app likely treats that as "successful login."

### 6.3 What SQLi can do

| Attack | What attacker can do |
|---|---|
| **Authentication bypass** | Login as any user without knowing password |
| **Data extraction** | `' UNION SELECT credit_card FROM payments --` |
| **Data modification** | `'; UPDATE users SET role='admin' WHERE id=1; --` |
| **Data destruction** | `'; DROP TABLE users; --` (the famous "Bobby Tables" XKCD) |
| **Database fingerprinting** | Find DB type and version to launch precise follow-up exploits |

### 6.4 Real-world SQLi disasters

- **Sony Pictures (2011)** — SQLi exposed 77 million PlayStation Network accounts.
- **TalkTalk (2015)** — SQLi led to 4 million customer records leaking; a 17-year-old was convicted.
- **Heartland Payment Systems (2008)** — SQLi as the entry point; 134 million card numbers stolen.

### 6.5 Mitigations

| Mitigation | How it works |
|---|---|
| **Parameterized queries / prepared statements** | The fix. The DB pre-compiles the query template, then parameters are bound separately. SQL syntax in user input is treated as data, not code. |
| **Stored procedures** | Encapsulate queries in DB-level functions (helps if used carefully — still vulnerable if they concatenate). |
| **Input validation/sanitization** | Reject or escape suspicious characters. Defense-in-depth, not the primary fix. |
| **ORM frameworks** | Object-Relational Mapping libraries (Hibernate, SQLAlchemy, Django ORM, Entity Framework) generate parameterized queries automatically. Developers interact with objects/methods, not raw SQL strings. |
| **Least-privilege DB account** | If your web app's DB user can only `SELECT` from one table, the damage from a successful SQLi is bounded. |
| **WAF (Web Application Firewall)** | Detects and blocks known SQLi patterns at the network edge. Not a substitute for fixing the code. |

#### Parameterized query example (the right way)

```javascript
// Safe
sql = "SELECT * FROM users WHERE username = ? AND password = ?;"
db.execute(sql, [username, password])
```

The `?` placeholders are filled in *after* parsing. Even if `password = "' OR '1'='1"`, the database treats it as one literal string, not SQL syntax.

> **Intuition: ORM.** Instead of writing `"SELECT * FROM users WHERE id = " + userId`, you write `User.findById(userId)`. The library handles the SQL safely behind the scenes. You can't make a SQL injection mistake if you never write SQL.

### 6.6 Exam Takeaways

- SQLi = user input gets parsed as SQL code instead of data.
- Classic payload: `' OR '1'='1` to bypass auth.
- Fix #1: **Parameterized queries** (a.k.a. prepared statements).
- Fix #2: **ORM frameworks** abstract SQL away.
- Defense-in-depth: validate input, principle-of-least-privilege DB account, WAF.

---

## 7. CROSS-SITE SCRIPTING (XSS)

### 7.1 The intuitive picture

Imagine a school bulletin board where anyone can pin a note. One student pins a note that reads: "Anyone who reads this, hand your wallet to person X." Most students realize this is absurd. But what if the bulletin board were a magic one that compelled readers to do whatever it said? That's a browser displaying HTML.

The browser **executes** code that arrives as part of a web page. If user-submitted content is inserted into a page without escaping, an attacker can submit `<script>...</script>` and every user who later views that page runs the attacker's JavaScript.

### 7.2 What "running attacker JS in your browser" lets the attacker do

- **Steal cookies / session tokens** — `document.cookie` → exfiltrate to attacker.
- **Hijack the session** — log in as the victim.
- **Read keystrokes** in form fields.
- **Redirect** the user to a phishing page.
- **Make API calls** as the user (the JS runs with the user's credentials).
- **Mine cryptocurrency** in the victim's browser.
- **Show fake login dialogs** to phish credentials.

### 7.3 The three flavors of XSS

| Type | Where the script lives | Trigger | Example scenario |
|---|---|---|---|
| **Stored (Persistent) XSS** | Server's database (e.g., a comment) | Any user who views the page | Forum post with `<script>` tag in it |
| **Reflected XSS** | Embedded in a URL parameter | Victim clicks a malicious link | `https://site.com/search?q=<script>...</script>` — server reflects `q` into the page |
| **DOM-based XSS** | Entirely client-side. Script in URL is read by JS and inserted into DOM | Vulnerability in client JS, not server | `document.body.innerHTML = location.hash` then attacker sends `https://site.com/#<img onerror=...>` |

### 7.4 Vulnerable example (from PDF)

```html
<p>User comment: <span id="comment"></span></p>
<script>
  let userInput = "<user_input>";
  document.getElementById("comment").innerHTML = userInput;
</script>
```

If `userInput = "<img src=x onerror=alert('hacked')>"`, the browser inserts the tag into the DOM. The `<img>` fails to load `x`, fires `onerror`, and the attacker's JS runs.

> **Why `innerHTML` is dangerous:** it parses the string as HTML markup, including `<script>` tags and event-handler attributes. Use `textContent` instead — that inserts the string as plain text, no HTML parsing.

### 7.5 Mitigations

| Mitigation | What it does |
|---|---|
| **Output encoding (escaping)** | When inserting user data into HTML, replace `<` with `&lt;`, `>` with `&gt;`, `"` with `&quot;`. Browser will display them as text, not interpret them. |
| **Use `textContent` not `innerHTML`** | The browser doesn't parse HTML when assigning to `textContent`. |
| **Input validation** | Reject obviously malicious input on the server (defense-in-depth). |
| **Content Security Policy (CSP)** | An HTTP header (`Content-Security-Policy: default-src 'self'`) telling the browser "only run scripts from these origins, and never run inline scripts." Even if XSS sneaks in, the browser refuses to execute. |
| **HttpOnly cookies** | Marks session cookies inaccessible to JavaScript (`document.cookie` can't read them). Even with XSS, the attacker can't steal the session token. |
| **Framework defaults** | Modern frameworks (React, Angular, Vue) auto-escape by default — `{userInput}` in JSX is safe. You'd have to explicitly do `dangerouslySetInnerHTML` to be vulnerable. |

> **Intuition: CSP.** It's like a building manager telling every elevator: "only stop at floors I have on this approved list. Anyone trying to reach an unlisted floor — refuse." The browser becomes a strict enforcer of where code is allowed to come from.

### 7.6 Exam Takeaways

- XSS = injecting JS into a webpage that runs in another user's browser.
- Three types: **Stored / Reflected / DOM-based**.
- Mitigations: **output encoding, CSP, HttpOnly cookies, input validation**.
- The browser's same-origin policy doesn't save you — XSS-injected scripts run *as if* from the legitimate origin.

---

## 8. ZERO-DAY EXPLOITS

### 8.1 What "zero-day" means

A **zero-day** vulnerability is one that the **vendor doesn't know about (or hasn't patched yet)**. The defenders have had **zero days** to prepare a fix. Attackers who possess a zero-day have an enormous advantage — there is no patch to download.

### 8.2 Zero-day lifecycle

```
1. Attacker discovers bug (vendor unaware)
2. Attacker writes exploit code
3. Attacker uses it in the wild — or sells it on a black/grey market
4. Eventually, defender (security researcher, vendor, or victim's incident response team) discovers the attack
5. Vendor develops & releases a patch (the bug is now "n-day" — no longer zero-day)
6. Race to patch — attackers exploit unpatched systems before users update
```

### 8.3 The economics

Zero-days are valuable — well-functioning iOS or Chrome zero-days sell for **\$1M+ on legitimate brokers (Zerodium, etc.) and even more on black markets**. Nation-states stockpile them for offensive cyber operations.

### 8.4 Famous example: Stuxnet (2010)

- Discovered targeting **Iranian nuclear facilities**.
- Used **four zero-day vulnerabilities** in Windows simultaneously — extraordinary.
- Targeted Siemens SCADA systems controlling uranium centrifuges.
- Caused centrifuges to spin at destructive speeds while showing operators normal readings.
- First widely-known **cyber-physical weapon** (designed to cause physical damage, not just steal data).
- Believed to be a U.S./Israel joint operation.

**Takeaway:** Stuxnet showed that cyberattacks can have kinetic, real-world consequences. It marked the start of modern cyber warfare.

### 8.5 Other notable zero-days

- **Heartbleed (2014)** — OpenSSL bug allowed reading server memory, including private keys.
- **EternalBlue** — NSA-developed Windows exploit, leaked by Shadow Brokers, weaponized into WannaCry/NotPetya.
- **Log4Shell (2021)** — JNDI injection in the Log4j logging library; one log line could trigger remote code execution. Affected millions of Java apps.

### 8.6 Mitigations

You can't patch what you don't know about, so zero-day defense is about **reducing impact and detection time**:

| Mitigation | How it helps |
|---|---|
| **Continuous monitoring & anomaly detection** | Detect the attack mid-execution by spotting unusual behavior |
| **Layered/defense-in-depth security** | Even if one layer is bypassed, others may stop attack progression |
| **Rapid patch management** | Once a patch exists, deploy it within hours, not weeks |
| **Application sandboxing** | Limit what an exploited process can do (e.g., Chrome's renderer sandbox) |
| **Threat intelligence feeds** | Subscribe to feeds that share newly-discovered attacks |
| **Bug bounty programs** | Pay researchers to find and disclose bugs before attackers do |
| **EDR (Endpoint Detection & Response)** | Modern AV-on-steroids that tracks process behavior, not just signatures |

### 8.7 Exam Takeaways

- Zero-day = unknown / unpatched vulnerability.
- Defense ≠ patch (you don't have one). Defense = monitoring, layered security, sandboxing, rapid response.
- Stuxnet (2010) used 4 zero-days, attacked nuclear centrifuges, first cyber-physical weapon.

---

## 9. WEAK AUTHENTICATION & PASSWORD MANAGEMENT

### 9.1 What goes wrong

- **Weak passwords** — `password123`, `admin`, `qwerty`. Easily guessed.
- **Default credentials** — vendor-shipped username/password never changed (huge problem in IoT).
- **No multi-factor authentication** — password alone is the only barrier.
- **Insecure storage** — passwords stored in plaintext, or with reversible encryption, or with weak hashing (MD5, SHA1 with no salt).
- **No rate-limiting** — brute-force attempts allowed unlimited.
- **Reused credentials** — users reuse passwords across services; one site breach → all their accounts compromised.

### 9.2 Two attack patterns

- **Brute force** — try every possible password. Defeated by rate-limiting, account lockout, and long random passwords.
- **Credential stuffing** — take leaked credentials from one breach, try them against other sites. Defeated by unique passwords per service + MFA.

### 9.3 The right way to store passwords

You should **never** store passwords. You store a one-way transformation that lets you verify a password without knowing it.

```
hash = HashFunction(salt + password)
store (salt, hash) in DB
```

When the user logs in:
```
re-compute hash with stored salt → compare to stored hash
```

#### Why salt?

Without salt, two users with the same password have the same hash, and an attacker with a stolen DB can use **rainbow tables** (precomputed `hash → password` lookups) to crack thousands of accounts at once.

A **salt** = a random per-user value mixed with the password before hashing. So:
```
Alice: hash = H("alice_salt_xyz" + password)
Bob:   hash = H("bob_salt_abc" + password)
```

Even if both used the password `Summer2024!`, their hashes differ. Rainbow tables become useless — attacker would need a unique table per salt.

> **Intuition for salt:** A salt is unique seasoning added to each user's password "stew" before cooking (hashing). Even if two users dump in the same potato, the seasoning makes the resulting stews look completely different. An attacker who has a recipe book of "stew → potato" mappings can't use it without knowing each user's seasoning.

#### Why a slow hash?

Modern password hashing functions (**bcrypt, scrypt, Argon2**) are **deliberately slow** — they take ~100ms per hash on commodity hardware. For an honest login this is imperceptible. For an attacker trying billions of guesses, it makes brute force orders of magnitude harder.

❌ Don't use: MD5, SHA1, plain SHA-256 (too fast).
✅ Use: **Argon2id** (modern), **bcrypt**, **scrypt**, **PBKDF2** (older, still acceptable).

#### Optional: pepper

A **pepper** = an additional secret value, *not stored in the DB*, mixed into the hash. If the DB leaks (but the pepper doesn't), even a slow hash can't be cracked. Salt is per-user and stored alongside the hash; pepper is global and stored elsewhere (e.g., in code or HSM).

### 9.4 Multi-Factor Authentication (MFA)

The principle: **something you know + something you have + something you are.**
- **Know:** password, PIN.
- **Have:** phone, hardware token, smart card.
- **Are:** fingerprint, face, iris.

A second factor means even a leaked password is not enough.

**MFA factor types (best to worst):**
1. **Hardware tokens (FIDO2/WebAuthn)** — phishing-proof, gold standard.
2. **TOTP authenticator apps** (Google Authenticator, Authy, 1Password) — strong and offline.
3. **Push notifications** (Duo, Okta Verify) — convenient but vulnerable to "MFA fatigue" attacks.
4. **SMS codes** — better than nothing but vulnerable to SIM-swap attacks. Avoid for high-value accounts.

### 9.5 Mitigations summary

| Mitigation | Does what |
|---|---|
| Strong password policy | Minimum length, complexity (or, modern view: long passphrases > short complex passwords) |
| Multi-Factor Authentication | Adds a second factor beyond password |
| Salted, slow hashing | Stops mass cracking after DB breach |
| Account lockout / rate limiting | Stops online brute force |
| Password manager | Lets users have unique strong passwords without remembering them |
| Breach detection | Cross-check user passwords against haveibeenpwned-style services |
| Periodic credential rotation | (Modern thought: only rotate when there's evidence of compromise — forced rotation makes users pick worse passwords) |

### 9.6 Exam Takeaways

- Bad: plaintext, MD5, no salt, no MFA.
- Good: Argon2id / bcrypt / scrypt + per-user salt + MFA + rate limiting.
- Salt prevents rainbow-table attacks; slow hash prevents mass brute force.
- MFA: something you know + have + are.

---

## 10. LAYER-BY-LAYER SECURITY: THE OSI LENS

Before diving into PDF 2's content, here's the mental model.

### 10.1 The OSI / TCP-IP stack reminder

```
Layer            What lives here              Security tech
─────────────────────────────────────────────────────────────
7. Application   HTTP, SMTP, DNS, SSH         HTTPS, S/MIME, PGP, OAuth, JWT
                                              (App-layer firewalls / WAFs)
4. Transport     TCP, UDP                     TLS / SSL
3. Network       IP                           IPsec, VPN, packet filters
2. Data Link     Ethernet, Wi-Fi              WPA2/3, MACsec, 802.1X
1. Physical      cables, radio                Physical security, faraday cages
```

### 10.2 The big idea: every layer needs its own defense

- TLS protects what's INSIDE the TCP segment, but does nothing about the routing of IP packets.
- IPsec protects entire IP packets but doesn't understand HTTP-level attacks.
- Application security (parameterized queries, etc.) doesn't help if your link layer is sniffed.

> **Intuition:** A bank vault has a door, a lock on each safe-deposit box, an alarm system, and a guard. Each defends against a different kind of attack. Network security works the same way: **defense in depth.**

### 10.3 Where each Unit-3 topic plugs in

- Buffer overflow / SQLi / XSS → application layer (and the *code* there).
- TLS → transport layer.
- IPsec, VPNs, firewalls → network layer.
- IDS/IPS → spans multiple layers.

---

## 11. APPLICATION LAYER SECURITY

### 11.1 Why is application-layer security needed?

The **application layer** is where end users interact with software directly. It's also where the most exposed surface lives. The PDF lists six reasons this layer needs special attention:

1. **Direct User Interaction** — browsers, email clients, mobile apps. Vulnerabilities here are easily exploited because attackers can send crafted inputs straight to the application.
2. **Sensitive Data Handling** — credentials, credit cards, personal info live in app-layer protocols.
3. **Common Attack Surface** — most internet-facing attacks (SQLi, XSS, RCE) target this layer.
4. **Authentication & Authorization** — verifying *who you are* and *what you're allowed to do* happens here.
5. **Compliance Requirements** — GDPR (privacy in EU), HIPAA (health records), PCI-DSS (payment cards) all require app-layer controls.
6. **Session Management** — keeping a user logged in safely across requests is an app-layer responsibility.

### 11.2 Goals of Application-Layer Security

- Secure communication between end-user applications.
- Ensure data **confidentiality, integrity, authenticity**.
- Defend against application-specific attacks (XSS, SQLi, CSRF, etc.).

### 11.3 Key Protocols & Techniques

| Protocol | What it does |
|---|---|
| **HTTPS** | HTTP over TLS. The lock-icon protocol. Makes web browsing private. |
| **S/MIME (Secure / Multipurpose Internet Mail Extensions)** | Encrypts and signs email at the message level using X.509 certificates. |
| **PGP / OpenPGP / GPG (Pretty Good Privacy)** | Encrypts/signs email with a "web of trust" model rather than CAs. |
| **OAuth 2.0** | Delegated authorization. Lets a third-party app access your data without giving it your password. ("Login with Google" button.) |
| **OpenID Connect (OIDC)** | An identity layer on top of OAuth 2.0 — adds standardized authentication (who is the user?). |
| **JWT (JSON Web Tokens)** | A signed token format used by OAuth/OIDC for representing user identity claims. |
| **WAF (Web Application Firewall)** | App-layer firewall that inspects HTTP and blocks attacks like SQLi. |

### 11.4 OAuth 2.0 in one paragraph

OAuth lets a service (e.g., a cool new photo-printing app) request limited access to your data on another service (e.g., your Google Photos) without you giving the photo app your Google password. The flow:
1. App redirects you to Google's login.
2. You log in to Google directly and *consent* to share certain scopes (e.g., "read photos").
3. Google redirects you back to the app with an **authorization code**.
4. The app exchanges that code for an **access token**.
5. The app uses the token to call Google APIs on your behalf.

The app **never sees your password**, and the token can be revoked or scoped narrowly.

### 11.5 JWT (JSON Web Token) basics

A JWT is three Base64-encoded JSON parts joined by dots:
```
header.payload.signature
```
- **Header:** algorithm and type (e.g., `{"alg":"HS256","typ":"JWT"}`).
- **Payload:** claims (`{"sub":"alice","exp":1735689600,"role":"admin"}`).
- **Signature:** HMAC or RSA signature over `header.payload`, signed with the server's secret/private key.

The server can verify the signature without DB lookup → fast, stateless authentication.

> **Pitfall:** if the server allows `alg: none` (an old vulnerability), an attacker can submit a JWT with no signature and the server will trust it. Always pin allowed algorithms.

### 11.6 Session Management Best Practices

- **Regenerate session IDs after login** (prevents session-fixation attacks).
- **Use cookie flags:** `Secure` (HTTPS-only), `HttpOnly` (JS can't read), `SameSite=Lax/Strict` (prevents CSRF).
- **Set short expirations** for sensitive sessions and require re-auth for critical actions.
- **Invalidate sessions on logout server-side**, not just delete the client cookie.

### 11.7 Threats Application-Layer Security Prevents

Per the PDF: **data theft, phishing (partially), session hijacking, XSS, SQL injection.**

### 11.8 Benefits

- Trust between users and services.
- Protects from data breaches & reputation damage.
- Enables secure digital transactions.
- Forms the **first line of defense** in defense-in-depth.

### 11.9 Exam Takeaways

- App-layer = where users meet code. Highest exposure.
- Goals: confidentiality, integrity, authenticity.
- Protocols: HTTPS, S/MIME, PGP, OAuth, OIDC, JWT, WAF.
- Compliance frameworks: GDPR, HIPAA, PCI-DSS.

---

## 12. TRANSPORT LAYER SECURITY (TLS / SSL)

### 12.1 Why is transport-layer security needed?

Without it, every byte that crosses the wire is **plaintext** — anyone in the path (Wi-Fi attacker, ISP, government, compromised router) can read or modify it. TLS provides:

1. **Data privacy / confidentiality** — encryption (only the recipient can decrypt).
2. **Protection against MITM** — certificate-based identity verification.
3. **Data integrity** — MAC + hash detect tampering.
4. **Authentication** — verifies the server (and optionally client) identity.
5. **Secure sessions** — handshake establishes ephemeral keys, key rotation, etc.
6. **Foundation for app-layer security** — HTTPS, FTPS, SMTPS all *are* their plain protocol + TLS.

### 12.2 SSL vs TLS — name confusion

- **SSL (Secure Sockets Layer)** — Netscape's original (1990s). SSL 1.0 (broken), 2.0 (broken), 3.0 (broken — POODLE attack).
- **TLS (Transport Layer Security)** — IETF rename starting at TLS 1.0 (essentially SSL 3.1).
- Current: **TLS 1.2** widely deployed, **TLS 1.3** is modern (2018, faster handshake, deprecated weak ciphers).
- "SSL" is **deprecated**. Don't use it. People still casually say "SSL" meaning TLS — but the actual protocol you should run is TLS 1.2 or 1.3.

### 12.3 What TLS provides (in security terms)

| Service | How it's achieved |
|---|---|
| **Confidentiality** | Symmetric encryption (AES, ChaCha20) on the data after handshake |
| **Integrity** | MAC (HMAC) or AEAD (e.g., AES-GCM) over each TLS record |
| **Authentication** | Server (and optionally client) certificate, signed by a trusted CA |
| **Forward secrecy** | Ephemeral Diffie-Hellman ensures even if the server's long-term key leaks later, past sessions stay encrypted |

### 12.4 The TLS Handshake (simplified, TLS 1.2)

```
CLIENT                                              SERVER
  │ ─── ClientHello ──────────────────────────────→  │
  │     (TLS version, ciphers, random, SNI)         │
  │                                                  │
  │ ←─── ServerHello ──────────────────────────────  │
  │     (chosen cipher, random)                     │
  │ ←─── Certificate ──────────────────────────────  │
  │     (X.509, signed by CA)                       │
  │ ←─── ServerKeyExchange (e.g., DH params) ──────  │
  │ ←─── ServerHelloDone ──────────────────────────  │
  │                                                  │
  │ ─── ClientKeyExchange ────────────────────────→  │
  │     (DH public, encrypted PreMasterSecret)      │
  │ ─── ChangeCipherSpec ─────────────────────────→  │
  │ ─── Finished (encrypted) ─────────────────────→  │
  │                                                  │
  │ ←─── ChangeCipherSpec ──────────────────────────  │
  │ ←─── Finished (encrypted) ──────────────────────  │
  │                                                  │
  │ ═══ Encrypted Application Data ═════════════════  │
```

**Key steps:**
1. Client says hello, lists what it supports.
2. Server picks a cipher, sends its certificate.
3. Client validates the cert (signed by trusted CA? matches the hostname? not expired?).
4. Both sides do an ephemeral **Diffie-Hellman** to derive a shared session key.
5. They switch to encrypted mode and exchange "Finished" messages to verify nothing was tampered with.
6. Application data (HTTP, etc.) flows encrypted.

> **TLS 1.3 simplification:** the handshake is reduced to **1 round-trip** (instead of 2), legacy ciphers and static-RSA key exchange are gone, all key exchanges are ephemeral by default → forward secrecy mandatory.

### 12.5 Public Key Infrastructure (PKI)

TLS server authentication relies on **certificates** that bind a public key to a hostname. The chain:

```
Root CA (trusted, embedded in your OS/browser)
       │ signs
   Intermediate CA
       │ signs
   Server cert (CN=example.com)
```

Your browser ships with a root store of ~150 trusted root CAs (DigiCert, Let's Encrypt, etc.). When you visit `https://example.com`, the server presents its certificate; your browser verifies the chain up to a trusted root.

If anyone in the chain is compromised, the whole system breaks for that domain. Real incidents: **DigiNotar (2011)** was hacked, fake `*.google.com` certs were issued, used for MITM in Iran.

**Modern defenses against bad CAs:**
- **Certificate Transparency (CT)** — all certs are publicly logged; suspicious certs are spotted.
- **HSTS (HTTP Strict Transport Security)** — site tells browser "always use HTTPS for me."
- **Certificate Pinning** — app pins a specific cert/key, refuses substitutes.

### 12.6 Threats TLS Prevents

Per the PDF: **eavesdropping, MITM attacks, session replay**.

### 12.7 Benefits of Transport Layer Security

- Confidentiality + authentication + integrity for data in transit.
- Mitigates eavesdropping & data leakage.
- Powers HTTPS, SMTPS, FTPS, SSH-style remote access.
- A critical **defense-in-depth** layer.

### 12.8 Exam Takeaways

- TLS = SSL's modern successor. SSL 3.0 and earlier are broken — don't use.
- Provides: **confidentiality, integrity, authentication**.
- Built on: **PKI (X.509 certs), cipher suites, handshake protocol**.
- Powers: HTTPS, SMTPS, FTPS.
- Prevents: eavesdropping, MITM, session replay.

---

## 13. NETWORK LAYER SECURITY (IPsec / VPN)

### 13.1 Why is network-layer security needed?

The network layer (IP) is the universal foundation of the internet. Issues:

1. **No built-in encryption** — by default, IP packets are plaintext. Anyone on the path sees source, dest, and payload.
2. **IP spoofing** — sender field is unauthenticated; an attacker can forge it.
3. **Packet sniffing** — promiscuous-mode network cards, Wi-Fi monitor mode.
4. **Replay attacks** — capture a packet, resend later (e.g., re-execute a "transfer money" command).
5. **DoS / DDoS** — network-layer floods (SYN flood, UDP amplification).
6. **Routing attacks** — BGP hijacking, route poisoning.

Encryption at higher layers (TLS) doesn't fix all of these. TLS protects payload but **not headers, not routing, not the metadata of who is talking to whom.**

### 13.2 Goals of Network-Layer Security

- Secure IP communications & routing.
- Prevent spoofing and packet tampering.
- Provide **end-to-end** or **site-to-site** secure tunnels.

### 13.3 IPsec — the network-layer crypto suite

IPsec is a set of protocols that operates **at the IP layer**, encrypting and/or authenticating each packet.

**Two protocols:**

| Protocol | What it provides |
|---|---|
| **AH (Authentication Header)** | Integrity + authentication of the entire packet (incl. headers). No encryption. |
| **ESP (Encapsulating Security Payload)** | Confidentiality (encryption) + integrity + authentication of the payload. The commonly-used one. |

**Two modes:**

| Mode | What it does | Used for |
|---|---|---|
| **Transport mode** | Only the IP **payload** is protected; original IP header preserved | Host-to-host |
| **Tunnel mode** | The entire original IP packet is encrypted + wrapped in a new IP header | Site-to-site VPNs (most common) |

#### Tunnel mode visualized

```
Original packet:    [ IP header | TCP | DATA ]

Tunnel-mode ESP:    [ NEW IP header | ESP header | encrypted{ IP header | TCP | DATA } | ESP trailer | auth ]
```

The original packet is fully encrypted and given a new outer IP header that points to the VPN gateway. An eavesdropper on the public internet sees only `gateway1 → gateway2` and a blob of ciphertext.

### 13.4 IKE (Internet Key Exchange)

Before IPsec can encrypt traffic, the two endpoints must **negotiate keys**. IKE (current version: IKEv2) handles this via an authenticated Diffie-Hellman exchange. Once keys are established, an **SA (Security Association)** is created — a one-way logical channel describing the algorithm, keys, and parameters in use.

### 13.5 VPNs in practice

- **IPsec VPN** — uses ESP in tunnel mode. Most enterprise site-to-site links.
- **SSL/TLS VPN** — uses TLS as the tunnel (e.g., OpenVPN, AnyConnect). Easier to traverse firewalls (just TCP 443).
- **WireGuard** — modern, minimal VPN protocol. Uses ChaCha20-Poly1305 + Curve25519. Faster, simpler code, easier audit. Increasingly popular.

### 13.6 Firewalls (revisit)

At the network layer, packet-filter firewalls inspect IP/port/protocol and apply rules. Modern stateful firewalls track connection state. This is also where you'd see DDoS protection and rate-limiting kick in.

### 13.7 Network Segmentation & Zoning

- **DMZ (Demilitarized Zone)** — a subnet exposed to the internet (web servers) but isolated from the internal LAN.
- **VLANs** — logical Ethernet partitions (different broadcast domains on the same physical switch).
- **Microsegmentation** — fine-grained per-workload firewalling (used in cloud / Kubernetes).
- **Zero-trust networking** — *never* trust by location; every connection is authenticated regardless of origin.

### 13.8 Threats Network-Layer Security Prevents

Per the PDF: **IP spoofing, packet sniffing, DDoS, routing attacks**.

### 13.9 Benefits of Network-Layer Security

- Confidentiality + integrity at the routing level.
- Prevents unauthorized packet inspection / tampering.
- Supports end-to-end and site-to-site secure communication.
- Forms the backbone for **enterprise VPNs**.

### 13.10 Exam Takeaways

- Network layer = IP layer. Default = no encryption.
- IPsec = the standard network-layer security suite. **AH** for integrity, **ESP** for encryption + integrity.
- **Tunnel mode** is the bread-and-butter of VPNs; **Transport mode** is host-to-host.
- IKE handles the key exchange, results in an SA.
- Network-layer security defends against IP spoofing, sniffing, DDoS, route hijacking.

---

## 14. MASTER CHEAT SHEET

### 14.1 The Five Pillars (CIA + AN)

| Pillar | One word |
|---|---|
| **Confidentiality** | Secrecy |
| **Integrity** | Trustworthy content |
| **Availability** | Uptime |
| **Authentication** | Identity |
| **Non-Repudiation** | Accountability |

### 14.2 Threats — Quick Lookup

| Threat | Layer | Primary Defense |
|---|---|---|
| Buffer overflow | App (in code) | Bounds checking, canaries, ASLR/DEP, memory-safe lang |
| SQL injection | App | Parameterized queries / ORM |
| XSS | App (browser) | Output encoding, CSP, HttpOnly cookies |
| Zero-day | Any | Defense-in-depth, monitoring, fast patching |
| Weak auth | App | Salted slow hash, MFA |
| Phishing | Human | Awareness training, MFA |
| MITM | Transport / Network | TLS, certificate pinning, HSTS |
| Eavesdropping | Network | TLS, IPsec |
| IP spoofing | Network | IPsec AH, ingress filtering |
| DDoS | Network | Rate limiting, CDN scrubbing |
| Malware/ransomware | App / OS | EDR, sandboxing, backups |
| Session hijacking | App | HttpOnly+Secure cookies, session regeneration |

### 14.3 Layer ↔ Protocol Map

| Layer | Protocols/Tech | Threats It Defends Against |
|---|---|---|
| **Application** | HTTPS, S/MIME, PGP, OAuth, OIDC, JWT, WAF | XSS, SQLi, session hijack, phishing |
| **Transport** | TLS 1.2/1.3, SSL (deprecated) | Eavesdropping, MITM, session replay |
| **Network** | IPsec (AH/ESP), VPN, firewalls | IP spoofing, sniffing, DDoS, route hijacking |

### 14.4 Vulnerability → Exploitation → Fix (one-liners)

- **Buffer overflow** = write past array → control return address → run shellcode. **Fix:** bounds check, canary, ASLR.
- **SQL injection** = unsanitized input → DB executes attacker SQL. **Fix:** parameterized queries.
- **XSS** = attacker JS in webpage → runs in victim browser. **Fix:** escape output, CSP, HttpOnly.
- **Zero-day** = unknown bug actively exploited. **Fix:** monitoring + layered security + fast patching.
- **Weak auth** = guessable / leaked passwords. **Fix:** Argon2 + salt + MFA.

### 14.5 The Two Acronym Cheats Worth Memorizing

**CIA-AN** — Confidentiality, Integrity, Availability, Authentication, Non-repudiation.

**OWASP Top 10 themes (real-world)** — Broken Access Control, Cryptographic Failures, Injection, Insecure Design, Security Misconfiguration, Vulnerable Components, Auth Failures, Software/Data Integrity Failures, Logging/Monitoring Failures, SSRF.

### 14.6 Real Incidents to Drop in an Answer

| Incident | Year | Vulnerability | Why famous |
|---|---|---|---|
| **Morris Worm** | 1988 | Buffer overflow in `fingerd` | First major Internet worm |
| **DigiNotar** | 2011 | CA breach | Showed PKI's single-point trust risk |
| **Heartbleed** | 2014 | OpenSSL memory disclosure | Could leak server private keys |
| **Stuxnet** | 2010 | 4 zero-days in Windows | First cyber-physical weapon |
| **WannaCry** | 2017 | EternalBlue (SMB exploit) | Hit NHS, FedEx, etc.; ransomware-at-scale |
| **Equifax** | 2017 | Apache Struts RCE | 147M records leaked |
| **Mirai** | 2016 | Default IoT credentials | Built largest DDoS botnet of its time |
| **Log4Shell** | 2021 | Log4j JNDI injection | One log line → RCE |
| **Target** | 2013 | HVAC vendor compromise → flat network | Showed importance of segmentation |

### 14.7 Useful "If asked, say…" lines

- *"Defense in depth"* = multiple independent layers of security so a single failure doesn't compromise the whole system.
- *"Principle of least privilege"* = every component gets the minimum permissions it needs to do its job.
- *"Zero trust"* = never trust a connection based on location alone; always authenticate and authorize.
- *"Forward secrecy"* = compromising a long-term key doesn't compromise past sessions.
- *"Salting"* = adding random per-user data to a password before hashing, so identical passwords hash differently.

### 14.8 Connection map: how Unit 3 ties into Units 1 & 2

```
Unit 1 math (modular, primes, DLP)
     ↓
Unit 2 schemes (RSA, ECDSA, AES, etc.)
     ↓
Unit 3 deployment:
   ├── In TLS:    cert signing (RSA/ECDSA), key exchange (ECDHE), bulk encryption (AES-GCM)
   ├── In IPsec:  IKE (Diffie-Hellman), ESP (AES-GCM)
   ├── In JWTs:   HMAC-SHA256 / RSA / ECDSA signatures
   ├── In OAuth:  signed tokens, TLS-protected endpoints
   └── In password storage: cryptographic hashes (Argon2id)
```

Cryptography (Units 1–2) is the **engine**. Network security (Unit 3) is the **vehicle** — the engine doesn't help unless it's wired correctly into a working car with brakes, doors, and seatbelts.

---

### 🎯 Final Exam-Prep Checklist

- [ ] Can you list the **five core security objectives** (CIA-AN)?
- [ ] Can you explain a buffer overflow in 3 sentences using the "mailbox" analogy?
- [ ] Can you write the unsafe SQL query and the parameterized fix from memory?
- [ ] Can you name the three types of XSS and how they differ?
- [ ] Why is Stuxnet historically important?
- [ ] What does a salt prevent that a plain hash doesn't?
- [ ] Can you list the 6 reasons app-layer security matters (per the PDF)?
- [ ] What are AH and ESP in IPsec, and which mode is used for VPNs?
- [ ] Can you sketch a TLS handshake at a high level?
- [ ] Why are protocols like SSL 3.0 deprecated?
- [ ] What is the difference between IDS and IPS?
- [ ] What's the principle of "defense in depth" in one sentence?

If yes to all → you own Unit 3. 🛡️
