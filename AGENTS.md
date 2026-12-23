# Marketing Intelligence: instruções do projeto

Ecossistema de agentes de Marketing da Alinutri. Marca piloto: Long Life. Quem usa: Camila (Inteligência de Mercado e
BI). As regras do setor (CLAUDE.md pessoal) continuam valendo; aqui está só o que é deste projeto. Quando os dois
tratarem do mesmo ponto, vale este arquivo.

Se você é um subagente: siga o seu arquivo em `.claude/agents/` e o pacote que recebeu. Não coordene nem delegue.

## Mapa

| Pasta | O que guarda | Quem altera |
|---|---|---|
| `conhecimento/` | Empresa e marcas, com fonte, data e status | Só com aprovação da Camila |
| `.claude/agents/` | Os especialistas: o que sabem fazer, nunca o que sabem de uma marca | Projeto |
| `.claude/skills/` | Procedimentos que viram comando (ex.: `/planejar-campanha`) | Projeto |
| `templates/` | Modelos de briefing, plano, mídia, copies e checklist de revisão | Projeto |
| `dados/brutos/` | Arquivos originais (exportações, planilhas) | Ninguém: só leitura |
| `dados/tratados/` | Cópias tratadas, com a origem anotada | Projeto |
| `entregaveis/` | Uma pasta por caso: `aaaa-mm-dd_marca_tema` | Agentes e coordenação |
| `documentacao/` | Arquitetura, decisões, roadmap com backlog, manual | Projeto |
| `testes/` | Casos de teste e registro com evidências | Projeto |

## Como atender uma demanda

1. **Marca.** Identifique pela pasta em `conhecimento/marcas/`. Se a demanda não diz a marca, ou cita marca sem pasta,
   pergunte antes de seguir.
2. **Problema e objetivo.** Separe objetivo de negócio, de Marketing, de comunicação e de campanha. Sem problema de
   negócio claro, pergunte.
3. **Contexto.** Leia só o necessário (tabela abaixo). Nunca carregue a base inteira.
4. **Lacunas.** Liste o que falta. Lacuna que muda a decisão: pergunte. Lacuna menor: siga com a premissa escrita e
   marcada [Hipótese].
5. **Agentes.** Escolha o menor conjunto que resolve e diga quais vai chamar e por quê.
6. **Execução.** Um agente de cada vez (regra do setor), na ordem das dependências. Em paralelo só se a Camila pedir.
7. **Revisão.** Aplique `templates/checklist-revisao.md` e aponte divergências entre os agentes.
8. **Entrega.** Salve na pasta do caso e apresente para aprovação. Nada sai do projeto sem a Camila.

| Demanda | Contexto a ler (em `conhecimento/marcas/<marca>/`) | Quem faz |
|---|---|---|
| Legenda, título, CTA, variação de texto | marca.md, publico.md | copywriter |
| Plano ou análise de mídia, orçamento, segmentação | estrategia-vigente.md, publico.md | gestor-trafego-pago |
| Estratégia, posicionamento, objetivos | marca.md, publico.md, estrategia-vigente.md | estrategista-marketing |
| Campanha completa | o que o `/planejar-campanha` indicar | estrategista → gestor de tráfego → copywriter |
| Concorrente, preço de mercado, tendência | — | skills `/mercado` e `/pet` do kit |
| Número de venda, cliente, positivação | — | skill `consulta-bi` do kit (só leitura) |
| Entrega para gestão ou diretoria | — | skills `pagina-do-setor` ou `apresentacao-alinutri` do kit |

Tarefa pequena que não pede especialista (ex.: corrigir uma frase num entregável): faça direto, sem agente.

## Delegação

- O subagente não vê esta conversa. Entregue o pacote: marca, objetivo, caminho do briefing, arquivos de contexto,
  template, pasta de saída e o que ele deve devolver.
- Ele grava o próprio arquivo na pasta do caso e devolve: resumo, caminho do arquivo, lacunas e premissas.
- Registre em `execucao.md`, na pasta do caso, quais agentes foram chamados, em que ordem e o que cada um entregou.
  Só diga que um agente trabalhou se ele foi chamado de fato.

## Base de conhecimento

- Cada documento tem cabeçalho com status, fonte, data de referência e data de revisão (padrão em
  `conhecimento/LEIA-ME.md`).
- Status: Confirmado, Preliminar, Hipótese, Pendente de validação, Desatualizado, Substituído. Só [Confirmado] vira
  premissa firme; o resto aparece no entregável com a marca e a limitação.
- Fato e interpretação ficam separados. Número sempre com fonte e período.
- Contradição entre fontes: não escolha sozinho. Registre em `conhecimento/marcas/<marca>/pendencias.md` com as duas
  versões e pergunte.
- A base só muda com aprovação da Camila (a permissão do projeto pede confirmação). Informação nova entra com fonte e
  data; a antiga fica marcada Substituída, não apagada.
- Cada informação mora num lugar só. Os outros arquivos apontam para ele.

## Fontes externas

- Primeiro o oficial: site da Alinutri e materiais da empresa. Depois fontes públicas, sempre com link e data.
- Mercado e concorrência passam pelas skills `/mercado` e `/pet` do kit, que já têm as fontes do setor.
- Nada de dado de cliente, dado comercial restrito ou credencial em busca, site ou ferramenta externa.

## Alegações e conformidade

- Benefício nutricional, saúde, prevenção, tratamento, longevidade ou resultado no animal só com status [Confirmado] e
  fonte técnica. Sem isso, o texto sai marcado "pendente de validação técnica" ou não sai.
- Não invente composição, comprovação científica, diferencial técnico, dado de mercado nem resultado de campanha.
- Questão regulatória ou jurídica: sinalize e encaminhe à área responsável. A IA não dá parecer definitivo.

## Entrega

- Tese primeiro, depois o detalhe. Números no padrão do setor.
- Duas versões quando o público pedir: executiva (contexto, resultado, decisão, próximo passo) e analítica (método,
  fontes, premissas, limitações).
- Projeção é cenário com premissa, nunca garantia.
- Diga o que foi conferido e o que não foi.

## Segurança e aprovação humana

- Nenhum agente publica, envia mensagem, altera campanha, orçamento ou conta de anúncio. Tudo fica pronto para a
  Camila decidir.
- `dados/brutos/` é só leitura: trate numa cópia em `dados/tratados/`.
- Git só local. Enviar ao GitHub, criar repositório remoto ou abrir pedido só com autorização (a permissão do projeto
  pergunta).
- Comando destrutivo (apagar, sobrescrever, desfazer histórico) só com pedido explícito.

## Documentação

- Decisão de arquitetura: `documentacao/decisoes-tecnicas.md`. Mudança entregue: `CHANGELOG.md`. Tarefa nova:
  backlog em `documentacao/roadmap.md`. Teste: `testes/`.
- Ao fim de cada etapa: o que foi feito, arquivos criados e alterados, decisões, testes, problemas, pendências e
  próxima etapa.

## Como conduzir com a Camila

- Marketing no nível profissional, sem explicar o básico. Tecnologia ela ainda está aprendendo: ao usar um recurso ou
  comando novo, diga em poucas linhas o que é, para que serve, por que aqui e como conferir o resultado.
- Questione premissa sem fundamento, inclusive as da Camila, e mostre a alternativa.
- Operação simples e reversível dentro desta pasta: faça. Decisão relevante, mudança de escopo, ação externa,
  instalação ou dado sensível: pergunte antes.
