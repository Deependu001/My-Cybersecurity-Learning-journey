#  Reconnaissance in Cybersecurity


> "The quieter the reconnaissance, the more dangerous the attack."

Reconnaissance (Recon) is the information gathering phase of cybersecurity and penetration testing. It is the foundation of every successful security assessment, red team operation, bug bounty hunt, and real-world cyber attack.

The main goal of reconnaissance is to gather as much information as possible about a target before attempting exploitation.

---

# Table of Contents

1. Introduction
2. Types of Reconnaissance
3. Passive Reconnaissance
4. Active Reconnaissance
5. Recon Workflow
6. Common Tools
7. Practical Examples
8. Important Notes
9. Conclusion

---

# Introduction

Reconnaissance is the process of collecting information about:
- Domains
- Networks
- Employees
- Technologies
- Servers
- APIs
- Applications
- Open Ports
- Hidden Assets

This helps security professionals:
- Understand the attack surface
- Identify vulnerabilities
- Map infrastructure
- Discover exposed services
- Plan further testing

Recon is usually the **first phase** of ethical hacking.

---

# Types of Reconnaissance

Reconnaissance is mainly divided into two categories:

| Type | Description |
|---|---|
| Passive Reconnaissance | Gathering information without directly interacting with the target |
| Active Reconnaissance | Directly interacting with the target to gather technical details |

---

# Passive Reconnaissance

Passive reconnaissance involves collecting publicly available information without touching the target infrastructure directly.

This method is stealthy and difficult to detect.

---

# Passive Recon Techniques

## 1. WHOIS Lookup

Used to gather domain registration information.

### Tool
- whois

### Example
```bash
whois example.com
```

### Information Collected
- Registrar
- Owner details
- Name servers
- Registration dates

---

## 2. DNS Enumeration

Used to discover DNS records and subdomains.

### Tool
- nslookup
- dig

### Examples

```bash
nslookup example.com
```

```bash
dig example.com ANY
```

### Information Collected
- A Records
- MX Records
- TXT Records
- CNAME Records

---

## 3. Google Dorking

Using advanced Google search operators to find exposed data.

### Examples

```bash
site:example.com
```

```bash
site:example.com filetype:pdf
```

```bash
site:example.com intitle:"index of"
```

```bash
site:example.com inurl:admin
```

### Can Reveal
- Login pages
- Public files
- Backups
- Directories
- Sensitive documents

---

## 4. Subdomain Enumeration

Finding subdomains associated with a target.

### Tools
- Subfinder
- Assetfinder
- Amass

### Examples

```bash
subfinder -d example.com
```

```bash
assetfinder example.com
```

```bash
amass enum -passive -d example.com
```

### Can Reveal
- Development servers
- Staging environments
- APIs
- Internal applications

---

## 5. GitHub Recon

Searching public repositories for sensitive data.

### Examples

Search for:
- API keys
- Tokens
- Credentials
- Config files

### Tools
- GitHub Search
- TruffleHog

```bash
trufflehog github --repo=https://github.com/example/repo.git
```

---

## 6. Social Media & OSINT

Collecting information from:
- LinkedIn
- Twitter/X
- GitHub
- Company websites
- Job postings

### Useful Information
- Employee names
- Tech stacks
- Internal terminology
- Organizational structure

---

# Active Reconnaissance

Active reconnaissance involves directly interacting with the target.

This method is more accurate but detectable.

---

# Active Recon Techniques

## 1. Ping Sweep

Checking if hosts are alive.

### Tool
- ping
- fping

### Example

```bash
ping example.com
```

```bash
fping -a -g 192.168.1.0/24
```

---

## 2. Port Scanning

Identifying open ports and services.

### Tool
- Nmap

### Basic Scan

```bash
nmap example.com
```

### Service Version Detection

```bash
nmap -sV example.com
```

### Aggressive Scan

```bash
nmap -A example.com
```

### Full Port Scan

```bash
nmap -p- example.com
```

### Stealth SYN Scan

```bash
sudo nmap -sS example.com
```

---

## 3. Service Enumeration

Gathering detailed information about running services.

### Example

```bash
nmap -sV -sC example.com
```

### Can Reveal
- Software versions
- Service banners
- Misconfigurations

---

## 4. Directory Enumeration

Finding hidden files and directories.

### Tools
- Gobuster
- Dirsearch
- FFUF

### Gobuster Example

