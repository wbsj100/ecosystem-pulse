---
name: ecosystem-pulse
description: "Audita o ecossistema Claude Code — token efficiency, vault coverage, overlap — com tracking de progresso entre execuções e linha de base persistente."
version: 2.1.0
author: wbsj100
trigger: |
  Use `/ecosystem-pulse baseline` para primeira auditoria (estabelece linha de base)
  Use `/ecosystem-pulse` para auditoria completa com delta
  Use `/ecosystem-pulse efficiency` para medir token efficiency
  Use `/ecosystem-pulse consistency` para verificar vault coverage
  Use `/ecosystem-pulse overlap` para detectar overlap entre skills
  Use `/ecosystem-pulse status` para ver progresso desde a última auditoria
---

# Skill: ecosystem-pulse

## Propósito

Auditoria sistêmica **leve** do ecossistema Claude Code: mede token efficiency, vault coverage, e overlap entre skills — com **ciclo de feedback por delta** entre execuções. Cada relatório é persistido em `memory/ecosystem-pulse-registro.md` para tracking longitudinal.

Opera sob as diretrizes do [[gabarito-adapt]] (ADAPTA). Esta skill não reimplementa — referencia.

---

## Comandos

| Comando | Ação | Fases |
|---|---|---|
| `/ecosystem-pulse baseline` | Primeira auditoria | 0 (skip) → 1 → 2 → 3 → 5 → 6 |
| `/ecosystem-pulse` ou `full` | Auditoria completa com delta | 0 → 1 → 2 → 3 → 4 → 5 → 6 |
| `/ecosystem-pulse efficiency` | Só token efficiency | 0 → 3 → 4 (se houver baseline) |
| `/ecosystem-pulse consistency` | Só vault coverage | 0 → 2 → 4 (se houver baseline) |
| `/ecosystem-pulse overlap` | Só overlap detector | 0 → 1 → relatório |
| `/ecosystem-pulse status` | Status do tracking | 0 → exibir resumo |

---

## Arquitetura

```
ecosystem-pulse
├── Fase 0: Estado anterior (inline)
├── Fase 1: Overlap Detector [comando separado]
├── Fase 2: Vault Coverage + Alignment Check
├── Fase 3: Token Efficiency (com pct_preamble)
├── Fase 4: Delta vs linha de base
├── Fase 5: Recomendações + Ação
└── Fase 6: Persistir em memory/ecosystem-pulse-registro.md
```

---

## Fase 0 — Estado Anterior

```bash
REGISTRO=~/.claude/projects/-home/memory/ecosystem-pulse-registro.md
if [ -f "$REGISTRO" ]; then
  cat "$REGISTRO"
  # Extrair execution_count, ultima_data, metricas anteriores
else
  echo "execution #1 — nenhuma linha de base"
fi
```

---

## Fase 1 — Overlap Detector

> **Comando dedicado:** `/ecosystem-pulse overlap`
> Não executa em auditorias completas. Ativar após adicionar/remover skills.

Listar descrições de todas as skills instaladas para inspeção visual:

```bash
for f in ~/.claude/skills/*/SKILL.md; do
  skill=$(basename $(dirname "$f"))
  desc=$(grep "^description:" "$f" | cut -d'"' -f2)
  echo "$skill → $desc"
done | sort
```

**Critérios de overlap (inspeção manual):**
- Descrições que cobrem a mesma função com palavras diferentes
- Triggers que disparam a skill errada
- Reimplementação vs delegação: skill que refaz o que outra já faz

**Saída:** Lista de pares suspeitos com recomendação de ação.

---

## Fase 2 — Context Consistency

### 2a. Vault Coverage (automático)

```bash
# Skills no disco
disco=$(ls -d ~/.claude/skills/*/ 2>/dev/null | wc -l)
disco_list=$(ls -d ~/.claude/skills/*/ | xargs -I{} basename {})

# Skills no vault
vault_skills=$(grep -r "skills/" ~/.claude/projects/-home/memory/ 2>/dev/null | grep -oP 'skills/\K[^/]+' | sort -u | wc -l)

echo "skills no disco: $disco"
echo "skills no vault: $vault_skills"
echo "coverage: $((vault_skills * 100 / disco))%"
```

