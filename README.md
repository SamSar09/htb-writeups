# Hack The Box — Writeups

Writeups personales de máquinas de [Hack The Box](https://www.hackthebox.com), escritos como reportes de pentesting: reconocimiento, explotación, escalada de privilegios y remediación.

> **Aviso:** solo se publican máquinas **retiradas** o de **Starting Point**, según las reglas de publicación de HTB. Las flags y contraseñas reales están censuradas. Contenido con fines educativos.

**Perfil HTB:** [tu-usuario](https://app.hackthebox.com/profile/XXXXXX)

## Máquinas

| # | Máquina | SO | Dificultad | Técnicas clave | Writeup |
|---|---------|----|------------|----------------|---------|
| 1 | Oopsie | Linux | Very Easy (Starting Point) | IDOR, manipulación de cookies, file upload → RCE, PATH hijacking en binario SUID | [Ver](Starting-Point/Oopsie/README.md) |

## Estructura

```
htb-writeups/
├── README.md               ← este índice
├── _plantilla/             ← copiar para cada máquina nueva
│   ├── README.md
│   └── img/
├── Starting-Point/
│   └── Oopsie/
│       ├── README.md       ← el writeup
│       └── img/            ← capturas
└── Machines/
    └── <Nombre>/
```

## Herramientas habituales

Nmap · Burp Suite · FoxyProxy · Gobuster/ffuf · Netcat · LinPEAS · GTFOBins
