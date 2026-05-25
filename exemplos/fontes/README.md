# Fontes — inputs crus das demos

Material bruto que alimenta as gravações. Na hora de gravar, copie o arquivo do
passo para o `_inbox/` da cópia de trabalho (`claude-exemple/` ou `ocode-exemple/`)
e dê o comando em linguagem natural pro agente.

> **Por que cru:** estes arquivos **não** têm anotações do tipo "a IA deve extrair
> X" — senão o agente lê a resposta pronta e não raciocina. O gabarito (o que cada
> input deve produzir) fica aqui no README, pra você conferir.

## Sequência

| Passo | Input | Comando ao agente | Vídeo |
|------|-------|-------------------|-------|
| 1 | `transcricao-reuniao.md` | *"estrutura esse briefing e cria o projeto"* | V1 / V2 |
| 2 | `email-cliente.md` | *"o cliente respondeu as perguntas, atualiza o briefing"* | (passo agêntico) |
| 3 | (briefing fechado) | *"bora planejar o desenvolvimento"* | — |
| 4 | `ata-baguncada.md` | *"limpa a ata dessa reunião"* (ou Copilot) | V4 |

A saída esperada de tudo isso está em **`../test/projetos/app-eventos/`** (a
referência feita à mão).

## Gabarito — o que cada passo deve produzir

**Passo 1 (transcrição → briefing):** projeto `app-eventos/` com briefing
preenchido (problema, escopo dentro/fora, stakeholders, critérios, riscos) e
**6 perguntas em aberto** marcadas "PERGUNTAR AO CLIENTE":
TI/e-mail institucional · manutenção pós-formatura · volume real · acessibilidade ·
LGPD · quem aprova conteúdo. Escopo FORA já decidido na conversa: push (Ana
desistiu) e app nativo ("nada de baixar app").

**Passo 2 (e-mail → atualização):** resolve **4** das 6 (TI = magic link no e-mail;
manutenção = próxima diretoria; volume = 500 no 1º mês; aprovação = Ana + 2 da
diretoria). Ficam **em aberto**: LGPD e acessibilidade.

**Passo 3 (planejar):** roadmap (Agora/Próximo/Depois), cards no board, e ADRs das
decisões — ex.: ADR de stack (Next.js + Supabase) e ADR do login via magic link.

**Passo 4 (ata):** transforma as notas cruas de 18/05 em ata limpa (resumo,
decisões, action items, pendências — inclusive LGPD e o e-mail caindo no spam).

> A transcrição canônica (com notas didáticas pra narração e o slide 2) continua em
> `roteiro/transcricao-briefing-bagunçada.md`. Aqui em `fontes/` fica só a versão
> crua, pronta pro `_inbox/`.
