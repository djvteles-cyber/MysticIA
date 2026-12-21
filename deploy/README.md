# MysticIA — produção

Esta configuração sobe o MysticIA com Docker Compose, MongoDB autenticado, Meilisearch, PostgreSQL/pgvector para RAG e Caddy para HTTPS automático.

## Requisitos

- Servidor Linux com Docker Engine e plugin Docker Compose.
- Domínio próprio apontando por DNS (registros A/AAAA) para o IP do servidor.
- Portas TCP 80 e 443 liberadas no firewall.
- Recursos suficientes para compilar e executar a aplicação. O primeiro build pode consumir bastante RAM e espaço em disco.

## Preparação única do servidor

1. Instale Docker Engine e Docker Compose pelo procedimento oficial da distribuição.
2. Clone este repositório no servidor:
   `git clone --branch main --depth 1 https://github.com/djvteles-cyber/MysticIA.git /opt/mysticia`
3. Crie a configuração YAML:
   `cp /opt/mysticia/librechat.example.yaml /opt/mysticia/librechat.yaml`
   Revise as opções em `librechat.yaml`; a configuração é montada em modo somente leitura no container.
4. Crie o arquivo de ambiente:
   `cp /opt/mysticia/deploy/.env.production.example /opt/mysticia/deploy/.env`
5. Edite `/opt/mysticia/deploy/.env`: informe o domínio real, e-mail e segredos fortes exclusivos.
6. Gere segredos aleatórios no próprio servidor: `JWT_SECRET=$(openssl rand -hex 32)`, `CREDS_KEY=$(openssl rand -hex 16)`, `CREDS_IV=$(openssl rand -hex 8)`, `MONGO_PASSWORD=$(openssl rand -hex 32)`, `MEILI_MASTER_KEY=$(openssl rand -hex 32)` e `RAG_DB_PASSWORD=$(openssl rand -hex 32)`. Copie cada valor para a variável correspondente. Nunca reutilize os valores de exemplo.
7. Inicie:
   `cd /opt/mysticia && docker compose --env-file deploy/.env -f deploy/compose.production.yaml up -d --build`
8. Confira:
   `docker compose --env-file deploy/.env -f deploy/compose.production.yaml ps`
   `docker compose --env-file deploy/.env -f deploy/compose.production.yaml logs -f api caddy`

O arquivo `.env` contém credenciais e não deve ser enviado ao GitHub. Faça backup seguro dos volumes Docker, especialmente MongoDB e `mysticia-data`.

## Deploy automático por GitHub Actions (opcional)

O workflow `.github/workflows/deploy-mysticia.yml` faz o deploy em um servidor via SSH após push em `main` ou execução manual. Configure estes **Actions secrets** no repositório:

- `DEPLOY_HOST`: IP ou hostname do servidor.
- `DEPLOY_USER`: usuário SSH com permissão para executar Docker Compose.
- `DEPLOY_SSH_KEY`: chave privada SSH dedicada ao deploy.
- `DEPLOY_KNOWN_HOSTS`: chave pública do host obtida e verificada por um canal confiável.
- `DEPLOY_PATH`: caminho absoluto do clone, por exemplo `/opt/mysticia`.

O workflow atualiza o clone e executa `docker compose up -d --build`. Antes do primeiro deploy automático, faça a preparação única e crie `deploy/.env` no servidor. O workflow não cria domínio, servidor nem credenciais.

## Segurança e custos

- Esta configuração não cria nem contrata hospedagem. O custo do servidor, domínio, tráfego e eventuais serviços externos depende do fornecedor escolhido.
- Não exponha MongoDB, Meilisearch ou PostgreSQL diretamente à internet; os serviços ficam apenas na rede Docker interna.
- Use HTTPS e mantenha o sistema operacional, Docker e imagens atualizados.
- Não use dados reais de terceiros em testes. Desative ou controle cadastro público conforme a política de acesso desejada.
- O MysticIA é baseado no LibreChat; confira as licenças e avisos de terceiros antes de redistribuir.
