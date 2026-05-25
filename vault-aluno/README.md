# Vault Obsidian — Gestão de projetos com IA

> Material distribuído na palestra **"Gestão de projetos de software com IA: do briefing à entrega"** — Faculdade Municipal Prof. Franco Montoro, Ciências da Computação.

Este vault é uma versão **enxuta e didática** do vault profissional que o palestrante usa para gerir projetos reais. Foi simplificado para você (aluno do 1º–3º semestre) começar a usar **segunda-feira** em projetos da faculdade, TCC e estágio.

---

## Dois jeitos de usar este vault

Os dois modos usam os mesmos `_templates/` e `_prompts/`:

1. **No Obsidian (manual):** você cria notas pelos templates (Templater), escreve à mão e, quando quer ajuda de IA, **copia** um prompt de `_prompts/` num chat (Claude.ai, ChatGPT) e cola o resultado de volta.
2. **Com uma CLI agêntica (Claude Code / OpenCode):** você abre o vault no terminal e **conversa em linguagem natural** — *"estrutura o briefing dessa reunião"*. O agente lê o `AGENTS.md` (o "cérebro" do vault), descobre **sozinho** qual prompt e qual template usar, e cria/atualiza os arquivos pra você.

> O `AGENTS.md` na raiz é o que faz o modo 2 funcionar. `CLAUDE.md` é um atalho (symlink) pra ele. Você não precisa abrir esses arquivos — eles são pro agente ler.

**Modelo mental:** este vault é o seu **cérebro único** de projetos. Cada cliente/projeto é uma pasta em `projetos/`. Jogue o material bruto (transcrição, e-mail do cliente) no `_inbox/` e peça pro agente estruturar.

---

## Primeiros passos (5 minutos)

### 1. Instalar o Obsidian
Se ainda não instalou: veja o **Guia de Instalação** ([guia.pdf](../guia-instalacao/guia.pdf)) — passo a passo para Linux, Mac e Windows.

### 2. Abrir este vault
- Obsidian → **Open folder as vault** → escolha a pasta `vault-aluno/`.

### 3. Habilitar os plugins
Os plugins **já vêm dentro do vault** — você não precisa instalar nada. Na primeira
vez que abrir, o Obsidian pode pedir pra você **confiar no autor / sair do Modo
Restrito**: confirme uma vez e todos carregam. (`Settings → Community plugins → Turn off Restricted Mode`, se não aparecer o aviso.)

Templater e Periodic Notes **já vêm apontados pras pastas certas** (`_templates` e
`daily/` com o template `_templates/tp-daily`) — não precisa configurar.

O que cada plugin faz:

| Plugin | Pra quê |
|--------|---------|
| **Templater** | Cria notas com estrutura pronta a partir dos templates |
| **Dataview** | Faz os dashboards funcionarem (queries dinâmicas) |
| **Tasks** | Cria queries de tarefas (com prazo, prioridade) |
| **Kanban** | Renderiza o `board.md` de cada projeto como quadro arrastável |
| **Periodic Notes** | Gera daily notes automaticamente |
| **Calendar** | Widget de calendário pra navegar dailies |
| **Omnisearch** | Busca melhor que a nativa |
| **Obsidian Git** | Versiona o vault (opcional, mas recomendado) |

### 4. Abrir o dashboard
Vá para [[_dashboards/projetos]] — é o seu home. Atualiza sozinho conforme você adiciona projetos.

### 5. Criar seu primeiro projeto
O vault vem **limpo** — `projetos/` está vazio pra você começar do zero. Na palestra mostramos um exemplo completo (o "App de Eventos": briefing → open-questions → roadmap → board → ADRs → ata). O passo a passo pra criar o seu está em **Fluxo recomendado**, logo abaixo.

---

## Estrutura

```
vault-aluno/
├── AGENTS.md            # cérebro do vault — instruções pro agente de IA (CLI)
├── CLAUDE.md            # symlink → AGENTS.md (Claude Code lê este)
├── _templates/          # estruturas prontas
│   ├── _projeto/           # scaffold de um projeto inteiro (o agente copia)
│   ├── tp-projeto.md       # briefing de projeto novo (Templater)
│   ├── tp-adr.md           # decisão técnica documentada
│   ├── tp-meeting.md       # ata de reunião
│   ├── tp-daily.md         # nota do dia
│   └── tp-readme.md        # README profissional para repos
├── _prompts/            # prompts (copia-cola no chat OU guia pro agente na CLI)
│   ├── briefing-de-conversa.md
│   ├── planejar-desenvolvimento.md
│   ├── adr-draft.md
│   ├── resumo-de-reuniao.md
│   └── readme-generator.md
├── _dashboards/         # views dinâmicas
│   ├── projetos.md         # visão geral (HOME)
│   └── tarefas.md          # tarefas em aberto
├── 00-MOCs/             # mapas de conteúdo
│   └── MOC-Projetos.md
├── _inbox/              # caixa de entrada: material bruto pro agente processar
├── _archive/            # originais já processados, por projeto (fora das buscas)
├── projetos/            # 1 pasta por cliente/projeto (começa vazio)
├── daily/               # notas diárias (Periodic Notes)
└── meeting-notes/       # reuniões avulsas (não vinculadas a projeto)
```

