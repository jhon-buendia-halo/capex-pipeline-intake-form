---
name: Store memory in project path
description: User wants memory files stored in the project's memory/ directory, not the default Claude memory path
type: feedback
---

Store memory files inside `memory/` at the project root rather than the default `.claude/projects/` path.

**Why:** User prefers memory to live within the project so it's visible and accessible alongside project files.

**How to apply:** When saving new memories, write them to `/memory/` in the project root.