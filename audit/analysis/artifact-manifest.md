# Artifact Manifest

| # | Path | Purpose | Status | Depends on Clone |
|---|------|---------|--------|-----------------|
| 1 | `audit/notes/scope.md` | Scope definition, contest info, scoped subsystems | Complete | Yes |
| 2 | `audit/notes/out-of-scope.md` | Out-of-scope files, context-only files | Complete | Yes |
| 3 | `audit/notes/attack-surface.md` | Attack surface map by category | Complete | Yes |
| 4 | `audit/notes/targets.md` | Primary review targets by priority tier | Complete | Yes |
| 5 | `audit/notes/invariants.md` | Protocol invariants checklist | Complete | No |
| 6 | `audit/notes/daily-log.md` | Audit log template with Day 1 entry | Complete | No |
| 7 | `audit/notes/test-commands.md` | Build/test prerequisites and commands | Complete | No |
| 8 | `audit/triage/repo-map.md` | Subsystem-oriented codebase map | Complete | Yes |
| 9 | `audit/triage/hotspots.md` | High-value review zones (14 hotspots) | Complete | Yes |
| 10 | `audit/triage/top-functions.md` | Important entrypoints and state-changing functions | Complete | Yes |
| 11 | `audit/triage/vulnerability-hypotheses.md` | 15 plausible bug class hypotheses | Complete | Yes |
| 12 | `audit/triage/trust-boundaries.md` | Trust boundary map (6 categories) | Complete | Yes |
| 13 | `audit/findings/finding-template.md` | Structured finding report template | Complete | No |
| 14 | `audit/analysis/repo-tree.md` | Repository directory tree | Complete | Yes |
| 15 | `audit/analysis/repo-summary.md` | Project purpose, architecture, priorities | Complete | Yes |
| 16 | `audit/analysis/module-index.md` | Grouped subsystem inventory with relevance | Complete | Yes |
| 17 | `audit/analysis/in-scope-files.md` | In-scope file inventory with hotspot markers | Complete | Yes |
| 18 | `audit/analysis/artifact-manifest.md` | This file — lists all created artifacts | Complete | No |
| 19 | `audit/docs/contest-brief.md` | Contest context and audit framing | Complete | No |
| 20 | `audit/docs/soroban-notes.md` | Soroban-specific review checklist | Complete | No |
| 21 | `audit/logs/setup-log.md` | Setup actions, commands, outcomes | Complete | No |

## Directory Summary

| Directory | Files | Purpose |
|-----------|-------|---------|
| `audit/notes/` | 7 | Scope, attack surface, targets, invariants, daily log, test commands, out-of-scope |
| `audit/triage/` | 5 | Repo map, hotspots, top functions, hypotheses, trust boundaries |
| `audit/findings/` | 1 | Finding template |
| `audit/analysis/` | 5 | Repo tree, summary, module index, in-scope files, manifest |
| `audit/docs/` | 2 | Contest brief, Soroban notes |
| `audit/logs/` | 1 | Setup log |
| `audit/hypotheses/` | 0 | Empty — reserved for audit phase |
| `audit/prompts/` | 0 | Empty — reserved for audit phase |
| `audit/scripts/` | 0 | Empty — reserved for audit phase |

**Total artifacts created**: 21
**Empty directories (reserved)**: 3
