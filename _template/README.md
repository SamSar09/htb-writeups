# <Machine name> — Hack The Box

| Field | Value |
|-------|-------|
| Platform | Hack The Box |
| Operating system | Linux / Windows |
| Difficulty | Easy / Medium / Hard |
| Status | Retired (date) / Starting Point |
| IP | 10.10.x.x |
| Techniques | e.g. IDOR, file upload, SUID |
| Date solved | YYYY-MM-DD |

---

## Executive summary

2–4 sentences: what was compromised, how, and how severe it is. Write this last, once you know the full chain.

**Attack chain:** `Recon → Vuln 1 → Initial access → Lateral movement → Root`

---

## 1. Reconnaissance

### 1.1 Port scan

```bash
nmap -p- --min-rate 5000 -n -Pn 10.10.x.x -oG allPorts
nmap -sCV -p22,80 10.10.x.x -oN targeted
```

```
# Paste the relevant scan output here (text, not a screenshot)
PORT   STATE SERVICE VERSION
22/tcp open  ssh     OpenSSH ...
80/tcp open  http    Apache ...
```

| Port | Service | Version | Notes |
|------|---------|---------|-------|
| 22 | SSH | | |
| 80 | HTTP | | |

### 1.2 Web / service enumeration

```bash
gobuster dir -u http://10.10.x.x -w /usr/share/wordlists/dirb/common.txt
```

Findings:

![description](img/01-web.png)

---

## 2. Exploitation — Initial access

### Vulnerability: <name> (<OWASP category / CWE>)

**What it is:** brief explanation of the vulnerability.
**Where it is:** affected endpoint, parameter or service.

**Steps:**

```bash
# exact commands, as text so they can be copied
```

![description](img/02-exploitation.png)

**Result:** shell as `www-data`.

---

## 3. Post-exploitation / Lateral movement

```bash
# enumeration inside the machine
```

Credentials found: `user : ********` (redacted)

---

## 4. Privilege escalation

**Vector:** e.g. SUID binary, sudo misconfiguration, cron, kernel.

```bash
find / -perm -4000 2>/dev/null
```

Explanation of why it works and the steps:

```bash
# commands
```

**Result:** shell as `root`.

---

## 5. Flags

| Flag | Value |
|------|-------|
| user.txt | `***redacted***` |
| root.txt | `***redacted***` |

---

## 6. Remediation

| Vulnerability | Severity | Recommendation |
|----------------|-----------|---------------|
| | High | |
| | Critical | |

---

## 7. Lessons learned

- What was new to you.
- Where you got stuck and how you solved it.

## References

- [GTFOBins](https://gtfobins.github.io/)
- [HackTricks](https://book.hacktricks.wiki/)
