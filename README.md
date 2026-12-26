Plataforma Local de Git e CI/CD (projeto-forgejo)

Solução completa e leve para hospedar repositórios Git, imagens Docker e deploy contínuo (CI/CD) dentro da sua própria rede local — sem depender de serviços em nuvem ou configurações complexas de servidor.

Como Funciona

Toda a plataforma roda em contêineres conectados na mesma rede interna (devops-net):
1. Traefik (Proxy Reverso): Recebe todos os acessos na porta 80 e direciona automaticamente para o Forgejo ou para cada aplicação publicada.
2. Forgejo (Git + Registry): Hospeda o código-fonte da equipe e armazena as imagens Docker geradas.
3. Forgejo Runner (Automação): Escuta alterações na branch main, constrói a imagem Docker do projeto e coloca o contêiner no ar automaticamente.
Endereços na rede local:
• Interface Git (Forgejo): http://<nome-do-servidor>/forgejo/
• Aplicações publicadas: http://<nome-do-servidor>/<caminho-da-app>

Pré-requisitos

1. Docker instalado na máquina servidora (Docker Desktop no Windows ou Docker Engine no Linux).
2. Liberar o Registry interno via HTTP:
	• No Windows (Docker Desktop): Abra Settings > Docker Engine, adicione "insecure-registries": ["forgejo:3000"] no JSON e clique em Apply & restart.
	• No Linux: Adicione "insecure-registries": ["forgejo:3000"] em /etc/docker/daemon.json e rode sudo systemctl restart docker.
3. Firewall (Windows): Libere a entrada na porta TCP 80 no Windows Defender Firewall para que outros computadores da rede acessem o servidor.

Instalação Passo a Passo (Servidor)


1. Preparar os arquivos de ambiente

Clone este repositório na máquina servidora e crie os arquivos .env a partir dos exemplos:
bash
cp .traefik.env.example .traefik.env
cp .forgejo.env.example .forgejo.env
cp .runner.env.example .runner.env
Use o código com cuidado.
Abra o arquivo .forgejo.env e substitua seu-servidor pelo nome (hostname) ou IP da máquina na sua rede local:
env
FORGEJO__server__DOMAIN=nome-do-seu-pc
FORGEJO__server__ROOT_URL=http://nome-do-seu-pc/forgejo/
Use o código com cuidado.

2. Subir o Traefik e o Forgejo

bash
docker compose up -d traefik forgejo
Use o código com cuidado.

3. Criar o usuário Admin e gerar o token do Runner

1. Acesse http://<nome-do-seu-pc>/forgejo/ no navegador e finalize a instalação criando a conta de administrador.
2. No menu do seu avatar (canto superior direito), vá em Administração do Site > Actions > Runners.
3. Clique em Create new runner e copie o token exibido.

4. Configurar e registrar o Runner

Crie a pasta de configuração do Runner e registre-o na rede interna:
bash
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
Use o código com cuidado.
Agora execute o registro substituindo <SEU_TOKEN> pelo código copiado:
• No Windows (Git Bash):bash
MSYS_NO_PATHCONV=1 docker run --rm -it --network devops-net -v "$(pwd)/runner-data:/data" -w /data data.forgejo.org/forgejo/runner:13 forgejo-runner register --no-interactive --instance http://forgejo:3000 --token <SEU_TOKEN> --name runner-local --labels docker:docker://docker:27-cli,ubuntu-latest:docker://node:22-bookworm
Use o código com cuidado.
• No Linux:bash
docker run --rm -it --network devops-net -v "$(pwd)/runner-data:/data" -w /data data.forgejo.org/forgejo/runner:13 forgejo-runner register --no-interactive --instance http://forgejo:3000 --token <SEU_TOKEN> --name runner-local --labels docker:docker://docker:27-cli,ubuntu-latest:docker://node:22-bookworm
Use o código com cuidado.

5. Iniciar toda a plataforma

bash
docker compose up -d
Use o código com cuidado.
Volte na tela Actions > Runners do Forgejo e confirme que o runner-local está com status verde (Idle).

Configuração Única da Organização

Para que todos os projetos compartilhem as credenciais de deploy sem precisar configurar repositório por repositório:
1. Crie um Token Pessoal: Vá em Configurações do Usuário > Aplicações > Gerenciar Tokens de Acesso, gere um token com permissão package: Read and Write e copie.
2. Crie uma Organização no Forgejo (botão + no topo > Nova Organização) para agrupar os projetos da equipe.
3. Acesse Configurações da Organização > Actions:
	• Em Secrets, crie FORGEJO_TOKEN colando o token gerado.
	• Em Variables, crie REGISTRY_USER informando seu nome de usuário do Forgejo.

Como Publicar uma Nova Aplicação (Guia do Desenvolvedor)

Para ativar o deploy automático no seu projeto, siga os passos abaixo no seu computador local:

1. Garanta que seu projeto tenha um Dockerfile

Na pasta raiz do seu projeto, deve existir um arquivo Dockerfile funcional que gere a imagem da sua aplicação.

2. Copie os arquivos da pasta app-template/ para o seu projeto

No repositório local da sua aplicação, crie a pasta oculta .forgejo/workflows/ e copie os dois arquivos de app-template/ para os seguintes locais:
• Copie app-template/.template.env para a raiz do seu projeto.
• Copie app-template/template-deploy.yml para dentro da pasta .forgejo/workflows/ do seu projeto.
A estrutura final do seu projeto ficará assim:
Mostrar código
Baixar SVG do diagrama
(Dica via terminal: estando dentro da pasta meu-projeto/, você pode rodar mkdir -p .forgejo/workflows e copiar os arquivos para lá).

3. Configure o .template.env do seu projeto

Abra o arquivo .template.env que você acabou de colar na raiz e preencha com os dados da sua aplicação:
env
APP_NAME=sistema-estoque     # Nome único para o contêiner (sem espaços ou acentos)
APP_PATH=/estoque            # Caminho na URL: http://<servidor>/estoque
INTERNAL_PORT=80             # Porta em que sua app roda dentro do contêiner (ex: 80, 3000, 8080)
Use o código com cuidado.

4. Faça o Push para a main

Envie os novos arquivos para o repositório no Forgejo:
bash
git add .template.env .forgejo/workflows/template-deploy.yml
git commit -m "ci: configura deploy automatico"
git push origin main
Use o código com cuidado.
Pronto! Acompanhe a execução na aba Actions do seu repositório no Forgejo. Assim que finalizar, sua aplicação estará acessível em http://<nome-do-servidor>/estoque.

Comandos Úteis de Manutenção

• Ver logs do Runner: docker logs -f forgejo-runner
• Reiniciar toda a plataforma: docker compose restart
• Listar aplicações no ar: docker ps

___
Gerado com IA — Google Gemini (LLM desenvolvida pelo Google).
