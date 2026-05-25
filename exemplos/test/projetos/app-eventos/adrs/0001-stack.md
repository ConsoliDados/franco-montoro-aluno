---
title: "ADR-001: Escolha de stack — PWA com Next.js + Supabase"
type: adr
adr-number: 001
status: aceito
created: 2026-05-05
updated: 2026-05-05
projeto: exemplo-app-eventos
tags:
  - adr
---

# ADR-001: Escolha de stack — PWA com Next.js + Supabase

## Status
Aceito (2026-05-05)

## Contexto
O time é júnior (3 alunos do 2º semestre). Prazo é o semestre (~4 meses). Orçamento zero. Precisa funcionar em celular sem instalação por App Store. Vai ter cadastro, login institucional, banco de dados, envio de email.

A escolha de stack precisa otimizar para:
1. **Curva de aprendizado curta** — time não pode perder 1 mês aprendendo ferramenta.
2. **Hospedagem grátis** — CA não tem verba.
3. **Pouco código de infra** — sem time de DevOps.

## Decisão
- **Frontend:** Next.js (React) configurado como PWA.
- **Backend / banco / auth:** Supabase (Postgres gerenciado + auth + storage).
- **Email:** Supabase com SMTP gratuito (limite 500/mês — suficiente pra MVP).
- **Deploy:** Vercel (free tier).

## Alternativas consideradas

### Alternativa A — Flutter (app nativo Android+iOS)
- Por que descartada: precisa publicar nas stores (custo + tempo de aprovação) e nenhum membro do time já mexeu. Complexidade desproporcional ao caso de uso.

### Alternativa B — Firebase em vez de Supabase
- Por que descartada: Firebase usa NoSQL (Firestore) — modelagem fica mais difícil pra quem está aprendendo. Postgres do Supabase é mais didático para o curso (alunos vão ver SQL em outras disciplinas).

### Alternativa C — Backend próprio (Node + Express + Postgres self-hosted)
- Por que descartada: dobra o trabalho de infra. Sem ganho real para esse escopo.

## Consequências

### Positivas
- Time só lida com React/JS — uma linguagem só.
- Auth pronto (incluindo email institucional via OAuth/SAML se a FMU permitir).
- Backup, scaling, segurança são responsabilidade do Supabase.
- PWA instala no celular sem App Store.

### Negativas / trade-offs
- Vendor lock-in com Supabase. Migrar depois exige trabalho.
- Free tier do Supabase tem limites (500 MB DB, 1 GB storage, 50k MAU). Suficiente pra MVP, não pra escalar regional.
- PWA tem limitações em iOS (push notifications precária, instalação menos óbvia).

### O que precisa mudar a partir daqui
- Bia abre conta Supabase + Vercel da organização do CA hoje.
- Marcos cria repo + boilerplate Next.js + integra Supabase.
- Johnny começa briefing de UX (componentes principais).
- Próxima reunião: 2026-05-11 com primeiro deploy de tela login.

## Referências
- Briefing: [[00-briefing]]
- Ata kickoff: [[2026-05-04-kickoff]]
- Docs Supabase: https://supabase.com/docs
- Docs Next.js: https://nextjs.org/docs
