---
title: "Prompt: Gerador de README profissional"
type: prompt
status: complete
created: 2026-05-05
tags:
  - readme
aliases:
  - readme
---

# Prompt: README profissional para projeto

> Use no final (ou meio) de um projeto, quando o código já existe mas o README ainda é o de quando você criou o repo. Resultado: README que outra pessoa consegue ler e rodar o projeto sem te perguntar nada.

## Modo CLI (agente) vs. chat web

- **Na CLI:** o humano diz *"gera o README do projeto"*. Você lê o briefing + o que
  já existe e escreve `projetos/<cliente>/README.md` (referência: [[tp-readme]]).
- **No chat web:** siga os passos abaixo (copia-cola).

## Como usar

1. Tenha à mão: o código (pode ser link do repo ou cole arquivos-chave) + o briefing do projeto.
2. Use o prompt abaixo.
3. Resultado vai pro `README.md` do repo (use `tp-readme.md` como referência de estrutura).

## Prompt

```
Você vai escrever um README profissional para um projeto de software.

Vou te dar:
- Briefing curto do projeto (o que ele faz e por quê).
- Stack técnica.
- (Opcional) Trechos do código.

Sua tarefa: gerar um README que contenha:

1. **Título + 1 frase** explicando o que faz e para quem.
2. **Por que existe** — qual problema resolve, sem rodeio.
3. **Quick start** — comandos para alguém clonar e rodar em <30 segundos.
   Use bloco de código com bash. Se faltar info, pergunte antes de
   inventar.
4. **Stack** — linguagem, framework, banco, deploy.
5. **Como contribuir** — branch, PR, review.
6. **Decisões importantes** — placeholder para wikilinks de ADRs.
7. **Status do projeto** — checklist (MVP, testado, deployado).
8. **Contato** — owner do projeto.

Tom: direto, sem hype. Sem "amazing tool" ou "revolutionary". Idioma: PT-BR
(ou EN se eu pedir explicitamente).

Aqui vai o briefing/info:
---
[COLE AQUI]
```

## Dica

Se o código tem comandos não-óbvios pra rodar (variáveis de ambiente, migrations, seeds), **mostre isso explicitamente**. README profissional não esconde a parte chata — ele documenta para que ninguém perca 1h descobrindo.
