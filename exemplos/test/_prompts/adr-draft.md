---
title: "Prompt: Rascunho de ADR"
type: prompt
status: complete
created: 2026-05-05
tags:
  - adr
aliases:
  - adr
  - decisao tecnica
---

# Prompt: Rascunho de ADR

> Use quando você está prestes a tomar (ou acabou de tomar) uma decisão técnica que vale a pena documentar. Ex: "vamos usar Postgres em vez de Mongo", "API REST em vez de GraphQL", "deploy no Render em vez de AWS".

## Modo CLI (agente) vs. chat web

- **Na CLI:** o humano diz *"registra a decisão de usar X"*. Você abre este arquivo,
  escreve o ADR e salva em `projetos/<cliente>/adrs/NNNN-titulo.md` (template
  [[tp-adr]]), atualizando o índice em `adrs/README.md`.
- **No chat web:** siga os passos abaixo (copia-cola).

## Como usar

1. Anote em 2-3 linhas: o que você decidiu + 1 alternativa que considerou + por que descartou.
2. Cole o prompt abaixo + suas notas.
3. IA devolve um ADR formatado.
4. Cole no `tp-adr.md`.

## Prompt

```
Você vai me ajudar a escrever um Architecture Decision Record (ADR).

Um ADR registra POR QUE uma decisão foi tomada — não só o que.
Inclui contexto, alternativas consideradas, e consequências.

Vou te dar 2-3 linhas com a decisão. Sua tarefa:

1. Reformular o CONTEXTO (qual problema/situação motivou a decisão).
2. Escrever a DECISÃO de forma clara e direta.
3. Listar pelo menos 2 ALTERNATIVAS que provavelmente foram consideradas
   (mesmo que eu não tenha mencionado todas) e por que poderiam ter sido
   rejeitadas.
4. Listar CONSEQUÊNCIAS positivas, negativas (trade-offs) e o que
   precisa mudar a partir daqui.

Formato: markdown com H2. Tom: técnico mas acessível.
Idioma: PT-BR.

Se faltar contexto crítico, faça perguntas antes de gerar o ADR.

Minha decisão:
---
[COLE AQUI]
```

## Dicas

- ADR bom é curto: 1 página é o ideal, 2 é o limite.
- Não tenha medo de listar consequências negativas — esse é o ponto. Quem não vê trade-off não vê a realidade.
- Se a IA inventou uma alternativa que você não considerou e ela faz sentido, **volte e considere de verdade** antes de seguir com a decisão original.
