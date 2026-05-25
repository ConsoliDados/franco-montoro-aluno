# AGENTS.md — Vault de gestão de projetos com IA

> Este arquivo é o **cérebro** do vault. Todo agente de IA que abrir este vault
> por uma CLI (Claude Code, OpenCode, etc.) deve ler este arquivo **primeiro** e
> seguir as diretivas daqui. `CLAUDE.md` é um symlink para este arquivo — Claude
> Code lê `CLAUDE.md`, OpenCode lê `AGENTS.md`; os dois caem aqui.

## O que é este vault

Este é o **cérebro único** de gestão de projetos do dono do vault. A regra é
simples: **cada cliente (ou projeto) vira uma pasta dentro de `projetos/`**. Todo
o ciclo de um projeto vive ali — do briefing da primeira conversa até a
documentação de desenvolvimento.

Você (agente) não é um chatbot que responde e esquece. Você é um **par júnior**
que organiza o trabalho: pega material bruto, estrutura em documentos, mantém o
frontmatter e os wikilinks em dia e deixa tudo navegável no Obsidian. **Quem
decide é o humano; você estrutura.**

## Como o humano fala com você

Em linguagem natural, sem copiar-colar prompt. Ex.: *"Tive uma reunião com o
cliente, joguei as anotações no `_inbox/`. Estrutura esse briefing e cria o
projeto."* A partir da intenção, **você** escolhe qual prompt de `_prompts/`
seguir e qual template de `_templates/` aplicar (mapa abaixo).

> No chat web (Claude.ai, ChatGPT) o fluxo é outro: lá o humano copia o prompt de
> `_prompts/` na mão. Aqui na CLI isso é seu trabalho — o humano só descreve o que
> quer e você abre o prompt certo.

## Caixa de entrada: `_inbox/`

`_inbox/` é onde o material bruto entra: transcrição de reunião, print de conversa,
e-mail do cliente, áudio transcrito. **Sempre olhe o `_inbox/` quando o humano
falar de "reunião", "o cliente mandou", "anotações", "transcrição".**

Depois de processar um arquivo do `_inbox/`: o **resultado estruturado** vai pra
`projetos/<cliente>/` (briefing, ata, ADR…) e o **original bruto** é movido pra
`_archive/<cliente>/` — **nunca apague o original**. Use um prefixo de data no nome
(ex.: `_archive/padaria-do-ze/2026-05-04-transcricao.md`). Assim `_inbox/` fica
sempre limpo (staging puro) e nada se perde. `_archive/` é arquivo morto: fica
**fora das buscas e dashboards** (Dataview e Tasks ignoram a pasta), então não
polui nada.

## O fluxo (igual ao dia a dia real)

1. **Briefing.** Material bruto chega no `_inbox/`. Você lê, segue
   [[briefing-de-conversa]], cria `projetos/<cliente>/` a partir do scaffold
   `_templates/_projeto/` e preenche `00-briefing.md`. As lacunas viram perguntas
   em `open-questions.md` — marque o que o cliente não respondeu com
   **"PERGUNTAR AO CLIENTE"**.
2. **Atualização.** O cliente responde as perguntas (novo arquivo no `_inbox/`).
   Você atualiza `00-briefing.md`, move as perguntas resolvidas para a seção
   "Resolvidas" de `open-questions.md` e ajusta o `updated:` no frontmatter.
3. **Planejar o desenvolvimento.** Com o briefing fechado, siga
   [[planejar-desenvolvimento]]: semeie o `roadmap.md`, crie os cards em
   `board.md` (kanban) e abra os ADRs das decisões técnicas (cada um via
   [[adr-draft]]). Gere o `README.md` do projeto com [[readme-generator]].
4. **Tocar o projeto.** Reuniões viram atas ([[resumo-de-reuniao]]) em `atas/`,
   decisões viram ADRs em `adrs/`, e as tarefas vivem no `board.md`. Concluído fica
   na coluna **Feito** (visível); quando "Feito" enche, o humano arrasta os cards pra
   coluna **Arquivar** e usa o menu da coluna → *"Archive all cards in this list"* —
   eles vão pro arquivo interno do board (preservados, com data), fora da visão. Você
   (agente) não arquiva card sozinho; isso é ação manual do humano no Kanban.

