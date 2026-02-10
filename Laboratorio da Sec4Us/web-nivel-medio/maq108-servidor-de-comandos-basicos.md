# Maq108 - Servidor de Comandos Básicos — Hacking Essentials

- **Plataforma:** Hacking Essentials (Sec4Us)
- **Categoria:** WEB Hacking Nível Médio
- **Alvo:** `192.168.10.108`
- **Data:** 10/02/2026 *(extraída do log do Nmap)*

---

## 1. Reconhecimento e Varredura

Comecei executando o `nmap`:

```bash
nmap -sSV 192.168.10.108
```

```text
Starting Nmap 7.98 ( https://nmap.org ) at 2026-02-10 09:56 -0300
Nmap scan report for 192.168.10.108
PORT    STATE SERVICE  VERSION
22/tcp  open  ssh      OpenSSH 4.6p1 Debian 5build1 (protocol 2.0)
25/tcp  open  smtp     Postfix smtpd
80/tcp  open  http     Apache httpd 2.2.4 ((Ubuntu) PHP/5.2.3-1ubuntu6)
110/tcp open  pop3     Dovecot pop3d
143/tcp open  imap     Dovecot imapd
993/tcp open  ssl/imap Dovecot imapd
995/tcp open  ssl/pop3 Dovecot pop3d
Service Info: Host: intraweb.localdomain; OS: Linux
```

## 2. Bypass de Login (SQL Injection) e Command Injection

> _[Nota: capturas de tela originais do Notion removidas neste export.]_

Na porta `80`, encontrei uma página de login vulnerável a **SQL Injection** clássico (`' or 1=1 -- -`):
- `'` fecha a string SQL anterior.
- `or 1=1` torna a condição sempre verdadeira.
- `-- -` comenta o restante da consulta (incluindo a verificação da senha).

Após autenticar, a aplicação exibia uma interface para consultar métricas de diretórios do sistema. Interceptando a requisição no **Burp Suite**, vi que o parâmetro `dir` era enviado diretamente ao servidor e concatenado em um comando do sistema.

Inserindo `;` após o diretório, confirmei **Command Injection (RCE)** e verifiquei a presença de `/bin/nc` com `whereis nc`, estabelecendo uma *reverse shell* para minha máquina.

## 3. Escalação de Privilégios (`sock_sendpage()`)

Executando `uname -a`, identifiquei o kernel **Linux `2.6.22`** (Ubuntu), vulnerável ao exploit local **`sock_sendpage()`**.

Transferi o código-fonte em C usando *heredoc*:

```bash
cat << 'EOF' > /tmp/teste.c
# <código do exploit sock_sendpage>
EOF
```

Compilei com `gcc`, executei e obtive acesso `root`.

## 4. Captura da Flag

Acessei `/root/flag.txt` e capturei a flag:

- **Flag:** `<FLAG_REDACTED>`
