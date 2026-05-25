---
title: "ADR-0002: Login via magic link no e-mail institucional"
type: adr
adr-number: 002
status: aceito
created: 2026-05-12
updated: 2026-05-12
projeto: exemplo-app-eventos
tags:
  - adr
---

# ADR-0002: Login via magic link no e-mail institucional

## Status
Aceito (2026-05-12) — destrava a [[open-questions|OQ-001]].

## Contexto
O cadastro/login tem que usar o e-mail institucional da FMU (decisão de produto, no
[[00-briefing]]). No kickoff ficou em aberto **como** integrar — a TI da FMU é
restritiva com o e-mail institucional. No e-mail de 12/05, a Ana confirmou: a TI
**não** libera single sign-on (OAuth/SAML), mas **aceita** login por link enviado
ao e-mail institucional.

## Decisão
Usar **Supabase Auth com magic link**: o aluno digita o e-mail `@fmu...`, recebe um
link de acesso e entra sem senha. Restringir o cadastro ao domínio institucional.

## Alternativas consideradas

### Alternativa A — OAuth/SSO institucional
- Por que descartada: a TI da FMU não libera. Inviável no prazo do semestre.

### Alternativa B — E-mail + senha tradicional
- Por que descartada: mais telas (recuperação de senha), mais superfície de erro
  pra um time júnior, e não aproveita que todo aluno já tem o e-mail da FMU.

## Consequências

### Positivas
- Zero senha pra gerenciar; menos código e menos suporte.
- Validar o domínio do e-mail já garante que só aluno da FMU se cadastra.

### Negativas / trade-offs
- Depende do aluno acessar o e-mail institucional pra entrar (mas ele já recebe os
  lembretes por lá — coerente).
- Magic link tem fricção em quem troca de dispositivo no meio do fluxo.

### O que precisa mudar a partir daqui
- Configurar template de e-mail do Supabase com a identidade do CA.
- Restringir signups ao domínio institucional.

## Referências
- Briefing: [[00-briefing]]
- Perguntas em aberto: [[open-questions]]
- ADR de stack: [[0001-stack]]
