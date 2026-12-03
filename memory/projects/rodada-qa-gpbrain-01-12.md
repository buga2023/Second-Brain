---
title: Rodada de QA do GP Brain (01–03/12/2026)
date: 2026-12-03
tags: [projeto, gpbrain, qa, processo, alucinacao, seguranca]
---

# Rodada de QA do GP Brain

**O que é:** a correção dos achados que a QA levantou sobre o [GP Brain](gpbrain.md) em
01/12/2026. Diferente das rodadas das automações, aqui o alvo não era um gerador de documento:
era o comportamento de um agente que responde sobre norma e acervo técnico.

**Onde está:** [Painel de QA do NTI](painel-qa-nti.md), seção GP Brain. Código em
`GpDevLab/gpbrain`.

## O que a QA mediu

**São 7 QAs, não 5, todas de 01/12 sobre o commit `ab26fe26`.** Os números abaixo são os da base
de conhecimento de QA (`GpDevLab/base-conhecimento-qa`, repo **privado**), gerada pelo painel em
03/12 — e é ela a fonte, não a minha contagem pela API:

| | |
|---|---|
| QAs | 5 validadas, 2 aguardando validação |
| Problemas | **180**, dos quais 125 validados |
| — dos 125: BLOQUEANTE | 1 |
| — dos 125: ERRO | 78 |
| — dos 125: AVISO | 46 |
| Sugestões de melhoria | 135 |
| Roteiro | 372 casos, 203 testados |

As frentes são cinco: agente conversacional (2 QAs), acervo técnico, Painel de Documentos,
planejamento (LD) e transversal (2 QAs). **Planejamento e transversal somam 9 bloqueantes**, todos
de segurança e integridade. O que são fica só na base privada, não aqui.

> **O mesmo número meu caiu duas vezes, pelo mesmo motivo.** Primeiro eu disse "96 brutos, 71
> únicos, 43 erros"; corrigi para "125 brutos, 100 únicos, 64 erros, 35 avisos, 127 sugestões";
> o medido é **180 problemas, 125 validados, 78 erros, 46 avisos, 135 sugestões**. Nas duas vezes
> a causa foi a mesma: **eu contei pela API, que só traz o que já foi importado, e não conferi
> contra a base gerada.** Pior, a segunda contagem deu `transversal 2` quando a transversal tem
> duas QAs inteiras com 2 bloqueantes e 14 erros — elas estavam "aguardando validação" e a minha
> consulta as ignorava.
>
> **A regra que fica:** o número de achados do GP Brain se lê em `GPbrain/README.md` da base de
> conhecimento de QA, não se conta pela API. A API serve para o detalhe de um achado, não para o
> total.

## O achado central, e ele é um só

Os erros de `resposta` não são 19 problemas independentes. A maioria é a mesma coisa, repetida:

> O sistema afirma um valor técnico que não leu, apresenta com **Confiança alta** e cita uma
> fonte que não consultou.

Relato da QA, medido em produção: 7 de 17 respostas trouxeram "Fonte: N-1710" sem nenhum
documento lido. Em 4 de 6 perguntas sobre a N-1710 a resposta saiu errada ou incompleta, toda
vez com confiança alta. Um vaso que não existe no acervo recebeu um torque exato, tirado do
relatório de outro equipamento.

Isso inverte a regra da casa: número que ninguém mediu é estimativa. Aqui número vira decisão
de engenheiro e entra em documento Petrobras, e **resposta errada com cara de certa é o que
mais custa, porque ninguém revisa o que parece já conferido**.

## As três causas, confirmadas no código

### 1. A fundamentação comparava por pedaço de texto

`src/gpbrain/harness_v2/fundamentacao.py` usava `c in blob`, teste de substring. Por isso
**"10 bar" passava como fundamentado quando o documento dizia "110 bar"**: qualquer número
contido em outro maior era dado como provado. Valia também para código de documento, onde
`FD-...-TSO-30` casava dentro de `FD-...-TSO-302`.

Hoje a função `_casa` usa `re.search(r"(?<![\w.,])" + re.escape(chave) + r"(?!\w)", blob)`, que
respeita fronteira de número, e `_casa_codigo` faz o equivalente para código de documento.

### 2. A base de conhecimento curada entrava como documento lido

A função `verificar` sempre separou `textos` de `textos_conhecimento` e devolvia veredito
`"fonte"` ou `"conhecimento"`. Quem chamava é que misturava: o resultado da tool
`consultar_base_conhecimento` ia para `textos_vistos`, e `textos_vistos` virava o argumento
`textos`. Valor que existia **só** na base curada saía com veredito `"fonte"` e confiança alta.

### 3. A escada de busca nunca rodava

O limiar de "busca fraca" comparava o score com `0,015`, que o sexto colocado de qualquer lista
já passa. Por isso a escada de reformular, ampliar, perguntar e desistir nunca era acionada, e
a norma pedida ficava fora dos primeiros resultados em 7 de 10 perguntas, com memoriais de
contrato que só citam a norma ocupando o lugar dela.

