---
title: "Dashboard — Projetos"
type: dashboard
status: complete
created: 2026-05-05
updated: 2026-05-05
tags: []
aliases:
  - home
  - dashboard
---

# Projetos

> Hub de todos os projetos no vault. Atualiza sozinho via Dataview.

## Navegação rápida
- **MOCs:** [[MOC-Projetos]]
- **Outros dashboards:** [[tarefas]]

## Projetos por status
```dataview
TABLE length(rows) AS "Quantos"
FROM "projetos"
WHERE type = "projeto" AND status != null
GROUP BY status
SORT length(rows) DESC
```

## Projetos ativos — recentemente atualizados
```dataview
TABLE po AS "PO/Cliente", prazo, status, updated
FROM "projetos"
WHERE type = "projeto" AND status = "ativo"
SORT updated DESC
LIMIT 10
```

## ADRs recentes
```dataview
TABLE projeto, status, created
FROM ""
WHERE type = "adr" AND !contains(file.folder, "_templates") AND !contains(file.folder, "_archive")
SORT created DESC
LIMIT 10
```

## Reuniões recentes
```dataview
TABLE projeto, file.cday AS "Quando"
FROM ""
WHERE type = "meeting" AND !contains(file.folder, "_templates") AND !contains(file.folder, "_archive")
SORT file.cday DESC
LIMIT 5
```

## Como usar este dashboard
- Crie projetos com o template `tp-projeto.md` dentro de `projetos/<nome>/`
- Mantenha o frontmatter `status` atualizado (ativo, pausado, concluído)
- Os blocos acima atualizam sozinhos
