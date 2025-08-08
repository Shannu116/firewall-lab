


# 🔥 Task - 4 (UFW – Uncomplicated Firewall )

## 📌 Overview
UFW (Uncomplicated Firewall) is a simple command-line interface for managing **iptables** on Linux.  
It allows you to define rules to **allow** or **block** network traffic with ease.

---

## ⚙️ Basic Commands

### 1️⃣ Check Current Rules
```bash
sudo ufw status numbered
````

### 2️⃣ Block a Port (e.g., Telnet – Port 23)

```bash
sudo ufw deny 23
```

### 3️⃣ Allow a Port (e.g., SSH – Port 22)

```bash
sudo ufw allow 22
```

### 4️⃣ Remove a Rule

```bash
sudo ufw delete <rule-number>
```



## 🧪 Testing

You can test blocked/allowed ports using:

```bash
telnet <ip> <port>
nc -zv <ip> <port>
```

---

## 🛡 How UFW Works

UFW filters traffic based on predefined rules, controlling **inbound** and **outbound** connections.
It’s a security gatekeeper for your Linux system. 🚪

---

💡 *Tip:* Always ensure SSH is allowed before enabling UFW on remote systems.

```

If you want, I can also make a **tiny ASCII diagram** showing how UFW filters traffic — would make the README even cuter and internship-friendly.
```
