# Roadmap e backlog

## Fases

| Fase | Entrega | Status |
|---|---|---|
| 1. Fundação | Diagnóstico, arquitetura, estrutura, instruções, base inicial, documentação | Em execução |
| 2. MVP | Estrategista, gestor de tráfego pago, copywriter, `/planejar-campanha`, templates, testes | Planejado |
| 3. Marketing Analytics | Analista de performance, leitura de exportação da Meta, indicadores, ligação com o BI | Backlog |
| 4. Inteligência e Growth | Inteligência de mercado (com `/mercado` e `/pet`), growth, experimentos | Backlog |
| 5. Conteúdo e governança | Social media, diretor criativo, revisor de conformidade, calendário, skills | Backlog |
| 6. Colaboração | Repositório remoto privado (com aval do gestor), rotina de revisão | Backlog |
| 7. MarTech | Avaliar integrações: Meta Ads, Google Analytics, Google Ads, RD Station, CRM, Power BI, n8n, MCP | Backlog |

Uma fase só começa depois da avaliação da anterior.

## Backlog

Status: Backlog, Planejado, Em execução, Em validação, Concluído, Bloqueado.

| ID | Demanda | Descrição | Prioridade | Dependências | Complexidade | Status | Critério de aceitação | Observações |
|---|---|---|---|---|---|---|---|---|
| MI-001 | Diagnóstico | Versões, ferramentas, configurações e riscos do ambiente | Alta | — | Baixa | Concluído | Resumo apresentado e aprovado | 23/12/2026 |
| MI-002 | Fundação | `AGENTS.md`, `CLAUDE.md`, permissões, `.gitignore`, documentação, Git local | Alta | MI-001 | Média | Em validação | Primeiro commit feito; o Claude lê as regras ao abrir a pasta | Leitura das regras é conferida no teste 01 |
| MI-003 | Base inicial | Padrão de documento, institucional e Long Life | Alta | MI-002 | Média | Planejado | Todo documento com cabeçalho completo e status | Fontes: plano 2027, estudo Meta Ads, site |
| MI-004 | Verificador da base | Script que lista pendências, revisões vencidas e campos faltando | Média | MI-003 | Baixa | Planejado | Aponta uma falha plantada de propósito | Só leitura |
| MI-005 | Agente estrategista | `estrategista-marketing` | Alta | MI-003 | Média | Planejado | Reconhecido e acionável sozinho | |
| MI-006 | Agente de tráfego | `gestor-trafego-pago` | Alta | MI-003 | Média | Planejado | Reconhecido; respeita o orçamento | |
| MI-007 | Agente copywriter | `copywriter` | Alta | MI-003 | Média | Planejado | Reconhecido; sinaliza alegação sem validação | |
| MI-008 | Templates | Briefing, plano de campanha, plano de mídia, copies, checklist de revisão | Alta | MI-002 | Baixa | Planejado | Usados pelos agentes e pela skill | |
| MI-009 | `/planejar-campanha` | Workflow 01 como skill | Alta | MI-005 a MI-008 | Média | Planejado | Gera a pasta do caso com 01 a 04 e o consolidado | |
| MI-010 | Registro de agentes | Hook que anota cada subagente chamado | Média | MI-005 | Baixa | Planejado | Cada chamada vira uma linha no registro | Prova de execução |
| MI-011 | Testes 01 a 09 | Casos e registro com evidência | Alta | MI-009, MI-010 | Média | Planejado | Nenhum aprovado sem executar | |
| MI-012 | Manual | `documentacao/manual-utilizacao.md` | Alta | MI-011 | Baixa | Planejado | A Camila repete o processo só com o manual | |
| MI-013 | Teste 10 | Sessão nova aberta na pasta, seguindo o manual | Alta | MI-012 | Baixa | Planejado | Feito pela Camila | |
| MI-014 | Primeiro caso real | Planejamento Long Life com versão executiva e analítica | Alta | MI-013 | Alta | Bloqueado | Entregue e avaliado com a Camila | Aguarda: escolha do caso e status do plano 2027 |
| MI-015 | Volume Long Life | 290.233 kg no slide x 290.220 kg no estudo (ERP), de 01/03 a 15/12/2026 | Média | — | Baixa | Backlog | Número conferido no BI e anotado na base | Diferença de 13 kg |
| MI-016 | Manual de marca | Manual da Long Life (logo, cores, tom de voz) | Alta | Camila | — | Backlog | Recebido e resumido em `marca.md` | O kit só tem a marca Alinutri |
| MI-017 | Catálogo técnico | Catálogo ou fichas técnicas: portfólio, espécies, composição | Alta | Camila | — | Backlog | Recebido e resumido em `portfolio.md` | Base para qualquer alegação |
| MI-018 | Aprovação de alegações | Definir a área que valida alegações nutricionais e de saúde | Alta | Camila | — | Backlog | Área registrada na base institucional | |
