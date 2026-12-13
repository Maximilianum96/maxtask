# CLAUDE.md

## Context management (rule for every chat)

Long chats lose quality as the context fills. Claude Code auto-compacts (it summarizes the
chat and continues from the summary). The owner wants this to happen early, at about 70%.

- If the context is past ~70% and a natural break point is reached (a task finished, a commit
  pushed), suggest running `/compact` instead of carrying on.
- Before compacting, make sure everything worth keeping is written down. That means committed
  and pushed work, plus the items under "Current state" below.
- When writing a compact summary, keep these: the goal of the current task, decisions made and
  why, files changed, the exact next steps, and any open bugs or unanswered questions. Drop
  exploration dead ends and tool output.
- After a compaction (or in a fresh chat), re-read this file before continuing.

## Current state

Keep this short and up to date. Update it when a task finishes or a decision is made, so the
next chat (or a chat after compaction) can pick up without the old conversation.

- Decisions: removed the unconfigured Azure deploy workflow (2026-12-13); add a new one once there is an app to deploy.
- Open to-dos: _none recorded yet_