```bash
gobuster dir -u http://example.com -w /usr/share/wordlists/dirb/common.txt
```

### FFUF Example

```bash
ffuf -u http://example.com/FUZZ -w wordlist.txt
```

### Can Reveal
- Admin panels
- Backup files
- Hidden APIs
- Upload directories

---

## 5. Banner Grabbing

Extracting service banners to identify technologies.

### Netcat Example

```bash
nc example.com 80
```

### Telnet Example

```bash
telnet example.com 80
```

### Curl Example

```bash
curl -I http://example.com
```

---

## 6. HTTP Technology Detection

Finding frameworks and technologies.

### Tools
- WhatWeb
- Wappalyzer

### Example

```bash
whatweb example.com
```

### Can Detect
- CMS
- Web servers
- JavaScript frameworks
- Security headers

---

# Common Recon Tools

| Tool | Purpose |
|---|---|
| Nmap | Port scanning & enumeration |
| Amass | Subdomain enumeration |
| Subfinder | Passive subdomain discovery |
| Gobuster | Directory brute forcing |
| FFUF | Fast web fuzzing |
| WhatWeb | Technology fingerprinting |
| Whois | Domain information |
| Dig | DNS enumeration |
| Wireshark | Packet analysis |
| Burp Suite | Web traffic interception |
| Shodan | Internet-exposed devices |
| Maltego | OSINT visualization |

---

# Typical Recon Workflow

## Step 1 — Gather Public Information
- WHOIS
- Google Dorking
- DNS Enumeration
- GitHub Recon
- Social Media OSINT

---

## Step 2 — Discover Assets
- Subdomains
- APIs
- Development servers
- Staging environments

---

## Step 3 — Scan Infrastructure
- Ping sweep
- Port scan
- Service enumeration

---

## Step 4 — Enumerate Web Content
- Directories
- Files
- Hidden endpoints
- APIs

---

## Step 5 — Analyze Results
- Identify technologies
- Detect outdated software
- Find exposed services
- Locate possible vulnerabilities

---

# Practical Recon Example

## Target

```bash
example.com
```

---

## Passive Recon

### WHOIS

```bash
whois example.com
```

### Subdomain Enumeration

```bash
subfinder -d example.com
```

### DNS Records

```bash
dig example.com ANY
```

---

## Active Recon

### Port Scan

```bash
nmap -sV example.com
```

### Directory Enumeration

```bash
gobuster dir -u http://example.com -w common.txt
```

### Technology Detection

```bash
whatweb example.com
```

---

# Important Notes

## Always Stay Authorized

Never perform active reconnaissance on systems without permission.

Unauthorized scanning may:
- Trigger security alerts
- Violate laws
- Result in legal consequences

---

## Recon is Continuous

Reconnaissance is not a one-time task.

Organizations constantly:
- Add new systems
- Deploy new applications
- Expose new assets

Continuous recon helps security teams stay aware of their attack surface.

---

# Passive vs Active Recon

| Passive Recon | Active Recon |
|---|---|
| Stealthy | Detectable |
| No direct interaction | Direct interaction |
| Public information only | Live technical data |
| Lower risk | Higher risk |
| Limited detail | More accurate |

---

# Why Recon is Important

Good reconnaissance can reveal:
- Forgotten subdomains
- Exposed admin panels
- Open databases
- Misconfigured services
- Public secrets
- Vulnerable software

Many successful attacks happen because organizations expose small pieces of information publicly.

Recon connects those pieces together.

---

# Conclusion

Reconnaissance is the backbone of cybersecurity assessments and ethical hacking.

Passive recon helps gather intelligence quietly, while active recon provides deeper visibility into live systems.

Mastering reconnaissance teaches you how to:
- Think like an attacker
- Understand attack surfaces
- Identify hidden assets
- Discover weak points

In cybersecurity, the attack usually starts long before exploitation.

It starts with reconnaissance.

---

# Disclaimer

This documentation is intended strictly for:
- Educational purposes
- Ethical hacking labs
- Authorized penetration testing
- Security research

Do not perform reconnaissance or scanning on systems without proper authorization.

---

# Future Updates

This repository will continue to be updated as I learn more about:
- Advanced recon methodologies
- OSINT techniques
- Automation
- Web enumeration
- Cloud reconnaissance
- API reconnaissance
- Red teaming workflows

Stay tuned for future improvements and additions.