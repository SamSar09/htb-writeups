# Hack The Box — Writeups

Personal writeups of [Hack The Box](https://www.hackthebox.com) machines, written as pentest reports: reconnaissance, exploitation, privilege escalation and remediation.

> **Disclaimer:** only **retired** or **Starting Point** machines are published, per HTB's content rules. Real flags and passwords are redacted. For educational purposes only.

**HTB profile:** [your-user](https://app.hackthebox.com/profile/XXXXXX)

## Machines

| # | Machine | OS | Difficulty | Key techniques | Writeup |
|---|---------|----|------------|----------------|---------|
| 1 | Oopsie | Linux | Very Easy (Starting Point) | IDOR, cookie tampering, file upload → RCE, PATH hijacking on SUID binary | [View](Starting-Point/Oopsie/README.md) |
| 2 | Archetype | Windows | Very Easy (Starting Point) | Anonymous SMB, MSSQL xp_cmdshell RCE, PowerShell-history credential leak, WinRM | [View](Starting-Point/Archetype/README.md) |
| 3 | Meow | Linux | Very Easy (Starting Point) | Telnet with no authentication (root login, no password) | [View](Starting-Point/Meow/README.md) |

## Structure

```
htb-writeups/
├── README.md               ← this index
├── _template/              ← copy for each new machine
│   ├── README.md
│   └── img/
├── Starting-Point/
│   ├── Archetype/
│   ├── Meow/
│   └── Oopsie/
│       ├── README.md       ← the writeup
│       └── img/            ← screenshots
└── Machines/
    └── <Name>/
```

## Common tools

Nmap · Burp Suite · FoxyProxy · Gobuster/ffuf · Netcat · LinPEAS · GTFOBins