**Métrica:** `vault_coverage` — skills documentadas no vault / skills no disco.

### 2b. Alignment Check (manual — checklist)

- `settings.json` reflete os MCP servers ativos?
- CLAUDE.md menciona skills que não estão no disco?
- Hook scripts correspondem aos hooks configurados em settings.json?
- `memory/*.md` com datas < 30 dias?

**Saída:** `inconsistency_count` (itens automáticos) + observações (itens manuais).

---

## Fase 3 — Token Efficiency

Para cada skill em `~/.claude/skills/*/SKILL.md`:

```bash
skill=$(basename $(dirname "$f"))
desc=$(grep "^description:" "$f" | cut -d'"' -f2)
desc_len=$(grep "^description:" "$f" | wc -c)
total=$(wc -c < "$f")
preamble=$(awk 'BEGIN{c=0} /^## /{exit} {c+=length($0)+1} END{print c}' "$f")
pct_preamble=$(( preamble * 100 / total ))
echo "$skill | desc=$desc_len | total=$total | preamble=$pct_preamble%"
```

**Métricas:**

| Métrica | Cálculo | Meta |
|---|---|---|
| `avg_desc_length` | Média de caracteres das descrições | < 200 |
| `pct_verbose` | Skills com descrição > 300 chars | < 15% |
| `pct_preamble` | Skills com preâmbulo > 20% do arquivo | < 20% |
| `total_skill_bytes` | Soma de bytes de todos os SKILL.md | — |

**Sinal de alerta:** Descrição > 300 chars OU preâmbulo > 30%.

---

## Fase 4 — Delta vs Linha de Base

Se existe auditoria anterior, calcular:

```yaml
deltas:
  vault_coverage: +12pp    # 🟢 melhorou
  avg_desc_length: -15     # 🟢 melhorou (mais curto)
  pct_verbose: -5pp        # 🟡 estável
  overlap_count: -1        # 🟢 melhorou
  total_skill_bytes: -12KB # 🟢 melhorou
```

Status: **🟢** melhorou · **🟡** estável (Δ < 5%) · **🔴** piorou

---

## Fase 5 — Recomendações + Ação

Cada recomendação inclui:

| Campo | Exemplo |
|---|---|
| Achado | `graphify` preâmbulo 42% |
| Impacto estimado | ~300 chars de economia |
| Métrica-alvo | Reduzir preâmbulo < 20% |
| Comando de correção | `grep -v "The Mindset" SKILL.md` (exemplo) |
| Status | aberta | aceita | rejeitada | concluída |

**Após apresentar o relatório, perguntar:**
> "Quer que eu corrija X? Recap: [comando exato]. Confirmar?"

Só aplicar com aprovação explícita. Mudança cirúrgica — não refatorar adjacente.

---

## Fase 6 — Persistir Estado

```bash
cat > ~/.claude/projects/-home/memory/ecosystem-pulse-registro.md << 'EOF'
---
ultima_auditoria: $(date +%Y-%m-%d)
execution_count: <N>
proxima_auditoria_sugerida: <date +30d>
---

# ecosystem-pulse Registro

## Linha de Base Atual
| Métrica | Valor |
|---|---|
| vault_coverage | <N>% |
| avg_desc_length | <N> |
| pct_verbose | <N>% |
| pct_preamble | <N>% |
| total_skill_bytes | <N>KB |

## Recomendações
| # | Achado | Impacto | Meta | Prazo | Status |
|---|---|---|---|---|---|

## Recomendações Anteriores
| # | Achado | Status | Delta observado |
|---|---|---|---|
EOF
```

---

## Guardrails

1. **Read-only até a ação:** diagnosticar sem modificar. Só agir com aprovação.
2. **Delegar, não reimplementar:** segurança → `mcp-security-audit`. Healthcheck → `mcp-auditor`. Debug → `structured-debugging`.
3. **Registro em memory/ é obrigatório:** sem ele, a skill perde tracking de progresso.
4. **Se não houver auditoria anterior, ignorar Fase 4 e registrar como execução #1.**
5. **Auto-pausa:** se 2 execuções consecutivas retornarem 0 delta em todas as métricas, sugerir pausar até próxima alteração no ecossistema.
