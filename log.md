---
title: Log
date: 2026-11-10
tags: [meta]
---

# Log

Registro cronológico (append-only) do que entrou ou mudou no vault.
Formato: `## [AAAA-MM-DD] operação | título`, onde operação é
`setup`, `ingest`, `query`, `lint` ou `refactor`. Últimas entradas:
`grep "^## \[" log.md | tail -5`.

## [2026-11-05] setup | Vault local criado (wiki/ + raw/)
Estrutura raw/ + wiki/ + CLAUDE.md (Karpathy LLM Wiki + schema PT-BR), em `~/Desktop/Brain`.

## [2026-11-05] ingest | Post LangChain/LangGraph
## [2026-11-05] ingest | Paper Self-Harness (arXiv 2606.09498)
## [2026-11-05] ingest | BD TechTalks — self-improving harnesses
## [2026-11-05] ingest | Pesquisa web — harness e auto-evolução
## [2026-11-05] ingest | Pesquisa web — ETL agêntico
## [2026-11-05] ingest | Pesquisa web — esteira NTI (sem resultado)
Criadas 8 páginas de conceito, 7 de entidade, 6 de fonte, 1 projeto, 2 sínteses, overview e index.
Lacuna aberta: [esteira-nti](wiki/projetos/esteira-nti.md).

## [2026-11-06] ingest | Slide RHAWK: ciclo de evolução orientado ao negócio
Imagem em raw/assets/. Criadas: fonte-slide-rhawk-ciclo-evolucao, ciclo-de-evolucao-rhawk, rhawk. Atualizadas: esteira-nti, self-harness-como-etl, overview, index.

## [2026-11-06] ingest | Slide RHAWK: como saber se a mudança gerou mais valor
Criadas: fonte-slide-rhawk-avaliar-mudanca, avaliacao-atual-vs-candidata. Atualizadas: ciclo-de-evolucao-rhawk (pergunta da etapa 06 respondida em parte), gate-de-regressao, index.

## [2026-11-06] ingest | Pesquisa web: avaliação, rollout, métricas e governança
## [2026-11-06] ingest | Docs e skills oficiais LangChain/LangGraph
Criadas: 4 conceitos, 2 entidades, 4 guias (nova categoria guias/), 1 síntese de respostas. Projeto rodável em ~/Projetos/estudo-langgraph (testado). 15 skills + 2 MCP instalados.

## [2026-11-06] ingest | Sessão Orca + documentação da Esteira NTI
Esteira NTI documentada por 3 workers Orca e empacotada como skill (github.com/buga2023/esteira-nti, privado). Criado guia-orca-orquestracao. Atualizados esteira-nti e index.

## [2026-11-10] setup | Scaffold do repo Second-Brain (memory/*, índice, glossário)
## [2026-11-10] ingest | Skill `triagem-automacao-gp` registrada em memory/projects
## [2026-11-10] ingest | Skills `graph-engineering` (criada) e `watch` (bradautomates/claude-video), backup em skills/
## [2026-11-10] ingest | Decisão "entrevista antes do grafo" (vídeos Maestros da IA) em memory/context
## [2026-11-10] ingest | Conselhos do Matt Pocock (vídeo + repo mattpocock/skills)
Plugin "Skills For Real Engineers" instalado; grilling/wayfinder/writing-for-agents citados em CLAUDE.md e graph-engineering; nota matt-pocock.md criada.

## [2026-11-10] ingest | Análise do histórico de sessões
Criadas as skills raio-x, triar-feedback, desenhar-loop, fechar-sessao, agents-md e
graph-engineering v2; claude-config com regras e instalador; notas fluxo-diario,
como-trabalho, inventario-skills e boas-praticas-instrucoes.

## [2026-11-10] refactor | Unificação dos dois vaults
`~/Desktop/Brain` (wiki/ + raw/) trazido para este repo. 276 wikilinks convertidos em links
relativos (skill obsidian-notes, `--to-markdown-links`); frontmatter do wiki padronizado
(`titulo`→`title`, `atualizado`→`date`); os dois logs fundidos aqui; CLAUDE.md do vault
criado; lint automático em `tools/` + GitHub Action; matt-pocock movido para people/;
notas das skills vibecode-flow, vuln-triage e prompt-engineering; glossário ampliado;
LICENSE da skill watch incluída. `raw/` copiado byte a byte, sem edição.

## [2026-11-10] ingest | Repositórios do vídeo de Enzo Barbatto (sessão na nuvem)
Humanizer instalado em skills/, Laya registrado como candidato, veredito dos demais em
memory/context/inventario-skills.md.

