---
name: repo-memoria-ia-coding
description: "Esta memória local também é publicada (manualmente, nesta máquina) no repositório systeme-dev-br/systeme-erp-ia-coding"
metadata:
  node_type: memory
  type: reference
  originSessionId: 0c621bb0-8346-4bf5-b9bb-7930582ed3ce
  modified: 2026-12-10T16:42:02.069Z
---

A memória local (`MEMORY.md` + arquivos de detalhe) tem um espelho público em
**`systeme-dev-br/systeme-erp-ia-coding`** (`README.md` + `memory/MEMORY.md` + `memory/*.md`),
criado em 2026-09-14 a pedido do dono.

Em outra máquina (Linux/WSL) esse espelho era sincronizado automaticamente por um hook
`PostToolUse` (`~/.claude/scripts/sync-memory-to-github.sh`). **Nesta máquina Windows não existe
esse hook** (`C:\Users\User\.claude\settings.json` não tem `PostToolUse` para isso) — cada escrita
de memória feita aqui precisa ser replicada manualmente no repo `ia-coding` via `gh api`
(`contents/memory/<arquivo>.md`, criando/atualizando o blob e o índice `memory/MEMORY.md`).

**How to apply:** depois de gravar uma memória local nova ou editada, replicar o mesmo arquivo (e
a linha correspondente em `memory/MEMORY.md`) no repo `systeme-erp-ia-coding` antes de considerar
o registro completo — não assumir sincronização automática nesta máquina.
