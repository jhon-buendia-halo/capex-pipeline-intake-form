---
name: Store memory in project path
description: User wants memory files stored in the project directory, not the default Claude memory path
type: feedback
---

Store memory files inside the project directory (e.g., under `resources/` or a dedicated `memory/` folder in the repo) rather than the default `.claude/projects/` path.

**Why:** User prefers memory to live within the project so it's visible and version-controllable alongside project files.

**How to apply:** When saving new memories, write them to the project root path instead of the `.claude/projects/` memory directory.