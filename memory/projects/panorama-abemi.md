---
title: Panorama ABEMI (perguntas por QR)
date: 2026-12-07
tags: [projeto, nti, evento, formulario]
---

# Panorama ABEMI

**O que é:** a página de perguntas do "Panorama da Transformação Tecnológica na Engenharia
Industrial". Foi aplicada na apresentação "De Usuário a Criador" (Manuela Ferraz e Caio Júlio,
ABEMI), em 08/12/2026. O público lê o QR no telão e responde pelo celular.

**Onde está:**
- Repositório `GpDevLab/forms-gp` (privado, criado em 07/12). Cópia local em
  `C:\Users\GTI\Documents\automaçoes\panorama-abemi`, branch `feature/panorama-perguntas-ao-vivo`.
- Roteiro do dia em `docs/runbook-evento.md`; desenho, plano e ADR 0001 em `docs/`.
- No ar: us02 (10.71.0.32), PM2 do `gpbrain`.
  - `panorama-producao` (8975) e `panorama-ensaio` (8976), em `/srv/panorama/{producao,ensaio}`,
    cada um com `.env` e `dados/panorama.db`.
  - nginx em arquivo próprio, `/etc/nginx/conf.d/panorama.conf`: 18443 (produção), 18444 e 18081
    (ensaio, só a rede interna).
- Endereço público `https://gp.gpce.com.br/panorama/`, no ar desde 07/12:
  - DNS `gp` → 179.185.60.15 (Hostinger, Jeanderson).
  - Um Nginx da borda da rede (TI) termina o TLS com o curinga `*.gpce.com.br` e encaminha para o
    18443 do us02. Sem certbot no us02 e sem encaminhamento de porta no firewall.
  - Para fora só sai `/panorama/`; a raiz, o portal e o GP Brain dão 404.
- Decks em `C:\Users\GTI\Downloads`: `... (1) (com QR).html` (apresentação) e
  `... (1) (ENSAIO interno).html` (com tarja, só para ensaio na GP).

**Como rodar:**
- `npm test` (156 testes em 07/12).
- `node scripts/e2e-aberto.js` (fluxo completo no Chrome; com `--deck` lê o QR do slide).
- `node scripts/ensaio-carga.js --n 400 --aberto`.
- `.\scripts\deploy.ps1 -Alvo ensaio|producao`.
- `.\scripts\enviar-email-final.ps1 -Instancia producao -Para <e-mail> [-Enviar]`.

**Pessoas:**
- Manuela Ferraz: conteúdo e regras.
- Caio Júlio: copresentador; recebe o e-mail final com as respostas.
- Jeanderson: DNS e Nginx da borda.
- Gustavo: construção.

## Decisões que valem

- **Hospedagem:** servidor da GP (us02) com SQLite (`node:sqlite`). A primeira escolha foi
  Vercel + Turso, e caiu no mesmo dia.
- **Modo "sempre aberto"** (Gustavo, fim da tarde de 07/12; é o que foi para o evento):
  - `SEMPRE_ABERTO=1` no `.env`: todas as perguntas abertas até 23h29 de 08/12, sem painel nem
    deck comandando.
  - 5 minutos por pergunta, contados **para cada pessoa**, no celular (`ritmo.js`).
  - Tempo esgotado: envia a opção marcada ou pula; as puladas voltam no fim, sem cronômetro.
  - Uma resposta por pergunta; a segunda vira `ja_respondida`.
- **Modos anteriores, ainda no código:** ao vivo pelo painel (5 min por pergunta) e abertura pelo
  deck (`/api/deck`, `DECK_CHAVE`). Foram testados e trocados no mesmo dia.
- **E-mail:** um único e-mail no fim, para o Caio, com a contagem por opção e duas planilhas
  (respostas anônimas e dados pessoais). Sai pelo Outlook da máquina do Gustavo.
- **Dados pessoais separados das respostas:** tabela `dados_pessoais`; `participante` só com
  código anônimo e token; jornada em `resposta_jornada`, em etapa própria da tela.
- **QR no deck:** só nos 6 slides que têm a caixa (capa, 4 perguntas e "Para levar"). O QR
  pequeno de canto, que o modelo repete em todos os slides, fica escondido (`--sem-canto`).
- **Portal e GP Brain fora da internet:** o bloco 443 do gp.gpce.com.br não foi tocado.
- **Sem CAPTCHA:** o QR só aparece no telão, há uma resposta por e-mail e pergunta, e um CAPTCHA
  tomaria tempo da pessoa.
- **Visual:** azul e branco do deck, sem laranja (Manuela). Também sem âmbar e verde.

## Medido em 07/12

- **Carga no us02 (ensaio, via nginx + TLS), modo sempre aberto, N=400 simuladas:** 1.600 de 1.600
  respostas, 400 de 400 jornadas, 0 duplicadas, 0 perdidas, 0 erros; 160 toques duplos recusados;
  responder p95 8 ms; cadastro p95 589 ms com os 400 no mesmo segundo.
- **Fluxo completo pelo QR do deck, no endereço público (produção):** 22 de 22, com um
  participante `@teste.invalid`, apagado depois. Persistência conferida: mesmos números antes e
  depois de reiniciar o processo e na cópia de segurança.
- **Leitura pelo caminho público (um IP, de dentro da GP):** 400 celulares consultando a cada 3 s
  por 30 s = 3.925 de 3.925, p95 136 ms. Rajada artificial de 400 conexões no mesmo instante =
  137 falhas de conexão em 3.200. Escrita sob carga pela borda não foi medida.
- **E-mail de teste** para o Caio: enviado e presente nos Itens Enviados.

## Armadilhas aprendidas

- **Conferir o deck pode abrir pergunta de verdade.** O `conferir-deck.js` (4 s em cada slide)
  rodou no deck com o script de abertura automática, com o DNS já no ar, e abriu as 4 perguntas
  na produção. O script agora aborta toda requisição de rede.
- **Filtro de regex mentiu sobre o deck.** Afirmei que a P4 do deck só tinha A–E porque meu grep
  usava `[A-E]`. O deck sempre teve a opção F.
- **PM2 não roda o script como principal:** o teste `argv[1] === script` dá falso. Por isso existe
  o `iniciar.js`.
- **PM2 do gpbrain:** chamar via `sudo -u gpbrain -H bash -lc "cd /tmp && pm2 ..."`.
- **`sudo ls /pasta/*.db`:** o glob é expandido antes do sudo. Usar `sudo bash -c '...'`.
- **PowerShell 5.1:**
  - `.ps1` sem BOM é lido como ANSI e os acentos quebram;
  - `ConvertFrom-Json` devolve o array inteiro como um objeto só (o e-mail por participante
    juntaria todos os destinatários);
  - aspas dentro de argumento para `ssh` se perdem; para comando remoto com JSON, usar o Bash.
- **Python inline no Bash** estraga `\n`, `\b` e `\U` em texto. Para editar arquivo com barra
  invertida, usar a ferramenta de edição.

Related: [README](README.md)
