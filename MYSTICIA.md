# MysticIA — Documento Mestre

> Documento central de direção, arquitetura, decisões e andamento do projeto. Atualizar este arquivo quando uma decisão estrutural mudar.

## 1. Identidade e objetivo

**MysticIA** é o projeto de IA unificada baseado no LibreChat. A intenção é evoluir a plataforma existente para concentrar experiências de criação e desenvolvimento com IA, preservando a base funcional do LibreChat em vez de reconstruir uma plataforma de chat do zero.

- Repositório: https://github.com/djvteles-cyber/MysticIA
- Base técnica atual: LibreChat, versão declarada no `package.json`: `v0.8.9`.
- Licença da base: MIT (consulte também o arquivo `LICENSE`).
- Branch padrão atual: `main`.
- Branch de desenvolvimento: `dev`.

## 2. Arquitetura de referência

O repositório mantém a arquitetura modular do LibreChat:

| Área | Responsabilidade |
|---|---|
| `client/` | Aplicação React e interface web |
| `packages/api/` | Serviços e lógica de backend em TypeScript |
| `packages/data-provider/` | Tipos, configuração e contratos compartilhados |
| `packages/data-schemas/` | Modelos e operações de persistência |
| `packages/client/` | Primitivos e componentes compartilhados |
| `packages/chat/` | Estado, transporte e componentes compartilhados de chat |
| `api/` | Camada legada de integração/rotas; não adicionar nova lógica de negócio aqui |
| `config/`, `docker-compose*.yml` | Configuração e execução/deploy |
| `.github/workflows/` | CI, verificações e automações |

### Regras obrigatórias de contribuição

- Ler `AGENTS.md` antes de alterar código.
- Desenvolvimento normal parte de `dev` e abre PR para `dev`; não enviar alterações comuns diretamente para `main`.
- Manter cada PR focada e pequena.
- Lógica nova de backend em TypeScript dentro de `packages/api`; persistência em `packages/data-schemas`.
- Novos limites, timeouts e toggles configuráveis devem entrar em `configSchema` de `packages/data-provider/src/config.ts`, com defaults compatíveis.
- Textos visíveis devem ser localizados usando o sistema de tradução existente.
- Preservar temas claro/escuro, acessibilidade e movimento reduzido.
- Para cada workspace alterado, executar `npx tsc --noEmit`; rodar testes focados e verificações estáticas indicadas em `AGENTS.md`.
- Mudanças em inicialização, autenticação, configuração, arquivos ou carregamento de mensagens também exigem avaliar/rodar `npm run lighthouse`.

## 3. Componentes externos planejados

### LibreChat

É a plataforma principal e a base da interface e do backend do MysticIA. Mudanças devem ser incrementais, mantendo compatibilidade com a arquitetura e as instruções de contribuição existentes.

Projeto upstream: https://github.com/LibreChat-AI/LibreChat

### mobile-agent-testers

Componente auxiliar de QA. A integração preparada usa personas web para explorar a interface do MysticIA em uma implantação de staging e produzir relatórios de defeitos.

Projeto: https://github.com/pierridotite/mobile-agent-testers

Limites conhecidos:
- Os agentes exploram e relatam; não corrigem o código automaticamente.
- Não substituem testes determinísticos, revisão de código ou verificações de segurança.
- O MysticIA é web; esta integração desativa personas Android e iOS.
- Os resultados são criptografados com a chave pública da instalação do testador. A chave privada correspondente deve permanecer com o responsável pelo projeto.
- Não usar o repositório upstream do testador como destino dos relatórios. Criar uma cópia própria e executar o setup oficial nela.

## 4. Integração de QA preparada

Arquivos adicionados na branch `mysticia/mobile-agent-testers-integration`:

