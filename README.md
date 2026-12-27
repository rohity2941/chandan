# AWSLabs AI-DLC Project

This repository is configured for **AI-DLC (AI-Driven Development Life Cycle)** with GitHub Copilot. AI-DLC guides work through scoped, reviewable stages, records decisions and progress, and pauses for approval at workflow gates.

## Get started

1. Open this repository in a trusted VS Code workspace and enable **Chat: Use Hooks**.
2. In GitHub Copilot Chat, describe the work you want to do, or start the workflow explicitly with `/aidlc` followed by a scope or project description.
3. Review the proposed plan and answer the workflow questions. AI-DLC creates a work record under `aidlc/spaces/default/intents/` and guides the work from there.

Useful commands:

- `/aidlc --doctor` — validate the AI-DLC setup.
- `/aidlc --version` — show the framework version.
- `/aidlc --status` — show the active workflow and guard settings.
- `/aidlc --stage <slug>` — jump to a workflow stage.
- `/aidlc compose "<task>"` — propose a plan for a task.

The `aidlc` command-line runtime must be available for framework commands and hooks. See [AGENTS.md](AGENTS.md) for prerequisites, Copilot-specific behavior, skills, configuration, and troubleshooting.

## Repository layout

- `AGENTS.md` — project onboarding and AI-DLC instructions for Copilot.
- `.github/skills/` — user-invocable AI-DLC workflows and session skills.
- `.github/agents/` — GitHub Copilot agent definitions.
- `.github/hooks/` — lifecycle hook configuration.
- `.aidlc/` — framework agents, tools, hooks, sensors, and knowledge.
- `aidlc/spaces/default/memory/` — project, team, organization, and phase guidance.
- `aidlc/spaces/default/intents/` — workflow records and deliverables.

## Working with AI-DLC

Workflow records and deliverables are stored in the repository under `aidlc/`. Commit the shared `aidlc/` records and memory with the related work. Per-user cursors and machine-local runtime data are excluded by `.gitignore`.

For the full workflow guide, see the [AI-DLC documentation](https://awslabs.github.io/aidlc-workflows/).