Cada projeto em `projetos/<cliente>/` segue o scaffold `_templates/_projeto/`: `00-briefing.md`, `open-questions.md`, `roadmap.md`, `board.md` (kanban: A fazer / Fazendo / Feito / Arquivar), `adrs/`, `atas/`, `README.md`.

> **`_inbox/` → `_archive/`:** depois que você (ou o agente) processa um material do `_inbox/`, o resultado estruturado vira nota no projeto e o **original** vai pra `_archive/<projeto>/` (com data no nome). O original nunca é apagado, e a pasta `_archive/` fica de fora dos dashboards e da busca.

---

## Fluxo recomendado

### Novo projeto

**Com CLI agêntica (recomendado):** jogue a transcrição/anotações no `_inbox/` e peça *"estrutura o briefing dessa reunião e cria o projeto"*. O agente cria `projetos/<cliente>/` a partir do scaffold e preenche tudo. Depois: *"o cliente respondeu as perguntas"* (atualiza o briefing) e *"bora planejar o desenvolvimento"* (semeia roadmap + board + ADRs).

**No Obsidian (manual):**
1. Crie a pasta `projetos/<cliente>/`.
2. Crie `00-briefing.md` com `Cmd/Ctrl+P → Templater: Insert template → tp-projeto`.
3. Preencha — ou cole a transcrição num chat com o prompt [[_prompts/briefing-de-conversa]] e cole o resultado de volta.
4. Toda decisão técnica importante vira um ADR (`tp-adr.md`); toda reunião vira uma ata (`tp-meeting.md`).

### Daily routine
- Manhã: abra o daily de hoje (Periodic Notes cria sozinho), liste 1–3 focos.
- Durante o dia: anote em bruto.
- Final do dia: passe pra "Concluído" / "Carry over". Bom também pra eu-do-futuro lembrar o que travou.

### Decisão técnica
- Você decidiu algo (stack, biblioteca, padrão arquitetural)? Antes de codar, escreva o ADR.
- Bata o prompt [[_prompts/adr-draft]] na IA com 2-3 linhas explicando a decisão. Resultado vai pro `tp-adr.md`.
- Você ou seu colega de 6 meses depois vai te agradecer.

### Reunião
- Anote bruto no `tp-meeting.md` durante a reunião (sem se preocupar com formato).
- Depois, cole as notas no prompt [[_prompts/resumo-de-reuniao]] pra IA limpar.
- Cole o resultado limpo na seção "Notas". Mande pro time.

---

## Bônus — IA dentro do vault

Se quiser turbinar: instale o plugin **Copilot for Obsidian** (community plugin) e configure com sua API key da Anthropic ou OpenAI. Aí você pode chamar IA direto na nota, sem sair do Obsidian.

Atenção: API tem custo (alguns dólares por mês para uso casual). Não é obrigatório — você pode usar Claude/ChatGPT/Gemini em outra aba e copiar/colar.

Setup detalhado no [Guia de Instalação](../guia-instalacao/guia.pdf), seção 3.

---

## Princípios deste vault (em 5 linhas)

1. **Frontmatter é obrigatório** — toda nota tem `type`, `status`, `created`. Sem isso os dashboards quebram.
2. **Wikilinks** (`[[nome-da-nota]]`) — nunca link markdown. Aproveita o graph view e a busca.
3. **`_inbox` é staging** — processou? estrutura no projeto e arquiva o original em `_archive/`. Nunca delete o original.
4. **IA estrutura, você decide** — IA é par júnior, você é tech lead.
5. **Documente o porquê, não o quê** — código mostra o quê. Vault guarda o porquê.

---

## Licença & créditos

CC BY 4.0 — material livre para uso pedagógico. Baseado no vault profissional do Johnny / [ConsoliDados](https://consolidados.digital).
