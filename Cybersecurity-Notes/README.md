# 🌐 Networking Notes for Cybersecurity

This repository contains my learning journey of networking fundamentals 
focused on cybersecurity.

## 📚 Topics Covered
- Networking Basics
- OSI Model
- TCP/IP
- DNS, HTTP
- Firewalls & NAT

## 🎯 Goal
To build strong networking knowledge required for offensive security.

## 🚀 Upcoming
- Wireshark labs
- Port scanning basics
- Network attacks


# 🔐 Networking Notes

## 🌐 Networking Fundamentals for Cybersecurity

---

## 📌 Introduction
Networking is the backbone of cybersecurity. Understanding how systems communicate helps identify vulnerabilities, detect attacks, and secure systems.

---

## 🧠 What is Networking?
Networking is the practice of connecting computers and devices to share data and resources.

**Example:**  
Accessing a website involves communication between your device and a server.

---

## 🧩 Key Networking Concepts

### 🔹 IP Address
An IP (Internet Protocol) address is a unique identifier for a device on a network.

**Types:**
- IPv4 → `192.168.1.1`
- IPv6 → `2001:0db8:85a3::8a2e:0370:7334`

**Public vs Private IP:**
- Public → Used on the internet  
- Private → Used inside local networks  

---

### 🔹 MAC Address
- A hardware-level unique identifier assigned to a network interface  
- Example: `00:1A:2B:3C:4D:5E`

---

### 🔹 DNS (Domain Name System)
DNS translates domain names into IP addresses.

**Example:**
```
google.com → 142.250.xxx.xxx
```

👉 Think of DNS as the **phonebook of the internet**

---

### 🔹 Ports & Protocols

#### Common Ports

| Port | Protocol | Purpose           |
|------|----------|-------------------|
| 80   | HTTP     | Web traffic       |
| 443  | HTTPS    | Secure web        |
| 21   | FTP      | File transfer     |
| 22   | SSH      | Remote login      |
| 53   | DNS      | Domain resolution |

---

### 🔹 Protocols

#### HTTP / HTTPS
- HTTP → Not secure  
- HTTPS → Encrypted communication  

#### TCP vs UDP

| Feature     | TCP        | UDP               |
|-------------|------------|-------------------|
| Reliability | Yes        | No                |
| Speed       | Slower     | Faster            |
| Usage       | Web, Email | Streaming, Gaming |

---

## 🏗️ OSI Model (7 Layers)

| Layer | Name        | Function                 |
|------|--------------|--------------------------|
| 7    | Application  | User interaction         |
| 6    | Presentation | Data formatting          |
| 5    | Session      | Session management       |
| 4    | Transport    | End-to-end communication |
| 3    | Network      | Routing (IP)             |
| 2    | Data Link    | MAC addressing           |
| 1    | Physical     | Hardware transmission    |

👉 **Mnemonic:**  
_All People Seem To Need Data Processing_

---

## 🌍 TCP/IP Model

| Layer           | Description             |
|-----------------|-------------------------|
| Application     | Combines OSI top layers |
| Transport       | TCP/UDP                 |
| Internet        | IP addressing           |
| Network Access  | Physical transmission   |

---

## 🔐 Networking in Cybersecurity

### 🔎 Why It Matters
- Helps identify attack vectors  
- Understand traffic flow  
- Detect anomalies  

---

### ⚔️ Common Network Attacks

#### 1. DDoS (Distributed Denial of Service)
- Floods a server with traffic  
- Makes services unavailable  

#### 2. Man-in-the-Middle (MITM)
- Attacker intercepts communication  

#### 3. Phishing
- Tricks users into revealing sensitive data  

#### 4. Port Scanning
- Identifying open ports using tools  

---

## 🛠️ Basic Networking Tools

### 1. Nmap
Used for scanning networks and discovering open ports.

```bash
nmap -sC -sV <target-ip>
```

---

### 2. Ping
Checks connectivity between devices.

```bash
ping google.com
```

---

### 3. Traceroute
Shows the path packets take.

```bash
traceroute google.com
```

---

## 🧪 Example: How a Website Loads

1. User enters URL  
2. DNS resolves domain → IP  
3. Browser sends request (HTTP/HTTPS)  
4. Server responds  
5. Page loads  

---

## 📚 Key Takeaways
- Networking is essential for cybersecurity  
- Understanding protocols helps in identifying attacks  
- Tools like Nmap are widely used in real-world scenarios  
- Strong fundamentals make advanced topics easier  



## 🌐 Advanced Networking Concepts (New Additions)

### 🔹 DHCP (Dynamic Host Configuration Protocol)
DHCP automatically assigns IP addresses to devices on a network.

🧠 **Why DHCP is Important**
- Eliminates manual IP configuration
- Prevents IP conflicts
- Simplifies network management

📡 **How DHCP Works (DORA Process)**
1. Discover → Client broadcasts request
2. Offer → DHCP server offers IP
3. Request → Client requests the offered IP
4. Acknowledge → Server confirms assignment

📌 Example:
When you connect to WiFi, your device gets an IP automatically using DHCP.

---

### 🔹 ARP (Address Resolution Protocol)
ARP maps an IP address to a MAC address within a local network.

🧠 **Why ARP is Important**
- Enables communication within LAN
- Required before sending packets to a device

📌 Example:
If your PC knows the IP but not the MAC, ARP helps find it.

⚠️ **Security Risk: ARP Spoofing**
- Attacker sends fake ARP messages
- Redirects traffic to themselves (MITM attack)

