# 🐳 Serviços com Docker Compose

Coleção de arquivos `docker-compose.yml` prontos para uso, organizados por serviço, seguindo um padrão consistente de estrutura, variáveis de ambiente e boas práticas.

---

## 📁 Estrutura do Projeto

```
servicos-docker-compose/
├── dns - pihole/
├── joomla/
├── minecraft-java-mods/
├── mysql e phpmyadmin/
├── nginx-proxy-manager/
├── portainer/
└── samba e filebrowser/
```

Cada pasta contém:

| Arquivo | Descrição |
|---|---|
| `docker-compose.yml` | Definição do serviço |
| `env.example` | Variáveis de ambiente necessárias — copie para `.env` |

---

## 🚀 Como usar

**1. Clone o repositório**
```bash
git clone https://github.com/caiosimioni/servicos-docker-compose.git
cd servicos-docker-compose
```

**2. Entre na pasta do serviço desejado**
```bash
cd nginx-proxy-manager
```

**3. Copie e edite o arquivo de variáveis**
```bash
cp env.example .env
nano .env
```

**4. Suba o serviço**
```bash
docker compose up -d
```

**5. Acompanhe os logs**
```bash
docker compose logs -f
```

---

## 🗂️ Serviços disponíveis

### 🌐 Nginx Proxy Manager
Gerenciamento de proxy reverso com interface web. Ponto de entrada para todos os outros serviços via domínio/subdomínio.
- **Imagem:** `jc21/nginx-proxy-manager`
- **Redes:** cria a rede `proxy` usada pelos demais serviços

---

### 🧭 Portainer
Interface web para gerenciamento visual de containers, imagens, volumes e redes Docker.
- **Imagem:** `portainer/portainer-ce`
- **Redes:** `proxy`

---

### 🛡️ Pi-hole (DNS)
Servidor DNS local com bloqueio de anúncios e gerenciamento de registros DNS internos.
- **Imagem:** `pihole/pihole`
- **Redes:** `proxy` + IPvlan com IP fixo `10.0.0.100`
- **Requer:** interface de rede do host configurada no `.env`

---

### 🗄️ MySQL + PHPMyAdmin
Stack de banco de dados relacional com interface web de administração.
- **Imagens:** `mysql` + `phpmyadmin`
- **Redes:** cria a rede interna `mysql` + `proxy` (apenas PHPMyAdmin)

---

### 📝 Joomla
CMS para criação e gerenciamento de sites, conectado à stack MySQL externa.
- **Imagem:** `joomla`
- **Redes:** `proxy` + `mysql` (externa)
- **Requer:** banco de dados criado previamente na stack MySQL

---

### 📁 Samba + FileBrowser
Servidor de arquivos com interface web (FileBrowser) e compartilhamento de rede local (Samba/SMB).
- **Imagens:** `filebrowser/filebrowser` + `dockurr/samba`
- **Redes:** `proxy` (FileBrowser) + `host` (Samba)

---

### ⛏️ Minecraft Java com Mods
Servidor Minecraft Java Edition com suporte a mods via Fabric/Forge/NeoForge.
- **Imagem:** `itzg/minecraft-server`
- **Redes:** nenhuma (porta exposta diretamente)
- **Requer:** mods já baixados em `./data/mods`

---

## 🔗 Dependências entre serviços

```
                    [ Pi-hole DNS ]
                         │ dns: 10.0.0.100
         ┌───────────────┼───────────────┐
         ▼               ▼               ▼
[Nginx Proxy Manager]  [MySQL]      [outros...]
         │               │
    rede: proxy     rede: mysql
         │               │
    ┌────┴────┐      ┌────┴────┐
    │Portainer│      │PHPMyAdm.│
    │FileBrows│      │ Joomla  │
    │Pi-hole  │      └─────────┘
    │Joomla   │
    └─────────┘
```

> O **Nginx Proxy Manager** cria a rede `proxy`. Todos os serviços que precisam de proxy reverso se conectam a ela.
> O **MySQL** cria a rede `mysql`. Serviços que precisam de banco de dados se conectam a ela.

---

## 📋 Padrão dos arquivos

Todos os `docker-compose.yml` seguem a mesma estrutura:

- Versão fixa da imagem (sem `latest`)
- `restart: unless-stopped`
- Volumes em `./data` e `./config` (relativos à pasta do serviço)
- Variáveis de ambiente via `.env`
- `healthcheck` configurado em todos os serviços
- Comentários explicativos em português

---

## ⚠️ Antes de subir qualquer serviço

- Copie `env.example` para `.env` e preencha os valores
- Leia a seção **Pré-requisitos** no topo de cada `docker-compose.yml`
- Suba o **Nginx Proxy Manager** primeiro — ele cria a rede `proxy`
- Suba o **MySQL** antes do Joomla — ele cria a rede `mysql`

---

## 👤 Autor

**Caio Simioni** — [github.com/caiosimioni](https://github.com/CaioSimioni)