- `.github/workflows/mobile-agent-testers.yml`: execução manual, valida URL HTTPS pública sem credenciais/query/fragmento, rejeita endereços locais, valida `source_ref` com `git check-ref-format --branch` e confirma pela API que `tester_repo` é um fork de `pierridotite/mobile-agent-testers` e usa a branch padrão desse fork para localizar o workflow; despacha apenas personas web.
- `docs/qa/mobile-agent-testers.md`: pré-requisitos, configuração, execução, privacidade e custos.
- `.github/scripts/merge-gate.mjs` e `merge-gate.test.mjs`: corrigida a descoberta de suites ignoradas por filtros de caminho; agora a verificação lista as execuções do commit e identifica cada workflow pelo campo `path`, com teste unitário dedicado. O check anterior falhava ao consultar o endpoint de execuções por nome de arquivo (HTTP 404); na nova execução, a etapa `Plan path-filtered suites` passou e gerou os contextos ausentes corretamente. Os demais checks da PR ainda estão em execução.

A integração espera:
1. Uma implantação staging pública por HTTPS, com dados fictícios.
2. Uma cópia própria do `mobile-agent-testers`, configurada com `./setup.sh` (ou `setup.ps1` no Windows), incluindo chave pública e segredos do workflow.
3. Um secret `MOBILE_AGENT_TESTERS_TOKEN` no MysticIA, com permissão para disparar Actions na cópia do testador.
4. Credencial de modelo configurada na cópia do testador. O uso de API pode gerar cobrança; não presumir que a execução é gratuita.

Nenhum teste automatizado de agentes foi iniciado nesta integração. Não há relatório de QA até que os pré-requisitos sejam configurados e uma execução seja disparada.

## 5. Fluxo de desenvolvimento

1. Consultar este documento, `AGENTS.md` e `CONTEXT.md`.
2. Identificar um problema ou melhoria específica e conferir se já existe implementação ou issue.
3. Criar uma branch de trabalho a partir de `dev`.
4. Fazer a menor alteração coerente possível, incluindo testes e traduções quando aplicável.
5. Executar os testes e verificações adequados ao escopo.
6. Revisar o diff, segredos, permissões, compatibilidade e comportamento de falha.
7. Abrir PR para `dev`, descrevendo problema, solução, testes executados e limitações.
8. Não fazer merge ou deploy automaticamente sem autorização explícita.

## 6. Identidade visual e interface

- Nome padrão exibido no navegador e no título da aplicação: `MysticIA`.
- Marca padrão: `client/public/assets/mysticia-logo.svg`, usada como logo, ícone do navegador e ícone da aplicação.
- `.env.example` define `APP_TITLE=MysticIA`, `APP_LOGO_URL=assets/mysticia-logo.svg` e `APP_ICON_URL=assets/mysticia-logo.svg`; uma implantação existente deve atualizar seu `.env` com esses valores.
- A marca padrão do componente React também usa `MysticIA` quando a configuração de implantação não informa outro título.
- A atribuição e a licença MIT da base LibreChat devem ser preservadas nos materiais legais e de distribuição.

## 7. Estado atual registrado

- [x] Repositório MysticIA identificado como fork do LibreChat.
- [x] Branch `dev` criada a partir de `main`.
- [x] Branch `mysticia/mobile-agent-testers-integration` criada.
- [x] Workflow manual de QA web adicionado.
- [x] Documentação de integração adicionada.
- [x] Integração ajustada para despachar para uma cópia própria do testador, protegendo a chave privada dos relatórios.
- [x] Workflow permite selecionar a branch do MysticIA a testar, evitando testar `main` por engano.
- [ ] Configurar cópia própria do `mobile-agent-testers`.
- [ ] Configurar `MOBILE_AGENT_TESTERS_TOKEN` no MysticIA.
- [ ] Preparar implantação staging pública e conta de teste fictícia.
- [ ] Configurar credencial do modelo na cópia do testador.
- [ ] Executar primeira rodada de QA e revisar os relatórios.
- [ ] Revisar e integrar a PR #1 após verificações.

PR de integração: https://github.com/djvteles-cyber/MysticIA/pull/1

## 8. Segurança, privacidade e custos

