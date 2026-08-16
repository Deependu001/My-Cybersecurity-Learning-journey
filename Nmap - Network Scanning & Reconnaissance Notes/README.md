# Nmap - Network Scanning & Reconnaissance Notes
Beginner-friendly notes on Nmap covering essential commands for network scanning and discovery.

# 🛰️ Nmap - Network Scanning Tool Notes

## 📌 What is Nmap?
Nmap (Network Mapper) is an open-source tool used for network discovery and security auditing.  
It helps identify live hosts, open ports, running services, and vulnerabilities.

## ⚙️ Basic Syntax
nmap [scan type] [options] <target>

## 🔍 Common Use Cases
- Discover devices on a network
- Scan open ports
- Identify services and versions
- Perform vulnerability scanning

## 🧪 Basic Commands

# Scan a single IP
nmap 192.168.1.1

# Scan multiple IPs
nmap 192.168.1.1 192.168.1.2

# Scan a range of IPs
nmap 192.168.1.1-100

# Scan a subnet
nmap 192.168.1.0/24

# Scan specific ports
nmap -p 80,443 192.168.1.1

# Service version detection
nmap -sV 192.168.1.1

# OS detection
nmap -O 192.168.1.1

# Aggressive scan (OS + version + scripts)
nmap -A 192.168.1.1

# Fast scan
nmap -F 192.168.1.1

# SYN scan (stealth scan)
nmap -sS 192.168.1.1

## 📂 Output Options

# Save output to a file
nmap -oN output.txt 192.168.1.1

# Save output in XML format
nmap -oX output.xml 192.168.1.1

## 🧾 Example Output
PORT   STATE SERVICE
80/tcp open  http
443/tcp open https

## ⚠️ Important Notes
- Some scans require root/admin privileges
- Aggressive scans can be detected
- Always scan authorized systems only

## 🛡️ Cybersecurity Relevance
- Reconnaissance phase of ethical hacking
- Attack surface analysis
- Vulnerability identification

## 🚀 I will continuously enhance this repository by adding new techniques, real-world examples, and hands-on learnings as I deepen my understanding of network analysis and cybersecurity.