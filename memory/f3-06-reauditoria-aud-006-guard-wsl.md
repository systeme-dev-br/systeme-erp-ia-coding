---
name: f3-06-reauditoria-aud-006-guard-wsl
description: f3-06-kardex-carga-saldos — reauditoria AUD-006 e necessidade de rodar o sdd-guard.sh via WSL nesta máquina Windows
metadata:
  node_type: memory
  type: project
  originSessionId: 0c621bb0-8346-4bf5-b9bb-7930582ed3ce
  modified: 2026-12-10T16:52:51.541Z
---

O incremento `f3-06-kardex-carga-saldos` tinha sido auditado (passo 05) só com revisão manual,
sem rodar `sdd-guard.sh` de verdade nesta máquina Windows — `python3` não existe no Git Bash do
Windows, e o guard se re-executa com `env -i PATH=/usr/bin:/bin` por design (trust-root), então
não dá pra contornar com um shim de PATH. Rodando via
`wsl.exe -- bash -lc "cd /mnt/d/... && bash sdd/governanca/sdd-guard.sh ..."`, o guard real achou
2 bugs reais de schema que a revisão manual tinha deixado passar: `complexity: large` em
`task_02.md`/`task_03.md` (enum válido é só `low|medium|high`) e `dependencies: ["task_01"]` com
aspas (parser estrito exige array sem aspas, `[task_01]`).

**Why:** confiar em "auditoria aprovada manualmente" sem rodar o gate automático de verdade deixa
passar erro de schema que parece válido à vista mas falha o parser estrito.

**How to apply:**
- Em máquina Windows, sempre rodar o `sdd-guard.sh` via WSL antes de confiar numa auditoria
  "aprovada" — nunca tentar contornar a falta de `python3` no Git Bash com PATH.
- `/usr/local/bin/sdd-authority-check` é por **ambiente de execução**, não por repositório — WSL
  é um ambiente novo e precisou de `sudo install -m 0755 sdd/governanca/authority-check.sh
  /usr/local/bin/sdd-authority-check` mesmo já estando instalado numa máquina Linux anterior
  (ver [[sdd-guard-authority-gap]] no repo espelho).
- O guard exige cada `SCN-*`/`TST-*` enumerado individualmente em relatórios de auditoria —
  notação de intervalo (`TST-001..016`) falha a cobertura.
- Editar `task_*.md` (artefato material) depois do Evidence SHA aprovado exige reauditoria
  formal (não é correção silenciosa) — tratado aqui como finding `AUD-006` (P1) na própria
  `auditoria-especificacao.md`.

**Resultado:** PR #347 (`systeme-erp-backend`) mesclada — correção de schema + reauditoria
AUD-006 + `.gitignore` para `*.pem` local de dev. CI `test` falhou 1x em
`TestProduto_BuscaPorCodigoCom10MilItens` (flaky de performance, RNF-002 200ms, mediu
429,85ms), passou limpo no re-run. `f3-06` pronto para o passo 06 (implementação, `task_01`).
Também registrado em `sdd/aprendizados/2026-12-10-f3-06-reauditoria-aud-006-guard-wsl.md`
(PR #348).
