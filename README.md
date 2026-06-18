# Agent Owner Sync Methodology

這份資料夾是可搬移的 AI agent 協作方法論套件。目標是讓負責人和 AI agent 在修改前後都能同步認知，降低 AI slop、錯誤 PASS、不可審計交付與過度自動化造成的風險。

## 核心原則

1. **Owner understanding over agent verbosity**：目標是負責人聽明白，不是 AI 講很多。
2. **Sync before act**：高風險修改前先產 Sync Card。
3. **Claim / Evidence / Risk after act**：完成後用證據交付，不自我蓋章。
4. **Assumptions are first-class**：假設必須標成 `PROVEN` / `ASSUMED` / `UNKNOWN` / `BLOCKED`。
5. **CRUD alignment**：負責人回饋用「增 / 刪 / 改 / 查」，降低語意漂移。
6. **Slides for cognition**：複雜狀態用 slide-style MD/HTML 呈現，一頁一個重點。

## 何時使用

- 修改會影響功能、驗證語意、build/test、部署、報告結論或操作流程。
- 產生或審查 AI agent handoff。
- 需要給負責人、主管、reviewer 快速掌握狀態。
- 任務含有高風險假設、外部環境、外部環境限定驗證或不可本機驗證項目。

## 三層落地

### 1. Project Soul

放在 `AGENTS.md` / `CLAUDE.md`：
- 硬規則與價值觀。
- 什麼時候要同步。
- 不准把未驗證假設寫成已證明。

### 2. Skills

放在 Codex / Claude 的 skills 目錄：
- `owner-sync-card`：事前同步。
- `owner-handoff-report`：事後交付。
- `slide-brief`：視覺化簡報式同步。

### 3. Templates / Gates

放在 repo 的 `docs/templates/` 或此資料夾的 `templates/`：
- `sync_card.md`
- `handoff.md`
- `slide_brief.md`
- `slide_brief.html`

未來可加 `scripts/check_sync_docs.py`，強制高風險改動必須有 sync/handoff 文件。

## 建議流程

```text
User request
  ↓
Agent detects risk / non-trivial task
  ↓
Sync Card
  ↓
Owner CRUD feedback or agent proceeds if safe
  ↓
Implementation / analysis
  ↓
Validation / evidence collection
  ↓
Owner Handoff
  ↓
Optional Slide Brief for broader audience
```

## CRUD 定義

- **增**：要補什麼 scope、證據、檢查、限制。
- **刪**：不要做什麼、移除什麼多餘內容。
- **改**：把 agent 的理解改成什麼。
- **查**：先查什麼，查到前不能當成事實。

## 狀態標籤

| Label | Meaning |
|---|---|
| `PROVEN` | 有直接證據，例如 file:line、command output、正式 run log。 |
| `ASSUMED` | 合理但未證明，不能當作 pass 結論。 |
| `UNKNOWN` | 目前沒有足夠資訊。 |
| `BLOCKED` | 需要負責人、外部環境或權限才能繼續。 |

## High-risk domain reminders

- A local generation/build PASS is not necessarily a real-world verification PASS.
- `errors=0` only means the checks that ran did not fail; it does not prove the right thing was checked.
- Expansion policy, timing/latency assumptions, shared data policy, and external environment requirements must be explicit.
- Compile/build readiness and semantic correctness should be reported separately.

