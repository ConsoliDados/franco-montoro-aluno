---
title: "README — exemplo-app-eventos"
type: readme
created: 2026-05-05
updated: 2026-05-05
projeto: exemplo-app-eventos
tags:
  - readme
---

# App de Eventos da Faculdade

> PWA para alunos da FMU descobrirem e se inscreverem em eventos do Centro Acadêmico.

## Por que existe
Eventos do CA tinham presença de menos da metade do esperado por falha de comunicação. Stories de Instagram somem, cartazes ninguém vê, email institucional os alunos não leem. Esse app centraliza descoberta + inscrição + lembrete em um só lugar.

## Quick start
```bash
git clone https://github.com/ca-fmu/app-eventos
cd app-eventos
cp .env.example .env.local   # preencher SUPABASE_URL e SUPABASE_ANON_KEY
npm install
npm run dev
# abre em http://localhost:3000
```

## Stack
- **Frontend:** Next.js 15 (React) configurado como PWA
- **Backend:** Supabase (Postgres gerenciado + Auth + SMTP)
- **Deploy:** Vercel (free tier)

Detalhes em [[0001-stack]].

## Como contribuir
1. Crie uma branch a partir de `main` com nome `feat/<nome>` ou `fix/<nome>`.
2. Abra PR descrevendo o **porquê** (não só o quê).
3. Peça review pra outro membro do time antes de mergear.
4. Não mergeie direto em `main` (proteção ativada).

## Decisões importantes
- [[0001-stack]] — Por que Next.js + Supabase

## Status

> Panorama dos milestones. As tarefas do dia a dia vivem no [[board]] — aqui é só a visão de cima.

- ✅ Briefing aprovado pela PO
- ✅ Stack decidida (ADR-001)
- ⬜ Tela de login deployada
- ⬜ CRUD de eventos funcional
- ⬜ Sistema de inscrição
- ⬜ MVP no ar pra alunos
- ⬜ Testado com público real

## Contato
- **Owner técnico:** Johnny (johnny@email-fictício.com)
- **Product Owner:** Ana Souza (Centro Acadêmico FMU)
- **Discord do time:** #app-eventos
