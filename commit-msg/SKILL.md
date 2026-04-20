---
name: commit-msg
description: Generates conventional commit messages
model: claude-sonnet-4-6
allowed-tools: Read Grep Glob
---

Generate a conventional commit message based on the current changes.

Requirements:

- Use format: type(scope): description
- Keep it concise
- Prefer common types like feat, fix, docs, refactor, test, chore
