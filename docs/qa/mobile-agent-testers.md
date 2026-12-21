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

1. Criar uma cópia própria do projeto a partir do template `pierridotite/mobile-agent-testers` (o README oficial recomenda `gh repo create SEU_REPO --public --template pierridotite/mobile-agent-testers --clone`).
2. Dentro da cópia, executar `./setup.sh` (Windows: `./setup.ps1`). O script gera o par de chaves, mantém a chave privada na sua máquina, configura `ARTIFACT_PASSPHRASE`, solicita a credencial do modelo e publica `results_public.pem`. **Guarde a chave privada**: sem ela não será possível descriptografar os relatórios.
3. Criar um token do GitHub com permissão para disparar Actions na sua cópia do testador.
4. Salvar esse token como secret `MOBILE_AGENT_TESTERS_TOKEN` em **Settings → Secrets and variables → Actions** do MysticIA.
5. No workflow do MysticIA, informar o nome da sua cópia no campo `tester_repo` (`dono/repositorio`). O workflow confirma pela API do GitHub que o destino é realmente um fork de `pierridotite/mobile-agent-testers` antes de despachar.

Não coloque tokens, chaves, senhas ou parâmetros de autenticação na URL de staging (incluindo query string e fragmento), em arquivos, inputs públicos de workflow ou mensagens de chat. O workflow rejeita URLs com credenciais, query string ou fragmento.

## Como iniciar

O GitHub só disponibiliza o botão **Run workflow** para workflows presentes na branch padrão. Esta alteração está em uma PR para `dev`; depois da revisão, ela precisa entrar no fluxo normal de sincronização de `dev` para `main` para aparecer no menu Actions.

No GitHub do MysticIA:

1. Abra **Actions → Mobile Agent Testers**.
2. Clique em **Run workflow**.
3. Informe `tester_repo` no formato `dono/repositorio`.
4. Informe a URL HTTPS da implantação staging.
5. Informe `source_ref` com a branch do MysticIA que deseja testar (o padrão é `dev`; use a branch da PR para testar alterações ainda não integradas).
6. Escolha as personas web e o modelo.
7. Inicie a execução e acompanhe a execução na sua cópia do mobile-agent-testers.

A branch informada em `source_ref` é validada pelo próprio Git (`git check-ref-format --branch`) antes do despacho; nomes inválidos interrompem a execução.

O workflow envia os parâmetros:
- `source_repo=djvteles-cyber/MysticIA` (repositório público; não exige `SOURCE_REPO_TOKEN`)
- `ref=source_ref` (branch escolhida na execução; padrão `dev`)
- `android_personas=none`
- `ios_personas=none`
- `web_personas` e `web_url` escolhidos na execução.

## Segurança e custos

- Não use o endereço da produção: os agentes interagem com a interface.
- Use somente contas e dados fictícios no staging.
- A cópia do testador deve ter sua própria chave pública; não despache os resultados para o repositório original do mantenedor.
- A execução requer credenciais externas. Uma assinatura Claude compatível pode usar o token de assinatura; uma chave de API pode gerar cobrança. Não existe garantia de execução gratuita.
- Nenhum teste foi iniciado automaticamente por esta alteração.
- O relatório dos agentes não substitui testes unitários, integração, typecheck ou revisão humana.

## Referências

- [Configuração oficial do mobile-agent-testers](https://github.com/pierridotite/mobile-agent-testers/blob/main/docs/configuration.md)
- [Workflow oficial dos agentes](https://github.com/pierridotite/mobile-agent-testers/blob/main/.github/workflows/agent-testers.yml)
