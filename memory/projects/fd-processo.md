---
title: Preenchimento de FD de Processo (fd-processo)
date: 2026-12-07
tags: [projeto, automacao, processo, folha-de-dados, n-2802]
---

# Preenchimento de FD de Processo

**O que é:** tela em que o engenheiro de Processo preenche a Folha de Dados de Processo passo a passo (capa N-381,
referências e premissas, formulário por TAG, notas) e exporta o Word no formulário do contrato. Nada é calculado.
Pedido da Manuela (nov/2026). Nos formulários de instrumento segue a Petrobras N-2802.

**Onde está:** repo GpDevLab/gpautomacoes, `Projetos/Preenchimento de FD de Processo/`. No portal de produção:
`http://10.71.0.32:8080/app/fd-processo/` (PM2, porta 8960), seção Processo, selo BETA.

**Como roda:** FastAPI + python-docx, sem estado no servidor (rascunho no navegador). Check = `python -m pytest tests -q`
dentro da pasta do projeto (Playwright/Chromium para a tela; testes com Word pulam sem Word).

**Pessoas:** Manuela Ferraz (pedido), Ana Dourado (Processo, pediu a rev. C da PSV em 07/12/2026), Bia (usuária no portal).

## Decisões
- 07/12/2026: **N-2802 rev. C (02/2026)**. Pelo FRI da norma só a folha de PSV mudou (Anexo A, folha 12/17): uma PSV por
  folha, A3 paisagem, dados gerais 01–17, cenários de alívio 18–41 (10 colunas), dispositivos 42–46 (10 colunas). Tipo
  novo `psv_c`; a PSV antiga (rev. B) fica só para revisar FD já emitida nela. As outras 6 folhas: rodapé rev. C com a
  folha certa e rótulos da norma. Rascunho antigo de PSV abre como rev. B. Formulário tirado da própria norma
  (anexo .docx embutido no PDF da norma).
- 07/12/2026 17:08, Ana Dourado: folha de notas da PSV em **A4 retrato** (só as folhas da PSV em A3, seção própria);
  campo 12 (sólidos em suspensão) **sem valor padrão**, depende do fluido. No ar às 17:14 (`7eb10218`).
- 08/12/2026, Ana Dourado: no **campo 10** a concentração vai **dentro** da caixinha de H2S e da de OUTROS (1,00 cm;
  valor comprido sai com letra menor); só ppm mol/ppm massa leva X; a célula da direita fica vazia. No ar 09:40 (`59dd4d79`).
- Ainda a confirmar com a Ana: rótulos da rev. B = rev. C nas outras folhas. Decisões antigas do construtor, para histórico: valor do campo 10 na linha de cima; folha de notas da PSV em A3;
  rótulos da rev. B = rev. C nas outras folhas (não havia a rev. B da norma na máquina).

## Lições
- A célula do campo 10 do formulário da norma vem com recuo negativo: no Word o valor some. Conferir no PDF exportado
  pelo **Word** (o LibreOffice diagrama diferente e escondeu o problema).
