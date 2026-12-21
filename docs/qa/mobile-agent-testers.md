# MysticIA — Mobile Agent Testers

## Objetivo

Usar o projeto [mobile-agent-testers](https://github.com/pierridotite/mobile-agent-testers) para explorar a interface web do MysticIA com agentes de QA e produzir relatórios de problemas reproduzíveis.

O MysticIA é uma aplicação web baseada no LibreChat. Portanto, esta integração executa **somente os agentes web**; não tenta instalar ou testar builds Android/iOS que o projeto não fornece.

## O que os agentes verificam

- Navegação, menus e responsividade.
- Fluxos de entrada e conta em ambiente de teste.
- Composição de mensagens e seleção de modelos.
- Configurações, acessibilidade e estados de carregamento.
- Mensagens de erro e comportamentos inconsistentes.
- Problemas reproduzíveis e evidências no relatório.

Os agentes são testadores: não alteram nem corrigem automaticamente o código do MysticIA.

## Pré-requisitos (uma única configuração)

1. Disponibilizar uma implantação **staging pública por HTTPS**, com dados fictícios e uma conta de teste.
2. Criar um token do GitHub com permissão para disparar Actions no repositório `pierridotite/mobile-agent-testers`.
3. Salvar esse token como secret `MOBILE_AGENT_TESTERS_TOKEN` em **Settings → Secrets and variables → Actions** do MysticIA.
4. Configurar `LLM_API_KEY` como secret no repositório `pierridotite/mobile-agent-testers`, usando uma chave de provedor compatível. A execução do modelo pode gerar cobrança; o modelo `haiku` costuma consumir menos que `sonnet`, mas não é gratuito.

Não coloque tokens, chaves ou senhas em arquivos, parâmetros públicos de workflow ou mensagens de chat.

## Como iniciar

O GitHub só disponibiliza o botão **Run workflow** para workflows presentes na branch padrão. Esta alteração está em uma PR para `dev`; depois da revisão, ela precisa entrar no fluxo normal de sincronização de `dev` para `main` para aparecer no menu Actions.

No GitHub do MysticIA:

1. Abra **Actions → Mobile Agent Testers**.
2. Clique em **Run workflow**.
3. Informe a URL HTTPS da implantação staging.
4. Escolha as personas web e o modelo.
5. Inicie a execução e acompanhe o relatório no repositório mobile-agent-testers.

O workflow envia os parâmetros:
- `source_repo=djvteles-cyber/MysticIA`
- `ref=main`
- `android_personas=none`
- `ios_personas=none`
- `web_personas` e `web_url` escolhidos na execução.

## Segurança e custos

- Não use o endereço da produção: os agentes interagem com a interface.
- Use somente contas e dados fictícios no staging.
- A execução requer credenciais externas e pode consumir créditos de API.
- Nenhum teste foi iniciado automaticamente por esta alteração.
- O relatório dos agentes não substitui testes unitários, integração, typecheck ou revisão humana.

## Referências

- [Configuração oficial do mobile-agent-testers](https://github.com/pierridotite/mobile-agent-testers/blob/main/docs/configuration.md)
- [Workflow oficial dos agentes](https://github.com/pierridotite/mobile-agent-testers/blob/main/.github/workflows/agent-testers.yml)
