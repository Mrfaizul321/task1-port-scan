# Task 1 – Local Network Port Scan (VAPT Internship)

## 🧭 Objective
To identify live hosts and open ports in a local network using **Nmap (TCP SYN Scan)** and analyze them for potential security risks.

---

## ⚙️ Commands Used
1. `ipconfig` – To find local IP and subnet.
2. `nmap -sS 192.168.1.0/24` – To perform TCP SYN (stealth) scan.
3. `nmap -sS 192.168.1.0/24 -oN nmap_task1_results.txt` – To save scan output.

---

## 📊 Summary of Findings
| IP Address     | Open Ports              | Common Services  |
|----------------|-------------------------|------------------|
| 192.168.1.1    | 53, 80, 443             | DNS, HTTP, HTTPS |
| 192.168.1.3    | 80, 554                 | HTTP, RTSP       |
| 192.168.1.10   | 49152, 62078            | iPhone sync      |
| 192.168.1.13   | 8008, 8009, 8443, 9000  | Web services     |
| 192.168.1.15   | 135, 139, 445, 902, 912, 2869 | Windows SMB/Remote Access |

---

## 🔍 Analysis
- Devices exposing **HTTP/HTTPS ports** may host web interfaces — must use authentication.
- **SMB ports (445/139)** indicate Windows file sharing — can be targeted by ransomware if unpatched.
- **RTSP (554)** might belong to CCTV cameras — should be protected with strong credentials.
- Some mobile devices (49152, 62078) communicate via sync ports — low risk but should be segmented.

---

## 🛡️ Recommendations
- Disable unused ports and services.
- Keep IoT and router firmware up-to-date.
- Restrict remote management access.
- Use strong passwords and network firewalls.

---

## 📁 Files in this Repository
- `task1-port-scan.txt` — Nmap scan results (sanitized)
- `README.md` — Documentation


---

**Author:** Faizul Rahman  
**Internship:** Nexavise Consulting – VAPT Program  
**Date:** October 2025
