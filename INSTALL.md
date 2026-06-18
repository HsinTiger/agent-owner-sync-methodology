# Install Guide

## Codex CLI

### Global skills

Copy generic skills to:

```powershell
Copy-Item -Recurse docs/agent_sync_methodology/skills/codex/* $env:USERPROFILE\.codex\skills\
```

Then add the Owner Sync Defaults block to:

```text
%USERPROFILE%\.codex\AGENTS.md
```

### Project skills

For a specific repository, copy or adapt skills into:

```text
<repo>/.codex/skills/
```

Add project-specific trigger rules to `<repo>/AGENTS.md`.

## Claude Code

### Global skills

Copy generic skills to:

```powershell
Copy-Item -Recurse docs/agent_sync_methodology/skills/claude/* $env:USERPROFILE\.claude\skills\
```

Then add the Owner Sync Defaults block to:

```text
%USERPROFILE%\.claude\CLAUDE.md
```

### Project skills

For a specific repository, copy or adapt skills into:

```text
<repo>/.claude/skills/
```

Add project-specific trigger rules to `<repo>/CLAUDE.md`.

## Recommended project files

```text
docs/agent_sync_methodology/
docs/sync_cards/
docs/handoffs/
docs/slide_briefs/
```

## Minimal trigger text for AGENTS.md / CLAUDE.md

```md
When work is non-trivial or risky, produce an Owner Sync Card before acting.
After work, produce an Owner Handoff using Claim / Evidence / Risk.
When summarizing for responsible owners, use slide-style Markdown or standalone HTML.
Never call assumptions proven without evidence.
```
