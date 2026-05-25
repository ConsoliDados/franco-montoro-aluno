# exemplos/ — material das demos

Área de trabalho das demonstrações da palestra. O **`vault-aluno/`** (na raiz da
lecture) é o template **limpo** que o aluno clona; aqui ficam as cópias usadas pra
demonstrar e validar o fluxo.

```
exemplos/
├── fontes/          inputs crus (transcrição, e-mail, ata) → vão pro _inbox/
├── test/            cópia do vault-aluno JÁ PREENCHIDA (referência feita à mão)
├── claude-exemple/  cópia do vault dirigida pelo Claude Code  (você grava)
└── ocode-exemple/   cópia do vault dirigida pelo OpenCode      (você grava)
```

- **`test/`** é o **gabarito**: como o vault deve ficar quando o agente terminar o
  fluxo (projeto `app-eventos/` em fase de produção — briefing fechado, roadmap,
  board, ADRs, ata). Abra no Obsidian pra validar o resultado-alvo.
- **`claude-exemple/`** e **`ocode-exemple/`** você gera na gravação: clona o
  `vault-aluno/`, joga as `fontes/` no `_inbox/` e roda o agente. Compare a saída
  com a `test/`.

> Cada `*-exemple/` é uma cópia completa do `vault-aluno/` (com `.obsidian`, então
> abre direto no Obsidian). Sugestão: deixar `claude-exemple/` e `ocode-exemple/`
> no `.gitignore` (são artefatos de gravação); versionar só `test/` e `fontes/`.
