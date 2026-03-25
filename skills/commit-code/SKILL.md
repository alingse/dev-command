---
description: Commit all changes and push to remote with AI-generated message
argument-hint: [message]
---

# Commit Code

Commits all current changes and pushes to remote repository.

## Execution Steps

1. Check current git status with `git status`
2. Review changes with `git diff`
3. Stage all changes with `git add .`
4. Create commit with AI-generated message based on changes
5. Push to remote:
   - Use `git push` for existing branches
   - Use `git push --set-upstream origin $(git branch --show-current)` for new branches
6. If output contains MR/PR link, open it in browser

## Usage

```
/commit-code
/commit-code "optional custom message"
```
