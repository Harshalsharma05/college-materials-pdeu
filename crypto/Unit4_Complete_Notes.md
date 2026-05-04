# UNIT 4 — COMPLETE NOTES (Cryptography & Network Security)

## Cyber Security Terminology + DoS/DDoS + Intrusion Detection + Malware Detection + Firewalls

> **How to read this file:** Top-down. Every section has **intuition** first (the human "why"), then **mechanics** (definitions, types, mechanisms), then **examples / real-world incidents**, then **exam takeaways**. Unit 4 is a **vocabulary unit** — it's the chapter where you learn to *name and classify* every kind of attack and defense. Pair it with Unit 3 and you have the complete defender's toolbox.

---

## TABLE OF CONTENTS

0. [The Big Picture of Unit 4](#0-the-big-picture-of-unit-4)
1. [Threats — Definition and Types](#1-threats--definition-and-types)
2. [Intruders — Who They Are](#2-intruders--who-they-are)
3. [Viruses](#3-viruses)
4. [Worms](#4-worms)
5. [Malware Family Tree](#5-malware-family-tree)
6. [Denial-of-Service (DoS) Attacks](#6-denial-of-service-dos-attacks)
7. [Distributed Denial-of-Service (DDoS) Attacks](#7-distributed-denial-of-service-ddos-attacks)
8. [DoS vs DDoS — The Comparison](#8-dos-vs-ddos--the-comparison)
9. [Intrusion Detection Systems (IDS)](#9-intrusion-detection-systems-ids)
10. [IDS Detection Techniques](#10-ids-detection-techniques)
11. [IDS Response Mechanisms](#11-ids-response-mechanisms)
12. [Malware Detection & Prevention](#12-malware-detection--prevention)
13. [Firewalls — Concepts, Types, Operation](#13-firewalls--concepts-types-operation)
14. [Worked Exercise (from PDF)](#14-worked-exercise-from-pdf)
15. [Master Cheat Sheet](#15-master-cheat-sheet)

---

## 0. THE BIG PICTURE OF UNIT 4

This unit is the **defender's vocabulary list**. You won't compute much — you'll learn to **name what's attacking you and what to deploy against it**. Three logical halves:

| Half | Focus | One-liner |
|---|---|---|
| **A. Vocabulary** (Lecture 4_1) | Threats, intruders, viruses, worms, malware | What ARE the bad things? |
| **B. The DoS Family** (Lecture 4_2) | DoS, DDoS, types & prevention | What about flood attacks? |
| **C. The Defender Toolbox** (Lecture 4_3) | IDS, malware detection, firewalls | How do we fight back? |

> **Intuition for Unit 4:** Imagine you're the head of security for a digital fortress.
> - Half A teaches you to **identify the enemies** (a worm is not a virus, ransomware is not adware).
> - Half B teaches you about **siege warfare** (DoS/DDoS — overwhelming the gates).
> - Half C teaches you to **build the watchtowers and walls** (IDS spots intruders, firewalls block bad traffic, antivirus quarantines infections).

This unit also strongly connects to:
- **Unit 3 § 5–9** (software vulnerabilities) — tells you what attackers exploit *to deliver* the malware described here.
- **Unit 3 § 13** (network layer security) — firewalls live at this layer.

---

## 1. THREATS — DEFINITION AND TYPES

### 1.1 What is a "threat"?

A **threat** = any potential danger to information or systems that can result in **unauthorized access, data theft, corruption, or service disruption**.

> **Intuition:** A threat is a *possibility*, not yet an event. Fire is a threat. A burning building is an attack. A fire extinguisher is a control.

### 1.2 Threats vs. attacks vs. vulnerabilities (you'll need this lingo)

| Term | Meaning | Example |
|---|---|---|
| **Threat** | A potential event that could cause harm | A flood could drown your server room |
| **Vulnerability** | A weakness that a threat could exploit | The server room has no waterproofing |
| **Attack** | A threat actually being realized | Water enters and shorts the servers |
| **Risk** | Threat × Vulnerability × Impact | Probability × Damage of the above |
| **Control** | A safeguard that reduces risk | Move servers to a higher floor; install sensors |

### 1.3 Two operational types of threats

| Type | What attacker does | Detectability |
|---|---|---|
| **Passive Threats** | **Eavesdropping or monitoring** the system without altering it. Examples: traffic analysis, wiretapping, packet sniffing | Hard to detect (no footprints) |
| **Active Threats** | **Attempt to alter** system resources or affect operations. Examples: modification, denial of service, replay, masquerade | Easier to detect (visible effects) but more damaging |

> **Intuition:**
> - **Passive** = a spy listening at the door but not entering. They don't break anything, just learn things.
> - **Active** = an arsonist setting fire to the building. Lots of damage, easy to spot, but harder to undo.
>
> Cryptography (encryption) defends against passive threats by making eavesdropping useless. Integrity controls (hashes, signatures) defend against active threats by making tampering detectable.

### 1.4 Three "source" categories of threats

| Category | Examples |
|---|---|
| **Natural** | Earthquakes, floods, fires, hurricanes affecting physical infrastructure |
| **Human** | Hacking, phishing, social engineering, insider sabotage |
| **Environmental** | Power failure, overheating, hardware aging |

> **Why this matters:** Most CS courses obsess over "human" threats (and that's where most of this unit lives), but exam answers earn marks by showing you understand security includes **physical and environmental** factors too. A datacenter has fire suppression, redundant power, cooling — these are security controls just as much as firewalls are.

### 1.5 Exam Takeaways

- Threat = potential danger; attack = actualized threat.
- Two types: **Passive (eavesdrop)** vs **Active (alter)**.
- Three categories: **Natural / Human / Environmental**.
- Crypto defends against passive; integrity checks defend against active.

---

## 2. INTRUDERS — WHO THEY ARE

### 2.1 Definition

An **intruder** is an individual or program attempting to gain **unauthorized access** to systems or data.

### 2.2 The Three Intruder Types (memorize)

| Type | Who they are | Example |
|---|---|---|
| **Masquerader** | An **outsider** pretending to be an authorized user (steals/guesses credentials) | Hacker logs in with stolen password |
| **Misfeasor (Insider Attack)** | A **legitimate user** who misuses their access | Employee with access to HR records browses friends' salaries |
| **Clandestine User** | Gains **supervisory (root/admin) control** without authorization, often hiding their tracks | Attacker who escalates to root and edits logs to remove evidence |

> **Intuition:**
> - Masquerader = stranger wearing your uniform.
> - Misfeasor = your coworker you trusted snooping in your desk.
> - Clandestine User = an attacker who broke in *and* turned off all the security cameras.

The Misfeasor is the most dangerous statistically — **insider threats** account for a huge share of real breaches because the person already has legitimate access. They don't need to "break in."

### 2.3 Attack Techniques Intruders Use

The PDF lists three core techniques:

| Technique | What it means |
|---|---|
| **Password cracking** | Brute force, dictionary attacks, rainbow tables (defeat by salting + slow hashes — see Unit 3 §9) |
| **Privilege escalation** | A logged-in user (or compromised process) gains higher privileges than they were assigned (e.g., regular user → root) |
| **Spoofing or impersonation** | Forging an identity (IP spoofing, email spoofing, ARP spoofing, DNS spoofing) |

Other commonly asked techniques you might mention:
- **Phishing** — trick the user into giving up credentials.
- **Session hijacking** — steal session token / cookie.
- **Pass-the-hash** — use stolen password hash without cracking it.

### 2.4 Privilege Escalation in More Depth

Two flavors:
- **Vertical escalation** — gain higher-level privileges (user → admin / root). Most dangerous.
- **Horizontal escalation** — access another user's data at the same privilege level (Alice reads Bob's account).

> **Intuition:** vertical = climbing the ladder; horizontal = stealing another tenant's apartment key while staying on the same floor.

### 2.5 Exam Takeaways

- 3 intruder types: **Masquerader / Misfeasor / Clandestine User**.
- Insider threats (Misfeasor) are statistically the most damaging.
- Core techniques: **password cracking, privilege escalation, spoofing**.
- Privilege escalation = vertical (higher privileges) or horizontal (peer access).

---

## 3. VIRUSES

### 3.1 Definition

A **computer virus** is a piece of malicious code that:
1. **Attaches itself to a legitimate file or program**, and
2. **Replicates** when that infected host file is executed.

The defining trait — like a biological virus, a computer virus **needs a host** to live and spread.

> **Intuition:** A virus is a parasitic stowaway. It can't move on its own. It hitches a ride inside an infected `.exe` or document, and only "wakes up" when the host runs. Until then it's dormant.

### 3.2 Virus Characteristics

- **Requires a host file/program** (this is the key distinguishing feature from worms).
- **Spreads through user interaction** — user opens the infected file, runs the macro, plugs in the infected USB.
- Can **damage files, corrupt systems, or steal information**.

### 3.3 Lifecycle of a virus

```
1. Dormant phase   — virus exists but hasn't activated yet
2. Propagation     — replicates itself to other files/disks
3. Triggering      — a condition (date, user action) causes the payload to run
4. Execution       — the malicious payload (delete files, encrypt data, steal info, etc.)
```

### 3.4 Types of Viruses (the syllabus 4)

| Type | What it infects |
|---|---|
| **File Infector Virus** | Executable files (`.exe`, `.com`, `.dll`). Runs when user runs the program |
| **Boot Sector Virus** | The disk's boot sector (the code that runs at startup). Loads before OS, very hard to remove |
| **Macro Virus** | Macros in documents (MS Word, Excel). Spreads through document sharing — Melissa virus (1999) was the famous example |
| **Polymorphic Virus** | **Changes its own code on each infection** to evade signature-based antivirus |

#### Polymorphic vs Metamorphic

- **Polymorphic** — encrypts itself with a different key each time, so the encrypted body looks different. The decryption stub stays the same (so it can still be detected by detecting the stub).
- **Metamorphic** — actually rewrites its own instructions (different opcodes, equivalent semantics) each time. Much harder to detect.

### 3.5 Famous virus examples

- **Brain (1986)** — first MS-DOS virus. Boot sector virus from Pakistan.
- **Melissa (1999)** — macro virus. Infected Word docs, emailed itself to top 50 contacts.
- **CIH / Chernobyl (1998)** — overwrote BIOS firmware on April 26.
- **Polymorphic family:** Storm Worm, Conficker variants.

### 3.6 Exam Takeaways

- Virus = malicious code that **attaches to a host file** and replicates when host runs.
- Needs **user action** to spread (running infected file, opening macro doc).
- Four types: **File Infector / Boot Sector / Macro / Polymorphic**.

---

## 4. WORMS

### 4.1 Definition

A **worm** is a **standalone** malicious program that **replicates itself across networks**, **without needing a host file** and usually **without user interaction**.

### 4.2 Key differences from a virus (the exam favorite)

| Property | Virus | Worm |
|---|---|---|
| **Needs a host file?** | Yes | No |
| **User interaction needed to spread?** | Yes (opening the file) | No (self-propagating across the network) |
| **Spread vector** | Files (USB sticks, email attachments) | Network vulnerabilities, exposed services |
| **Primary impact** | File corruption / data theft | Network congestion + system slowdown |

> **Intuition:** A virus is a parasite — it needs a host body to live. A worm is **a self-driving bot car** — it scans the highway looking for unlocked garages, pulls in, and uses each garage as a launchpad to find more.

### 4.3 How worms spread

A typical worm:
1. Compromises a machine (often via a network vulnerability — e.g., an unpatched service).
2. From the new host, scans the local network and the internet for **other vulnerable machines**.
3. Infects each one and repeats — exponential growth.

### 4.4 Famous Worm Examples (memorize at least two for exams)

| Worm | Year | Vector | Impact |
|---|---|---|---|
| **Morris Worm** | 1988 | Buffer overflow in `fingerd` + weak passwords | Slowed down ~10% of the early internet |
| **Code Red** | 2001 | IIS web server bug | Defaced government sites |
| **SQL Slammer** | 2003 | MS SQL Server UDP bug | Doubled in size every 8.5 seconds; saturated the internet |
| **Blaster** | 2003 | Windows DCOM RPC bug | Made millions of XP machines auto-reboot |
| **ILOVEYOU** | 2000 | Email attachment with VBScript ("LOVE-LETTER-FOR-YOU.txt.vbs") | Estimated \$10B+ in damages globally |
| **WannaCry** | 2017 | Windows SMB ("EternalBlue") + ransomware payload | Hit NHS, FedEx, 200K+ machines in 150 countries |

> **Note:** ILOVEYOU is technically a **worm** that *carried* a virus payload — the line between virus and worm has always been fuzzy. WannaCry is also a hybrid: it propagates worm-style via SMB, but the payload is **ransomware**.

### 4.5 Exam Takeaways

- Worm = standalone, self-replicating, network-based.
- Differs from virus: **no host file needed, no user action needed**.
- Causes **network congestion** as a primary side effect.
- Famous: **ILOVEYOU (2000), WannaCry (2017)**.

---

## 5. MALWARE FAMILY TREE

**Malware** = umbrella term for any **malicious software** designed to damage, disrupt, or gain unauthorized access.

### 5.1 The PDF's malware taxonomy

| Type | Defining feature | Real example |
|---|---|---|
| **Virus** | Needs host file to replicate | Melissa, CIH |
| **Worm** | Standalone, self-replicating across networks | ILOVEYOU, WannaCry |
| **Trojan Horse** | Disguised as legitimate software; doesn't self-replicate | Zeus banking trojan |
| **Spyware** | Secretly monitors user activity | Keyloggers, FinSpy |
| **Adware** | Displays unwanted ads (often bundled with free software) | Browser hijackers |
| **Ransomware** | Locks files (usually with strong encryption) and demands payment | WannaCry, LockBit, Ryuk |
| **Rootkits** | Gains administrator-level access by hiding malicious processes | Sony rootkit (2005), TDL4 |

### 5.2 Trojan Horse (deeper dive)

The mythological reference: Greek soldiers hid inside a giant wooden horse "gift" to the Trojans, who wheeled it inside the city walls. At night the soldiers came out and opened the gates. A digital trojan works the same way: it disguises itself as something useful (a free game, an update, a PDF reader), and once you install it, it does something malicious.

**Crucially: a trojan does NOT self-replicate.** It relies on the user being deceived into installing it.

**Common trojan payloads:**
- **Backdoor trojan** — opens a remote-access channel for the attacker.
- **Banking trojan** — steals credentials when you log into your bank.
- **Downloader trojan** — small initial payload that pulls down other malware.
- **RAT (Remote Access Trojan)** — full remote control over your machine.

### 5.3 Spyware

Silently records:
- **Keystrokes** (keylogger).
- **Browsing history**.
- **Screenshots**.
- **Microphone / camera** (in advanced cases).

Reports back to attacker. Common path: bundled with "free" software, installed by trojans, or as a browser extension.

### 5.4 Adware

The **least harmful** category. Pops up unwanted ads, redirects search results, shows banners. Often bundled into free software ("toolbars"). Annoying, sometimes a privacy issue, occasionally a path to more malicious infection.

### 5.5 Ransomware (the modern epidemic)

How it works:
1. Trojan / phishing email gains entry.
2. Quietly **encrypts user files** with a strong cipher (AES-256 typically).
3. Pops up a ransom note: *"Pay X bitcoin within 72 hours or your data is gone forever."*
4. Sometimes also threatens to **leak the data** (double extortion).

Real-world impact:
- **Colonial Pipeline (2021)** — DarkSide ransomware shut down the largest US fuel pipeline. \$4.4M ransom paid.
- **Hollywood Presbyterian Hospital (2016)** — paid \$17K to recover patient records.
- **Costa Rica national government (2022)** — Conti gang declared "national emergency."

**Defense:** offline backups + tested restore procedures + email filtering + endpoint protection. Once encrypted, you usually can't recover without paying or having backups.

### 5.6 Rootkits — the hidden lurker

A rootkit is malware that:
1. Achieves **root / administrator privileges**.
2. **Hides its presence** from the OS — process lists don't show it, antivirus can't see its files.
3. Provides a **persistent backdoor** for the attacker.

Levels of stealth (worst → most dangerous):
- **User-mode rootkit** — modifies user-space programs (`ps`, `ls`, etc.) to hide files.
- **Kernel-mode rootkit** — modifies the OS kernel; antivirus running on the same OS can't see it.
- **Bootkit** — infects the boot loader; runs *before* the OS, sees everything.
- **Firmware/UEFI rootkit** — lives in BIOS/UEFI; survives even disk wipes.
- **Hardware rootkit** — built into a CPU or chip (theoretical, occasionally suspected in supply-chain attacks).

> **Intuition: rootkit.** Imagine a burglar who, after breaking in, replaces the security camera footage with a loop of an empty room. As long as you trust the camera, you'll never know they're there. To find a rootkit, you need a **trustworthy outside vantage point** — boot from a known-clean USB and scan the disk offline.

### 5.7 Botnets — networks of infected machines

A **botnet** = a network of compromised computers (called **zombies**) controlled by one attacker (the **botmaster**) via a **command-and-control (C2)** channel.

Used for:
- DDoS attacks (the main use — see § 7).
- Spam relays.
- Click fraud.
- Cryptocurrency mining.
- Credential-stuffing attacks.

Famous botnets: **Mirai** (IoT-based, hit DNS provider Dyn in 2016), **Emotet**, **Conficker**, **Necurs**.

### 5.8 Exam Takeaways

- Malware = any malicious software (umbrella term).
- 7 categories: **Virus, Worm, Trojan, Spyware, Adware, Ransomware, Rootkit**.
- Trojan **does not self-replicate** — relies on user deception.
- Rootkit = **stealthy + admin-level** = hardest to remove.
- Botnet = network of zombie hosts under attacker control.

---

## 6. DENIAL-OF-SERVICE (DoS) ATTACKS

### 6.1 Definition

A **DoS attack** = a single machine (or attacker) **floods a server or network with traffic** so legitimate users cannot use the service. Goal: overload the system's resources (**CPU, memory, or bandwidth**) until it crashes or becomes unusably slow.

> **Intuition:** Imagine you're trying to call a pizza place to order, but one prankster keeps redialing them every 0.1 seconds — their phone line is permanently busy. The pizza place isn't damaged, but no real customer can get through. That's DoS in a nutshell.

### 6.2 The mechanics

A DoS attack consumes one or more of:
- **Bandwidth** — pipe to the server is saturated.
- **CPU / memory** — server is so busy processing junk requests it can't process real ones.
- **Connection table slots** — server's max-connections is reached, no new logins.
- **Application logic** — sending malformed input that triggers expensive operations (e.g., a regex bomb).

### 6.3 The "single source" limitation

Because DoS comes from **one IP address**, the defense is comparatively easy:
1. **Detect** the source IP (it's spamming you).
2. **Block** it at the firewall.
3. Done.

This is why pure single-source DoS attacks are rare today. Modern attackers use **DDoS** (next section) where the source is *thousands* of IPs.

### 6.4 Common DoS attack types

These are usually called "DoS" when from one source, "DDoS" when distributed — but the **technique** is the same:

| Attack | Mechanism |
|---|---|
| **SYN flood** | Send TCP SYN packets but never complete the handshake. Server keeps half-open connections in memory until table fills |
| **Ping of Death** | Send malformed/oversized ICMP packets that crash older OSes |
| **Smurf attack** | Spoofed ICMP echoes sent to broadcast address; all hosts reply to victim |
| **UDP flood** | Spam UDP packets to random ports; victim returns "destination unreachable" until exhausted |
| **HTTP flood** | Send legitimate-looking GET/POST requests rapidly |
| **Slowloris** | Open many HTTP connections, send headers slowly, never close — exhaust connection limit |

### 6.5 Exam Takeaways

- DoS = **single source** floods target → resource exhaustion → service unavailable.
- Resources targeted: **CPU, memory, bandwidth, connection table**.
- Mitigation: detect source IP and block it.

---

## 7. DISTRIBUTED DENIAL-OF-SERVICE (DDoS) ATTACKS

### 7.1 Definition

A **DDoS attack** = the same idea as DoS, but the attack traffic comes from **many sources simultaneously**, typically a **botnet** of compromised machines (called **zombies**).

> **Intuition:** It's not one prank caller anymore. Now there's an army of 100,000 phones all dialing the pizza place at once, from all over the world. Even if you block one, 99,999 are still calling.

### 7.2 The mechanism

```
        Botmaster (attacker)
              │
              │ commands via C2 (Command & Control)
              ↓
   ┌──────────┼──────────┐
   ↓          ↓          ↓
Zombie 1   Zombie 2  ... Zombie N      (thousands or millions)
   ↓          ↓          ↓
   └──────────┼──────────┘
              ↓
         Target server (overwhelmed)
```

1. Attacker has previously infected many hosts (via worms, phishing, exploiting IoT default credentials).
2. Each zombie waits for a command from a Command-and-Control (C2) server.
3. On signal, all zombies attack the target simultaneously.
4. Even if defenders block individual IPs, the *aggregate* traffic is overwhelming.

### 7.3 Why DDoS is dramatically harder to defend against

- **Massive bandwidth** — modern DDoS attacks reach 1+ **Tbps** (terabit per second). No single server's pipe can absorb that.
- **Geographic distribution** — attackers come from every country.
- **Real-looking traffic** — application-layer DDoS uses normal HTTP requests; can't be filtered by signature.
- **Untraceable origin** — the botmaster hides behind layers of C2 infrastructure.
- **Cheap to launch** — DDoS-as-a-service (booters / stressers) sell attacks for as little as \$10/hour.

### 7.4 Three Types of DDoS Attacks (the syllabus split)

| Type | What it consumes | Example |
|---|---|---|
| **Volume-based** | **Bandwidth** of the target's pipe | UDP floods, ICMP floods, amplification attacks (DNS / NTP / Memcached reflection) |
| **Protocol attacks** | **Server resources** (state tables, sockets) | SYN flood, fragmented packet attacks, Ping of Death |
| **Application-layer attacks** | **Specific application's resources** (CPU, DB, sessions) | HTTP GET/POST flood, Slowloris, RUDY attack |

#### Volume-based example: DNS amplification

1. Attacker sends a small DNS query with a **spoofed source IP** (the victim's IP).
2. The DNS server replies with a **much larger response** to that "source" — i.e., the victim.
3. Amplification factor of ~50x: 100Mbps of attacker bandwidth → 5Gbps of attack on the victim.

Memcached amplification has reached 50,000x.

#### Protocol attack example: SYN flood

```
[Attacker]  ─SYN→  [Server]    Server allocates state, sends SYN-ACK
[Attacker]   X     [Server]    Attacker never sends ACK
                                Server holds half-open connection until timeout
[Repeat 1M times]
                                Server's SYN queue is full → refuses new connections
```
Defense: **SYN cookies** — server doesn't allocate state until ACK arrives.

#### Application-layer example: HTTP flood

Just send millions of `GET /search?q=...` requests. Each looks legitimate; the server has to do real DB lookups for each. CPU and database overwhelmed.

### 7.5 Famous DDoS Incidents

| Incident | Year | Peak | Notes |
|---|---|---|---|
| **Estonia attacks** | 2007 | (smaller) | Took down government, banks, news sites. First nation-scale DDoS |
| **Spamhaus** | 2013 | 300 Gbps | DNS amplification |
| **Dyn (Mirai)** | 2016 | 1.2 Tbps | IoT-botnet-driven; took down Twitter, Reddit, Spotify, Netflix on US East Coast |
| **GitHub** | 2018 | 1.35 Tbps | Memcached amplification |
| **Cloudflare** | 2022 | 26 million RPS | HTTP/2 application-layer attack |
| **Google** | 2023 | 398 million RPS | HTTP/2 "Rapid Reset" zero-day |

### 7.6 DDoS Prevention & Mitigation Techniques

The PDF lists four; here's the broader picture:

| Technique | What it does |
|---|---|
| **IDS / IPS** | Detect known DDoS patterns and trigger response |
| **Firewalls + rate limiting** | Block obvious attack signatures; cap requests per IP per second |
| **Traffic filtering / scrubbing services** | Specialized providers (Cloudflare, Akamai, AWS Shield, Arbor) reroute traffic through their network, "scrub" attacks, deliver only clean traffic to your server |
| **Load balancing & redundancy** | Spread load across many servers; auto-scale up under attack |
| **Anycast** | Same IP advertised from many locations — attack is naturally absorbed across the world |
| **CAPTCHAs** | Force suspected bots to solve a challenge before full request |
| **Blackholing / sinkholing** | When attack is overwhelming, drop ALL traffic to the targeted IP (last-resort) |
| **BCP 38 / ingress filtering** | ISPs filter spoofed source addresses at the edge — would prevent amplification attacks if widely deployed |

> **Intuition: scrubbing.** Imagine a bouncer who pre-screens 100,000 incoming guests on the sidewalk and only lets in the 10,000 that look real. The club inside never feels the load of the rejects.

### 7.7 Exam Takeaways

- DDoS = **distributed** DoS via a **botnet of zombies**.
- Three types: **Volume-based / Protocol / Application-layer**.
- Mitigation: IDS, firewalls + rate limiting, scrubbing services, load balancing.
- Famous: **Mirai/Dyn (2016) 1.2 Tbps; GitHub (2018) 1.35 Tbps**.

---

## 8. DoS vs DDoS — THE COMPARISON

This table is a near-guaranteed exam question. **Memorize all four rows.**

| Feature | DoS | DDoS |
|---|---|---|
| **Origin** | **Single attacker** (one IP) | **Multiple attackers** (botnet of zombies) |
| **Complexity** | Easier to detect & block | Harder to trace and mitigate |
| **Power** | Limited impact | Massive, large-scale disruption |
| **Cost** | Less costly to launch | Requires control of many devices (or paying for booter services) |

### 8.1 Common one-line summaries you can use

- *"DDoS is DoS with the attack distributed across thousands of compromised hosts (a botnet), making it dramatically harder to trace and mitigate."*
- *"DoS exhausts a server's resources from one source; DDoS does the same from many, defeating per-IP blocking."*

---

## 9. INTRUSION DETECTION SYSTEMS (IDS)

### 9.1 Definition

An **Intrusion Detection System (IDS)** is a security system designed to **detect and respond to potential threats, attacks, or suspicious activities** in a network or system. It monitors **traffic, logs, and behavior patterns** to identify malicious activities.

> **Intuition:** A firewall is the **wall** around the castle. An IDS is the **watchtower with sentries**. The wall stops what shouldn't get in. The watchtower sees what's already inside (or trying to climb over) and raises the alarm.

### 9.2 IDS vs IPS — the one-letter difference (already in Unit 3, recap)

| | IDS | IPS |
|---|---|---|
| Action | **Detects** and alerts | **Detects + blocks** |
| Mode | Passive (off to the side) | Active (in the data path) |
| Risk | Cannot block attacks in progress | Can accidentally block legitimate traffic if it false-positives |

### 9.3 Objectives of an IDS (per the PDF)

1. **Detect unauthorized access** to network resources.
2. **Monitor network traffic** for signs of malicious activity.
3. **Generate alerts** for potential security breaches.
4. **Log events** for later investigation and forensic analysis.
5. **Prevent or limit damage** by taking action based on detected threats (advanced IDS / IPS).

### 9.4 Types of IDS

There are **two primary types** based on **where the IDS sits**:

#### Network-based IDS (NIDS)

- Monitors **network traffic** (packets flowing on the wire).
- Placed at **strategic points** like network perimeters, between subnets, or behind the firewall.
- **Best for detecting:** Denial of Service (DoS), port scanning, buffer overflow exploits — anything visible in network traffic.
- Cannot see inside encrypted traffic (TLS, VPN).

#### Host-based IDS (HIDS)

- Monitors **a single host** (a server or workstation).
- Looks at: **system files, logs, registry changes, running processes, unusual application behavior**.
- **Best for detecting** attacks that bypass network defenses — e.g., **rootkits, privilege escalation, insider misuse**.
- Sees activity even if traffic was encrypted on the wire (since the host already decrypted it).

#### Block diagram (placement)

```
                    ┌──────────────────────────────┐
                    │       Internal Network        │
   ┌──────┐         │                                │
   │      │         │   ┌────────┐    ┌────────┐    │
   │ The  │         │   │  Host  │    │  Host  │    │
   │ Big  │  ─────→ │   │ +HIDS  │    │ +HIDS  │    │
   │ Bad  │         │   └────────┘    └────────┘    │
   │ ‑Net │         │                                │
   │ aka  │  ───→ ┌─┴─┐                              │
   │ The  │       │NIDS│ at perimeter                │
   │ Inter│       └─┬─┘                              │
   │ -net │         │   ┌────────┐                   │
   │      │         │   │  Host  │                   │
   └──────┘         │   │ +HIDS  │                   │
                    │   └────────┘                   │
                    └──────────────────────────────┘
```

NIDS sees all traffic crossing the perimeter; each HIDS watches its own host.

### 9.5 NIDS vs HIDS — quick compare

| Property | NIDS | HIDS |
|---|---|---|
| Scope | Whole network segment | One machine |
| Sees encrypted traffic? | No | Yes (after decryption on host) |
| Detects rootkits? | No | Yes |
| Detects DoS? | Yes | Limited (sees only traffic to itself) |
| Resource cost | One device watches many hosts | Per-host overhead |
| Bypass risk | Tunnels, encryption | Compromise of host disables HIDS |

**Smart deployment:** use **both**. Defense in depth.

### 9.6 Exam Takeaways

- IDS = security system that **monitors** for threats and **alerts**.
- Two primary types: **NIDS (network-wide, perimeter)** and **HIDS (single-host, deep)**.
- NIDS catches DoS, port scans, exploits; HIDS catches rootkits, insider misuse, post-decryption activity.
- For coverage, **deploy both**.

---

## 10. IDS DETECTION TECHNIQUES

How does the IDS *decide* something is suspicious? Three techniques:

### 10.1 Signature-based Detection

**How it works:** Compare observed traffic / files / behavior to a **database of known attack signatures**.

> **Intuition:** Like a doctor looking up your symptoms in a textbook of known diseases. If your symptoms match smallpox exactly, "you have smallpox." If you have a brand-new disease never described before, the textbook can't help.

**Pros:**
- Very accurate for known threats (low false positives).
- Fast (just pattern matching).

**Cons:**
- **Cannot detect zero-day attacks or new variants.**
- Signature database needs constant updates.
- **Polymorphic / metamorphic malware** evades signatures by changing each instance.

**Example:** "Any TCP packet containing the byte sequence `0x90 0x90 0x90 ... shellcode_X`" → known buffer-overflow exploit.

### 10.2 Anomaly-based Detection

**How it works:** Learn what **"normal" behavior** looks like, then alert on **deviations** from that baseline.

> **Intuition:** Like a doctor who knows YOUR specific normal — heart rate, sleep patterns, mood. If you suddenly start sleeping 16 hours/day, they investigate, even without knowing what disease it might be.

**Steps:**
1. **Training phase:** observe traffic / system behavior for days/weeks. Build a statistical profile.
2. **Detection phase:** flag activity that deviates substantially from the profile.

**What "anomaly" can mean:**
- Sudden spike in outbound traffic (data exfiltration).
- Login at 3 AM from an unusual country.
- A user accessing files they've never accessed before.
- Process spawning unusual child processes.

**Pros:**
- **Can detect unknown / zero-day attacks** by their behavioral fingerprint.
- Doesn't depend on having seen the attack before.

**Cons:**
- **Higher false positive rate** — legitimate-but-unusual activity also flags.
- Requires careful baseline tuning.
- Vulnerable to **slow drift** — attacker performs the malicious action gradually, so it never crosses the anomaly threshold.

### 10.3 Hybrid Detection

**How it works:** Combine **both** signature-based and anomaly-based methods.

- Use **signatures** to catch known threats with high accuracy.
- Use **anomaly** detection to catch novel ones.
- **Modern IDS solutions** (Snort with anomaly modules, Zeek/Bro, Suricata, commercial NDR products) overwhelmingly use this hybrid model.

> **Intuition:** Belt and suspenders. Signature catches what's in the textbook; anomaly catches anything weird. Together they cover both axes.

### 10.4 Comparison Table

| Property | Signature-based | Anomaly-based |
|---|---|---|
| Detects known threats | ✅ (high accuracy) | ✅ |
| Detects unknown / zero-day | ❌ | ✅ |
| False positives | Low | Higher |
| Needs training period | No (just sig DB) | Yes |
| Effectiveness vs. polymorphic malware | Low | Medium-high |

### 10.5 Exam Takeaways

- **Signature-based** = matches known patterns. Accurate for known, blind to new.
- **Anomaly-based** = learns "normal," flags deviations. Catches new, more false positives.
- **Hybrid** = combine both. Modern industry standard.

---

## 11. IDS RESPONSE MECHANISMS

What does the IDS *do* once it detects something?

### 11.1 The three response types

| Mechanism | Action | Risk |
|---|---|---|
| **Alerting** | Send notification (email, SMS, dashboard, SIEM event) to security team | Alerts can be missed if too many; "alert fatigue" |
| **Logging** | Records the event with full context for later forensic analysis | Required for compliance + incident response |
| **Active Response** | Automatically takes action — block IP, kill process, quarantine host, terminate connection | Can disrupt legitimate traffic if false-positive |

### 11.2 IDS vs IPS in this lens

- **IDS** does only **alerting + logging** (passive).
- **IPS** does all three including **active response**.

### 11.3 Typical alert flow in a real SOC (Security Operations Center)

```
IDS detects anomaly
        ↓
Generates an alert (with severity level: low / medium / high / critical)
        ↓
Alert sent to SIEM (Splunk, ELK, QRadar, Sentinel)
        ↓
Correlated with other alerts
        ↓
Tier-1 analyst triages: false positive? real?
        ↓
If real → escalate to Tier-2 / incident response team
        ↓
Containment → eradication → recovery → lessons learned
```

### 11.4 Exam Takeaways

- 3 response types: **Alerting, Logging, Active Response**.
- IDS = alert + log; IPS = alert + log + act.
- Active response can backfire on false positives — needs careful tuning.

---

## 12. MALWARE DETECTION & PREVENTION

### 12.1 Objectives of malware detection

1. **Identify** harmful software before it causes damage.
2. **Prevent infection** by blocking malware from entering the system.
3. **Quarantine or remove** malware once detected.

### 12.2 Detection Techniques

The PDF presents **four techniques** for malware detection:

#### 1. Signature-based Detection

- Relies on a **database of known malware signatures** (file hashes, byte sequences).
- Compares files against this database.
- **Effective for known malware** but **ineffective for zero-day / polymorphic** variants.
- Powers traditional antivirus.

#### 2. Heuristic-based Detection

- Analyzes the **structure of code** to identify suspicious patterns *without* needing exact signatures.
- Looks for "this looks like malware" cues — e.g., self-modifying code, hidden API calls, unusual section layouts in `.exe`.
- Can detect **new malware variants** (because it doesn't need the exact byte sequence).
- Higher false positives than signature.

> **Intuition:** Signature says "this exact face is in our wanted poster." Heuristic says "this person's behavior looks like a thief — twitchy, casing the place."

#### 3. Behavioral-based Detection

- Monitors **runtime behavior** of programs:
  - File system changes.
  - Network activity.
  - Process injections.
  - Registry modifications.
- Identifies malicious activity by **what the program DOES**, not what it looks like.
- Great against fileless malware, scripts, polymorphic threats.
- Used by modern **EDR (Endpoint Detection & Response)** platforms.

#### 4. Sandbox Analysis

- Runs the suspicious program in an **isolated environment (sandbox)** — a virtual machine that mimics a real OS.
- Observes its behavior:
  - Does it try to encrypt files? (ransomware fingerprint)
  - Does it phone home to a suspicious IP?
  - Does it try to disable antivirus?
- If malicious, it's **flagged and never released** into the real system.

> **Intuition:** Like trying out a new employee in a fake training environment before giving them access to real data. If they try to steal during the simulation, they don't get hired.

**Sandbox evasion:** sophisticated malware **detects sandboxes** (checking for VM artifacts, sleeping for days before activating, looking for user activity). Defenders counter with realistic-looking sandboxes (mouse movement simulation, real-looking files, time acceleration).

### 12.3 Comparison

| Technique | Strength | Weakness |
|---|---|---|
| Signature | Fast, accurate for known | Blind to new / polymorphic |
| Heuristic | Catches variants of known | Higher false positives |
| Behavioral | Catches anything that ACTS bad, including fileless | Needs runtime; may detect after some damage |
| Sandbox | Safe, deep introspection | Slow; sandbox-aware malware can evade |

### 12.4 Malware Prevention Techniques

#### 1. Antivirus / Antimalware Software

- Scans files for known signatures.
- Uses heuristics + behavioral analysis.
- **Regular updates** crucial — outdated AV is mostly useless.
- Modern **next-gen AV / EDR** combines signatures, ML, behavior, and cloud reputation.

#### 2. Firewalls (network-layer prevention)

- Block unauthorized inbound/outbound traffic that could deliver or exfiltrate malware.
- **Deep packet inspection (DPI)** can detect malware payloads in HTTP traffic.
- **Application-layer filtering** blocks specific dangerous protocols.
- Egress firewall rules also block malware from "phoning home" to its C2 server.

#### 3. User Education

- The single best ROI security investment.
- Train users to:
  - Avoid suspicious links and email attachments.
  - Verify unusual requests (the CEO emailing for an urgent wire transfer is probably a phisher).
  - Report suspicious activity, not hide it.
- Regular **simulated phishing campaigns** measure and improve awareness.

#### 4. Secure Configurations

- **Disable unnecessary services** (smaller attack surface).
- **Regular OS / application updates and patches** (close known holes).
- **Principle of least privilege** — users don't need admin rights for daily work.
- **Application whitelisting** — only approved binaries can execute.
- **Disable macros** in MS Office for untrusted documents.

### 12.5 Exam Takeaways

- 4 detection techniques: **Signature / Heuristic / Behavioral / Sandbox**.
- 4 prevention pillars: **Antivirus / Firewalls / User Education / Secure Configurations**.
- Modern stack uses **all of them simultaneously** (defense in depth).

---

## 13. FIREWALLS — CONCEPTS, TYPES, OPERATION

### 13.1 Definition

A **firewall** is a network security system that **monitors and controls incoming and outgoing traffic based on predefined security rules**. It serves as a **barrier** between a **trusted internal network** and **untrusted external networks** (e.g., the Internet).

> **Intuition:** A firewall is a bouncer with a clipboard. Every packet is a person trying to enter. The bouncer reads the rule sheet ("only let in people on the guest list, dressed appropriately, between 8 PM and 2 AM") and either lets them through or turns them away.

### 13.2 Objectives of a Firewall

1. **Protect networks** from unauthorized access.
2. **Block malicious traffic** or traffic from suspicious sources.
3. **Enforce security policies** for traffic entering or leaving the network.

### 13.3 The Five Types of Firewalls (per PDF)

#### Type 1: Packet Filtering Firewall

- **The simplest type.** Inspects **individual packets** based on header fields:
  - Source / destination IP address
  - Source / destination port
  - Protocol (TCP, UDP, ICMP)
- Either **allows** or **drops** the packet based on rules.
- **Stateless** — each packet is judged independently, with no memory of context.

**Example rule:**
```
ALLOW  TCP  any → 10.0.0.5:80    # Allow HTTP to web server
DENY   TCP  any → 10.0.0.0/24:23 # Block all Telnet inbound
```

**Pros:** Very fast (just header inspection), low overhead.
**Cons:** Cannot detect attacks spread across multiple packets; cannot understand connection context; vulnerable to IP spoofing, fragmentation attacks.

#### Type 2: Stateful Inspection Firewall

- Tracks **active connections** in a **state table** and ensures incoming packets are part of a **valid session**.
- Maintains: source IP, destination IP, ports, sequence numbers, connection state (NEW, ESTABLISHED, RELATED, INVALID).
- More secure than packet filtering — knows that an inbound packet is "expected" only if there's an outbound connection it matches.

**Example:** If your computer initiated a TCP connection to `example.com:443`, return packets are allowed. An unsolicited inbound packet from `example.com:443` (without prior outbound) is dropped.

> **Intuition:** A packet-filter bouncer just checks IDs. A stateful bouncer also remembers who's already inside and only lets people LEAVE who came IN, and only lets people IN if they're plus-ones to a current guest.

#### Type 3: Proxy Firewall (Application-Level)

- Acts as an **intermediary between clients and servers**.
- Operates at the **application layer** (layer 7), so it can inspect protocols like HTTP, FTP, SMTP **deeply**.
- Two flavors:
  - **Forward proxy** — internal users go through it to reach the internet.
  - **Reverse proxy** — external users hit it before the internal server.
- Can perform:
  - **URL / category filtering** (block social media, gambling sites).
  - **Content inspection** (scan for malware in downloads).
  - **Request rewriting**.

**Pros:** Application-aware; can stop application-specific attacks. Hides internal IPs.
**Cons:** Slower than packet filters; needs a proxy per protocol; can break end-to-end encryption (interception is a privacy / trust issue).

> **Intuition: proxy.** Instead of you talking to the bank teller directly, your assistant goes to the bank, asks your question, hears the answer, and relays it back. The bank only ever sees your assistant. Slower but the assistant can also screen what you ask and what you receive.

#### Type 4: Next-Generation Firewall (NGFW)

The **modern, all-in-one** firewall. Includes:
- Stateful inspection
- Packet filtering
- Application-layer filtering
- **Deep Packet Inspection (DPI)** — looks inside the packet payload, not just headers
- **Integrated IPS** (intrusion prevention)
- **User-identity-aware** rules (rules per user, not just per IP)
- **TLS inspection** (decrypt-inspect-re-encrypt, for trusted environments)
- **Threat intelligence feeds** (auto-block known-bad IPs)

**Examples:** Palo Alto, Fortinet FortiGate, Cisco Firepower, Check Point.

#### Type 5: Web Application Firewall (WAF)

- **Specialized for HTTP / HTTPS** traffic.
- Sits in front of web applications.
- Detects and blocks application-layer attacks like:
  - **SQL injection** (Unit 3 § 6)
  - **Cross-Site Scripting (XSS)** (Unit 3 § 7)
  - **CSRF (Cross-Site Request Forgery)**
  - **OWASP Top 10** in general

**Examples:** Cloudflare WAF, AWS WAF, ModSecurity, Akamai Kona.

> **Why WAF when NGFW exists?** NGFW is general-purpose. WAF is **HTTP-specialized** with rule sets tuned specifically for web apps (signatures for SQLi, XSS, etc.). For sites with significant traffic, a dedicated WAF is more effective and easier to tune.

### 13.4 Firewall Types — comparison summary

| Type | Layer | What it inspects | Stateful? | Speed | Use case |
|---|---|---|---|---|---|
| Packet Filter | 3-4 (Network/Transport) | Headers only | No | Very fast | Basic ACLs |
| Stateful Inspection | 3-4 + state | Headers + session context | Yes | Fast | General LAN protection |
| Proxy | 7 (Application) | Full payload, app protocol | Yes | Slow | App-aware filtering, anonymization |
| NGFW | 3-7 | Everything | Yes | Fast (with hardware) | Modern enterprise edge |
| WAF | 7 (HTTP only) | Web requests / responses | Yes | Fast | Web app protection |

### 13.5 Firewall Operation Mechanisms (per PDF)

The PDF lists three operational primitives:

#### 1. Packet Filtering

- Inspects each packet of data.
- Allow or block based on rules.
- **Stateless** decision-making.

#### 2. Stateful Inspection

- Tracks the **state of active connections**.
- Filters packets according to the connection they belong to.
- **Stateful** — packet judged in context.

#### 3. Proxying

- Intercepts requests and responses between clients and servers.
- Inspects them at the application layer.
- Ensures compliance with security policies before forwarding.

> **Note:** these aren't mutually exclusive — modern firewalls (especially NGFWs) do **all three** simultaneously.

### 13.6 Firewall placement (architecture)

```
Internet  ──┬──[ Firewall ]── DMZ ──[ Firewall ]── Internal LAN
            │
            └─ external services like web/mail
```

**Common architecture: dual-firewall DMZ:**
- **Outer firewall** — facing internet, lets carefully selected traffic into the DMZ.
- **Inner firewall** — between DMZ and internal LAN, much stricter.
- **DMZ (Demilitarized Zone)** — where externally-accessible servers (web, mail, DNS) live. If breached, attackers don't directly reach the LAN.

### 13.7 What firewalls CAN'T do (very common exam point)

A firewall is **not** a complete defense:
- Doesn't stop attacks delivered over **allowed ports** (e.g., a SQLi over port 443 looks like normal HTTPS).
- Doesn't stop **insider threats** (the misfeasor).
- Doesn't stop **encrypted malicious traffic** unless TLS-inspecting.
- Doesn't stop **social engineering / phishing**.
- Doesn't stop **physical access attacks** (someone plugs a USB into a server).
- Doesn't stop **malware already inside** the network.

This is why firewalls are paired with IDS/IPS, antivirus, EDR, user training, etc. **Defense in depth.**

### 13.8 Exam Takeaways

- Firewall = network barrier between trusted and untrusted networks.
- Five types: **Packet Filter / Stateful Inspection / Proxy / NGFW / WAF**.
- Three operational mechanisms: **Packet Filtering / Stateful Inspection / Proxying**.
- Firewalls don't stop everything → must be combined with IDS/IPS, antivirus, user education.

---

## 14. WORKED EXERCISE (FROM PDF)

> **Scenario from Lecture 4_2 page 6:**
> *SecureFinance recently suffered a major operational collapse. First, their client portal was overwhelmed by a DDoS attack, where a botnet of "zombies" flooded the server with traffic. Simultaneously, an employee accidentally triggered a virus by executing a malicious file disguised as a report, which then began encrypting sensitive data.*

### Question parts and full answers

#### Q1. Identify the three specific types of malware or attacks mentioned above.

1. **DDoS attack** — botnet floods the server.
2. **Trojan Horse** — a malicious file *disguised* as a legitimate report. (The disguise is the trojan signature.)
3. **Ransomware** — the trojan's payload encrypts sensitive data and would typically demand payment.

> Side note: the PDF says "virus" but encrypting files is the behavior of **ransomware**, and the disguise-as-report is the behavior of a **trojan**. So this is best described as a **trojan that delivers ransomware**.

#### Q2. Compare the DDoS attack to a standard DoS attack in terms of origin and complexity.

- **Origin:** DoS comes from a **single attacker / single source IP**, while DDoS comes from a **botnet of multiple compromised hosts (zombies)** distributed worldwide.
- **Complexity:** DoS is **easier to detect and block** (block the one IP). DDoS is **harder to trace and mitigate** because traffic comes from thousands of legitimate-looking sources, and blocking one doesn't stop the rest.

#### Q3. Why is the file-encrypting software classified as an Active Threat rather than a Passive Threat?

- A **Passive Threat** only **monitors / eavesdrops** without altering the system (e.g., wiretapping).
- An **Active Threat** **alters system resources or affects operations** (e.g., modification, denial of service).
- The ransomware encrypts data — directly **modifying** the data and making it inaccessible. This **alters resources and disrupts operations**, fitting the definition of an Active Threat.

#### Q4. List three specific techniques used to prevent or mitigate the impact of a DDoS attack.

1. **Intrusion Detection / Prevention Systems (IDS / IPS)** — detect attack patterns and trigger countermeasures.
2. **Firewalls + rate limiting** — drop excessive traffic per source IP.
3. **Traffic filtering / scrubbing services** (e.g., Cloudflare, AWS Shield) — reroute traffic through specialized providers that absorb and clean attack traffic before it reaches the server.

(Bonus: load balancing & redundancy across servers / regions also helps absorb load.)

#### Q5. Difference between Volume-based and Application-layer DDoS attacks.

- **Volume-based attacks** consume the **bandwidth** of the target's network pipe — the target is overwhelmed by raw traffic volume (e.g., UDP floods, ICMP floods, DNS amplification).
- **Application-layer attacks** target a **specific application's resources** (CPU, database, sessions) by sending **legitimate-looking** requests that are expensive to process (e.g., HTTP GET/POST flood, Slowloris). Lower bandwidth needed but harder to filter because the requests look like normal users.

---

## 15. MASTER CHEAT SHEET

### 15.1 The Vocabulary at a Glance

| Term | One-liner |
|---|---|
| **Threat** | Potential danger to a system |
| **Vulnerability** | Weakness that a threat can exploit |
| **Attack** | Realized threat |
| **Risk** | Threat × Vulnerability × Impact |
| **Passive threat** | Monitor without altering |
| **Active threat** | Alter / disrupt |
| **Masquerader** | Outsider pretending to be authorized user |
| **Misfeasor** | Insider misusing legitimate access |
| **Clandestine User** | Gains supervisory control, hides tracks |
| **Virus** | Malicious code, attaches to host file, replicates when host runs |
| **Worm** | Standalone, self-replicating, spreads via network without host |
| **Trojan Horse** | Disguised as legitimate; doesn't self-replicate |
| **Spyware** | Secretly monitors user |
| **Adware** | Unwanted ads |
| **Ransomware** | Locks files, demands payment |
| **Rootkit** | Stealthy admin-level malware that hides itself |
| **Botnet** | Network of compromised hosts (zombies) controlled by attacker |
| **DoS** | Single-source flood attack |
| **DDoS** | Multi-source (botnet) flood attack |
| **IDS** | Detects threats, alerts |
| **IPS** | Detects + blocks |
| **NIDS** | Network-based IDS (perimeter) |
| **HIDS** | Host-based IDS (single machine) |
| **Firewall** | Network traffic filter |
| **WAF** | Web Application Firewall (HTTP-specific) |
| **NGFW** | Next-gen firewall, all-in-one |

### 15.2 Critical Comparisons

#### Virus vs Worm

| | Virus | Worm |
|---|---|---|
| Needs host file | ✅ | ❌ |
| Needs user action | ✅ | ❌ |
| Spreads via | Files / docs / USB | Network |
| Primary impact | File corruption | Network congestion |

#### DoS vs DDoS

| | DoS | DDoS |
|---|---|---|
| Origin | Single attacker | Botnet of zombies |
| Complexity | Easier to block | Harder to mitigate |
| Power | Limited | Massive |
| Cost | Low | Requires botnet |

#### NIDS vs HIDS

| | NIDS | HIDS |
|---|---|---|
| Scope | Network | Single host |
| Sees encrypted traffic? | No | Yes (after decrypt) |
| Catches DoS | ✅ | Limited |
| Catches rootkit | ❌ | ✅ |

#### Signature vs Anomaly Detection

| | Signature | Anomaly |
|---|---|---|
| Known threats | ✅ accurate | ✅ |
| Unknown / zero-day | ❌ | ✅ |
| False positives | Low | Higher |
| Needs training | No | Yes |

### 15.3 The "5 of Each" Lists Worth Memorizing

**5 Categories of Malware (the broad list):** Virus / Worm / Trojan / Spyware / Adware / Ransomware / Rootkit (this is 7, but the textbook table you should know shows all of them).

**4 Virus Types:** File Infector / Boot Sector / Macro / Polymorphic.

**3 Intruder Types:** Masquerader / Misfeasor / Clandestine User.

**3 DDoS Categories:** Volume-based / Protocol attacks / Application-layer.

**4 DDoS Mitigations (PDF list):** IDS / Firewalls + rate limiting / Traffic filtering & scrubbing / Load balancing & redundancy.

**3 IDS Detection Techniques:** Signature / Anomaly / Hybrid.

**3 IDS Response Mechanisms:** Alerting / Logging / Active Response.

**4 Malware Detection Techniques:** Signature / Heuristic / Behavioral / Sandbox.

**4 Malware Prevention Pillars:** Antivirus/Antimalware / Firewalls / User Education / Secure Configurations.

**5 Firewall Types:** Packet Filtering / Stateful Inspection / Proxy / NGFW / WAF.

**3 Firewall Operations:** Packet Filtering / Stateful Inspection / Proxying.

### 15.4 Real-World Incidents to Quote

| Incident | Year | Type | Key takeaway |
|---|---|---|---|
| **Morris Worm** | 1988 | Worm + buffer overflow | First major Internet worm |
| **Melissa** | 1999 | Macro virus | Word docs as infection vector |
| **ILOVEYOU** | 2000 | Worm via email | \$10B+ damage; weaponized social engineering |
| **SQL Slammer** | 2003 | Worm | Doubled every 8.5 sec |
| **Conficker** | 2008 | Worm | Built one of the largest botnets |
| **Stuxnet** | 2010 | Cyber-physical worm | First real-world physical damage from cyber |
| **Mirai / Dyn** | 2016 | DDoS via IoT botnet | 1.2 Tbps; took down Twitter, Netflix |
| **WannaCry** | 2017 | Worm + ransomware | Hit NHS, used EternalBlue exploit |
| **Colonial Pipeline** | 2021 | Ransomware | National-infrastructure impact, \$4.4M ransom |
| **GitHub** | 2018 | Memcached DDoS | 1.35 Tbps, largest at the time |

### 15.5 One-line "drop these in any answer" definitions

- *"Defense in depth"* — multiple, independent security controls so a single failure doesn't compromise the whole system.
- *"Principle of least privilege"* — every actor (user, process) gets the minimum permissions needed for its task.
- *"Botnet"* — a coordinated network of malware-infected hosts (zombies) used by a botmaster as a single weapon.
- *"Polymorphism"* — malware's ability to alter its code on each infection to evade signature detection.

### 15.6 Connection map (Unit 4 ↔ other units)

```
Unit 1: Math foundations
   ↓
Unit 2: Cryptosystems (RSA, AES, signatures, hashes)
   ↓ used by ↓
Unit 3: Software vulnerabilities (the bugs malware exploits)
   ↓
Unit 4: THIS UNIT
   ├── Identifying the malware (virus/worm/trojan/...)
   ├── Identifying the attack (DoS/DDoS, intrusion)
   └── Defending: IDS, AV/EDR, firewalls, user education

Encryption (Unit 1-2) appears IN ransomware (the attacker's tool)
                                AND in HTTPS / VPN / IPsec (the defender's tool)
Hashes (Unit 1-2) appear IN malware signatures (the AV's tool)

Unit 3 § 5 (buffer overflow)        ↔ Unit 4 § 4 (worms exploiting them)
Unit 3 § 6 (SQL injection)          ↔ Unit 4 § 13 (WAF blocks it)
Unit 3 § 8 (zero-day)               ↔ Unit 4 § 10 (anomaly-based detection)
Unit 3 § 9 (weak auth)              ↔ Unit 4 § 2 (masquerader)
Unit 3 § 13 (firewalls overview)    ↔ Unit 4 § 13 (deep dive)
```

---

### 🎯 Final Exam-Prep Checklist

- [ ] Can you explain the difference between **passive and active threats** in one sentence each?
- [ ] Can you name the **three types of intruders** and give one example of each?
- [ ] Can you list the **four types of viruses** in the PDF?
- [ ] What's the **single defining difference between a virus and a worm?**
- [ ] Can you list **at least 5 types of malware** with one-line descriptions?
- [ ] Can you fill out the **DoS vs DDoS comparison table** from memory?
- [ ] Can you name the **three types of DDoS attacks** and give an example of each?
- [ ] What's the difference between **NIDS and HIDS**?
- [ ] Can you compare **signature-based vs anomaly-based detection**?
- [ ] What are the **three IDS response mechanisms**?
- [ ] Can you list the **four malware detection techniques**?
- [ ] Can you list and briefly describe the **five types of firewalls**?
- [ ] What does a firewall **NOT protect against**?
- [ ] Can you answer the SecureFinance exercise word-for-word?

If yes to all → you own Unit 4. 🛡️