## A lição que vale mais: consertar a régua antes do que ela mede

O avaliador do projeto (`dev/eval/run_eval.py`) estava quebrado de dois modos:

- dava **nota 10 a resposta errada** quando a fonte estava certa, porque nenhuma das seis
  parcelas do score media o conteúdo da resposta. O `golden_offline` tinha o campo
  `resposta_esperada` em cada pergunta, e ele não entrava na conta;
- contava **confiança baixa como recusa correta**, porque `alucinou` só valia quando a pergunta
  era de recusa. Inventar valor numa pergunta comum, com confiança baixa, não era contado.

Enquanto isso valesse, qualquer número de "melhorou" era vazio. **Consertar o avaliador foi a
primeira tarefa, não a última.** Vale para qualquer rodada: se a régua não reprova o defeito que
você vai corrigir, o placar depois não prova nada.

Havia um terceiro: o modo offline substituía `_ollama_chat`, que é do harness v1, e não cobria o
`_chat_ollama` do v2, que é o de produção. A avaliação rodava contra código que o usuário não usa.

## Outras lições desta rodada

### Conflito: antes de escolher um lado, procure a variável órfã

Dois conflitos de proximidade, e nos dois a decisão "fica com os dois lados" não foi
preferência: era obrigação. O lado que eu descartaria definia uma variável usada logo abaixo.

- `loop.py`: descartar o lado da QA tira `afirm_so_conhec`, que o cálculo da confiança usa
  três linhas depois.
- `memory_agent.py`: descartar o lado da `develop` tira `resposta_id`, usado no `out` e na
  chamada de auditoria.

Nos dois casos o resultado seria `NameError` em produção, dentro de um `except`. **Teste de
conflito que vale: compile e procure quem usa o que você apagou.**

No `loop.py` as duas proteções ainda atuam em vereditos disjuntos — `sanear_valores` só mexe em
`nao_fundamentada`, o bloco de conhecimento curado só em `conhecimento` — então a ordem entre
elas não muda comportamento.

### Mensagem de commit pode travar um PR inteiro

Um commit com ponto final no assunto reprovou o `commitlint` de um PR de 51 commits
(`subject-full-stop`). A branch tinha commits de merge, e rebase linearizaria tudo, desfazendo
resoluções. `git filter-branch --msg-filter` reescreve só a mensagem e preserva o DAG.

**O check que prova que deu certo:** comparar o hash da árvore antes e depois
(`git rev-parse HEAD^{tree}`). Idêntico significa que nada além de texto de mensagem mudou.

### Nem todo vermelho é defeito de código

Seis PRs vermelhos no mesmo check, e a causa era a base errada. Ver o fluxo de branch em
[gpbrain](gpbrain.md).

## O que entrou

Mergeado na `develop` em 03/12: o PR consolidado **#57**, que junta os seis PRs de correção
(#50 a #55), e o **#56**. Antes de confiar na consolidada eu conferi que as seis pontas
originais são ancestrais dela e que não há commit não-merge vindo de fora delas ou da `develop`.

Os commits que entraram citam 18 códigos de achado distintos (G01, G02, G03, G04, G05, G06,
G09, G12, G19, G20, G21, G27, G29, G30, G31, G39, G44, G45). **Citar não é fechar:** quantos a
QA aceita como resolvidos depende do reteste contra a coluna "Resultado esperado (corrigido)" do
painel, e nenhum foi marcado "Resolvi" ainda.

Na mesma data, no `gpautomacoes`, mergearam os PRs **#206** (ZWCAD), **#213** (13 automações) e
**#214** (FD de Equipamento Elétrico), fechando a fila daquele repo.

## Pendências

- **A frente `documentos` ficou fora do plano**, com 29 achados, incluindo o **único
  BLOQUEANTE**. São achados de controle de acesso e de integridade de dados, e **nenhum deles é
  descrito aqui**: seguem abertos e este vault é repo público. A lista fica na máquina, em
  `qa-01-12/gpbrain/PAINEL-SEGURANCA.md`.
- **As 28 sugestões de segurança** não foram aplicadas, por decisão: mexer em segurança de
  produção pede janela. Uma delas foi corrigida. **Quais são, não fica aqui**, pelo mesmo motivo
  do item acima; a lista priorizada está na máquina.
- A `main` do GP Brain só recebe a rodada quando o PR de release passar — ele exige aprovação
  de code owner.
- Marcar os achados como "Resolvi" no painel, sem o que o retestador não é chamado. Ver
  [painel-qa-marcar-resolvido](painel-qa-marcar-resolvido.md).

Related: [gpbrain](gpbrain.md), [painel-qa-nti](painel-qa-nti.md),
[painel-qa-marcar-resolvido](painel-qa-marcar-resolvido.md),
[rodada-qa-automacoes](rodada-qa-automacoes.md)
