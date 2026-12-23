# Dados

| Pasta | O que vai | Regra |
|---|---|---|
| `brutos/` | Arquivo original como veio (exportação da Meta, planilha do BI) | Nunca alterar. A IA está bloqueada para editar aqui |
| `tratados/` | Cópia tratada, com a origem no nome ou numa nota ao lado | Pode ser refeita a qualquer momento a partir do bruto |

- Nome do arquivo: `aaaa-mm-dd_fonte_conteudo.ext` (ex.: `2026-12-17_meta-ads_long-life-campanhas.csv`).
- Dado de cliente (nome, CNPJ, contato) só entra se a análise precisar e nunca vai para fora da empresa.
- O conteúdo das duas pastas fica fora do Git (`.gitignore`): só existe nesta máquina.
- Dados fictícios para teste ficam em `testes/`, não aqui.
