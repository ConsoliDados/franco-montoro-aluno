---
title: "Prompt: Briefing a partir de conversa"
type: prompt
status: complete
created: 2026-05-05
tags:
  - briefing
aliases:
  - briefing
  - briefing po
---

# Prompt: Briefing a partir de conversa com PO/cliente

> Use quando você acabou de sair de uma reunião com PO (interno) ou cliente (externo) e tem só notas bagunçadas, transcrição de áudio, ou print de chat. Cole tudo bruto. A IA estrutura, você refina.

## Modo CLI (agente) vs. chat web

- **Na CLI (Claude Code / OpenCode):** você **não** copia este prompt. O humano diz
  *"estrutura o briefing do que está no `_inbox/`"*. Você lê o `AGENTS.md`, abre este
  arquivo, lê o material bruto do `_inbox/`, cria `projetos/<cliente>/` a partir de
  `_templates/_projeto/` e preenche `00-briefing.md` + `open-questions.md`.
- **No chat web (Claude.ai / ChatGPT):** siga os passos abaixo (copia-cola).

## Como usar

1. Abra um chat com Claude/ChatGPT/Gemini.
2. Cole o **prompt abaixo** como primeira mensagem.
3. **Em seguida**, cole sua transcrição/notas/chat completo (mesmo bagunçado).
4. A IA vai devolver o briefing em markdown — copie pro template `tp-projeto.md`.

## Prompt (copie tudo abaixo)

```
Você é um analista sênior de produto ajudando um dev junior a estruturar
um briefing a partir de uma conversa bagunçada com um Product Owner ou
cliente. Vou colar a conversa em seguida.

Sua tarefa:
1. Extraia o problema central (1 frase).
2. Liste stakeholders mencionados (PO, time, aprovadores).
3. Liste o escopo: o que está DENTRO e o que está FORA.
4. Identifique critérios de sucesso (como saberemos que deu certo).
5. Liste premissas e riscos não-ditos que você inferiu.
6. Liste perguntas em aberto que ainda precisam ser feitas ao PO.

Formato: markdown limpo, com títulos H2. Não invente requisitos —
se algo não foi falado, marque como "PERGUNTAR AO PO".

Linguagem: PT-BR, direta, sem jargão corporativo.

Aqui vai a conversa:
---
[COLE AQUI]
```

## Refinamento

Depois da primeira resposta, você quase sempre quer perguntar:

- *"Reescreva o problema central como um user story (Como X, eu quero Y, para Z)."*
- *"Quais 3 perguntas você faria primeiro ao PO se tivesse 15min com ele?"*
- *"O que você acha mais arriscado nesse escopo?"*

## Próximo passo no vault

Cole o resultado em `projetos/<nome>/00-briefing.md` usando `tp-projeto.md`.
