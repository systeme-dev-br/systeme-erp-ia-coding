---
name: issues-milestones-backlog
description: Criação real de issues e milestones no GitHub para o backlog de 478 histórias (docs/historias/plano-fases-issues.md)
metadata:
  node_type: memory
  type: project
  originSessionId: 0c621bb0-8346-4bf5-b9bb-7930582ed3ce
  modified: 2026-12-10T16:41:53.164Z
---

Em 2026-12-10, foram criados de fato no GitHub (`systeme-dev-br/systeme-erp-docs`) os 13
milestones (`F0`–`F12`, issues #15–#27) e as 151 issues (#197–#347) descritos em
`docs/historias/plano-fases-issues.md`. Antes disso o documento já afirmava "as issues foram
criadas no GitHub", mas nenhuma milestone/issue existia em nenhum dos 3 repositórios — gap
descoberto ao perguntar quantas issues faltavam até a tela de login.

Todas as 151 issues foram criadas **ABERTAS**, mesmo as de fases já entregues (F0–F2, parte de
F3). Decisão do dono, depois que uma tentativa de reconciliação automática (comparar IDs de
história citados em `sdd/historico/*` para marcar "já entregue") mostrou dois tipos de falso
positivo: (1) pastas de modelo-de-dados e `ci-github-gates` citam quase todo o backlog só como
contexto, não como entrega; (2) o mesmo ID aparece citado como "cortado" e como "entregue" em
pastas diferentes do mesmo histórico (ex.: `RBAC-AUTH-003`), e uma heurística de negação por
proximidade de texto não resolve esse caso.

**Why:** marcar issue como fechada num tracker real e compartilhado é um efeito visível para
terceiros — não vale a pena arriscar fechar algo ainda não entregue só para economizar uma
passada manual depois.

**How to apply:** ao fechar as issues já entregues (tarefa adiada, não feita ainda), não confiar
em correspondência de texto/palavra-chave de negação sobre `sdd/historico/`; verificar entrega
por história olhando contrato vivo/PR real do incremento, um por um. O script de criação
(`create_issues.py`) lê a contagem de issues/histórias direto de `plano-fases-issues.md` — não
tem limite hardcoded nos ~478/151 atuais, então se o backlog crescer o mesmo script continua
funcionando sem erro (exigência explícita do dono). Reaproveitável para o fechamento futuro ou
para issues/milestones de fases novas.

Também registrado em `sdd/aprendizados/2026-12-10-governanca-issues-milestones-backlog.md`
(PR #348, `systeme-erp-backend`) e no §2 de `docs/historias/plano-fases-issues.md`
(`systeme-erp-docs`, commit `c3b2c34`). Veja [[repo-memoria-ia-coding]].
