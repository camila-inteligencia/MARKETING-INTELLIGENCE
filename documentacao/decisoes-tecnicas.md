# Decisões técnicas

Uma decisão por bloco, a mais nova no fim. Decisão revista não é apagada: ganha "Substituída por D-xxx".

## D-001 · Pasta do projeto com o nome existente · 23/12/2026
- **Contexto e problema:** a pasta `MARKETING INTELLIGENCE` tem espaço no nome, o que obriga aspas em comandos de
  terminal e em caminhos de configuração.
- **Alternativas:** renomear para `marketing-intelligence`; manter o nome.
- **Decisão:** manter `C:\Inteligencia\MARKETING INTELLIGENCE`.
- **Justificativa:** é a pasta definida pela Camila para o projeto.
- **Impactos:** caminhos sempre entre aspas nos comandos e no hook. A pasta precisa ser a aberta no VS Code para o
  Claude Code encontrar `.claude/`.

## D-002 · Git local desde a fundação · 23/12/2026
- **Contexto e problema:** a proposta original deixava o Git para a fase 6; sem ele, não há como ver nem desfazer o
  que mudou em cada etapa.
- **Alternativas:** Git só na fase 6; Git local agora e remoto depois.
- **Decisão:** Git local agora, sem repositório remoto. Um commit ao fim de cada etapa.
- **Justificativa:** histórico de cada etapa, aprendizado com risco baixo, nada sai do computador.
- **Impactos:** o `.gitignore` deixa de fora dados e entregáveis. Enviar ao GitHub exige autorização (D-007). Se um
  dia houver remoto: repositório privado, na organização do setor, com aval do gestor.

## D-003 · Regras no AGENTS.md, importado pelo CLAUDE.md · 23/12/2026
- **Contexto e problema:** os projetos do setor (ex.: `gestao-comercial`) guardam as regras no `AGENTS.md`, e o
  `CLAUDE.md` traz só `@AGENTS.md`. A regra pessoal do setor diz que o `AGENTS.md` do projeto vem antes dela.
- **Alternativas:** tudo no `CLAUDE.md`; `AGENTS.md` com import.
- **Decisão:** `AGENTS.md` com as regras e `CLAUDE.md` com `@AGENTS.md`.
- **Justificativa:** mesmo padrão do setor; o `AGENTS.md` também é lido por outras IAs; a precedência da regra do
  setor fica correta.
- **Impactos:** para mudar as regras, edite o `AGENTS.md`, não o `CLAUDE.md`.

## D-004 · Workflow executável como skill · 23/12/2026
- **Contexto e problema:** a proposta tinha `workflows/*.md` além de agentes e skills: a mesma instrução em dois
  lugares, e um documento solto só é lido quando alguém manda.
- **Alternativas:** documento de workflow; skill.
- **Decisão:** cada workflow é uma skill em `.claude/skills/<nome>/SKILL.md`, chamada por `/nome`. Não há pasta
  `workflows/`.
- **Justificativa:** a skill o Claude executa passo a passo. Skill e comando foram unificados no Claude Code
  (documentação: skills).
- **Impactos:** nome de skill do projeto não pode repetir nome do kit, porque a skill pessoal vence a do projeto.

## D-005 · Reaproveitar o kit do setor · 23/12/2026
- **Contexto e problema:** o kit já instala `/mercado`, `/pet` (que cobre pequenos pets), `consulta-bi`,
  `pagina-do-setor` e `apresentacao-alinutri`. Criar equivalentes geraria duas versões que divergem com o tempo.
- **Alternativas:** agentes próprios de mercado e de relatório; reaproveitar o kit.
- **Decisão:** reaproveitar. O agente de Inteligência de Mercado (fase 4) usará as skills do kit.
- **Justificativa:** mesmas fontes e mesmo padrão de entrega do setor.
- **Impactos:** o projeto depende do kit atualizado ("atualiza meu kit").

## D-006 · Base de conhecimento enxuta · 23/12/2026
- **Contexto e problema:** a proposta previa 11 arquivos por marca; com pouca informação confirmada, ficariam quase
  vazios.
- **Alternativas:** 11 arquivos desde já; 5 arquivos e divisão quando crescer.
- **Decisão:** 5 arquivos por marca no MVP: `marca`, `publico`, `portfolio`, `estrategia-vigente`, `pendencias`.
- **Justificativa:** menos arquivo vazio, menos contexto carregado por demanda.
- **Impactos:** um arquivo é dividido quando passar de 150 linhas ou tiver aprovador diferente.

## D-007 · Governança por permissão, não só por instrução · 23/12/2026
- **Contexto e problema:** instrução depende de o modelo seguir; permissão é imposta pelo Claude Code. O nível
  pessoal libera `git push` e `gh pr create` sem pergunta.
- **Alternativas:** só instruções no `AGENTS.md`; permissões do projeto mais instruções.
- **Decisão:** `.claude/settings.json` bloqueia leitura de credenciais e edição em `dados/brutos/`, e pede
  confirmação para editar `conhecimento/` e as próprias permissões, para `git push`, `git remote add`,
  `gh repo create` e `gh pr create`.
- **Justificativa:** as regras são avaliadas na ordem bloquear, perguntar, liberar, somando os níveis (documentação:
  permissions). Regra de edição cobre também a criação de arquivo.
- **Impactos:** cada mudança na base gera um pedido de confirmação: é o mecanismo de aprovação. As permissões só valem
  em sessão aberta nesta pasta.

## D-008 · Agentes em sequência · 23/12/2026
- **Contexto e problema:** a regra do setor proíbe rodar vários agentes ao mesmo tempo sem pedido; no planejamento,
  cada etapa depende da anterior.
- **Alternativas:** paralelo quando as tarefas forem independentes; sequência.
- **Decisão:** um agente de cada vez. Paralelo só a pedido da Camila.
- **Justificativa:** limite de uso do setor e dependência real entre as etapas.
- **Impactos:** o planejamento completo leva mais tempo, com consumo previsível.

## D-009 · Agentes gravam só na pasta do caso · 23/12/2026
- **Contexto e problema:** o resultado do subagente volta inteiro para a conversa principal, e é preciso saber quem
  produziu cada parte.
- **Alternativas:** agentes só leem e o coordenador grava tudo; cada agente grava a própria seção.
- **Decisão:** cada agente grava o seu arquivo na pasta do caso e devolve um resumo.
- **Justificativa:** autoria rastreável por arquivo e menos texto na conversa principal.
- **Impactos:** os agentes têm a ferramenta de gravar. O limite de pasta é instrução; as permissões de D-007 protegem
  dados e base.

## D-010 · Fora do MVP: Agent Teams e integrações · 23/12/2026
- **Contexto e problema:** Agent Teams é experimental e desligado por padrão (documentação: agent-teams).
  Integrações exigem credenciais, custo e aval da empresa.
- **Alternativas:** testar já; deixar para as fases 6 e 7.
- **Decisão:** nenhum dos dois no MVP.
- **Justificativa:** o MVP precisa provar o fluxo com o que é estável.
- **Impactos:** dados de mídia entram por arquivo exportado (fase 3).