## [2026-11-10] lint | desenhar-loop revisado após teste com agente de contexto novo
Tipos de loop, ambiente de execução, armadilhas dos motores.

## [2026-11-10] ingest | Repositórios do vídeo: páginas no wiki
Lista colada + metadados do GitHub em raw/. Criadas: fonte-repos-video-ferramentas-agentes
e 5 entidades (humanizer, laya, scroll-craft, voicestudio, rea), com os vereditos do
inventario-skills. Link do ScrollCraft completado (nateherkai/scroll-craft).

## [2026-11-10] lint | raio-x revisado após teste em aplicação real
Teste com agente de contexto novo gerou 422 linhas e misturava achado reproduzido com
achado só lido. A skill agora pede selo (reproduzido / lido / não verificado), resumo no
topo, até 15 regras e um diagrama, e mantém fechados os arquivos de credencial. Cuidados
com a skill watch reproduzidos no teste anotados em memory/context/inventario-skills.md.

## [2026-11-10] setup | Ferramentas do vídeo instaladas e vault como regra global
Máquina Fedora: humanizer e demais skills do vault (install.sh), ScrollCraft (symlink),
Laya (venv), VoiceStudio (AppImage, checksum conferido), REA (MCP + skill, rea-agents 6.8.0).
Regra nova em claude-config/regras.md: todo projeto lê e mantém sua nota no vault.
Vault registrado no Obsidian (Flatpak).

Related: [00-Index](00-Index.md)

## [2026-11-10] ingest | Reel nogCYBER e guia de bug bounty
Reel do Instagram (nogCYBER, 13 ferramentas de pentest por fase) transcrito com a skill watch
(motor local + WhisperX; instalador corrigido para fixar torchvision CPU). Pesquisa web sobre
trilha de bug bounty, plataformas (HackerOne, Bugcrowd, Intigriti, BugHunt), recon e report.
Novo guia wiki/guias/guia-bug-bounty.md; 5 termos no glossário.

## [2026-11-10] ingest+build | Skill bug-bounty criada e testada no lab
Pesquisa aprofundada (subagente) sobre ferramentas e regras de bug bounty -> raw +
wiki/fontes/fonte-pesquisa-bug-bounty-ferramentas.md. Skill skills/bug-bounty criada: SKILL.md
com portao de escopo (escopo.py, testado), 4 referencias de fase + lab Juice Shop. Ferramentas
instaladas (subfinder, httpx, nuclei, ffuf em ~/.local/bin; Juice Shop em podman). IDOR da cesta
provado no lab (alice leu a cesta do bob via GET /rest/basket/7); report de exemplo gravado.
Skill instalada em ~/.claude. Projeto: memory/projects/bug-bounty.md.

## [2026-11-13] memory | Auditoria das automações e harness de contexto de engenharia
Auditoria de todas as automações da GP em produção (4 revisores por disciplina + reprodução
do teste de um especialista; achados graves remedidos). Classes de bug e lições de processo em
memory/context/licoes-auditoria-automacoes.md (detalhe por app fica no vault privado). Projeto
novo memory/projects/contexto-engenharia.md: harness local (SQLite FTS5, sem nuvem) que monta o
dossiê de contexto antes de criar uma automação; skill de triagem ganha passo 0 e checklist.

## [2026-11-16] sessao | PRs do dia nas automacoes da GP
Fechamento do dia: tudo commitado, cada mudança no repositório dela, PRs abertos para revisão
(CI verde; títulos de commit acima de 100 caracteres foram encurtados para passar no commitlint).
- gpautomacoes, abertos: #17 esteira NTI no servidor; #61 ajustes do Cauan na FD de bomba centrífuga;
  #62 RM de Elétrica com N-2760 no lugar da N-0332; #65 número da RM pela N-1710; #66 lista de materiais
  (detalhe típico e isométricos); #67 falhas da suíte geral; #68 RM de Instrumentação; #69 novos tipos de FD
  de instrumento; #71 FD de painel CC e CA ([nota](memory/projects/eletrica-fd-e-rm.md)).
- gpautomacoes, mergeados hoje: #59, #60, #63, #64, #70.
- sgm-api #22 e #23, sgm-front #25 ([nota](memory/projects/sgm.md)); PORTAL-FRONT #146 (apps no ar entram no catálogo).
- Balanço de Massa: Gustavo escolheu a branch que está no deploy. Ela virou `feat/balanco-massa-processo`,
  limpa a partir da development (só o app, o registro no portal e o plano), porta 8940 porque a 8930 é do
  fd-motor-bt. PR aguarda o registro no GPlan (sessão do GPlan expirou). A outra implementação
  (% mol, versão no rodapé) ficou fora.
