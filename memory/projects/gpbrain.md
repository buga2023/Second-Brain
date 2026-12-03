---
title: GP Brain
date: 2026-12-03
tags: [projeto, gpbrain, agente, rag, on-premises]
---

# GP Brain

**O que é:** o agente de memória e planejamento da GP. Junta num servidor o que a empresa
sabe (acervo técnico, normas, documentos de projeto) e o que ela está planejando, para as
equipes de projeto e planejamento. Roda **100% on-premises** na rede da GP: LLM e embeddings
no Ollama local, sem nuvem.

**Stack:** Python 3.11+ com FastAPI/Uvicorn no backend, Next.js 16 no front, Qdrant para
vetores, PostgreSQL 15, Ollama para inferência.

**Onde está:** repo `GpDevLab/gpbrain`. Cópia de trabalho nesta máquina em
`C:\Users\GTI\Documents\gpbrain-repo`. O README do repo tem pré-requisitos, instalação e uso.

## Frentes

O sistema tem quatro frentes, e a QA mede cada uma separado:

| Frente | O que é |
|---|---|
| `chat` | o agente conversacional |
| `planejamento` | Lista de Documentos (LD) |
| `documentos` | Painel de Documentos |
| `acervo` | acervo técnico em produção, só leitura |
| `transversal` | segurança, testes, infraestrutura |

## Fluxo de branch, e o erro que ele me custou

`fix/*` ou `feat/*` → **`develop`** → `main`. Não é convenção solta: o workflow
`.github/workflows/origem-do-pr.yml` roda em todo PR com base na `main` e reprova qualquer
origem que não seja `develop` ou `release-please--*`.

Em 03/12 eu abri seis PRs da QA apontando para a `main`, porque era onde estava o commit que a
QA testou. Os seis ficaram vermelhos no mesmo check, e o vermelho não era defeito de código:
era a rota errada. Retargetar para a `develop` resolveu, e o diff não mudou, porque na época
`develop` e `main` tinham conteúdo idêntico.

**Detalhe que não é óbvio:** depois do retarget o check reprovado **continua** no rollup do
commit, porque o workflow não roda mais (a base deixou de ser `main`) e ninguém o substitui. O
GitHub marca o PR como `UNSTABLE`, não `BLOCKED`, então ele merge. Para limpar de verdade, é
preciso um commit novo na branch.

## CI

Sete workflows: `ci.yml` (roda `tests/unit` em todo PR), `commitlint.yml`, `security.yml`
(gate), `deploy.yml`, `rollback.yml`, `release-please.yml` e `origem-do-pr.yml`.

Para rodar a suíte local, o repo usa layout `src/`, então precisa de
`PYTHONPATH=<repo>/src`. Sem isso o pytest quebra na coleta com `No module named 'gpbrain'`.

**A suíte local engana no Windows.** Em 03/12 oito testes falhavam aqui e passavam no CI do
Linux (`test_chat_html_download_cancelar.py` e `test_compactar_texto_limite.py`). Antes de
chamar falha de regressão, meça a mesma coisa na base. Há também um teste que falha por lock
do Qdrant embarcado quando duas instâncias sobem no mesmo processo
(`test_fila_carga.py::test_seis_pessoas_duas_instancias`).

## Perguntas abertas

- As 28 sugestões de segurança da QA de 01/12 seguem sem aplicar, por decisão: mexer em gate
  de admin e filtro por contrato em produção precisa de janela. A lista priorizada fica na
  máquina, porque este vault é repo público e os achados seguem abertos. Ver
  [rodada-qa-gpbrain-01-12](rodada-qa-gpbrain-01-12.md).
- O flag `escopo_global` continua sem decisão.

Related: [rodada-qa-gpbrain-01-12](rodada-qa-gpbrain-01-12.md),
[painel-qa-nti](painel-qa-nti.md),
[painel-qa-marcar-resolvido](painel-qa-marcar-resolvido.md),
[rodada-qa-automacoes](rodada-qa-automacoes.md)
