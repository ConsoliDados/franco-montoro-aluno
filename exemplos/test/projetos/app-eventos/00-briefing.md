---
title: "Projeto — App de Eventos da Faculdade"
type: projeto
status: ativo
created: 2026-05-05
updated: 2026-05-12
po: Centro Acadêmico FMU
prazo: 2026-08-30
tags:
  - projeto
aliases:
  - app eventos
---

# App de Eventos da Faculdade

## Resumo em 1 frase
App mobile (PWA) para alunos da FMU descobrirem, se inscreverem e receberem lembrete de eventos do Centro Acadêmico (palestras, hackathons, workshops).

## Stakeholders
- **Product Owner / Cliente:** Ana Souza (presidente do Centro Acadêmico)
- **Time:** 3 alunos do 2º semestre (Johnny, Bia, Marcos)
- **Quem precisa aprovar:** Centro Acadêmico (UX e funcionalidades) + Coordenação (uso de logo institucional)

## Problema
> O que está doendo? Por que esse projeto existe?

Eventos do CA hoje são divulgados em stories de Instagram que somem em 24h e em cartazes que ninguém vê. Resultado: público real é metade do esperado, palestras chegam com sala vazia, comprometimento de palestrantes externos cai. Aluno reclama que "não sabia que tinha".

## Solução proposta
> O que vamos construir, em alto nível?

Um PWA simples (acessível pelo navegador, instalável no celular) com:
1. Lista de próximos eventos com filtros (categoria, semana, curso).
2. Inscrição em 1 clique (email institucional).
3. Lembrete por email 24h antes do evento.

Sem app nativo (custo de manter na App Store/Play Store é alto pra um CA).

## Escopo
### Dentro
- Cadastro de aluno via email institucional
- CRUD de eventos (admin: presidência do CA)
- Inscrição em evento + email de confirmação
- Lembrete automático 24h antes
- Listagem com filtros

### Fora (importante deixar claro)
- ❌ App nativo (iOS/Android stores)
- ❌ Pagamento (eventos do CA são gratuitos)
- ❌ Sistema de avaliação pós-evento (v2 talvez)
- ❌ Integração com Google Calendar (v2)
- ❌ Notificação push (PWA tem limitações; deixar pra v2)

## Critérios de sucesso
> Como vamos saber que deu certo?
- 200+ alunos cadastrados nos 30 dias após launch
- Pelo menos 60% dos eventos pós-launch tem inscrição via app
- Coordenação aprova continuidade após semestre piloto

## Riscos conhecidos
- Time é júnior (1º projeto real do trio) — risco de sub-estimar prazo
- Integração com email institucional precisa autorização da TI da FMU (pode demorar)
- Manutenção pós-semestre (quem cuida quando o trio se formar?)

## Links
- Perguntas em aberto: [[open-questions]]
- Roadmap: [[roadmap]] · Board: [[board]]
- ADRs: [[adrs/README|índice]] — [[0001-stack]], [[0002-auth-email-institucional]]
- Atas: [[2026-05-04-kickoff]]
- Repositório: github.com/ca-fmu/app-eventos (placeholder)
