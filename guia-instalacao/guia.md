---
title: "Guia de Instalação — IA, CLIs e Obsidian"
subtitle: "Material da palestra: Gestão de projetos de software com IA"
author: "Johnny — ConsoliDados"
date: "2026-05-25"
---

# Guia de Instalação

Material da palestra **"Gestão de projetos de software com IA: do briefing à entrega"** — Faculdade Municipal Prof. Franco Montoro, Ciências da Computação.

Este guia é ponta-a-ponta. No fim você terá:

- Contas em **Claude (Anthropic)**, **ChatGPT (OpenAI)**, **Gemini (Google)** e **NVIDIA NIM**.
- **Claude Code**, **Cursor** e **OpenCode** instalados e funcionando.
- **Obsidian** com plugins essenciais e o vault da palestra aberto.
- (Bônus) Plugin **Copilot for Obsidian** rodando dentro do vault.

> **Tempo estimado:** 60–90 minutos seguidos. Pode fazer por partes — cada seção é independente.

> **Sistemas suportados:** Linux, macOS, Windows (com WSL recomendado para CLIs).

---

# Parte 1 — Contas em providers de IA

## 1.1 — Claude (Anthropic)

**O que é:** o provedor por trás do Claude.ai (chat) e do Claude Code (CLI). Família de modelos forte em raciocínio e escrita longa.