- Lista de Equipamentos: commits de 13/11 que estavam só na branch do Balanço (ex.: upload com nome
  repetido) não estão na development; avaliar se viram PR próprio.
- Lição: o formulário de FD de painel guarda os valores em caixas de texto do desenho e cada arquivo da
  família tem layout próprio; localizar campo pelo rótulo da linha, recusar rótulo repetido, e conferir
  posição fora do próprio localizador (Excel).
- Higiene: hook global de commit com Conventional Commits e sem co-autor do Claude; git com o nome do Gustavo.

## [2026-11-17] decisao | Respostas do Cauan sobre a FD de bomba centrífuga
- Posição do bocal HORIZ./VERT. e ÁREA da capa como vier na FD de Processo: já implementados no #61.
- Número "1.500" (1 a 3 dígitos, ponto, 3 dígitos) é ambíguo entre milhar e decimal: o campo fica em branco
  com pendência; o Cauan pediu um exemplo para decidir. No PDF em inglês o ponto é sempre decimal.
- Revisão: densidade relativa com diferença só de arredondamento passa (0,853 × 0,85).
- Branch `fix/bombas-respostas-cauan-17-11` enviada; PR aguarda o registro no GPlan (sessão expirada).


## [2026-11-18] ingest | Wardado Clips documentado
Página [wardado-clips](wiki/projetos/wardado-clips.md): arquitetura da esteira (coleta → pauta → pesquisa com fonte conferida → roteiro Claude com crítico ≥ 80 e nota editorial → voz → HyperFrames com gameplay oficial → masterização → qa.py → estoque → postagem 09/13/19h), quatro travas, identidade da skill edicao-wardado, skills e workflows. Ligada no índice e em memory/projects/lol-dark.md.

## [2026-11-18] ingest | Wardado: aprendizados e laço de melhoria
Páginas [wardado-aprendizados](wiki/projetos/wardado-aprendizados.md) (lições de roteiro, fontes, edição, voz, infra e plataformas) e [wardado-melhorias](wiki/projetos/wardado-melhorias.md) (registro automático de cada vídeo). Voz do canal escolhida pelo dono: VoiceStudio tom médio. Séries novas: jogada de pro, agenda, build, lore.

## [2026-11-18] sessao | Wardado: fechamento do dia
Estado, decisões 18–23 e pendências em memory/projects/lol-dark.md; lições em wiki/projetos/wardado-aprendizados.md.

## [2026-11-24] sessao | MC de Processo (Vasos/Trocador/PSV): acabamento, cobertura e QA
Três automações niveladas no padrão v1.0: acabamento portado da MC de Linhas (XXX amarelo, imagens órfãs e metadados do arquivo-modelo zerados — fechou vazamento do autor Petrobras ENGENHARIA/IEABAST/EAB em todo .docx), painel de cobertura (preenchido × base, via dataclass Cobertura + gerar_com_cobertura + header X-MC-Cobertura) e aviso de formato de tabela no Trocador/PSV (casamento por ordem). 4 achados do reteste do Vasos corrigidos (decimal em notação científica, texto do botão, aviso de "não recalcula", título de seção vazando p/ Documentos). PRs #115/#101/#104/#116 mergeados no development; apps 8952-8954 no ar. Coordenação com a sessão zerar-pendencias-painel-qa (QA do painel 8960). GPlan 617/618/619 em Concluído. Pendente da Manuela: chave de identidade da trava anti-corpo-alheio no Trocador/PSV + metodologia-padrão. Nota: memory/projects/mc-processo-vasos-trocadores-psv.md.

## [2026-11-25] ingest | Rodada de QA das automações: 180 achados, 21 PRs
Dia inteiro corrigindo os achados da QA do Caio em `GpDevLab/gpautomacoes`: 139 dos 152 do escopo
original e 41 da segunda leva; 11 PRs mergeados e 10 abertos com CI verde (149 checks, zero falha).
Criadas: [rodada-qa-automacoes](memory/projects/rodada-qa-automacoes.md),
[painel-qa-nti](memory/projects/painel-qa-nti.md),
[painel-qa-marcar-resolvido](memory/projects/painel-qa-marcar-resolvido.md).
O que vale guardar, mais que as correções: a `development` não tinha o código que roda em produção
(62 commits só no servidor, 51 de 80 pastas diferentes); o critério de aceite está na coluna
"Resultado esperado" do checklist, não na descrição do erro; corrigir e mergear não tira o achado da
fila do painel; e medir no Excel e no Word reais (`win32com`) achou defeito que o teste não pegava.

