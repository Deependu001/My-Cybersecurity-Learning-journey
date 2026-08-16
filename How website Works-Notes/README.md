# How website Works-Notes
Documenting my cybersecurity journey: understanding how websites work — including HTTP, DNS, and client-server architecture.

# 🌐 How Websites Work 

## 📌 Introduction
A website is a collection of interconnected web pages and resources that are delivered to users over the internet. These resources are stored on servers and accessed through web browsers using standard protocols.

Understanding how websites work is fundamental for anyone entering cybersecurity, especially in web application security and penetration testing.

---

## 🧠 High-Level Overview
When a user visits a website, several processes happen behind the scenes:

1. The user enters a URL into a browser  
2. The browser finds the server using DNS  
3. A connection is established  
4. The browser sends an HTTP request  
5. The server responds with resources  
6. The browser renders the webpage  

---

## 🔗 Core Components of the Web

### 🖥️ Client (Browser)
The client is the user’s device or software (e.g., Chrome, Firefox).

**Responsibilities:**
- Sending requests to servers  
- Rendering HTML, CSS, JavaScript  
- Handling user interactions  

---

### 🗄️ Server
A server is a computer that stores and delivers website content.

**Responsibilities:**
- Processing incoming requests  
- Running backend logic  
- Sending responses to clients  

---

### 🌍 Domain Name
A domain name is a human-readable address used to access websites (e.g., example.com).

**Why needed?**
- Easier than remembering IP addresses  

---

### 📍 DNS (Domain Name System)
DNS translates domain names into IP addresses.

**Process:**
1. Browser checks cache  
2. OS checks cache  
3. Request goes to DNS resolver  
4. Resolver queries DNS servers  
5. IP address is returned  

---

### 🔢 IP Address
An IP address uniquely identifies a device on a network.

**Types:**
- IPv4 → 192.168.1.1  
- IPv6 → longer hexadecimal format  

---

### 📡 HTTP / HTTPS
Protocols used for communication between client and server.

- HTTP → Not secure  
- HTTPS → Encrypted using SSL/TLS  

---

## 🔄 Detailed Website Loading Process

### Step 1: URL Input
User enters a URL in the browser.

### Step 2: DNS Resolution
Domain is converted into an IP address.

### Step 3: TCP Connection
A connection is established using TCP (3-way handshake).

### Step 4: HTTP Request
Browser sends request to server.

### Step 5: Server Processing
Server handles request (may interact with database).

### Step 6: HTTP Response
Server sends back status + content.

### Step 7: Rendering
Browser parses:
- HTML → Structure  
- CSS → Styling  
- JavaScript → Functionality  

---

## 📦 HTTP Request (Detailed)

### Structure:
- Request Line  
- Headers  
- Body (optional)

### Example:
```
GET /index.html HTTP/1.1
Host: example.com
User-Agent: Mozilla/5.0
```

### Common Methods:
- GET → Fetch data  
- POST → Send data  
- PUT → Update resource  
- DELETE → Remove resource  

---

## 📬 HTTP Response (Detailed)

### Structure:
- Status Line  
- Headers  
- Body  

### Example:
```
HTTP/1.1 200 OK
Content-Type: text/html
```

### Important Status Codes:
- 200 → Success  
- 301/302 → Redirect  
- 400 → Bad Request  
- 403 → Forbidden  
- 404 → Not Found  
- 500 → Internal Server Error  

---

## 🎨 Frontend vs Backend

### 🖌️ Frontend (Client-Side)
What users see and interact with.

**Technologies:**
- HTML → Structure  
- CSS → Design  
- JavaScript → Interactivity  

---

### ⚙️ Backend (Server-Side)
Handles application logic and data processing.

**Responsibilities:**
- Authentication  
- Authorization  
- Database interaction  

**Languages:**
- Python  
- Node.js  
- PHP  
- Java  

---

## 🗃️ Databases
Used to store and manage data.

### Types:
- Relational (SQL):
  - MySQL  
  - PostgreSQL  

- Non-relational (NoSQL):
  - MongoDB  

---

## 🔐 HTTPS & Security

### SSL/TLS
- Encrypts communication  
- Prevents eavesdropping  

### Why HTTPS Matters:
- Protects sensitive data  
- Ensures integrity  
- Builds trust  

---

## ⚡ Additional Concepts

### 🍪 Cookies
- Small pieces of data stored in browser  
- Used for sessions and tracking  

### 🧾 Sessions
- Server-side storage of user data  
- Maintains login state  

### 🗂️ Caching
- Stores copies of resources  
- Improves performance  

---

## 🚀 Cybersecurity Perspective

Understanding web fundamentals helps in identifying vulnerabilities:

### Common Attacks:
- XSS (Cross-Site Scripting)  
- SQL Injection  
- CSRF (Cross-Site Request Forgery)  

### Tools:
- Burp Suite  
- Browser DevTools  

---

## 📊 Summary
- Websites use client-server architecture  
- DNS resolves domain names  
- HTTP/HTTPS handles communication  
- Servers respond with resources  
- Browsers render content  

---

## 📝 Conclusion
Learning how websites work is the foundation for web security, ethical hacking, and penetration testing. Mastering these basics will make it easier to understand vulnerabilities and exploit techniques in later stages.

---

## ✨ This repository is continuously evolving as I learn and explore more advanced Metasploit techniques.