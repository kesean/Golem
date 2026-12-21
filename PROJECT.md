# Golem: project rules

Read the org tier first: `~/.claude/how-i-work.md` (source: the `kesean/context` repo, `org/`). Where this file names a point, it wins here.

## What this is
A chatbot integration project, built as hands-on practice: Flask API with the Anthropic SDK, React frontend, Clerk auth, Convex data, Qdrant retrieval, deployed on Vercel. Stack and local setup: `README.md`.

## Agent team
Not opted in. Do not add `.claude/agent-team.json` or install the apps here until Kesean opts it in.

## Specs and plans
Spec first. Write the spec and have it reviewed for code and security before planning or building (`spec.md`, `tasks.md`).

## Branches and merges
- One branch per change, one PR per branch, watch CI, then merge with a merge commit and `--delete-branch` once CI is green.
- Merge without asking, unless the change needs new API keys, adds an external integration, or is a breaking change. Those wait for Kesean.
- Worktrees go inside this folder (`.claude/worktrees/`), never beside it.
- Remote is SSH (`git@github.com:`). If SSH is unavailable, use `git -c url.https://github.com/.insteadOf=git@github.com: <command>` for that one command. Do not change the repo's remote.
- One command per shell call. No `&&` or `;`.

## Checks and constraints
- Security pass before merge, with the org checklist (`~/.claude/org/security-checklist.md`). Flag every finding.
- Never read or print `.env*`. Keys were rotated after the 2026-12 Qdrant breach, and key C, the re-embed and 2FA are still open. Do not rotate or re-embed without Kesean.
- Public surfaces must not mention Qdrant, RAG or vector search (this comes from Portfolio's copy rules).
- Deploy: `make deploy-dev`, `make deploy-pre`, `make deploy-prod` (Vercel). `make deploy-prod` changes production: wait for Kesean's go-ahead.
- Evals: `make eval`.

## Instruction files (Kesean merges)
`CLAUDE.md`, `PROJECT.md`, `AGENTS.md`, `.claude/**`, `.github/**`.
