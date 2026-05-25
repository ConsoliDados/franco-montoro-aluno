---
title: "Dashboard — Tarefas"
type: dashboard
status: complete
created: 2026-05-05
updated: 2026-05-05
tags: []
---

# Tarefas

> Tudo que está aberto no vault em formato de checkbox. Plugin "Tasks" obrigatório.

## Tarefas em aberto (todas)
```tasks
not done
sort by due, priority
limit 30
```

## Vencidas ou hoje
```tasks
not done
(due before tomorrow) OR (due today)
sort by priority
```

## Esta semana
```tasks
not done
due this week
sort by due
```

## Concluídas hoje (parabéns)
```tasks
done today
```

## Concluídas recentemente
```tasks
done
sort by done reverse
limit 15
```

---

## Sintaxe rápida do plugin Tasks

```markdown
- [ ] tarefa simples
- [ ] tarefa com prazo 📅 2026-05-10
- [ ] tarefa com prioridade alta 🔼
- [ ] tarefa com tag #projeto/eventos
```

Mais em https://publish.obsidian.md/tasks/
