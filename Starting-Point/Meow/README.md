# Meow — Hack The Box

| Field | Value |
|-------|-------|
| Platform | Hack The Box |
| Operating system | Linux |
| Difficulty | Easy |
| Status | Starting Point |
| IP | 10.129.169.107 |
| Techniques | Telnet default login |
| Date solved | 2026-12-09 |

---

## Executive summary

Meow runs a Telnet service (port 23) on a Linux host. 
The root account has no password set, so anyone who connects can log in directly as root and take full control of the machine — no exploit required.


**Attack chain:** `Recon → Telnet (port 23) → Root login with no password → Root`

---

## 1. Reconnaissance

### 1.1 VPN connection

```bash
sudo openvpn Meow.ovpn
ip a            # verify the tun0 interface and connectivity
```

### 1.2 Port scan

```bash
sudo nmap -privileged -sV -sC -oN meow_nmap_scan.txt 10.129.169.107
nmap -sCV -p23 10.129.169.107 -oA _work/scan
```

```
23/tcp open telnet Linux telnetd
Service Info: OS: Linux; CPE: cpe:/o:linux:linux_kernel
```

| Port | Service | Version | Notes |
|------|---------|---------|-------|
| 23/tcp | telnet | Linux telnetd | Only exposed service; led to root. | 

### 1.3 Service enumeration

Port 23 serves a telnet network protocol based on TCP/IP

---

## 2. Exploitation — Initial access

### Vulnerability: Telnet — root login with no password (CWE-306: Missing Authentication for Critical Function)

**What it is:** The access to the root via telnet communication doesn't have authentication.

**Where it is:** The vulnerability happened in the 23/tcp port for the telnet connection.

**Steps:** 1. Access via the telnet command; 2. Use root as username with empty password. 

```bash
telnet 10.129.169.107
```

**Result:** shell/access as root.

---

## 3. Flags

| Flag | Value |
|------|-------|
| root.txt / flag.txt | `***redacted***` |

---

## 4. Remediation

| Vulnerability | Severity | Recommendation |
|----------------|-----------|---------------|
| (blank root password / no auth) | Critical | Assign a strong password to the root access. |
| (telnet in cleartext) | Medium | Replace telnet with SSH connection. |

## References

- [HackTricks — Pentesting Telnet](https://book.hacktricks.wiki/en/network-services-pentesting/pentesting-telnet.html)

