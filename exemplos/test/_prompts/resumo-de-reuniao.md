---
title: "Prompt: Resumo de reunião"
type: prompt
status: complete
created: 2026-05-05
tags:
  - reuniao
aliases:
  - ata
  - resumo reuniao
---

# Prompt: Resumo de reunião → ata limpa

> Você anotou bruto durante a reunião (ou tem transcrição de áudio). Quer transformar em ata útil com decisões + action items que pode mandar pro time.

## Modo CLI (agente) vs. chat web

- **Na CLI:** o humano joga as notas no `_inbox/` e diz *"limpa a ata dessa
  reunião"*. Você estrutura e salva em `projetos/<cliente>/atas/<data>-titulo.md`
  (template [[tp-meeting]]).
- **No chat web:** siga os passos abaixo (copia-cola).

## Como usar

1. Cole suas notas brutas ou a transcrição.
2. Use o prompt abaixo.
3. Resultado vai pro `tp-meeting.md` na pasta `meeting-notes/` ou `projetos/<cliente>/atas/`.

## Prompt

```
Você vai estruturar uma ata de reunião a partir de notas brutas.

Sua tarefa:

1. **Resumo executivo** (3-5 linhas): do que se tratou a reunião e qual
   foi o output principal.
2. **Decisões tomadas**: lista clara, em bullet, sem ambiguidade.
3. **Action items**: cada um com:
   - quem é responsável (se mencionado),
   - o que precisa fazer,
   - prazo (se mencionado, senão "a definir").
4. **Pontos em aberto / pendências**: o que ficou sem decisão.
5. **Próxima reunião** (se mencionada): data + pauta inicial.

Tom: factual, sem floreio.
Idioma: PT-BR.

Se algo nas notas estiver ambíguo, marque com "[CONFIRMAR]" em vez de
inventar. Não suavize discordâncias — registre como ocorreram.

Notas:
---
[COLE AQUI]
```

## Bônus — antes de mandar pro time

Pergunte na sequência:
- *"Liste 3 perguntas que alguém que não estava na reunião provavelmente faria depois de ler essa ata."*
- *"O que esta ata deixa de fora que pode causar mal-entendido depois?"*
