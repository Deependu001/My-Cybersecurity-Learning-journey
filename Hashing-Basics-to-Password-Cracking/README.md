# Hashing-Basics-to-Password-Cracking
From hashing fundamentals to real-world password cracking with John the Ripper — a beginner-friendly cybersecurity guide.

# 🔐 Hashing Techniques & John the Ripper Guide

This repository documents my hands-on learning of hashing techniques and password cracking using John the Ripper as part of my cybersecurity journey.

---

## 📌 What is Hashing?

Hashing is a **one-way cryptographic process** that converts input data (like passwords) into a fixed-length string called a *hash*.

- It is **not reversible**
- Used for **secure password storage**
- Even a small change in input produces a completely different hash

### Example:

Input:
```
password123
```

Hash (MD5):
```
482c811da5d5b4bc6d497ffa98491e38
```

---

## 🔑 Key Properties of Hashing

- Deterministic → Same input = Same hash
- Fixed Length Output
- Fast Computation
- Collision Resistant (ideally)
- One-Way Function

---

## 🔍 Common Hashing Algorithms

| Algorithm | Description | Security |
|----------|------------|----------|
| MD5 | Fast but broken | ❌ Insecure |
| SHA-1 | Improved but vulnerable | ❌ Insecure |
| SHA-256 | Strong modern hash | ✅ Secure |
| bcrypt | Designed for passwords | ✅ Highly Secure |

---

## ⚠️ Hashing vs Encryption

| Feature | Hashing | Encryption |
|--------|--------|------------|
| Reversible | ❌ No | ✅ Yes |
| Purpose | Integrity & Storage | Confidentiality |
| Key Required | ❌ No | ✅ Yes |

---

## 🧂 What is Salting?

Salting adds **random data to a password before hashing**.

### Why it's important:
- Prevents **rainbow table attacks**
- Ensures identical passwords have different hashes

### Example:
```
Password: admin123
Salt: XyZ!9

Hash input: admin123XyZ!9
```

---

## 💣 Password Cracking Basics

Attackers do not "decrypt" hashes. Instead, they:

- Guess passwords
- Hash those guesses
- Compare with the target hash

---

## 🔧 Introduction to John the Ripper

John the Ripper is a popular **password cracking tool** used in cybersecurity.

### 🔹 Features:
- Supports multiple hash formats
- Dictionary attacks
- Brute-force attacks
- Custom wordlists

---

## ⚙️ Installation (Linux)

```bash
sudo apt update
sudo apt install john -y
```

---

## 📂 Basic Usage

### 1. Create a hash file

```bash
echo "482c811da5d5b4bc6d497ffa98491e38" > hash.txt
```

---

### 2. Run John the Ripper

```bash
john hash.txt
```

---

### 3. Use a wordlist

```bash
john --wordlist=/usr/share/wordlists/rockyou.txt hash.txt
```

---

### 4. Show cracked passwords

```bash
john --show hash.txt
```

---

## 🚀 Attack Types

### 🔹 Dictionary Attack
Uses a list of common passwords.

### 🔹 Brute Force Attack
Tries all possible combinations.

### 🔹 Hybrid Attack
Combines dictionary + variations.

---

## 🧠 Real-World Insight

- Weak passwords = cracked in seconds
- Strong hashing algorithms + salting = harder to crack
- Tools like John highlight **human password weaknesses**

---

## 🔐 Best Practices for Password Security

- Use long & complex passwords
- Avoid common words
- Use password managers
- Enable multi-factor authentication (MFA)
- Use bcrypt or Argon2 for storage

---

## 📚 What I Learned

- Hashing is fundamental to cybersecurity
- Password cracking is about **speed + probability**
- Human behavior is the weakest link in security
- Practical tools like John the Ripper make theory real

---

## 🎯 Next Steps

- Learn about rainbow tables
- Explore hashcat
- Practice on TryHackMe labs
- Study advanced password attacks

---

## ⚙️ Advanced John the Ripper Usage

### 🔍 Identify Hash Type

```bash
john --list=formats
```

OR use external tools like `hashid`:

```bash
hashid <hash>
```

---

### 📁 Using Custom Wordlists

```bash
john --wordlist=wordlist.txt hash.txt
```

Example with rockyou:

```bash
john --wordlist=/usr/share/wordlists/rockyou.txt hash.txt
```

---

### 🔄 Rule-Based Attacks (Modify Wordlist)

```bash
john --wordlist=wordlist.txt --rules hash.txt
```

👉 Applies transformations like:
- Adding numbers
- Capitalization
- Common patterns

---

### 🎯 Incremental Mode (Brute Force)

```bash
john --incremental hash.txt
```

👉 Tries all possible character combinations (slow but powerful)

---

### ⚡ Target Specific Format

```bash
john --format=raw-md5 hash.txt
```

Examples:
```bash
john --format=raw-sha1 hash.txt
john --format=raw-sha256 hash.txt
```

---

### 🧪 Single Crack Mode

```bash
john --single hash.txt
```

👉 Uses username-related guesses (useful for system hashes)

---

### 📊 Show Cracked Passwords

```bash
john --show hash.txt
```

---

### ⏸️ Pause & Resume Session

```bash
john --session=mysession hash.txt
```

Resume:
```bash
john --restore=mysession
```

---

### 🔥 Forking (Use Multiple CPU Cores)

```bash
john --fork=4 hash.txt
```

👉 Adjust number based on CPU cores

---

### 📂 Combine Multiple Wordlists

```bash
cat list1.txt list2.txt > combined.txt
john --wordlist=combined.txt hash.txt
```

---

### 🧬 Generate Custom Wordlists

Using `crunch`:

```bash
crunch 6 8 abc123 -o wordlist.txt
```

👉 Generates passwords from length 6–8

---

### 🔗 Pipe Wordlist into John

```bash
crunch 6 6 0123456789 | john --stdin hash.txt
```

---

### 🧠 Mask Attack (Pattern-Based)

```bash
john --mask='?l?l?l?d?d' hash.txt
```

👉 Example pattern:
- `?l` = lowercase
- `?u` = uppercase
- `?d` = digit

---

## 🧰 Useful Wordlists

### 📌 Default Wordlists (Linux)

```bash
/usr/share/wordlists/rockyou.txt
```

Unzip if needed:
```bash
gunzip /usr/share/wordlists/rockyou.txt.gz
```

---

### 📥 Popular Wordlist Sources

- SecLists (collection of multiple wordlists)
- RockYou (most commonly used)
- Custom-generated lists

---

## 🚨 Performance Tips

- Use `--fork` for faster cracking
- Start with **dictionary attacks**, then brute force
- Use **rules before brute force**
- Smaller, targeted wordlists = faster results

---

## ⚠️ Common Mistakes

- Not identifying correct hash format
- Jumping directly to brute force (very slow)
- Ignoring rules (huge missed potential)
- Using weak or irrelevant wordlists

---

## 🧠 Pro Tip

> Password cracking is not about power — it's about **strategy**.

Always follow:
1. Identify hash
2. Use wordlist
3. Apply rules
4. Then brute force (last option)


## ⚠️ Disclaimer

This project is for **educational purposes only**.  
Do not use these techniques on systems you do not own or have permission to test.

---

## 🌐 Connect With Me

If you're also learning cybersecurity, feel free to connect and share knowledge!

---

⭐ If you found this helpful, consider starring the repo!