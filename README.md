# BeaverNest Squad Ledger

Local Forgejo repository for BeaverNest Squad engineering memory that should be versioned outside day-to-day chat.

## Purpose

This repo records:

- findings from agents;
- bugs and UX confusion with evidence;
- dead/unused code candidates;
- research summaries;
- architecture/design guidelines;
- weekly changelog.

## System Boundary

- **Kanban** = active execution and review gate.
- **Obsidian** = durable knowledge, interpretation, context, and study notes.
- **Forgejo/Git** = versioned engineering ledger, issues, docs, and changelog.

## Operating Rule

If an agent finds a bug, unused/dead function, stale smoke artifact, UX confusion, or knowledge gap, it must report the finding with evidence. Toku triages it; Aruna records durable knowledge; actionable engineering items become Forgejo issues or Kanban tasks.