---

### 🔹 ICMP (Internet Control Message Protocol)
ICMP is used for error reporting and network diagnostics.

🧠 **Common Uses**
- Checking connectivity
- Reporting unreachable hosts

📌 Example:
```bash
ping google.com
```

🔎 **ICMP Message Types**
- Echo Request (Ping)
- Echo Reply
- Destination Unreachable
- Time Exceeded

⚠️ **Security Note**
ICMP can be used in:
- Network reconnaissance
- DDoS attacks (Ping flood)

---

### 🔹 NAT (Network Address Translation)
NAT allows multiple devices in a private network to share a single public IP.

🧠 **Why NAT is Important**
- Conserves IPv4 addresses
- Adds a layer of security by hiding internal IPs

📌 Example:
Your home router uses NAT to connect multiple devices to the internet.

🔄 **Types of NAT**
- Static NAT → One-to-one mapping
- Dynamic NAT → Pool of public IPs
- PAT (Port Address Translation) → Many-to-one (most common)

---

## 🔐 Networking Concepts in Cybersecurity (Extended)

### ⚔️ Attacks Related to These Protocols

🔹 DHCP Starvation Attack
- Attacker floods DHCP server with requests
- Exhausts available IPs → Denial of Service

🔹 ARP Spoofing (MITM)
- Attacker intercepts traffic by poisoning ARP cache

🔹 ICMP Flood (Ping Flood)
- Overwhelms target with ICMP requests

🔹 NAT Bypass Techniques
- Exploiting misconfigured NAT/firewalls

---

## 🛠️ Additional Networking Tools

### 🔹 arp
Displays or modifies ARP table

```bash
arp -a
```

### 🔹 ipconfig / ifconfig
Shows network configuration

```bash
ipconfig      # Windows
ifconfig      # Linux
```

### 🔹 netstat
Displays active connections

```bash
netstat -tuln
```

---

## 📚 Updated Key Takeaways

- DHCP automates IP assignment  
- ARP links IP with MAC (critical in LAN communication)  
- ICMP is essential for diagnostics and can be abused  
- NAT helps conserve IPs and adds basic security  
- These protocols are common targets in real-world attacks  

---


## 🌐 Advanced Networking Concepts (Extended – Secure Protocols)

### 🔹 HTTPS (HyperText Transfer Protocol Secure)
HTTPS is the secure version of HTTP that encrypts communication between a user and a website.

🧠 **How It Works**
- Uses SSL/TLS encryption  
- Encrypts data in transit  
- Ensures secure communication between client and server  

📌 **Example:**
```
https://example.com
```

📡 **Default Port:**
- 443

🔒 **Why HTTPS is Important**
- Protects sensitive data (passwords, banking info)  
- Prevents eavesdropping  
- Ensures data integrity and authentication  

⚠️ **Security Risks**
- SSL Stripping (forces HTTP instead of HTTPS)  
- Weak/Outdated TLS versions  

---

### 🔹 POP3S (Post Office Protocol Secure)
POP3S is the secure version of POP3 used to retrieve emails from a mail server.

🧠 **How It Works**
- Uses SSL/TLS encryption  
- Downloads emails to the local device  
- Usually removes emails from the server  

📡 **Default Port:**
- 995

🔒 **Advantages**
- Simple and lightweight  
- Works offline after download  

⚠️ **Limitations**
- No synchronization across multiple devices  
- Emails may be lost from server after download  

---

### 🔹 IMAPS (Internet Message Access Protocol Secure)
IMAPS is the secure version of IMAP used to access and manage emails directly on the server.

🧠 **How It Works**
- Uses SSL/TLS encryption  
- Keeps emails stored on the server  
- Allows synchronization across multiple devices  

📡 **Default Port:**
- 993

🔒 **Advantages**
- Multi-device access  
- Server-side email management  
- More flexible than POP3S  

---

### 🔹 VPN (Virtual Private Network)
A VPN creates a secure, encrypted tunnel between your device and the internet.

🧠 **How It Works**
- Encrypts internet traffic  
- Routes traffic through a remote server  
- Masks your real IP address  

📌 **Example:**
Connecting to public WiFi using a VPN to stay secure

🔒 **Why VPN is Important**
- Protects privacy and anonymity  
- Prevents ISP tracking  
- Secures data on public networks  

⚠️ **Security Risks**
- Free VPNs may log user data  
- DNS/IP leaks if misconfigured  
- Trust depends on VPN provider  

---

## ⚔️ Attacks Related to Secure Protocols

🔹 SSL Stripping  
- Downgrades HTTPS → HTTP  
- Makes communication unencrypted  

🔹 MITM on Weak TLS  
- Exploits outdated encryption protocols  

🔹 VPN Leaks  
- DNS leaks expose browsing activity  
- IP leaks reveal real identity  

---

## 📚 Key Takeaways (Secure Protocols)

- HTTPS secures web communication using encryption  
- POP3S & IMAPS protect email communication  
- IMAPS is more modern and flexible than POP3S  
- VPN provides encrypted tunneling and privacy  
- Misconfigurations can still lead to security risks  

## 🚀 Updated Next Steps

- Learn Subnetting (very important 🔥)  
- Practice packet capture using Wireshark  
- Explore Nmap deeper (flags, scanning techniques)  
- Try basic network attack labs (ARP spoofing, MITM)  

## ✍️ Author Note
This document is part of my cybersecurity learning journey. I will continue updating it as I learn more.