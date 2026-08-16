# Content-discovery-techniques
Comprehensive notes and practical guide on web content discovery techniques, directory brute forcing, fuzzing, hidden endpoint enumeration, and reconnaissance methodologies used in web security testing.

# 🌐 Content Discovery Techniques – Complete Notes & Practical Guide

A beginner-to-intermediate guide covering **Content Discovery** techniques used in web application reconnaissance and penetration testing.  
This documentation includes concepts, methodologies, tools, commands, wordlists, automation, filtering, recursion, extensions, and best practices.

---

# 📌 What is Content Discovery?

Content Discovery is the process of finding:

- Hidden files
- Hidden directories
- Backup files
- Admin panels
- APIs
- Configuration files
- Development endpoints
- Misconfigured resources

that are **not directly linked** on a website but still accessible.

It is one of the most important phases during:

- Web Application Reconnaissance
- Bug Hunting
- Penetration Testing
- Red Teaming
- Security Assessments

---

# 🎯 Objectives of Content Discovery

The main goal is to discover:

- Sensitive files
- Forgotten endpoints
- Hidden admin interfaces
- Internal APIs
- Backup archives
- Development/test environments
- Debug pages
- Upload directories
- Configuration leaks

---

# 🧠 Why Content Discovery Matters

Poorly managed web servers often contain:

- Old backups
- Test applications
- Debugging files
- Hidden login pages
- Unused APIs
- Sensitive configuration files

Attackers can exploit these to gain:

- Sensitive information
- Authentication bypasses
- Source code access
- Remote code execution
- Database credentials

---

# 🔍 Types of Content Discovery

## 1️⃣ Manual Discovery

Performed by manually inspecting:

- URLs
- HTML source code
- JavaScript files
- robots.txt
- sitemap.xml
- HTTP headers

### Example Targets

```txt
/robots.txt
/sitemap.xml
/admin
/login
/dashboard
/api
/uploads
/backup
```

---

# 🤖 Automated Discovery

Automated tools brute-force directories and files using wordlists.

These tools send HTTP requests to potential paths and analyze responses.

---

# 📂 Common Hidden Directories

```txt
/admin
/login
/dashboard
/panel
/uploads
/images
/dev
/test
/api
/private
/backup
/config
/assets
/includes
```

---

# 📄 Common Sensitive Files

```txt
.env
config.php
backup.zip
db.sql
robots.txt
sitemap.xml
.htaccess
.git/config
id_rsa
credentials.txt
```

---

# 🧰 Popular Content Discovery Tools

| Tool | Purpose |
|---|---|
| Gobuster | Directory/File brute forcing |
| Feroxbuster | Fast recursive discovery |
| Dirsearch | Python-based discovery |
| FFUF | Fast web fuzzing |
| Wfuzz | Web fuzzing |
| Burp Suite | Manual & automated discovery |
| Nikto | Web server scanning |

---

# ⚡ Gobuster

## What is Gobuster?

Gobuster is a fast directory and file brute-forcing tool written in Go.

Used for:

- Directory discovery
- DNS subdomain enumeration
- Virtual host discovery
- S3 bucket enumeration

---

# 📥 Basic Gobuster Syntax

```bash
gobuster dir -u http://target.com -w wordlist.txt
```

---

# 🔎 Directory Discovery

```bash
gobuster dir -u http://target.com -w /usr/share/wordlists/dirb/common.txt
```

---

# 📄 File Extension Discovery

```bash
gobuster dir -u http://target.com -w wordlist.txt -x php,txt,html
```

---

# 🚫 Excluding Status Codes

```bash
gobuster dir -u http://target.com -w wordlist.txt -b 404
```

---

# 🎯 Specifying Threads

```bash
gobuster dir -u http://target.com -w wordlist.txt -t 50
```

---

# 🔐 Using Cookies

```bash
gobuster dir -u http://target.com -w wordlist.txt -c "PHPSESSID=abc123"
```

---

# 🧾 Custom User-Agent

```bash
gobuster dir -u http://target.com -w wordlist.txt -a "Mozilla/5.0"
```

---

# 📦 Finding Backup Files

```bash
gobuster dir -u http://target.com -w wordlist.txt -x zip,bak,old,tar.gz
```

