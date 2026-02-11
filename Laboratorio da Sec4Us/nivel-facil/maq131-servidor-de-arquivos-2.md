# Maq131 - Servidor de Arquivos 2 — Hacking Essentials

- **Plataforma:** Hacking Essentials (Sec4Us)
- **Categoria:** Hacking Nível Fácil
- **Alvo:** `192.168.10.131` (`CHORA`)
- **Data:** 11/02/2026 *(extraída do log do Nmap)*

---

## 1. Reconhecimento e Varredura

Executei o `nmap` para identificar as portas abertas:

```bash
nmap -sSV 192.168.10.131
```

```text
Starting Nmap 7.98 ( https://nmap.org ) at 2026-02-11 08:23 -0300
Nmap scan report for 192.168.10.131
PORT    STATE SERVICE     VERSION
22/tcp  open  ssh         OpenSSH 7.2p2 Ubuntu 4ubuntu2.1 (Ubuntu Linux; protocol 2.0)
80/tcp  open  http        Apache httpd 2.4.18 ((Ubuntu))
139/tcp open  netbios-ssn Samba smbd 3.X - 4.X (workgroup: WORKGROUP)
445/tcp open  netbios-ssn Samba smbd 3.X - 4.X (workgroup: WORKGROUP)
Service Info: Host: CHORA; OS: Linux
```

## 2. Exploração (Samba `is_known_pipename` — CVE-2017-7494)

Pesquisando pela versão do Samba (inferior à `4.5.9`), identifiquei a vulnerabilidade **SambaCry (`is_known_pipename` / CVE-2017-7494)**.

> **Como funciona:** o atacante envia uma biblioteca compartilhada maliciosa (`.so`) para um compartilhamento gravável e solicita ao serviço SMB que a carregue via *pipe* através de `IPC$`, passando o caminho absoluto da biblioteca. Como o Samba não validava corretamente a origem da requisição e rodava como `root`, a biblioteca é carregada e executada com privilégios máximos.

## 3. Captura da Flag

Com acesso `root`, localizei e li `/root/flag.txt`:

```bash
locate flag.txt
# /root/flag.txt
```

- **Flag:** `<FLAG_REDACTED>`
