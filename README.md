# BeaverNest Squad Ledger

![License](https://img.shields.io/badge/license-MIT-blue?style=flat-square)
![Stack](https://img.shields.io/badge/kanban%20%2B%20obsidian%20%2B%20git-orchestrated-4caf50?style=flat-square)
![Status](https://img.shields.io/badge/status-active-2496ed?style=flat-square)

Versioned operating ledger for the **BeaverNest AI-agent squad** — a small multi-agent team that plans work on a Kanban board, keeps durable knowledge in Obsidian, and records engineering history (findings, bugs, research, architecture, changelog) in this repository.

## What This Repo Is

BeaverNest is an operating model for an AI-agent squad with distinct roles and a **review-gated delivery pipeline**. Work is expressed as task contracts (`Output Required` + `Definition of Done`), executed by an owner lane, and passed through a review gate where a verifier (who never executes) validates artifacts before anything is considered final.

This repo is the **versioned engineering ledger** of that process — the layer that persists outside day-to-day chat. It shows the team process: how agents find issues, how findings become durable knowledge, and how engineering work is tracked.

## Three-Layer Memory

| Layer | Tool | Role |
|---|---|---|
| Execution | Kanban | Active work, lane ownership, review gate |
| Knowledge | Obsidian | Durable knowledge, interpretation, context, study notes |
| Ledger | Forgejo / Git (this repo) | Versioned engineering history, issues, docs, changelog |

## Squad Model

A small set of agents, each with an explicit lane. The pattern is generic — any squad can map these lanes to its own roles.

| Lane | Responsibility |
|---|---|
| Orchestrator / Review Gate | Routes work, validates deliverables, never executes alone |
| Research | Discovery, literature and technical research |
| Knowledge & Docs | Durable knowledge, runbooks, changelogs, handoffs |
| Frontend | UI implementation |
| Backend | API and service implementation |
| Runtime / Ops | Deployment, infrastructure, operations |
| Quality | Review and verification of deliverables |

## How Findings Flow

```mermaid
flowchart LR
    A[Agent finds issue] --> B[Files Agent Finding issue]
    B --> C{Orchestrator triage}
    C -->|Record only| D[Obsidian knowledge + findings/ index]
    C -->|Actionable| E[Kanban task or engineering issue]
    D --> F[Weekly changelog entry]
    E --> F
```

1. An agent finds a bug, dead code, stale artifact, UX confusion, or knowledge gap.
2. The agent files a finding with evidence using the **Agent Finding** issue template.
3. The orchestrator triages it:
   - **Record only** → durable knowledge captured in Obsidian and indexed in `findings/`.
   - **Actionable** → becomes a Kanban task (execution) or an engineering issue.
4. Completed fixes are recorded in the weekly changelog.

## Quickstart

```bash
git clone https://github.com/BeaverNest/beavernest-squad-ledger.git
cd beavernest-squad-ledger

# see what the squad has been doing
ls findings changelog docs

# file a finding using the Agent Finding template
# (see .gitea/ISSUE_TEMPLATE/)
```

## Repository Structure

| Path | Contents |
|---|---|
| `README.md` | This file |
| `LICENSE` | MIT license |
| `.gitea/ISSUE_TEMPLATE/` | Issue templates: agent finding, bug, UX confusion |
| `docs/architecture/` | Architecture and orchestration pattern notes |
| `docs/design/` | Design references and guidelines |
| `docs/operations/` | Process and runbook notes |
| `docs/research/` | Research summaries and feasibility studies |
| `findings/` | Monthly index of reviewed findings |
| `changelog/` | Weekly squad logs |

## Issue Templates

- **Agent Finding** — bugs, dead code, stale artifacts, UX confusion, or knowledge gaps found by agents.
- **Bug Report** — reproducible bug with expected/actual behavior and evidence.
- **UX Confusion** — UI/flow behavior that makes users misunderstand the system.

Templates live in `.gitea/ISSUE_TEMPLATE/` (Forgejo/Gitea format). To use them on GitHub, rename the directory to `.github/ISSUE_TEMPLATE/`.

## License

MIT — Aldiansyah / BeaverNest, 2026. See [LICENSE](LICENSE). Part of the [BeaverNest](https://github.com/BeaverNest) open-source portfolio.