---

# ⚡ Feroxbuster

## What is Feroxbuster?

Feroxbuster is a recursive content discovery tool written in Rust.

Features:

- Recursive scanning
- Auto-filtering
- Parallel requests
- Extension discovery

---

# 📥 Basic Feroxbuster Scan

```bash
feroxbuster -u http://target.com
```

---

# 📂 Using Wordlists

```bash
feroxbuster -u http://target.com -w wordlist.txt
```

---

# 🔁 Recursive Scanning

```bash
feroxbuster -u http://target.com -r
```

---

# 📄 Extension Scanning

```bash
feroxbuster -u http://target.com -x php,txt,bak
```

---

# ⚡ FFUF (Fuzz Faster U Fool)

## What is FFUF?

FFUF is a fast web fuzzing tool commonly used for:

- Directory discovery
- Parameter fuzzing
- Virtual host discovery
- API endpoint fuzzing

---

# 📥 Basic FFUF Command

```bash
ffuf -u http://target.com/FUZZ -w wordlist.txt
```

---

# 📂 Directory Discovery

```bash
ffuf -u http://target.com/FUZZ -w wordlist.txt
```

---

# 📄 File Extension Discovery

```bash
ffuf -u http://target.com/FUZZ -w wordlist.txt -e .php,.txt,.bak
```

---

# 🚫 Filter Response Size

```bash
ffuf -u http://target.com/FUZZ -w wordlist.txt -fs 4242
```

---

# 🔍 Filter by Status Code

```bash
ffuf -u http://target.com/FUZZ -w wordlist.txt -mc 200,301,302
```

---

# 🌐 Virtual Host Discovery

```bash
ffuf -u http://target.com -H "Host: FUZZ.target.com" -w wordlist.txt
```

---

# 🧠 Wordlists

Wordlists are crucial in content discovery.

They contain:

- Common directories
- Filenames
- Extensions
- API routes
- Backup names

---

# 📚 Common Wordlists

## Dirb Wordlists

```txt
/usr/share/wordlists/dirb/common.txt
```

## SecLists

One of the best security wordlist collections.

Common paths:

```txt
/usr/share/seclists/
```

Popular lists:

```txt
Discovery/Web-Content/common.txt
Discovery/Web-Content/directory-list-2.3-medium.txt
Discovery/Web-Content/big.txt
```

---

# 📁 Important File Extensions

## Web Files

```txt
.php
.html
.js
.asp
.aspx
.jsp
```

## Backup Files

```txt
.bak
.old
.zip
.tar
.tar.gz
.rar
```

## Config Files

```txt
.conf
.ini
.env
.yml
```

---

# 🔍 robots.txt

The `robots.txt` file tells search engines which paths should not be indexed.

Sometimes developers accidentally expose sensitive paths.

## Example

```txt
User-agent: *
Disallow: /admin
Disallow: /private
Disallow: /backup
```

---

# 🗺️ sitemap.xml

Contains indexed website URLs.

Useful for:

- Endpoint mapping
- Hidden page discovery
- API discovery

---

# 🔎 Viewing Page Source

Inspecting source code may reveal:

- Hidden comments
- API endpoints
- JavaScript routes
- Credentials
- Internal IPs

---

# ⚙️ JavaScript Enumeration

JavaScript files often expose:

- API endpoints
- Secret keys
- Hidden routes
- Internal functionality

---

# 🔍 Useful Things to Search in JS Files

```txt
/api/
/admin/
token
key
password
secret
localhost
internal
```

---

# 🧪 HTTP Response Codes

| Code | Meaning |
|---|---|
| 200 | OK |
| 301 | Redirect |
| 302 | Temporary Redirect |
| 403 | Forbidden |
| 404 | Not Found |
| 500 | Internal Server Error |

---

# 🚨 Interesting Status Codes

## 200 OK

Resource exists and accessible.

## 301/302

Can reveal redirected admin panels or login pages.

## 403 Forbidden

Very important in recon.  
The resource exists but access is denied.

## 500 Errors

May indicate:

- Misconfiguration
- Vulnerable application
- Debugging information

---

# 🔁 Recursive Discovery

