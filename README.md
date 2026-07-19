# ecosystem-pulse

Auditoria sistêmica do ecossistema Claude Code com tracking de progresso entre execuções.

3 checkpoints, 1 ciclo de feedback:

- **Token Efficiency** — tamanho real vs descrição vs preâmbulo de cada skill
- **Vault Coverage** — skills no disco sem entrada no vault
- **Overlap Detector** — skills competindo pela mesma função

Cada execução gera um relatório persistido com delta em relação à linha de base anterior.

## Instalação

```bash
npx skills add wbsj100/ecosystem-pulse
```

## Comandos

| Comando | Para que |
|---|---|
| `/ecosystem-pulse baseline` | Primeira auditoria (estabelece linha de base) |
| `/ecosystem-pulse` | Auditoria completa com delta |
| `/ecosystem-pulse efficiency` | Só token efficiency |
| `/ecosystem-pulse consistency` | Só vault coverage |
| `/ecosystem-pulse overlap` | Só overlap detector |
| `/ecosystem-pulse status` | Progresso desde última auditoria |

## Como funciona

```
Fase 0: Carregar estado anterior (linha de base)
Fase 1: Overlap Detector — skills sobrepostas
Fase 2: Vault Coverage + Alignment Check
Fase 3: Token Efficiency — tamanho, descrição, preâmbulo
Fase 4: Delta vs linha de base anterior
Fase 5: Recomendações com ação
Fase 6: Persistir relatório
```

## Pré-requisitos

- Claude Code com setup em `~/.claude/skills/`
- Diretório `~/.claude/projects/*/memory/` para persistência
- (Opcional) `gabarito-adapt` para fundamentação ADAPTA

## Licença

MIT
