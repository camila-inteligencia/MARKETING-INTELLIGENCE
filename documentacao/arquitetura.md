# Arquitetura

Como o projeto está montado e por quê. O procedimento do dia a dia está no `AGENTS.md`; as decisões e as
alternativas descartadas, em `decisoes-tecnicas.md`.

Data de referência: 23/12/2026 · Claude Code (extensão do VS Code) 2.1.353.

## Seis camadas

| Camada | Função | Onde fica | No MVP |
|---|---|---|---|
| 1. Conhecimento | O que se sabe da empresa e de cada marca, com fonte, data e status | `conhecimento/` | Institucional mínimo e Long Life |
| 2. Agentes | Competências: o que cada especialista sabe fazer | `.claude/agents/` | Estrategista, gestor de tráfego pago e copywriter |
| 3. Skills e métodos | Procedimentos repetíveis e modelos de documento | `.claude/skills/`, `templates/` | `/planejar-campanha` e 5 modelos |
| 4. Orquestração | Entender a demanda, escolher agentes, consolidar | Sessão principal, guiada pelo `AGENTS.md` e pela skill | Sim |
| 5. Dados e entregáveis | Entrada e saída de cada trabalho | `dados/`, `entregaveis/` | Uma pasta por caso |
| 6. Governança | Permissões, registro, testes, versões, documentação | `.claude/settings.json`, `testes/`, Git, `documentacao/` | Sim |

## Recursos do Claude Code usados

Conferidos na documentação oficial (code.claude.com/docs) em 23/12/2026.

| Recurso | O que é | Neste projeto |
|---|---|---|
| `CLAUDE.md` | Instruções lidas ao abrir a pasta; também vão para cada subagente | Só importa o `AGENTS.md` (`@AGENTS.md`) |
| Subagente | Especialista com contexto próprio e ferramentas limitadas; recebe uma tarefa e devolve o resultado | 3 no MVP, em `.claude/agents/` |
| Skill | Procedimento reutilizável, chamado por `/nome`; hoje é o mesmo que comando | O workflow de planejamento |
| Hook | Comando que o Claude Code roda sozinho num evento (ex.: quando um subagente termina) | Registro dos agentes chamados (Etapa 4) |
| Permissões | Regras de bloquear, perguntar ou liberar ferramentas | `.claude/settings.json` |
| MCP | Conector com sistema externo | Nenhum novo; o do Power BI vem do kit |
| Agent Teams | Vários Claude conversando entre si | Fora: experimental e desligado por padrão |

Workflow documentado (texto que explica) e workflow executável (skill que o Claude segue) não convivem aqui: só o
executável existe, para a mesma instrução não morar em dois lugares.

## Marca separada de competência

O agente não traz nada de uma marca específica. Em cada demanda, o coordenador diz qual é a marca e quais arquivos de
`conhecimento/marcas/<marca>/` o agente deve ler. Marca nova = pasta nova com os mesmos arquivos; nenhum agente muda.

## Como uma campanha é planejada

```text
Demanda da Camila
  → coordenador: marca, problema, objetivo, lacunas, escolha dos agentes
  → estrategista-marketing     → 01-estrategia.md
  → gestor-trafego-pago        → 02-plano-midia.md   (soma do orçamento conferida)
  → copywriter                 → 03-copies.md
  → coordenador: checklist e divergências → 04-revisao.md
  → consolidado (executivo e analítico) → aprovação da Camila
```

Os subagentes começam sem a conversa e recebem o `CLAUDE.md`. Por isso o coordenador manda um pacote com tudo que o
agente precisa, e as instruções do projeto ficam curtas: elas são lidas de novo a cada agente chamado.

Os agentes rodam um de cada vez: cada etapa depende da anterior, e a regra do setor não deixa rodar vários ao mesmo
tempo sem pedido.

## O que é imposto e o que é pedido

| Proteção | Tipo | Onde |
|---|---|---|
| Bloqueio de credenciais e de edição em `dados/brutos/` | Imposta pelo Claude Code | `.claude/settings.json` |
| Confirmação para editar a base e as permissões, e para enviar ao GitHub | Imposta | `.claude/settings.json` |
| Ferramentas de cada agente (sem terminal, sem internet, sem delegar) | Imposta | Cabeçalho de cada agente (Etapa 3) |
| Registro de cada agente chamado | Automática | Hook (Etapa 4) |
| Não inventar dado, marcar o status, não prometer saúde | Instrução: depende de o modelo seguir | `AGENTS.md`, agentes, checklist |
| Aprovação final | Humana | Camila |

Instrução pode falhar. Por isso existem o checklist de revisão e os testes.

No Claude Code, as regras de permissão são avaliadas na ordem bloquear, perguntar, liberar, somando os níveis
(pessoal, projeto, local). Assim o `git push` liberado no nível pessoal passa a perguntar dentro deste projeto.

## Relação com o kit do setor

O kit instala skills em `%USERPROFILE%\.claude\skills`, que valem em qualquer pasta. Este projeto usa:

| Skill do kit | Para quê aqui |
|---|---|
| `/mercado`, `/pet` | Mercado, concorrência, preço de gôndola (pequenos pets estão no `/pet`) |
| `consulta-bi` | Números de venda do BI publicado, só leitura |
| `pagina-do-setor`, `apresentacao-alinutri` | Versão executiva para a gestão e a diretoria |

Nenhuma skill do projeto pode ter o nome de uma skill do kit: com o mesmo nome, a pessoal vence a do projeto.

## Dados de Marketing no futuro (fase 3 em diante)

Exportações da Meta em `dados/brutos/`, tratadas em `dados/tratados/` e cruzadas com a venda por cidade do BI. O
modelo de dados (dicionário, dimensões, granularidade, regras de atribuição) será desenhado na fase 3, partindo do
painel "gasto da Meta e vendas por cidade" previsto no plano Long Life de 2027. Até lá, nenhuma infraestrutura nova.

## Limitações conhecidas

- Não confirmado na documentação se um subagente pode chamar outro. O desenho não depende disso: só o coordenador
  delega, e os agentes não recebem a ferramenta de delegar.
- O comando `/agents` não foi confirmado na extensão do VS Code. O teste 01 verifica como os agentes aparecem.
- O comando `claude` não está no PATH do terminal. Não faz falta no MVP (só para `claude --agent`).
