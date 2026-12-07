---
title: GP Insights (Indicadores de Produção)
date: 2026-12-07
tags: [projeto, nti, planejamento, indicadores]
---

# GP Insights

**O que é:** base de conhecimento do sistema de Indicadores de Produção da GP, para passar à equipe.
Junta o pedido #64 da Lara (três indicadores por contrato → projeto → disciplina) e o índice real
de HH por documento do Alberto. Desde 04/12 são **um projeto só**.

**Onde está:**
- Repositório privado `GpDevLab/gp-insights`; cópia local em `C:\Users\GTI\Documents\automaçoes\gp-insights`.
- Código vivo do v0: gpautomacoes, ramo `feature/64-indicadores-producao`, ainda não publicado em 07/12.
- Rotas do RDweb: rdweb-api, PR #127 (aberto).
- Dados reais: `AutomacoesGP\_Dados Reais\Planejamento\` (fora do git).

**Como rodar:** `python -m pytest -q` em `codigo/indicadores-producao/`. Em 07/12 passaram 34 testes.

**Pessoas:**
- Lara Ferraz (Planejamento): solicitante.
- Alberto Carvalho: índice real.
- Jeanderson: RDweb e e-clic.
- Joana: gabarito.
- Gustavo: responsável NTI.

## Decisões que valem

- Sem USPR: produção em HH, valor em R$ (Lara, 03/12).
- Custo vem do RDweb e nunca sai por pessoa. Rota nova no rdweb-api, só leitura e agregada (03/12).
- Horas do RDweb = rateio × 1,76. `totalCost` = só remuneração.
- Painel no portal, não Power BI.
- No PTB20, a base de HH é a planilha de índices do Alberto.

## Estado em 07/12

- O v0 do índice real está pronto, mas não foi verificado no caso real porque falta o token do RDweb.
- Indicadores 1, 2 e 3 e o painel: não começaram.

Lista de pendências por pessoa: README do repositório.

## Lição

Pedido que cresce em várias sessões fica espalhado por worktrees, ramos não publicados e notas
cronológicas com trechos superados. Ramo local não publicado é ponto único de perda. A base de
conhecimento separa o estado vigente (README) da história (nota do pedido).
