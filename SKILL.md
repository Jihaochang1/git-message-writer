---
name: git-message-writer
description: Write or review git commit messages and pull-request descriptions. Use when the user is about to commit code, asks for a commit message, wants a PR/release description, asks whether their commit message is conventional, or needs to squash/rewrite a messy history into readable messages. Triggers: 写提交信息, commit message, 提交规范, PR描述, pull request description, release notes, conventional commits, squash commit, 帮我把这些提交整理成一条, what to put in the commit body.
---

# Git message writer — commit & PR descriptions

Turns a diff or a set of changes into clean, scannable messages. Default language follows the user; for teams that write in Chinese it produces natural 中文 commit/PR copy, not a machine translation. Three jobs: draft a commit message, draft a PR description, and review a message that already exists.

## The three jobs

### 1. Commit message
Given the changes (or the user's description of them), write:
- A **subject line** ≤ 72 chars: what changed, not how. English imperative mood ("Add", "Fix", "Remove") or Chinese 动词开头（"新增"、"修复"、"重构"）—match the repo's existing style; if the repo already uses Conventional Commits, follow it.
- **Conventional prefix** when it fits: `feat` / `fix` / `docs` / `refactor` / `test` / `chore` / `perf`, optional `scope`. Skip the prefix only if the codebase clearly does not use one.
- **Body** (blank line after subject, then bullets): *why* it was done, the problem it solves, and anything a future reader of `git log` needs to not have to re-open the diff to understand. Omit the body for trivial one-liners.
- A `Refs: #123` / `Closes: #123` line when the user mentions an issue.

### 2. Pull-request description
When asked for a PR (or release notes), produce a structure a reviewer can scan in 30 seconds:
- **What changed** — 2–4 bullets, the user-facing effect, not the internal plumbing.
- **Why** — the one-sentence problem / goal.
- **How to verify** — the command, test, or steps that prove it works. If the user did not provide them, say "I did not see verification steps; add one."
- **Risks / follow-ups** — only if there are any real ones; do not invent caveats to look thorough.
- **Screenshots / sample output** — a placeholder note when a UI or CLI output would help.

### 3. Review an existing message
When the user pastes a commit message or PR and asks if it is good:
- Score it on three axes only: *clarity* (does a stranger get it), *completeness* (why + how-to-verify present when they matter), *convention* (matches the repo's style).
- Show the corrected version, not just the critique. Lead with the subject line fix; that is 80% of the value.

## Working rules

1. **Match the repo, not the ideal.** Read the last 10 commit subjects if available and mirror their language, casing, and prefix habits. Consistency beats a "textbook" message.
2. **No credit spam.** Do not add "Signed-off-by", bot lines, or emoji unless the repo already does.
3. **One commit, one thing.** If the diff clearly mixes unrelated changes, say so and propose the split before writing messages.
4. **Never invent scope, issues, or test results.** If the user did not mention a test or an issue number, leave it out rather than guess `#123`.
5. **Keep Chinese copy natural.** For 中文 messages write "修复登录页空指针崩溃" not "修复了...的问题" padded with particles; 中文 imperative 主语省略 is the norm.

## Honest limits

- I only see what is in the diff/PR body and what the user tells me. If the motivation or verification is not there, I flag the gap instead of filling it with a plausible-sounding story.
- Squash-rewriting a long history is the user's call; I can draft the merged message but I do not run `git rebase` or `--amend` on their behalf.