### Conta no chat (claude.ai)
1. Acesse [claude.ai](https://claude.ai).
2. **Sign up** com Google ou email.
3. Confirme email.
4. Pronto — você já tem o tier gratuito (limite diário, modelo Sonnet).

### Conta na API (console.anthropic.com)
*Necessário só se for usar Claude Code, OpenCode com Anthropic, ou Copilot for Obsidian.*

1. Acesse [console.anthropic.com](https://console.anthropic.com).
2. Faça login com a mesma conta de claude.ai.
3. Menu lateral → **API Keys** → **Create Key**.
4. Copie a key (começa com `sk-ant-...`). **Salve num lugar seguro** — não vai aparecer de novo.
5. Vá em **Plans & Billing** e adicione um cartão. Adicione $5–10 de crédito inicial — dá pra brincar bastante.

> 💡 **Dica:** ative *spend limits* nas configurações de billing pra não levar susto.

---

## 1.2 — ChatGPT (OpenAI)

**O que é:** o pioneiro. Família GPT-4o / o1.

### Conta no chat (chatgpt.com)
1. Acesse [chatgpt.com](https://chatgpt.com).
2. **Sign up** com Google ou email.
3. Confirme.
4. Free tier disponível (limites diários no GPT-5).

### Conta na API (platform.openai.com)
*Necessário só se for usar Cursor com chave própria, OpenCode com OpenAI, etc.*

1. Acesse [platform.openai.com](https://platform.openai.com).
2. Login com mesma conta.
3. Menu → **API keys** → **Create new secret key**.
4. Copie e salve (começa com `sk-...`).
5. **Settings → Billing → Add payment method** + adicione $5–10.

> ⚠️ **Atenção:** OpenAI cobra "tier 1" só depois do primeiro pagamento processado (até 24h). Antes disso alguns modelos dão erro de quota.

---

## 1.3 — Gemini (Google)

**O que é:** família de modelos do Google. Tem **free tier muito generoso** na API — vale a pena ter.

### Conta no chat (gemini.google.com)
1. Acesse [gemini.google.com](https://gemini.google.com).
2. Login com sua conta Google.
3. Pronto.

### API key (aistudio.google.com)
1. Acesse [aistudio.google.com/apikey](https://aistudio.google.com/apikey).
2. Login com mesma conta Google.
3. **Create API key** → escolha um projeto (cria um novo se não tiver).
4. Copie e salve (começa com `AIza...`).
5. **Sem cartão** pro free tier. Limite generoso (15 requests/min nos modelos Flash).

---

## 1.4 — NVIDIA NIM

**O que é:** plataforma da NVIDIA com modelos hospedados (Llama, DeepSeek, Mistral, etc) com **API compatível com OpenAI** — você troca o endpoint e o resto do código continua igual.

### Conta + API key (build.nvidia.com)
1. Acesse [build.nvidia.com](https://build.nvidia.com).
2. **Login** ou crie conta NVIDIA Developer (gratuita).
3. Escolha um modelo (ex: `meta/llama-3.3-70b-instruct`).
4. Aba **Get API Key** → copie a key (começa com `nvapi-...`).
5. Você ganha **1.000 créditos grátis** por modelo — suficiente pra brincar bastante.

> 💡 A API NIM tem **endpoint OpenAI-compatible** em `https://integrate.api.nvidia.com/v1`. Isso vai ser útil na seção 4.

---

# Parte 2 — CLIs e IDEs com IA

## 2.1 — Claude Code

**O que é:** CLI oficial da Anthropic. Roda no terminal, lê seu código, executa comandos. O queridinho pra refactors longos.

### Instalar
**macOS / Linux / WSL:**
```bash
curl -fsSL https://claude.ai/install.sh | bash
```

**Windows nativo:** instale WSL primeiro ([microsoft.com/wsl](https://learn.microsoft.com/en-us/windows/wsl/install)), depois rode o comando acima dentro do WSL.

### Login
```bash
claude
```
Ele vai abrir um link no navegador — autorize com sua conta Anthropic.

### Testar
```bash
cd ~/algum-projeto
claude
```
Digite uma tarefa, por exemplo:
> *"Liste os arquivos deste repo e me explique a estrutura."*

Custo: cobra direto na sua conta API (parte 1.1).

---

## 2.2 — Cursor

**O que é:** fork do VSCode com IA integrada. Boa pra codar com par-IA dentro do IDE.

### Instalar
1. Baixe em [cursor.sh](https://cursor.sh).
2. Instale como qualquer programa.
3. Abra Cursor.

### Configurar
- **Plano grátis:** sign in e use os tokens que vêm de presente (limitado).
- **Plano Pro ($20/mês):** dá conta pra uso diário.
- **Trazer chave própria:** `Settings → Cursor Settings → Models` → adicionar API key (Anthropic/OpenAI).

### Atalhos essenciais
- `Cmd/Ctrl+K` — editar código com prompt inline.
- `Cmd/Ctrl+L` — abrir chat com contexto do arquivo.
- `Cmd/Ctrl+I` — composer (mudanças multi-arquivo).

---

## 2.3 — OpenCode

**O que é:** CLI open-source agnóstico de provider. Funciona com Anthropic, OpenAI, Gemini, **NIM**, e modelos locais (Ollama).

### Instalar
**macOS / Linux:**
```bash
curl -fsSL https://opencode.ai/install | bash
```

**Verificar:**
```bash
opencode --version
```

### Configurar com NIM (free credits)
Crie/edite `~/.config/opencode/opencode.json`:

```json
{
  "$schema": "https://opencode.ai/config.json",
  "provider": {
    "nvidia": {
      "npm": "@ai-sdk/openai-compatible",
      "name": "NVIDIA NIM",
      "options": {
        "baseURL": "https://integrate.api.nvidia.com/v1",
        "apiKey": "{env:NVIDIA_API_KEY}"
      },
      "models": {
        "meta/llama-3.3-70b-instruct": {
          "name": "Llama 3.3 70B (NIM)"
        }
      }
    }
  }
}
```

Exporte a chave no shell rc:
```bash
# adicione em ~/.bashrc, ~/.zshrc, etc
export NVIDIA_API_KEY="nvapi-..."
```

Teste:
```bash
opencode
```
Selecione `nvidia / meta/llama-3.3-70b-instruct` como modelo.

> 💡 Trocar de provider é só mudar o bloco do JSON. Mesmo CLI, qualquer provider compatível com OpenAI.

---

# Parte 3 — Obsidian + plugins

## 3.1 — Instalar Obsidian

### macOS
```bash
brew install --cask obsidian
```
Ou baixe em [obsidian.md](https://obsidian.md).

### Linux
- **Snap:** `sudo snap install obsidian --classic`
- **Flatpak:** `flatpak install flathub md.obsidian.Obsidian`
- **AppImage:** baixe em [obsidian.md](https://obsidian.md), torne executável, rode.

### Windows
1. Baixe instalador em [obsidian.md](https://obsidian.md).
2. Instale.
3. Abra.

## 3.2 — Clonar o vault da palestra

```bash
git clone https://github.com/ConsoliDados/franco-montoro-aluno.git
cd franco-montoro-aluno
```

> Use o QR code que estiver no slide final pra confirmar a URL no dia.

No Obsidian: **Open folder as vault** → escolha `franco-montoro-aluno/vault-aluno`.

> 💡 Esse mesmo repo traz o **guia** (esta pasta) e exemplos resolvidos em `exemplos/` — o projeto "App de Eventos" pronto pra você explorar e refazer.

## 3.3 — Habilitar plugins (já vêm no vault)

**Você não precisa instalar plugin nenhum.** Os plugins já vêm **dentro do vault**, na pasta `.obsidian/`. Na primeira vez que abrir, o Obsidian pede pra você confiar no autor / sair do **Modo Restrito**:

`Settings → Community plugins → Turn off Restricted Mode` → confirme **uma vez** e todos carregam.

O que cada um faz (só pra você saber — não precisa mexer):

| Plugin | Pra quê |
|--------|---------|
| **Templater** | Cria notas com estrutura pronta a partir dos templates |
| **Dataview** | Faz os dashboards funcionarem (queries dinâmicas) |
| **Tasks** | Queries de tarefas (prazo, prioridade) |
| **Kanban** | Renderiza o `board.md` de cada projeto como quadro arrastável |
| **Periodic Notes** | Gera daily notes automaticamente |
| **Calendar** | Widget de calendário pra navegar dailies |
| **Omnisearch** | Busca melhor que a nativa |
| **Obsidian Git** | Versiona o vault (opcional) |

## 3.4 — Configuração: já vem pronta

**Templater** e **Periodic Notes** já vêm **apontados pras pastas certas** (`_templates` e `daily/` com o template `_templates/tp-daily`) — não precisa configurar nada. Se algum dia quiser conferir: `Settings → Templater → Template folder location` deve estar em `_templates` (sem barra inicial).

## 3.5 — Dois jeitos de usar o vault

Os dois usam os mesmos `_templates/` e `_prompts/`:

1. **No Obsidian (manual):** você cria notas pelos templates e, quando quer ajuda de IA, **copia** um prompt de `_prompts/` num chat (Claude.ai, ChatGPT) e cola o resultado de volta.
2. **Com uma CLI agêntica (Claude Code / OpenCode):** abra a pasta do vault no terminal e **fale em linguagem natural** — *"estrutura o briefing dessa reunião"*. O agente lê o `AGENTS.md` (o "cérebro" do vault), descobre **sozinho** qual prompt e template usar, e cria/atualiza os arquivos pra você.

> O `AGENTS.md` na raiz do vault é o que faz o modo 2 funcionar (`CLAUDE.md` é um atalho pra ele). O passo a passo de uso está no `README.md` do vault.

## 3.6 — (Bônus) Copilot for Obsidian

> ⚠️ **Custo:** API tem custo (alguns dólares/mês para uso casual). Não é obrigatório para usar o vault.

1. `Settings → Community plugins → Browse` → busque **Copilot**.
2. Instale o plugin **"Copilot for Obsidian"** (autor: logancyang).
3. Habilite.
4. `Settings → Copilot` → cole sua API key da Anthropic ou OpenAI.
5. Escolha modelo padrão (sugestão: `claude-sonnet-4-6` para qualidade ou `gpt-5-mini` para economia).
6. Use: `Cmd/Ctrl+P → Copilot: Open Copilot Chat`.

---

# Parte 4 — Conectando tudo

## 4.1 — OpenCode apontando para NIM (já feito na seção 2.3)
Recapitulando: `~/.config/opencode/opencode.json` define o provider NVIDIA. Custo: free até esgotar créditos.

## 4.2 — Cursor apontando para Anthropic com chave própria
1. Cursor → **Settings → Cursor Settings → Models**.
2. **Add custom API key** → cole `sk-ant-...`.
3. Selecione um modelo Claude no header do chat.

## 4.3 — Quando usar o quê (matriz)

| Tarefa | Use |
|--------|-----|
| Conversar, explorar ideia, gerar briefing | **Chat web** (claude.ai, chatgpt.com, gemini.google.com) |
| Codar com IA olhando junto | **Cursor** |
| Refactor longo, automação no terminal | **Claude Code** ou **OpenCode** |
| Resumir/refatorar nota dentro do vault | **Copilot for Obsidian** |
| Testar modelo open-source / economizar | **OpenCode + NIM** |
| Estruturar pensamento, gerir projeto | **Obsidian (sem IA)** + chat web |

---

# Parte 5 — Troubleshooting

### "Comando não encontrado" depois de instalar CLI
Reabra o terminal — o instalador adiciona o PATH na config do shell (`.bashrc`, `.zshrc`), mas terminais já abertos não enxergam.

### Claude Code: "401 Unauthorized" no login
Saia e logue de novo:
```bash
claude logout
claude
```

### OpenAI API: "You exceeded your current quota"
Você ainda não tem tier 1. Após adicionar pagamento espere até 24h ou faça uma chamada simples no playground pra "ativar" a conta.

### Gemini API: "403 Forbidden"
Confira se a key é da `aistudio.google.com` — não confunda com chaves do Google Cloud (essas são diferentes).

### NIM: "Insufficient credits"
Você esgotou os 1.000 créditos do modelo. Mude pra outro modelo (cada um tem cota separada) ou peça mais créditos via formulário no portal.

### Plugin Obsidian não aparece na lista
- Verifique se **Community plugins** está habilitado em Settings.
- Verifique conexão com internet.
- Reinicie o Obsidian.

### Dataview não renderiza
- Certifique que Dataview está habilitado em Community plugins.
- Em `Settings → Dataview`, ative **Enable JavaScript Queries** (alguns dashboards usam).
- Reabra o arquivo.

### Templater diz "Template folder not found"
`Settings → Templater → Template folder location` → certifique-se de que aponta para `_templates` (sem barra inicial, sem `vault-aluno/` no caminho).

### Copilot for Obsidian: "Invalid API key"
- Confira se copiou a key inteira, sem espaços.
- Confira se há crédito na conta API correspondente.
- Tente trocar de provider (Anthropic ↔ OpenAI) pra isolar o problema.

---

# Onde aprender mais

- **Obsidian:** [help.obsidian.md](https://help.obsidian.md), [Obsidian Hub](https://publish.obsidian.md/hub)
- **Dataview:** [blacksmithgu.github.io/obsidian-dataview](https://blacksmithgu.github.io/obsidian-dataview)
- **Claude:** [docs.anthropic.com](https://docs.anthropic.com)
- **OpenCode:** [opencode.ai](https://opencode.ai)
- **NIM:** [build.nvidia.com](https://build.nvidia.com)
- **Prompt engineering (de graça):** [Anthropic Prompting Course](https://github.com/anthropics/prompt-eng-interactive-tutorial)

---

**Material do aluno (vault + guia + exemplos):** github.com/ConsoliDados/franco-montoro-aluno *(URL final no QR code).*

**Contato:** Johnny — ConsoliDados — [consolidados.digital](https://consolidados.digital).
