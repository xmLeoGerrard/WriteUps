# Maq100 - Servidor DNS — Hacking Essentials

- **Plataforma:** Hacking Essentials (Sec4Us)
- **Categoria:** Hacking Nível Fácil
- **Alvo:** `192.168.10.100`
- **Data:** 24/01/2026 *(última edição no Notion)*

---

## Dica do Lab

> Será que esse servidor `192.168.10.100` está com o DNS bem configurado? Teste e capture a tão esperada flag na transferência de zona.

## 1. Reconhecimento e Varredura

Ao executar o `nmap`, identifiquei as seguintes portas abertas:

```text
PORT   STATE SERVICE VERSION
22/tcp open  ssh     OpenSSH 6.7p1 Debian 5+deb8u3 (protocol 2.0)
53/tcp open  domain  ISC BIND 9.9.5-9+deb8u8 (Debian Linux)
80/tcp open  http    Apache httpd 2.4.10 ((Debian))
Service Info: OS: Linux
```

## 2. Enumeração e Transferência de Zona DNS

Verificando o serviço HTTP na porta `80`, encontrei o domínio configurado no servidor:

```text
labpentestbrasil.com
```

Com o domínio e o servidor DNS (porta `53`), executei uma tentativa de **transferência de zona DNS (AXFR)**, que estava mal configurada e permitiu listar os registros internos do domínio — incluindo o hash/flag da máquina:

- **Flag:** `<FLAG_REDACTED>`
