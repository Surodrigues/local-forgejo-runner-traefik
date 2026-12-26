# 🚀 Plataforma Local de Git e CI/CD (`projeto-forgejo`)

> Solução completa, leve e replicável para hospedar repositórios Git, imagens Docker e deploy contínuo (CI/CD) dentro da sua própria rede local — sem depender de serviços em nuvem.

---

## 🏗️ Arquitetura da Solução

Todos os serviços rodam isolados em contêineres conectados na mesma rede interna (`devops-net`):

| Componente | Papel na Arquitetura | Acesso |
| :--- | :--- | :--- |
| **Traefik** | Proxy reverso automático na porta `80` | Entrada única da rede |
| **Forgejo** | Servidor Git + Container Registry integrado | `http://<servidor>/forgejo/` |
| **Forgejo Runner** | Executa pipelines de build e sobe os apps no push | Interno (`devops-net`) |
| **Aplicações** | Contêineres publicados automaticamente | `http://<servidor>/<app>` |

---

## 📋 Pré-requisitos no Servidor

Antes de iniciar a instalação na máquina que servirá como host:

1. **Docker instalado:** Docker Desktop (Windows) ou Docker Engine + Compose (Linux).
2. **Liberar o Registry interno via HTTP (`insecure-registries`):**
   * **Windows (Docker Desktop):** Abra *Settings > Docker Engine*, adicione a linha abaixo no JSON e clique em **Apply & restart**:
     ```json
     {
       "insecure-registries": ["forgejo:3000"]
     }
     ```
   * **Linux:** Adicione `"insecure-registries": ["forgejo:3000"]` em `/etc/docker/daemon.json` e execute `sudo systemctl restart docker`.
3. **Firewall (apenas Windows):** Libere a entrada na **porta TCP 80** no *Windows Defender Firewall* para que outros computadores da rede acessem o servidor.

---

## ⚙️ Instalação do Servidor (Passo a Passo)

### Passo 1: Preparar os arquivos de ambiente
Clone este repositório na máquina servidora e crie os arquivos `.env` a partir dos modelos:

```bash
cp .traefik.env.example .traefik.env
cp .forgejo.env.example .forgejo.env
cp .runner.env.example .runner.env
```

Edite o arquivo **`.forgejo.env`** substituindo `seu-servidor` pelo nome (hostname) ou IP da máquina na rede local:

```env
FORGEJO__server__DOMAIN=nome-do-seu-pc
FORGEJO__server__ROOT_URL=http://nome-do-seu-pc/forgejo/
```

### Passo 2: Subir o Traefik e o Forgejo
```bash
docker compose up -d traefik forgejo
```

### Passo 3: Criar o Administrador e Gerar o Token do Runner
1. Acesse **`http://<nome-do-seu-pc>/forgejo/`** no navegador e conclua a instalação inicial criando a conta de administrador.
2. No menu do seu avatar (canto superior direito), acesse **Administração do Site > Actions > Runners**.
3. Clique em **Create new runner** e copie o token gerado.

### Passo 4: Configurar e Registrar o Runner
Crie a pasta de dados e o arquivo `config.yml` do Runner:

```bash
mkdir -p ./runner-data

cat << 'EOF' > ./runner-data/config.yml
log:
  level: info

runner:
  file: .runner
  capacity: 1
  timeout: 3h
  insecure: true

container:
  network: devops-net
  privileged: false
  volumes:
    - /var/run/docker.sock:/var/run/docker.sock
EOF
```

Execute o comando de registro correspondente ao seu sistema operacional (substituindo `<SEU_TOKEN>`):

* **Windows (Git Bash):**
  ```bash
  MSYS_NO_PATHCONV=1 docker run --rm -it \
    --network devops-net \
    -v "$(pwd)/runner-data:/data" \
    -w /data \
    data.forgejo.org/forgejo/runner:13 \
    forgejo-runner register --no-interactive \
    --instance http://forgejo:3000 \
    --token <SEU_TOKEN> \
    --name runner-local \
    --labels docker:docker://docker:27-cli,ubuntu-latest:docker://node:22-bookworm
  ```

