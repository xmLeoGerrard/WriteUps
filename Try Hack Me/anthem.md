# Anthem — TryHackMe

- **Plataforma:** TryHackMe
- **Link:** https://tryhackme.com/r/room/anthem
- **Objetivo:** Capturar as flags da máquina.
- **Data estimada:** Abril/2024

---

## 1. Reconhecimento e Varredura

Inicialmente, executei o `nmap` e identifiquei duas portas abertas:

```text
80/tcp    HTTP
3389/tcp  RDP
```

## 2. Enumeração Web

Acessando o site na porta `80`, encontrei um blog com dois posts:
- Um informava que estavam contratando e indicava contato pelo e-mail `JD@anthem.com`.
- O outro agradecia ao administrador do blog, mencionando poemas. Pesquisando o poema, descobri que o autor era **Solomon Grundy**.

Enquanto inspecionava o código HTML da página, encontrei uma flag oculta:

- **Flag (HTML):** `<FLAG_REDACTED>`

Observando o perfil do autor do blog, vi que o nome era **Jane Doe**, cujas iniciais formavam o e-mail `JD@anthem.com`. Fazendo a associação com **Solomon Grundy**, deduzi que o e-mail do administrador seria `SG@anthem.com`.

Em seguida, executei o `dirsearch`:

```bash
dirsearch -e php,asp,aspx,pl,js,html,xml,txt,pdf,jpg,png -u http://10.10.116.52/ -w /usr/share/dirb/wordlists/big.txt -t 100 -r -F -R 2 -f 2>/dev/null
```

Os diretórios e arquivos mais relevantes encontrados foram:

- **`/robots.txt`:** continha a senha `UmbracoIsTheBest!`.
- **`/umbraco/`:** painel de administração do blog, onde também encontrei duas flags nos metadados/páginas (`<FLAG_REDACTED>` e `<FLAG_REDACTED>`).

## 3. Acesso Inicial (RDP)

Com o usuário `SG` (de Solomon Grundy) e a senha `UmbracoIsTheBest!`, tentei autenticar via Remote Desktop (porta `3389`):

```bash
rdesktop <IP_DA_MAQUINA>
```

O login foi bem-sucedido.

## 4. Escalação de Privilégios

Já dentro do Windows 10, explorei o **Local Disk (C:)**, habilitei a exibição de arquivos ocultos (**View → Hidden items**) e encontrei o diretório `backup`, contendo apenas o arquivo `restore`.

Ao tentar abrir o arquivo, o sistema informou que era necessário ter permissão. Então:

1. Abri as **Propriedades** do arquivo `restore` e verifiquei o proprietário — era o meu próprio usuário (`SG`).
2. Na aba **Segurança**, adicionei meu usuário e concedi **Controle Total**.
3. Consegui abrir o arquivo e encontrei a senha `ChangeMeBaby1MoreTime`.

Suspeitando ser a senha do administrador, tentei acessar `C:\Users\Administrator` e utilizei a credencial para confirmar o acesso privilegiado. Por fim, na Área de Trabalho (`Desktop`) do administrador, encontrei o arquivo de texto com a última flag:

- **Flag de administrador:** `<FLAG_REDACTED>`
