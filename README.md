# 🌐 Common Network Ports for Cybersecurity

<div align="center">

![Ports](https://img.shields.io/badge/Cybersecurity-Networking-red?style=for-the-badge)
![Nmap](https://img.shields.io/badge/Nmap-Port%20Scanning-black?style=for-the-badge)
![Level](https://img.shields.io/badge/Level-Beginner%20to%20Advanced-blue?style=for-the-badge)

*A quick reference guide for the most important network ports used in Cybersecurity, Networking, Penetration Testing, and CTFs.*

</div>

---

## 📑 Table of Contents

* 🔹 What is a Port?
* 🔹 Port Ranges
* 🔹 Common Ports
* 🔹 Web Ports
* 🔹 Remote Access Ports
* 🔹 Email Ports
* 🔹 Database Ports
* 🔹 Active Directory Ports
* 🔹 VPN Ports
* 🔹 Pentesting Important Ports
* 🔹 Nmap Examples
* 🔹 Quick Revision

---

# 📖 What is a Port?

A **Port** is a logical communication endpoint used by applications and services to send or receive network traffic.

> **Think of an IP Address as a building address and a Port as the room number inside that building.**

Example:

```text
IP Address : 192.168.1.10
Port       : 80

Result:

192.168.1.10:80
```

---

# 📌 Port Ranges

| Range             | Description               |
| ----------------- | ------------------------- |
| **0 – 1023**      | Well-Known Ports          |
| **1024 – 49151**  | Registered Ports          |
| **49152 – 65535** | Dynamic / Ephemeral Ports |

---

# 🚀 Most Common Ports

| Port    | Protocol | Service              | Usage                           |
| ------- | -------- | -------------------- | ------------------------------- |
| **20**  | TCP      | FTP Data             | File Transfer                   |
| **21**  | TCP      | FTP                  | File Transfer Protocol          |
| **22**  | TCP      | SSH                  | Secure Remote Login             |
| **23**  | TCP      | Telnet               | Remote Login (Insecure)         |
| **25**  | TCP      | SMTP                 | Sending Email                   |
| **53**  | TCP/UDP  | DNS                  | Domain Name Resolution          |
| **67**  | UDP      | DHCP Server          | Assign IP Address               |
| **68**  | UDP      | DHCP Client          | Receive IP Address              |
| **69**  | UDP      | TFTP                 | Simple File Transfer            |
| **80**  | TCP      | HTTP                 | Websites                        |
| **88**  | TCP/UDP  | Kerberos             | Active Directory Authentication |
| **110** | TCP      | POP3                 | Receive Email                   |
| **123** | UDP      | NTP                  | Time Synchronization            |
| **135** | TCP      | RPC                  | Microsoft RPC                   |
| **137** | UDP      | NetBIOS Name Service | Windows Networking              |
| **138** | UDP      | NetBIOS Datagram     | Windows Networking              |
| **139** | TCP      | NetBIOS Session      | Windows File Sharing            |
| **143** | TCP      | IMAP                 | Receive Email                   |
| **161** | UDP      | SNMP                 | Network Monitoring              |
| **389** | TCP      | LDAP                 | Directory Services              |
| **443** | TCP      | HTTPS                | Secure Websites                 |
| **445** | TCP      | SMB                  | Windows File Sharing            |
| **465** | TCP      | SMTPS                | Secure SMTP                     |
| **587** | TCP      | SMTP Submission      | Secure Email Sending            |
| **636** | TCP      | LDAPS                | Secure LDAP                     |
| **993** | TCP      | IMAPS                | Secure IMAP                     |
| **995** | TCP      | POP3S                | Secure POP3                     |

---

# 🌐 Web Ports

| Port     | Service         |
| -------- | --------------- |
| **80**   | HTTP            |
| **443**  | HTTPS           |
| **8080** | Alternate HTTP  |
| **8443** | Alternate HTTPS |

---

# 💻 Remote Access Ports

| Port     | Service              |
| -------- | -------------------- |
| **22**   | SSH                  |
| **23**   | Telnet               |
| **3389** | Remote Desktop (RDP) |
| **5900** | VNC                  |
| **5985** | WinRM HTTP           |
| **5986** | WinRM HTTPS          |

---

# 🗄️ Database Ports

| Port      | Database             |
| --------- | -------------------- |
| **1433**  | Microsoft SQL Server |
| **1521**  | Oracle               |
| **3306**  | MySQL                |
| **5432**  | PostgreSQL           |
| **6379**  | Redis                |
| **27017** | MongoDB              |
| **9200**  | Elasticsearch        |

---

# 🏢 Active Directory Ports

| Port     | Service                  |
| -------- | ------------------------ |
| **53**   | DNS                      |
| **88**   | Kerberos                 |
| **135**  | RPC                      |
| **389**  | LDAP                     |
| **445**  | SMB                      |
| **464**  | Kerberos Password Change |
| **636**  | LDAPS                    |
| **3268** | Global Catalog           |
| **3269** | Global Catalog SSL       |

---

# 🔐 VPN Ports

| Port     | VPN         |
| -------- | ----------- |
| **500**  | IKE         |
| **1701** | L2TP        |
| **1723** | PPTP        |
| **4500** | IPsec NAT-T |
| **1194** | OpenVPN     |

---

# 🛡️ Most Important Ports for Pentesting

| Port      | Service        | Why Important?               |
| --------- | -------------- | ---------------------------- |
| **21**    | FTP            | Anonymous Login              |
| **22**    | SSH            | Remote Access                |
| **23**    | Telnet         | Plain Text Login             |
| **25**    | SMTP           | User Enumeration             |
| **53**    | DNS            | Zone Transfer                |
| **80**    | HTTP           | Web Enumeration              |
| **139**   | NetBIOS        | Windows Enumeration          |
| **161**   | SNMP           | Information Disclosure       |
| **389**   | LDAP           | Active Directory Enumeration |
| **443**   | HTTPS          | Secure Web Testing           |
| **445**   | SMB            | SMB Enumeration              |
| **3306**  | MySQL          | Database Access              |
| **3389**  | RDP            | Remote Desktop               |
| **5432**  | PostgreSQL     | Database Enumeration         |
| **5900**  | VNC            | Remote Desktop               |
| **6379**  | Redis          | Misconfiguration             |
| **8080**  | Alternate HTTP | Web Applications             |
| **27017** | MongoDB        | Database Exposure            |

---

# 🔍 Nmap Examples

## Scan Default Ports

```bash
nmap 192.168.1.10
```

---

## Scan Specific Port

```bash
nmap -p 80 192.168.1.10
```

---

## Scan Multiple Ports

```bash
nmap -p 22,80,443 192.168.1.10
```

---

## Scan Port Range

```bash
nmap -p 1-1000 192.168.1.10
```

---

## Service Version Detection

```bash
nmap -sV 192.168.1.10
```

---

## OS Detection

```bash
nmap -O 192.168.1.10
```

---

## Aggressive Scan

```bash
nmap -A 192.168.1.10
```

---

## Save Output

```bash
nmap -oN scan.txt 192.168.1.10
```

---

# 🧠 Quick Revision

| Port         | Service        |
| ------------ | -------------- |
| 🌐 **80**    | HTTP           |
| 🔒 **443**   | HTTPS          |
| 💻 **22**    | SSH            |
| 📂 **21**    | FTP            |
| 📧 **25**    | SMTP           |
| 🌍 **53**    | DNS            |
| 🪟 **445**   | SMB            |
| 🖥️ **3389** | RDP            |
| 🗄️ **3306** | MySQL          |
| 🐘 **5432**  | PostgreSQL     |
| ⚡ **6379**   | Redis          |
| 🌍 **8080**  | Alternate HTTP |

---

> [!TIP]
> 💡 Memorize **22, 53, 80, 443, 445, 3389, 3306, and 8080** first—they are the most frequently encountered ports in penetration testing, CTFs, and real-world security assessments.

---

<div align="center">

### ⭐ If you found these notes useful, consider giving this repository a **Star**!

**Made with ❤️ by Ujjwal Kumar**

</div>
