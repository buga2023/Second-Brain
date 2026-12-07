---
title: Panorama ABEMI (perguntas ao vivo por QR)
date: 2026-12-07
tags: [projeto, nti, evento, formulario]
---

# Panorama ABEMI

**O que é:** a página de perguntas do "Panorama da Transformação Tecnológica na Engenharia
Industrial", aplicado na apresentação "De Usuário a Criador" (Manuela Ferraz e Caio Júlio), num
auditório da ABEMI em 08/12/2026. O público, engenheiros de todas as disciplinas, lê o QR no
telão e responde pelo celular.

**Onde está:**
- Pasta local: `C:\Users\GTI\Documents\automaçoes\panorama-abemi`.
- Desenho: `docs/superpowers/specs/2026-12-07-panorama-abemi-design.md`.
- Deck: `De Usuário a Criador_Webinar.html`, no Downloads do Gustavo. A cópia em disco tem a P4 só
  com A–E; a versão certa tem a opção F.

**Como rodar:** em construção (07/12).

**Pessoas:**
- Manuela Ferraz: conteúdo e regras.
- Caio Júlio: copresentador.
- Gustavo: construção.

## Decisões que valem

- **Hospedagem:** Vercel + Turso (libSQL, compatível com SQLite). Escolha do Gustavo em 07/12.
  SQLite em arquivo dentro da Vercel não serve, porque só `/tmp` aceita gravação e ele é efêmero.
  O mesmo código usa `file:panorama.db` no local.
- **Tela de entrada:**
  - Campos: Nome, Empresa, Cargo, E-mail e Telefone (Manuela).
  - Pergunta da jornada do usuário ao criador (5 opções), respondida uma vez.
  - E-mail primeiro: quem já está cadastrado não digita mais nada.
- **Tempo:** 5 min por pergunta, aberta pelo painel do apresentador. Ao fim, as não respondidas
  reabrem até 23h29 de 08/12 (Manuela).
- **Comentário:** opcional em cada uma das 4 perguntas (Manuela).
- **Visual:** azul e branco do deck, sem laranja, com logos da GP e da ABEMI em fundo transparente
  (Manuela).
- **Integridade:**
  - Uma resposta por e-mail e pergunta, travada no banco.
  - Fila no `localStorage` com reenvio até o servidor confirmar.
  - Log bruto de todo envio recebido.
- **Qualidade:** padrão de produto, por ser apresentado em auditório.
  - Página leve para rede saturada.
  - QR legível do fundo da sala, com o endereço também em texto.
  - Ensaio com N = público esperado.

## Em aberto (07/12)

- E-mail: quem recebe e de qual caixa sai.
- Plano da Vercel: os termos do Hobby são para uso não comercial.
- Quem opera o painel durante a apresentação.

Related: [README](README.md)
