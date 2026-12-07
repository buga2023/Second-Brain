---
title: Panorama ABEMI (perguntas ao vivo por QR)
date: 2026-12-07
tags: [projeto, nti, evento, formulario]
---

# Panorama ABEMI

**O que é:** a página de perguntas do "Panorama da Transformação Tecnológica na Engenharia
Industrial". Foi aplicada na apresentação "De Usuário a Criador" (Manuela Ferraz e Caio Júlio),
num auditório da ABEMI, em 08/12/2026. O público lê o QR no telão e responde pelo celular.

**Onde está:**
- Repositório local `C:\Users\GTI\Documents\automaçoes\panorama-abemi`, branch
  `feature/panorama-perguntas-ao-vivo` (sem remoto em 07/12).
- Desenho em `docs/superpowers/specs/`, plano em `docs/superpowers/plans/`, ADR 0001 e runbook
  em `docs/`.
- No ar: us02 (10.71.0.32), PM2 do `gpbrain`.
  - `panorama-producao`: porta 8975.
  - `panorama-ensaio`: porta 8976.
  - Pastas em `/srv/panorama/{producao,ensaio}`, cada uma com `.env` (senha do painel) e
    `dados/panorama.db`.
- nginx: arquivo próprio `/etc/nginx/conf.d/panorama.conf`.
  - 18443: público, só `/panorama/`.
  - 18080: Let's Encrypt.
  - 18444: ensaio, só a rede 10.71.0.0/23.
- Endereço público: `https://gp.gpce.com.br/panorama/`. Em 07/12 dependia do Jeanderson: registro A
  na Hostinger e firewall 443→18443 e 80→18080.

**Como rodar:**
- `npm test` (110+ testes).
- `node scripts/e2e.js` (Chrome via puppeteer-core).
- `node scripts/ensaio-carga.js --n 400`.
- `.\scripts\deploy.ps1 -Alvo ensaio|producao`.

**Pessoas:**
- Manuela Ferraz: conteúdo e regras.
- Caio Júlio: copresentador.
- Jeanderson: DNS e firewall.
- Gustavo: construção.

## Decisões que valem

- **Hospedagem:** servidor da GP (us02) com SQLite (`node:sqlite`), escolha do Gustavo em
  07/12. A primeira escolha foi Vercel + Turso, e caiu.
- **Portal e GP Brain fora da internet:** o bloco 443 atual do gp.gpce.com.br (portal, /brain,
  /painel) não fica exposto, porque o firewall encaminha só para os listeners próprios.
- **Dados pessoais separados das respostas** (Gustavo, 07/12):
  - tabela `dados_pessoais`;
  - `participante` só com código anônimo e token;
  - jornada em `resposta_jornada`, numa etapa própria da tela.
  - Exportação em duas planilhas: respostas anônimas (análise) e dados pessoais (só e-mail).
- **Tempo:** 5 min por pergunta, aberta pelo painel. Ao fim, as não respondidas reabrem até 23h29
  de 08/12 (Manuela). Tolerância de 30 s depois de fechar (estimativa, não medida).
- **Sem CAPTCHA:**
  - o QR só aparece no telão;
  - há uma resposta por e-mail e pergunta, travada no banco;
  - um CAPTCHA come o tempo da janela e manda dado para terceiros.
- **Visual:** azul e branco do deck, sem laranja (Manuela). Também sem âmbar e verde, para não
  parecer laranja no celular.
- **Página de celular:** exceção consciente ao `min-width` do padrão GP.

## Medido em 07/12

- **Ensaio de carga no us02** (via nginx + TLS, instância de ensaio), com N=400 pessoas
  simuladas:
  - 1.600 de 1.600 respostas e 400 de 400 jornadas;
  - 0 duplicadas, 0 perdidas e 0 erros;
  - p95: responder 9 ms, estado 9 ms, cadastro 572 ms (todos no mesmo segundo).
- **E2E no Chrome contra o us02:** 38 de 38. Primeira carga de 66,7 KB, com gzip.

## Armadilhas aprendidas

- **PM2 não roda o script como principal:** o teste `argv[1] === script` dá falso. Por isso existe
  o `iniciar.js`.
- **PM2 do gpbrain:** chamar via `sudo -u gpbrain -H bash -lc "cd /tmp && pm2 ..."`. Sem o `cd`,
  dá "File not found".
- **`sudo ls /pasta/*.db`:** o glob é expandido antes do sudo. Usar `sudo bash -c '...'`.
- **PowerShell 5.1 lê `.ps1` sem BOM como ANSI:** acentos quebram. Gravar com BOM.
- **Instalar pacote apt no us02** dispara o needrestart. Em 07/12 não reiniciou nada de produção,
  mas vale conferir o PM2 e o nginx depois.

Related: [README](README.md)
