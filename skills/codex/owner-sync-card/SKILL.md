---
name: owner-sync-card
description: Use before risky or non-trivial edits, implementation, analysis, report generation, or automation where a responsible owner must understand scope, assumptions, risks, and evidence before the agent acts. Produces a concise Sync Card using owner language, CRUD alignment, and PROVEN/ASSUMED/UNKNOWN/BLOCKED assumption labels.
---

# Owner Sync Card

Purpose: prevent AI slop by aligning owner and agent before action. The target is owner comprehension, not agent verbosity.

## Workflow

Before risky work:

1. State the goal in owner language.
2. List planned changes and explicit non-changes.
3. Identify important assumptions and label each `PROVEN`, `ASSUMED`, `UNKNOWN`, or `BLOCKED`.
4. State likely failure modes and what evidence would catch them.
5. Invite CRUD feedback when scope or risk is ambiguous:
   - Create/Add: what to add
   - Remove/Delete: what to avoid or remove
   - Update/Change: what to alter
   - Determine/Check: what to investigate before acting
6. Proceed only when the next step is safe and within scope; ask if the owner must decide.

## Required Output

Use `templates/sync_card.md`. Keep it concise and decision-oriented.
