# 🍯 cowrie-honeypot

![Status](https://img.shields.io/badge/status-complete-blue)
![Platform](https://img.shields.io/badge/platform-Proxmox_VM-blue)
![Python](https://img.shields.io/badge/python-3.11-blue)
![License](https://img.shields.io/badge/license-MIT-green)
![Duration](https://img.shields.io/badge/duration-Aug_7–21_2026-lightgrey)

A medium-interaction SSH honeypot deployed on an isolated Proxmox VM. It captured and analyzed real-world attack traffic from the public internet and was built to study attacker TTPs (Tactics, Techniques, and Procedures), credential stuffing patterns, and post-entry reconnaissance behavior.

> **Project closed Aug 21, 2026** — data collection ran for exactly 2 weeks (Aug 7–21, 2026). Dashboard remains as a fully accessible live snapshot.

📊 **Dashboard (data collection closed Aug 21, 2026):** [honeypot.jakobsiudryga.dev](https://honeypot.jakobsiudryga.dev)

🔒 **Closure:** at project end the Cowrie container was stopped and its restart policy disabled, the parser cron job was removed, the router port forward was removed, and the database was trimmed to the exact Aug 7–21 collection window, so the numbers below match the dashboard.

---

## 📊 Final Data Captured
> Data collection closed: Aug 7 – Aug 21, 2026

| Metric | Count |
|---|---|
| Total Sessions | 46,347 |
| Login Attempts | 30,006 |
| Successful Logins (simulated) | 29,817 |
| Unique Source IPs | 834 |
| Unique Credential Pairs | 10,561 |
| Countries | 10+ |
| Collection Period | 15 days |
| Status | Complete |

---

## 🔧 How It Works

```
Attacker (somewhere on the internet)
↓
Eero Router (port 22 → forwards to port 2222; removed at closure)
↓
Proxmox VM 101 - cowrie container
↓
Cowrie logs sessions to cowrie.json
↓
Cron job (every 9 minutes) → parse_cowrie.py → cowrie.db (SQLite)
↓
Flask dashboard (gunicorn)
↓
CloudFlare Zero Trust Tunnel
↓
honeypot.jakobsiudryga.dev
```

---

## 🖥️ Dashboard Panels

- **01: Attempts Over Time** — login attempts grouped by day
- **02: Top Source IPs** — highest volume attacking IPs by session count
- **03: Top Credential Pairs** — most attempted username/password combos
- **04: Post-Login Commands** — commands attackers ran after receiving fake shell access
- **05: Top Countries** — attack origin by geo location lookup
- **06: Attacker Infrastructure** — cloud/hosting IPs vs residential ISPs

![Dashboard Overview](dashboard-overview1.png)
![Dashboard Overview2](dashboard-overview2.png)

---

## 🔐 Security Design

| Component | Detail |
|---|---|
| VM Isolation | Cowrie VM cannot reach trusted-core (verified by packet loss) |
| Firewall | Default-deny input policy · explicit ACCEPT for port 2222 only (honeypot listener, closed at project end) |
| Zero Trust | Dashboard published through Cloudflare Tunnel · no inbound ports opened for it, no exposed origin IP |
| Web Server | Gunicorn (production WSGI server) · no Flask debug console |
| Least Privilege | Dashboard runs as a non-root user |

---

## 🗺️ MITRE ATT&CK Mapping

| ID | Technique | Tactic | Observed |
|---|---|---|---|
| T1110.001 | Brute Force: Password Guessing | Credential Access | 30,006 attempts using breach credential lists |
| T1078.004 | Valid Accounts: Default Accounts | Initial Access | support/support, admin/admin, root/admin |
| T1082 | System Information Discovery | Discovery | `uname -s -v -n -r -m` — 19,523 executions; automated OS/kernel fingerprinting |
| T1497.001 | Virtualization/Sandbox Evasion | Defense Evasion | `echo xsec` — known honeypot detection string, 8,334 times |
| T1036.003 | Masquerading: Rename Utility | Defense Evasion | `/bin/./uname` path obfuscation to evade string-based detection |
| T1592 | Gather Victim Host Information | Reconnaissance | Systematic OS/kernel/CPU/GPU profiling before payload deployment |
| T1005 | Data from Local System | Collection | Hunting for Telegram session files and SMS-modem hardware |
| T1057 | Process Discovery | Discovery | `ps aux \| grep '[Mm]iner'` — actively scanning for existing cryptomining processes |

---

## 🔍 Key Finding: Automated Reconnaissance Script

The most sophisticated behavior captured was a **multi-stage shell script appearing 431 times**, designed to fully fingerprint the host before deploying any payload:

```bash
uname -s -v -n -r -m; nproc; lscpu | grep -i "model name"; ls /dev/ttyUSB* 2>/dev/null; ls ~/.config/Telegram* 2>/dev/null; echo xsec
```

Beyond this behavior, a significantly more advanced variant was also captured. This one performs deep system enumeration with fallback chains for every command, active shell behavior testing, and GPU detection:

```bash
export PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:$PATH
uname=$(uname -s -v -n -m 2>/dev/null || /bin/uname -s -v -n -m 2>/dev/null || busybox uname ...)
arch=$(uname -m 2>/dev/null || ... || echo "")
cpus=$(nproc 2>/dev/null || busybox nproc 2>/dev/null || grep -c "^processor" /proc/cpuinfo)
cpu_model=$(lscpu | awk -F: '/Model name/ {print $2}' ...)
gpu_info=$(lspci | grep -i vga; lspci | grep -i nvidia ...)
# + shell behavior fingerprinting, last login history, honeypot detection
```

**What each stage does:**

| Command | Purpose | MITRE Technique |
|---|---|---|
| `uname -s -v -n -r -m` | OS name, kernel version, hostname, architecture | T1082 |
| `nproc` / `grep -c "^processor"` | CPU core count — evaluating mining viability | T1082 |
| `lscpu \| grep "model name"` | CPU model with fallback chain | T1082 |
| `lspci \| grep -i nvidia` | GPU detection — cryptomining capability check | T1592 |
| `ps \| grep '[Mm]iner'` | Scan for existing mining processes on the host | T1057 |
| `ls /dev/ttyUSB*` | Checks for USB serial devices (SMS modems) | T1592 |
| `ls ~/.local/share/TelegramDesktop/tdata` | Hunts for saved Telegram session credentials | T1005 |
| `locate D877F783D5D3EF8Cs` | Searches for a specific credential artifact by hash | T1005 |
| `echo xsec` / shell behavior test | Known honeypot detection — if environment looks fake, abort | T1497.001 |

> **Why this matters:** Because this is an automated pre-payload reconnaissance answering three specific questions before committing: *Is this a real machine or a trap? Is it powerful enough to mine crypto? Does it already hold credentials worth stealing?* The fallback chains (`|| /bin/uname || busybox uname || grep /proc/cpuinfo`) show the attacker is hardening their script against non-standard environments. This suggests a well-engineered script and botnet operation, not a lone attacker simply running scripts.

![Post-Login Commands](post-login-commands.png)

---

## 🕸️ Key Finding: Distributed Scanning Fleet (TechTies Inc)

15,197 sessions attributed to TechTies Inc weren't from one host — they came from **40 distinct IPs**, confirmed via WHOIS (`org-name: TechTies Inc.`, maintainer `techties-mnt`).

| Tier | IPs | Sessions each |
|---|---|---|
| Lead node (`91.92.42.52`) | 1 | 1,445 |
| Main fleet | 14 | 772–773 |
| Secondary tier | 4 | 501–605 |
| Noise / probes | ~21 | 1–4 |

Fourteen IPs landing within a single session of each other isn't opportunistic — it's a signature of centrally-orchestrated task distribution. The lead node's first session was **Aug 18, 2026 (day 12 of 15)** — this was a late, sustained operation, not one of the first attacks.

---

## 🕵️ Key Findings

- **65% residential IPs, 35% cloud/hosting** — showing a mix of compromised home routers and VPS-based botnets
- **Aug 16 spike — ~9,498 login attempts in a single day**, concentrated almost entirely in a 12-hour window. Traced to two specific IPs — 110.173.190.221 (Primenet Global Ltd., India) and 64.235.58.29 (a Dallas, TX datacenter) — which together make up ~90% of that day's entire session volume
- **TechTies Inc (Netherlands/Germany)** — 15,197 sessions across 40 distinct IPs, confirmed via WHOIS. Not one host — a fleet: 14 IPs each logged 772–773 sessions, within a single session of each other, a signature of centrally-orchestrated task distribution. This was a late-stage operation, not an early one — the lead node's first session was Aug 18, day 12 of the 15-day collection window
- **Primenet Global Ltd. (India)** — 15,284 sessions, the single largest org by volume, but confirmed to come entirely from one IP (110.173.190.221) in a single-day burst on Aug 16 — not sustained activity. A sharp contrast to TechTies Inc, whose comparable session count was spread across a coordinated 40-IP fleet over multiple days
- **University of Education, Winneba (Ghana)** — 1,143 sessions from an academic network, indicating probably compromised institutional infrastructure
- **`echo xsec` appeared 8,334 times** — attackers actively probing for honeypot environments before deploying payloads
- **`uname` executed 19,523 times** — automated OS fingerprinting at scale across the full session window
- **Credential stuffing confirmed** — top passwords (support/support, admin/admin, root/1234) sourced from known breach databases
- **Active miner hunting** — `ps | grep '[Mm]iner'` suggests attackers probing for existing cryptomining infrastructure to hijack
- **Telegram session + SMS-modem harvesting** — full tdata path enumeration across multiple home directory patterns

---

## ⚠️ Risk Narrative

This honeypot captured attacker behavior consistent with **organized, automated botnet infrastructure**, not simple opportunistic scanning. The scale of credential spraying (30,006 attempts across 10,561 unique credential pairs), combined with active honeypot evasion and a multi-layered pre-payload reconnaissance, indicates threat actors operating with a level of sophistication that poses real risk to any exposed SSH service.

The most significant finding: a 431-count fingerprinting script hunting for Telegram sessions, SMS-modem hardware, GPU resources, and existing miner processes. This is a clear example of what these attackers actually look for, showing that they are not only seeking computing capabilities for cryptomining, but are also harvesting existing credentials whenever possible and identifying infrastructure they can repurpose. The presence of fallback command chains and active shell behavior testing shows deliberate engineering to evade detection environments. A real-world deployment of the same service, without the honeypot layer, would represent a high-probability path to credential and crypto mining infrastructure loss.

**Recommended controls:** Key-based SSH authentication only (disable password auth), MFA on all remote access, network segmentation that will isolate the internet facing services, and behavioral detection rules aligned to T1082, T1497, and T1057 activity patterns.

---

## 🛠️ Stack

| Component | Detail |
|---|---|
| Honeypot | Cowrie 3.0.12 (Docker) |
| Database | SQLite |
| Parser | Python 3 (custom) |
| Dashboard | Flask + Chart.js |
| Web Server | Gunicorn |
| Geo Enrichment | ip-api.com |
| Public Exposure | Cloudflare Zero Trust Tunnel |
| Monitoring | Uptime Kuma |
| Hypervisor | Proxmox VE 9.2.5 |

---

## 📁 Repo Structure

```
cowrie-honeypot/
├── dashboard/        Flask app (app.py) + HTML template
├── scripts/          Log parser, geo enrichment, analysis queries (queries.sql)
├── *.png             Dashboard and post-login command screenshots
└── LICENSE           MIT
```

---

## 📚 What I Learned

- Network segmentation and VM-level firewall architecture
- Real-world attacker TTP analysis mapped to MITRE ATT&CK
- Python log parsing and SQLite database design
- Production web server deployment (Gunicorn vs Flask dev server)
- Zero Trust networking with Cloudflare Tunnel
- Threat actor behavior analysis from raw log data
- Anti-evasion technique identification (T1497.001 in the wild)
- Botnet infrastructure analysis across residential and cloud ASNs
- Incident documentation and structured project closure

---

*Jakob Siudryga · Cybersecurity Student · Sacred Heart University · Part of my homelab project → [github.com/siudrygaj/homelab](https://github.com/siudrygaj/homelab)*

