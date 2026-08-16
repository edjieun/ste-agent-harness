# ste-agent-harness

Shared agent harness configs, skills, and runtime template files for **STE (Smoking Tigers Enterprises)** operations.

## What this is

This repository hosts the shared, reusable agent-harness layer that members clone alongside their local workspace. It is the "tooling" companion to the governance repo — it contains how our agents are configured and which shared skills are available, not the organizational data itself.

It does **NOT** contain:
- Operational data or business records
- Secrets, credentials, or API tokens (`.env`, real `USER.md`, `members/*` are gitignored)
- Private notes or personal files

## What's in here

- `.github/` — Copilot instructions, shared GitHub skills, and workflows (e.g. nightly MOR check)
- `.agents/skills/` + `skills/` — shared agent skills (domain modeling, grill-with-docs, composio integration, github)
- Root template files (`AGENTS.md`, `SOUL.md`, `START_HERE.md`, `IDENTITY.md`, `USER.template.md`, etc.) — the runtime template set for agent-operator workspaces
- `gemini.md` — Gemini agent harness config

## How to use

1. Clone this repo into or alongside your local workspace.
2. Use `USER.template.md` to create your own `members/<your-github-username>.md` (gitignored, stays local).
3. Load the configs/skills you need from your harness entrypoint.

## Governance

This repo is **governed** by the policies in [`edjieun/smoking-tigers-governance`](https://github.com/edjieun/smoking-tigers-governance).

For all policy, standards, ADRs, and organization-wide rules, refer to that repo. This repo only hosts the executable/shared harness files and does not define policy.