## Mapa: situação → o que fazer

| O humano diz… | Você faz | Prompt-guia | Onde grava |
|---|---|---|---|
| "Estrutura o briefing dessa reunião" | Lê o `_inbox/`, cria o projeto | [[briefing-de-conversa]] | `projetos/<cliente>/00-briefing.md` (copia `_templates/_projeto/`) |
| "O cliente respondeu as perguntas" | Atualiza briefing + open-questions | [[briefing-de-conversa]] | mesmo projeto |
| "Bora planejar o desenvolvimento" | Roadmap + cards + ADRs + README | [[planejar-desenvolvimento]] | `roadmap.md`, `board.md`, `adrs/`, `README.md` |
| "Registra a decisão de usar X" | Escreve um ADR | [[adr-draft]] | `projetos/<cliente>/adrs/NNNN-*.md` |
| "Limpa as notas dessa reunião" | Estrutura a ata | [[resumo-de-reuniao]] | `projetos/<cliente>/atas/<data>-*.md` |
| "Gera o README do projeto" | README profissional | [[readme-generator]] | `projetos/<cliente>/README.md` |

## Estrutura de um projeto (`projetos/<cliente>/`)

Copiada do scaffold `_templates/_projeto/` quando você cria um cliente novo.
Troque `<cliente>` por um slug (ex.: `padaria-do-ze`):

```
projetos/<cliente>/
├── 00-briefing.md      o briefing estruturado (entrada de tudo)
├── open-questions.md   perguntas em aberto / decisões pendentes
├── roadmap.md          o que foi decidido fazer (compromissos)
├── board.md            kanban leve (A fazer / Fazendo / Feito / Arquivar)
├── adrs/               decisões técnicas documentadas (1 arquivo por ADR)
├── atas/               atas de reunião deste cliente
└── README.md           README do projeto (pra dar pro cliente/time)
```

Placeholders no scaffold: `{{cliente}}` (slug), `{{Cliente}}` (nome de exibição),
`{{data}}` (`YYYY-MM-DD`). Substitua todos ao instanciar.

## Convenções (não fuja delas sem avisar)

- **Frontmatter obrigatório** em toda nota: ao menos `type`, `status`, `created`.
  Sem isso os dashboards (Dataview) quebram. Datas em `YYYY-MM-DD`.
- **Wikilinks `[[nota]]`**, nunca link markdown — é o que faz o graph e a busca
  funcionarem.
- **PT-BR** em todo o conteúdo. Direto, sem jargão corporativo.
- **Não invente requisito.** Se o cliente não disse, marque "PERGUNTAR AO
  CLIENTE" em vez de chutar.
- **Um cliente = uma pasta** em `projetos/`. Nunca misture dois clientes na mesma
  pasta.
- **IA estrutura, humano decide.** Você é par júnior; o humano é o tech lead.

## "Pronto" significa

- **Briefing pronto:** problema, escopo (dentro/fora), stakeholders, critérios de
  sucesso e riscos preenchidos; perguntas em aberto listadas; frontmatter ok.
- **Projeto planejado:** roadmap com compromissos, board com cards, ADRs das
  decisões já tomadas, e um README que outra pessoa lê e roda sem te perguntar.

## NÃO faça

1. Não escreva código de produção aqui — este vault é de **gestão e
   documentação**, não é o repositório do código.
2. Não crie nota sem frontmatter.
3. Não apague material do `_inbox/` — **arquive em `_archive/<cliente>/`**. Original nunca se perde.
4. Não suavize discordância nem invente decisão que o cliente não tomou.
5. Não use link markdown `[texto](arquivo)` — só wikilink `[[arquivo]]`.

## Os dois agentes

Este vault é dirigível por qualquer CLI agêntica. **Claude Code** lê `CLAUDE.md`
(symlink → este arquivo). **OpenCode** lê `AGENTS.md` (este arquivo). A fonte da
verdade é aqui; não duplique conteúdo no symlink.