Recursive discovery means scanning newly found directories automatically.

Example:

```txt
/admin/
/admin/uploads/
/admin/private/
/admin/config/
```

---

# ⚡ Recursive Example with Feroxbuster

```bash
feroxbuster -u http://target.com -r
```

---

# 🧹 Filtering False Positives

Some websites return:

- Custom 404 pages
- Wildcard responses
- Same-size responses

Filtering helps identify real findings.

---

# 🔍 FFUF Filtering Examples

## Filter by Size

```bash
ffuf -u http://target.com/FUZZ -w wordlist.txt -fs 1234
```

## Filter by Words

```bash
ffuf -u http://target.com/FUZZ -w wordlist.txt -fw 50
```

## Filter by Lines

```bash
ffuf -u http://target.com/FUZZ -w wordlist.txt -fl 20
```

---

# 🧠 Common Discovery Targets

## Admin Panels

```txt
/admin
/admin/login
/admin.php
/cpanel
/dashboard
```

## APIs

```txt
/api
/api/v1
/graphql
/swagger
```

## Development Environments

```txt
/dev
/staging
/test
/beta
```

## Backup Files

```txt
backup.zip
site.tar.gz
db.sql
```

---

# 🔐 Authentication Bypass Clues

Discovery may reveal:

- Hidden login endpoints
- Debug portals
- Admin APIs
- Backup databases

---

# 🛡️ Defensive Security Measures

Organizations should:

- Remove unused files
- Restrict sensitive directories
- Disable directory listing
- Use authentication
- Hide backups
- Configure proper permissions

---

# 🚫 Common Mistakes During Discovery

## Excessive Requests

Too many requests can:

- Trigger WAFs
- Cause IP bans
- Alert security monitoring

---

## Ignoring 403 Responses

403 often means:

> “The resource exists.”

Always investigate them further.

---

## Using Small Wordlists Only

Large wordlists improve discovery coverage.

---

# ⚡ Useful Linux Commands

## Filtering Status Codes

```bash
grep "200"
```

## Save Output

```bash
tee results.txt
```

## Sort Unique Results

```bash
sort -u
```

---

# 🧪 Example Workflow

## Step 1 — Check robots.txt

```txt
http://target.com/robots.txt
```

## Step 2 — Run Directory Scan

```bash
gobuster dir -u http://target.com -w common.txt
```

## Step 3 — Check Interesting Results

Look for:

- 200
- 301
- 302
- 403

---

## Step 4 — Recursive Enumeration

```bash
feroxbuster -u http://target.com -r
```

---

## Step 5 — Search for Backups

```bash
ffuf -u http://target.com/FUZZ -w wordlist.txt -e .zip,.bak,.old
```

---

# 📚 Best Practices

- Use multiple tools
- Try different wordlists
- Enumerate recursively
- Inspect JavaScript files
- Investigate redirects
- Check response lengths
- Analyze 403 responses
- Look for backups
- Use realistic user-agents

---

# ⚠️ Legal & Ethical Notice

Perform content discovery only on:

- Systems you own
- Authorized labs
- Legal bug bounty targets
- Approved penetration testing environments

Unauthorized scanning may violate laws and regulations.

---

# 🏁 Conclusion

Content Discovery is a critical skill in web reconnaissance and penetration testing.

Effective discovery can uncover:

- Hidden attack surfaces
- Sensitive information
- Misconfigurations
- Vulnerable endpoints

Mastering tools like:

- Gobuster
- Feroxbuster
- FFUF

combined with manual analysis greatly improves web security assessment capabilities.

---

# 📌 Future Topics to Explore

- Virtual Host Discovery
- Parameter Fuzzing
- API Enumeration
- Subdomain Enumeration
- Web Application Fuzzing
- Authentication Testing
- WAF Bypass Techniques
- JavaScript Recon
- Directory Traversal
- Hidden Parameter Discovery

---

## ⚠️ Disclaimer

This project is for **educational purposes only**.  
Do not use these techniques on systems you do not own or have permission to test.

---

## 🌐 Connect With Me

If you're also learning cybersecurity, feel free to connect and share knowledge!

---

⭐ If you found this helpful, consider starring the repo!