* **Linux:**
  ```bash
  docker run --rm -it \
    --network devops-net \
    -v "$(pwd)/runner-data:/data" \
    -w /data \
    data.forgejo.org/forgejo/runner:13 \
    forgejo-runner register --no-interactive \
    --instance http://forgejo:3000 \
    --token <SEU_TOKEN> \
    --name runner-local \
    --labels docker:docker://docker:27-cli,ubuntu-latest:docker://node:22-bookworm
  ```

### Passo 5: Iniciar toda a plataforma
```bash
docker compose up -d
```
> **Verificação:** Volte em **Administração do Site > Actions > Runners** e confirme que o `runner-local` está com o status verde (**Idle**).

---

## 🏢 Configuração da Organização (Credenciais Compartilhadas)

Configure uma única vez na **Organização** do Forgejo para que todos os repositórios da equipe herdem as credenciais de deploy automaticamente:

1. **Gerar Token Pessoal:** Vá em *Configurações do Usuário > Aplicações > Gerenciar Tokens de Acesso*, crie um token com permissão **`package: Read and Write`** e copie.
2. **Criar Organização:** Clique no botão `+` no topo > *Nova Organização* para agrupar os projetos da equipe.
3. **Cadastrar Credenciais:** Acesse *Configurações da Organização > Actions*:
   * Na aba **Secrets**, crie `FORGEJO_TOKEN` colando o token copiado.
   * Na aba **Variables**, crie `REGISTRY_USER` informando seu nome de usuário no Forgejo.

---

## 💻 Guia do Desenvolvedor: Como Publicar uma Aplicação

Para ativar o deploy automático em qualquer projeto da Organização:

### 1. Adicione um `Dockerfile`
Garanta que existe um arquivo `Dockerfile` funcional na raiz do repositório da sua aplicação.

### 2. Copie os templates para o seu projeto
Crie a pasta oculta `.forgejo/workflows/` no seu repositório e copie os dois arquivos da pasta `app-template/` deste projeto:

* `app-template/.template.env` ➡️ **Raiz do seu projeto**
* `app-template/template-deploy.yml` ➡️ **Dentro de `.forgejo/workflows/`**

```text
meu-projeto/
├── .template.env                 <-- Colado na raiz
├── Dockerfile                   <-- Arquivo Docker do seu projeto
├── src/                         <-- Código-fonte
└── .forgejo/
    └── workflows/
        └── template-deploy.yml  <-- Colado dentro de .forgejo/workflows/
```

### 3. Preencha o `.template.env`
Abra o arquivo **`.template.env`** na raiz do seu projeto e ajuste os três valores:

```env
APP_NAME=sistema-estoque     # Nome único do contêiner (sem espaços ou acentos)
APP_PATH=/estoque            # Rota na URL: http://<servidor>/estoque
INTERNAL_PORT=80             # Porta interna exposta no Dockerfile (ex: 80, 3000, 8080)
```

### 4. Envie para a branch `main`
```bash
git add .template.env .forgejo/workflows/template-deploy.yml
git commit -m "ci: configura deploy automatico"
git push origin main
```
> **Acompanhamento:** Veja o progresso na aba **Actions** do repositório. Assim que concluir, o sistema estará disponível em `http://<nome-do-servidor>/estoque`.

---

## 🛠️ Comandos Úteis de Manutenção

| Ação | Comando |
| :--- | :--- |
| **Acompanhar logs do Runner** | `docker logs -f forgejo-runner` |
| **Reiniciar todos os serviços** | `docker compose restart` |
| **Listar aplicações publicadas** | `docker ps` |
| **Parar toda a plataforma** | `docker compose down` |

---

*Gerado com ajuda de IA — Google Gemini (LLM desenvolvida pelo Google).*
