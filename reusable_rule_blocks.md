# Reusable Owner Sync Blocks

## Global Codex AGENTS.md Block

```md
# Owner Sync Defaults

For non-trivial or risky work, use owner-sync style before acting and owner-handoff style after acting.
Before risky edits or analysis, automatically use `owner-sync-card` when available.
After non-trivial work, automatically use `owner-handoff-report` when available.
When summarizing complex work for a responsible owner, automatically use `slide-brief` when available.
Default language is Traditional Chinese.
```

## Global Claude CLAUDE.md Block

```md
# Owner Sync Defaults（負責人同步）

除既有 audit-native 流程外，任何非瑣碎或高風險任務都要把「負責人理解」當成交付的一部分。
修改或分析前，若 scope / risk / assumption 需要負責人掌握，自動使用 `owner-sync-card`。
完成非瑣碎工作後，自動使用 `owner-handoff-report`。
要給負責人、主管、reviewer 快速理解時，自動使用 `slide-brief`。
Default language is Traditional Chinese.
```

## Project Trigger Block

```md
# Owner Sync Protocol for AI Agents

當任務會影響專案語意、重要交付、build/test、runbook、部署、報告或任何 PASS/FAIL 聲稱時，agent 必須先同步再修改。
修改前使用 project owner-sync skill。
修改後使用 project owner-handoff skill。
整理給負責人時使用 slide brief。
```