- Nunca gravar tokens, senhas, chaves privadas ou credenciais em commits, issues ou logs.
- Não colocar segredos em inputs de workflows: os inputs de execução podem ser visíveis no GitHub.
- Usar staging com dados fictícios; não apontar agentes exploratórios para produção.
- Guardar a chave privada de descriptografia fora do GitHub e fazer backup seguro.
- Considerar que Actions, modelos externos, armazenamento e deploy podem ter limites ou custos próprios.
- Não disparar workflows que chamem modelos pagos sem credenciais e autorização apropriadas.
- Não alegar que testes passaram sem evidência de execução.

## 9. Histórico de decisões

| Decisão | Estado |
|---|---|
| Usar LibreChat como plataforma principal | Ativa |
| Manter MysticIA como projeto unificado | Ativa |
| Usar mobile-agent-testers como apoio de QA | Preparada; depende de configuração |
| Testar a interface web com personas web | Preparada |
| Desativar personas Android/iOS nesta integração | Ativa |
| Não enviar relatórios criptografados para a chave do upstream | Ativa |


## 10. Preparação de implantação de produção

- `deploy/compose.production.yaml`: stack de produção com API MysticIA construída a partir do repositório, MongoDB com autenticação, Meilisearch, pgvector/RAG e Caddy para HTTPS automático.
- `deploy/Caddyfile`: proxy reverso com certificados TLS automáticos para o domínio configurado.
- `deploy/.env.production.example`: modelo de variáveis; deve ser copiado para `deploy/.env` no servidor e preenchido com segredos gerados localmente. O arquivo real não deve ser versionado.
- `deploy/README.md`: requisitos, preparação inicial, comandos e secrets de deploy.
- `.github/workflows/deploy-mysticia.yml`: valida a configuração Compose em PRs e oferece deploy SSH em `main` quando os secrets de servidor estão configurados.
- Nenhum servidor, domínio, conta de hospedagem ou credencial SSH foi criado. A infraestrutura está preparada em código, mas o deploy real depende de servidor Linux, DNS, portas 80/443 e secrets `DEPLOY_HOST`, `DEPLOY_USER`, `DEPLOY_SSH_KEY`, `DEPLOY_KNOWN_HOSTS` e `DEPLOY_PATH`.
- O workflow não inicia contratação nem serviço pago. A execução de produção deve ser feita apenas após configuração do servidor e do arquivo `deploy/.env`.


### Revisão complementar da implantação

- Compose inclui montagem somente leitura de `librechat.yaml`; o servidor deve criar esse arquivo a partir de `librechat.example.yaml` antes de iniciar.
- Variáveis de identidade MysticIA são definidas no container (`APP_TITLE`, `APP_LOGO_URL`, `APP_ICON_URL`).
- API usa encerramento gracioso de 75 segundos para não interromper operações em andamento.
- A documentação lista geração local de segredos aleatórios. Nenhum segredo real foi incluído no repositório.
- A validação inicial de Compose passou antes desses últimos ajustes; a revisão atualizada ainda precisa de CI para validar novamente.


## 11. Revisão de CI — 21/12/2026

- Na revisão da execução paralela da PR #1, passaram Merge Gate, Merge Gate Tests, Repository Safety, Static Checks, Docker Build Smoke Tests (incluindo inicialização da imagem de produção), Lighthouse CI, Channel Gateway e Bombadil.
- Os testes do backend estavam em execução durante esta revisão; os shards de API e TypeScript concluídos estavam aprovados, enquanto data-schemas, um shard de API e Golden agent runs ainda aguardavam conclusão.
- O frontend teve 1 falha em 7.253 testes: a expectativa do fallback de logo em AuthLayout.spec.tsx ainda apontava para assets/logo.svg, embora a marca padrão já fosse assets/mysticia-logo.svg. Corrigido na branch com commit 1e79d4849417593636a89d5d2fecab95431b49fb; a CI do novo commit deve confirmar a correção.
- A etapa axe-linter pode concluir sem executar a análise real quando AXE_LINTER_API_KEY não está configurado; esse check não deve ser interpretado como auditoria de acessibilidade concluída.
- A validação do workflow de deploy não equivale a implantação: sem servidor e secrets de deploy, nenhuma instância pública é criada.