## [2026-11-30] ingest | Rodada 4 de QA: consolidação em 2 PRs, deploy e painel verde
Rodada 4 corrigida, reconciliada com produção e no ar na us02 (cbbfd976). Consolidado num PR por
repo: #134 (gpautomacoes, development→main) e #23 (gpbrain, develop→main, fecha 220 alertas +
3 fixes de segurança). 80 achados "Resolvi". Checks do GitHub destravados: origem-do-pr passou a
rodar no runner self-hosted (ubuntu-latest hospedado trava na cobrança da org); commits de
merge/header-longo já no ar entraram no commitlint.legado.json. Sobra o revisar/Análise (cobrança,
Wendel, não Required). Merge para main exige code owner (Caio/jeandeson). Guia de reteste do Caio no
vault QA-Automaçoes (rodada-qa-30-11). Levantamento painel×git e pendências por pessoa em
loop-painel-qa/rodada-4.

## [2026-12-03] ingest | QA do GP Brain: 100 achados, consertar a régua primeiro, fila de PR fechada
Rodada de QA do GP Brain (5 execuções de 01/12 sobre `ab26fe26`) medida e corrigida em parte.
Medido no painel em 03/12: 125 achados brutos, **100 únicos** (1 BLOQUEANTE, 64 ERRO, 35 AVISO) e
127 sugestões. Caiu um número meu: eu havia dito 71 únicos e 43 erros, sem conferir contra a tela,
e a diferença inteira é a frente `documentos`, que por isso ficou fora do plano — e é onde está o
único BLOQUEANTE, de controle de acesso na API do Painel de Documentos (detalhe fica na máquina,
em `qa-01-12/gpbrain/PAINEL-SEGURANCA.md`, porque este vault é público e o achado segue aberto).
O achado central é um só, repetido: o sistema afirma valor que não leu, com Confiança alta, citando
fonte que não consultou (7 de 17 respostas com "Fonte: N-1710" sem documento lido). Três causas
confirmadas no código: fundamentação comparando por substring ("10 bar" casava dentro de "110 bar"),
base de conhecimento curada contada como documento lido, e limiar de busca fraca em 0,015 que fazia
a escada de reformular/ampliar/desistir nunca rodar.
A lição que vale: **o avaliador estava quebrado e foi a primeira tarefa, não a última** — dava nota
10 a resposta errada com fonte certa, contava confiança baixa como recusa correta, e o modo offline
cobria o harness v1 em vez do v2 de produção. Sem régua que reprove, placar de "melhorou" é vazio.
Entrou na `develop`: PR #57 (consolida #50–#55) e #56; conferi que as 6 pontas são ancestrais e que
não há commit de fora. Os commits citam 18 códigos de achado, mas citar não é fechar: nenhum foi
marcado "Resolvi". No `gpautomacoes` mergearam #206, #213 e #214, zerando a fila daquele repo.
Duas armadilhas novas registradas em [gpbrain](memory/projects/gpbrain.md): o check `origem-do-pr`
reprova PR para a `main` que não venha da `develop` (seis PRs vermelhos por rota errada, não por
código), e o resultado reprovado continua no rollup depois do retarget porque o workflow não roda
mais. Notas: [gpbrain](memory/projects/gpbrain.md),
[rodada-qa-gpbrain-01-12](memory/projects/rodada-qa-gpbrain-01-12.md).

## [2026-12-07] build | FD de Processo na N-2802 rev. C e nome antigo da Lista de Material N-381

A Ana Dourado avisou que a Petrobras revisou a N-2802 (rev. C, 02/2026). Pelo FRI da norma só a folha de PSV mudou:
agora é uma PSV por folha em A3, com cenários de alívio e dispositivos. A automação `fd-processo` ganhou o tipo novo
(formulário tirado da própria norma), o rodapé e os rótulos das outras 6 folhas foram para a rev. C, e a rev. B ficou
para revisar FD já emitida nela. No ar desde 16:48 (`e246920d`), conferido pela tela de produção. No mesmo deploy o
cartão `li-tubulacao-e3d` voltou a "Listas de Material N-381 a partir do E3D". Lição: conferir .docx no PDF do Word,
não do LibreOffice. A Consulta de Materiais do Orlando teve a causa achada (tipo do item e schedule); correção num
worktree, sem deploy. Notas: [fd-processo](memory/projects/fd-processo.md), [ana-dourado](memory/people/ana-dourado.md).
