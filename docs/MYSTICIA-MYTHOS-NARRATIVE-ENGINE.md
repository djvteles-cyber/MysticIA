# MysticIA — Motor de Narrativa Dinâmica do Mythos: RPG

## Prioridade do produto

O primeiro objetivo funcional do MysticIA é ajudar a desenvolver e validar a IA narrativa do **Mythos: RPG**. O MysticIA é uma ferramenta interna de desenvolvimento, usada somente pela equipe do projeto; não é um produto para jogadores. A IA narrativa resultante, essa sim, conversa com os jogadores dentro do RPG.

A experiência não deve parecer um menu de respostas pré-escritas. O jogo precisa construir uma história contextual, apresentar possibilidades compreensíveis a quem acabou de entrar e reagir às escolhas do jogador sem retirar sua liberdade.

## Experiência desejada para o jogador

### 1. Entrada acessível, sem exigir conhecimento prévio
- Receber o jogador no mundo com uma cena contextual, não com uma parede de instruções.
- Explicar naturalmente onde ele está, o que está acontecendo e por que sua presença importa.
- Apresentar objetivos imediatos e opções concretas em linguagem simples.
- Permitir perguntar “o que posso fazer?” e receber sugestões úteis sem obrigar o jogador a segui-las.
- Ensinar sistemas por contexto e consequência, gradualmente.

### 2. Personagem e identidade narrativa
A IA deve considerar, quando esses dados existirem:
- identidade, origem, reino/facção, passado e motivações escolhidos pelo jogador;
- classe, profissão, habilidades, reputação, relações e estado atual;
- fatos estabelecidos no mundo e acontecimentos anteriores.

A IA não deve inventar que o jogador escolheu uma origem, título ou passado. Quando faltar uma informação importante, deve perguntar ou oferecer escolhas opcionais.

### 3. Liberdade de estilo
O jogador pode escolher entre aventura guiada, exploração livre, interpretação de personagem (RP), intriga, vida cotidiana, amizade e romance apropriado à faixa etária e às regras do jogo. Esses estilos não podem virar trilhas obrigatórias nem limitar outras formas de jogar.

### 4. Narrativa reativa
- NPCs têm objetivos, conhecimento limitado, personalidade e relações próprias.
- NPCs não sabem automaticamente o que o jogador sabe; informação precisa ter uma origem plausível.
- Decisões alteram relações, reputação, missões, mundo e oportunidades futuras.
- A história pode gerar ganchos e consequências, mas não deve forçar um único caminho.
- A IA deve distinguir fatos persistentes, hipóteses e sugestões narrativas.
- Eventos importantes devem ser registrados para manter continuidade entre sessões.

## Arquitetura proposta

Separar responsabilidades para evitar que um prompt enorme tente controlar o jogo inteiro:

1. **Context Builder** — reúne personagem, local, cena, estado do mundo, relações, missões e resumo de memória relevante.
2. **Narrative Director** — identifica o momento dramático, o ritmo e os ganchos possíveis, sem decidir pelo jogador.
3. **Dialogue Actor** — escreve a fala natural do NPC com voz e conhecimento coerentes.
4. **World State Validator** — valida qualquer consequência proposta contra regras, inventário, permissões, distância, tempo e estado real do jogo.
5. **Choice & Onboarding Guide** — oferece de duas a cinco sugestões contextuais quando úteis, sempre permitindo ação livre ou pergunta aberta.
6. **Memory Recorder** — salva apenas fatos relevantes e confirmados, com origem, personagem relacionado e momento.
7. **Safety & Consistency Filter** — verifica conteúdo permitido, contradições, metagaming e tentativas de alterar estado sem autorização.

A geração de texto não deve escrever diretamente no banco de dados nem executar ações arbitrárias. Ela propõe ações em formato estruturado; serviços determinísticos validam e aplicam somente as operações autorizadas.

## Contrato de saída sugerido

Cada turno narrativo deve poder ser representado por um objeto validável com:
- `narration`: texto apresentado ao jogador;
- `speaker`: NPC ou narrador;
- `scene_summary`: resumo curto para continuidade;
- `suggested_actions`: sugestões opcionais, com rótulos claros;
- `proposed_world_events`: eventos candidatos, nunca aplicados sem validação;
- `memory_candidates`: fatos candidatos, separados de opiniões e hipóteses;
- `needs_clarification`: indicação de que falta uma escolha do jogador.

A implementação deve definir schema versionado, limites de tamanho, validação estrita e tratamento de resposta inválida. Texto livre nunca deve ser interpretado como comando de sistema.

## Memória e continuidade

- Manter estado canônico do jogo fora do modelo de linguagem.
- Armazenar resumos de cenas e fatos persistentes com IDs e timestamps.
- Recuperar apenas memórias relacionadas ao personagem, NPC, local ou missão atual.
- Resolver conflitos consultando o estado canônico; a memória narrativa não pode sobrescrever dados do jogo.
- Permitir que o jogador corrija informações sobre seu próprio personagem.
- Não transformar uma possibilidade narrada em fato consumado.

## Personalidade dos NPCs

Cada NPC deve ter dados próprios: objetivos, traços, valores, estilo de fala, relações, conhecimentos, limites e estado emocional atual. Emoções influenciam a forma de falar e decisões plausíveis, mas não substituem regras do mundo nem criam conhecimento impossível.

## Testes de aceitação prioritários

1. Jogador novo entende a situação inicial e consegue escolher uma ação sem conhecer os sistemas.
2. Perguntar “o que posso fazer?” produz opções relevantes à cena, sem obrigar uma delas.
3. Duas origens diferentes recebem contextos e oportunidades coerentes, sem contradições com o lore.
4. Uma ação inesperada do jogador recebe resposta contextual; a IA não fica presa a opções fixas.
5. Um NPC não revela informação que não conhece.
6. Uma escolha relevante aparece corretamente em sessões posteriores.
7. Uma sugestão narrativa não altera inventário, atributos, missão ou mundo sem validação do servidor.
8. Respostas inválidas, contraditórias ou fora do schema são rejeitadas com fallback seguro.
9. O jogador pode ignorar o gancho principal e continuar explorando.
10. Conversas longas preservam fatos importantes sem enviar todo o histórico ao modelo.

## Plano de implementação

**Fase A — Auditoria:** localizar o fluxo atual de conversa do Mythos, prompts, memória, contexto de personagem, ferramentas e persistência. Mapear o que já existe antes de duplicar sistemas.

**Fase B — Protótipo isolado:** implementar o Context Builder e o contrato estruturado de turno, com testes unitários e fixtures de personagens/cenas.

**Fase C — Narrativa dinâmica:** adicionar onboarding contextual, sugestões opcionais, NPCs com conhecimento limitado e continuidade de memória.

**Fase D — Integração segura:** conectar propostas narrativas ao estado real do jogo por validadores determinísticos e operações permitidas.

**Fase E — Avaliação:** rodar cenários automatizados de jogador iniciante, RP livre, exploração, relações, continuidade e tentativas de contradição; medir qualidade, latência e custo.

## Limite atual

Este documento define a primeira especificação de produto e arquitetura. Ele **não significa que o motor narrativo já foi implementado ou integrado ao Mythos**. Antes de alterar código de runtime, é necessário identificar o repositório e os módulos reais do Mythos e auditar o fluxo de conversa existente. O repositório MysticIA contém a plataforma de assistência baseada no LibreChat; não se deve presumir que ele contém o código do jogo.
