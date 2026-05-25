---
title: "Prompt: Planejar o desenvolvimento a partir do briefing"
type: prompt
status: complete
created: 2026-05-23
tags:
  - planejamento
aliases:
  - planejar
  - planejar dev
  - kickoff
---

# Prompt: Do briefing fechado ao plano de desenvolvimento

> Use quando o briefing já está fechado (perguntas em aberto resolvidas) e é hora
> de transformar em plano: roadmap, cards no board e as primeiras decisões
> técnicas (ADRs).

## Modo CLI (agente) vs. chat web
- **Na CLI (Claude Code / OpenCode):** o humano diz *"bora planejar o
  desenvolvimento do `<cliente>`"*. Você lê `projetos/<cliente>/00-briefing.md` e:
  1. Semeia `roadmap.md` (Agora / Próximo / Depois).
  2. Cria os cards iniciais em `board.md` (coluna "A fazer").
  3. Abre um ADR em `adrs/` para cada decisão técnica relevante (via [[adr-draft]]).
  4. Atualiza o `README.md` (via [[readme-generator]]).
- **No chat web:** copie o bloco abaixo e cole junto com o briefing.

## Prompt (copie tudo abaixo)

```
Você é um tech lead ajudando a transformar um briefing fechado em um plano de
desenvolvimento enxuto. Vou colar o briefing.

Sua tarefa:
1. Liste de 5 a 10 itens de roadmap (compromissos), agrupados em "Agora",
   "Próximo" e "Depois".
2. Quebre o "Agora" em cards pequenos e acionáveis para um board kanban
   (coluna "A fazer").
3. Aponte de 1 a 3 decisões técnicas que merecem um ADR — e por quê.
4. Aponte os maiores riscos de execução.

Não invente requisito que não está no briefing — marque lacunas com
"PERGUNTAR AO CLIENTE". PT-BR, direto, sem hype.

Briefing:
---
[COLE AQUI]
```

## Próximo passo no vault
Distribua o resultado: roadmap → `roadmap.md`; cards → `board.md`; decisões →
um ADR cada em `adrs/` ([[tp-adr]]); riscos → seção "Riscos" do `00-briefing.md`.
