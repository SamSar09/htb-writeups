# <Nombre de la máquina> — Hack The Box

| Campo | Valor |
|-------|-------|
| Plataforma | Hack The Box |
| Sistema operativo | Linux / Windows |
| Dificultad | Easy / Medium / Hard |
| Estado | Retirada (fecha) / Starting Point |
| IP | 10.10.x.x |
| Técnicas | ej. IDOR, file upload, SUID |
| Fecha de resolución | AAAA-MM-DD |

---

## Resumen ejecutivo

2–4 frases: qué se comprometió, cómo, y qué tan grave es. Escríbelo al final, cuando ya sepas toda la cadena.

**Cadena de ataque:** `Recon → Vuln 1 → Acceso inicial → Movimiento lateral → Root`

---

## 1. Reconocimiento

### 1.1 Escaneo de puertos

```bash
nmap -p- --min-rate 5000 -n -Pn 10.10.x.x -oG allPorts
nmap -sCV -p22,80 10.10.x.x -oN targeted
```

```
# Pega aquí la salida relevante del escaneo (texto, no captura)
PORT   STATE SERVICE VERSION
22/tcp open  ssh     OpenSSH ...
80/tcp open  http    Apache ...
```

| Puerto | Servicio | Versión | Notas |
|--------|----------|---------|-------|
| 22 | SSH | | |
| 80 | HTTP | | |

### 1.2 Enumeración web / de servicios

```bash
gobuster dir -u http://10.10.x.x -w /usr/share/wordlists/dirb/common.txt
```

Hallazgos:

![descripción](img/01-web.png)

---

## 2. Explotación — Acceso inicial

### Vulnerabilidad: <nombre> (<categoría OWASP / CWE>)

**Qué es:** explicación breve de la vulnerabilidad.
**Dónde está:** endpoint, parámetro o servicio afectado.

**Pasos:**

```bash
# comandos exactos, en texto para que se puedan copiar
```

![descripción](img/02-explotacion.png)

**Resultado:** shell como `www-data`.

---

## 3. Post-explotación / Movimiento lateral

```bash
# enumeración dentro de la máquina
```

Credenciales encontradas: `usuario : ********` (censurada)

---

## 4. Escalada de privilegios

**Vector:** ej. binario SUID, sudo mal configurado, cron, kernel.

```bash
find / -perm -4000 2>/dev/null
```

Explicación de por qué funciona y pasos:

```bash
# comandos
```

**Resultado:** shell como `root`.

---

## 5. Flags

| Flag | Valor |
|------|-------|
| user.txt | `HTB{***censurada***}` |
| root.txt | `HTB{***censurada***}` |

---

## 6. Remediación

| Vulnerabilidad | Severidad | Recomendación |
|----------------|-----------|---------------|
| | Alta | |
| | Crítica | |

---

## 7. Lecciones aprendidas

- Qué fue nuevo para ti.
- Dónde te atascaste y cómo lo resolviste.

## Referencias

- [GTFOBins](https://gtfobins.github.io/)
- [HackTricks](https://book.hacktricks.wiki/)
