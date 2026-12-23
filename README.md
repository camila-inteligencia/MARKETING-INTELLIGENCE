# Marketing Intelligence · Alinutri

Ambiente de trabalho com agentes de IA para demandas de Marketing da Alinutri, dentro do Claude Code.
Marca piloto: Long Life. Situação: MVP em construção (ver `CHANGELOG.md`).

## Como abrir

1. No VS Code: **Arquivo › Abrir Pasta** › `C:\Inteligencia\MARKETING INTELLIGENCE`.
2. Abra o Claude Code nessa janela. Ele lê o `CLAUDE.md`, que traz as regras do `AGENTS.md`, e encontra os agentes e
   as skills da pasta `.claude`.

A pasta precisa ser a aberta no VS Code. Aberto em `C:\Inteligencia`, o Claude Code não encontra os agentes deste
projeto.

## Onde está cada coisa

| Quero… | Abra |
|---|---|
| Ver as regras que a IA segue | `AGENTS.md` |
| Entender como o projeto foi montado | `documentacao/arquitetura.md` |
| Saber por que algo foi decidido | `documentacao/decisoes-tecnicas.md` |
| Ver o que vem a seguir | `documentacao/roadmap.md` |
| Ver o que mudou em cada versão | `CHANGELOG.md` |

## Regras que valem sempre

- Nada é publicado, enviado ou alterado em campanha real sem aprovação.
- Dados originais ficam em `dados/brutos/` e não são alterados.
- O Git é só local: nada vai para o GitHub sem autorização.
