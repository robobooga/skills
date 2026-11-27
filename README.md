# Skills

A personal collection of Claude Code skills — reusable slash commands and agents for tasks worth keeping and sharing.

## Installing a skill

Uses the [`npx skills`](https://github.com/vercel-labs/skills) CLI. Install a specific skill by name:

```bash
npx skills add robobooga/skills --skill summarize
```

Or install everything at once and pick interactively:

```bash
npx skills add robobooga/skills
```

After installing, the skill is available as a slash command in Claude Code (e.g. `/summarize`).

## Available skills

| Skill | Category | Description |
|-------|----------|-------------|
| [design-craft](design/design-craft/) | design | Build and refine interfaces with real taste — register-aware (brand vs product), anti-AI-slop discipline, design tokens, surfaces/layering, typography, color (OKLCH), motion, UX copy, accessibility, and the validation gates that catch generic output before it ships. |
| [fable-scaffold](engineering/fable-scaffold/) | engineering | Align project goals and build features using Claude Fable best practices — reads project context, picks applicable practices (effort calibration, scope discipline, async delegation, progress grounding, de-prescribing older-model prompts), and optionally writes them to CLAUDE.md. |
| [opus-scaffold](engineering/opus-scaffold/) | engineering | Structure and drive work to play to Claude Opus's strengths — specify upfront, set effort explicitly, cap subagent fan-out, keep scope and verification lean, handle frontend defaults, and execute with autonomy. Works through a backlog or a single feature. |
| [orchestrate](engineering/orchestrate/) | engineering | Run a wave of parallel work as an orchestrator — plan features with disjoint file ownership, spawn worker agents in isolated worktrees, review and merge their branches into an integration branch, and deliver one PR for the human to merge. |
| [security-audit](engineering/security-audit/) | engineering | Audit code for security vulnerabilities — injection, broken auth/access control, secrets exposure, crypto failures, SSRF, XXE, XSS, insecure deserialization, unsafe file handling, and known-vulnerable dependencies. Every finding traces untrusted input to a dangerous sink and rates exploitability. Targeted and full-sweep modes. |
| [sonnet-scaffold](engineering/sonnet-scaffold/) | engineering | Drive everyday coding and agent work on Claude Sonnet — effort calibration, real verification at low effort, tool-use steering, mid-turn input placement, and prompt cleanup. Also sets Sonnet up as the worker model in orchestrated flows. |
| [swe-audit](engineering/swe-audit/) | engineering | Audit code for SWE best practices — DRY, SOLID, KISS/YAGNI, naming, magic numbers, complexity, error handling, separation of concerns, Law of Demeter, comments, testing, logging, code smells, and state/mutability. Targeted, branch-diff, and full-sweep modes. |
| [deep-dive](productivity/deep-dive/) | productivity | Interview the user about their current task to surface goals, assumptions, and risks — building a clear shared plan before diving in. |
| [explain-simply](productivity/explain-simply/) | productivity | Explain any document, concept, or text in plain everyday language with analogies — no background knowledge required. |
| [ingest-llm-wiki](productivity/ingest-llm-wiki/) | productivity | Ingest a raw source file (PDF, transcript, article) into a structured personal wiki with concept, principle, and topic pages. |
| [llm-council](productivity/llm-council/) | productivity | Pressure-test a decision, plan, or project with six independent advisors who answer separately, peer-review each other anonymously, then get synthesized into one verdict by a chairman. |
| [summarize](productivity/summarize/) | productivity | Summarize the current session into a structured handoff document for resuming later or passing to another LLM. |
| [rstack](rstack/rstack/) | rstack | Single entry point for the rstack loop — describe the outcome in plain words and it picks the route (set up, next item, feature, fix, refactor, review, plan, land) and runs the rstack skills for it. |
| [rstack-commit](rstack/rstack-commit/) | rstack | Write commits in Conventional Commits format with the touched component as the scope, `type(component): subject`, split into logical commits with a why-focused body. Used by every rstack commit. |
| [rstack-init](rstack/rstack-init/) | rstack | Set a project up for the rstack loop — scaffold the standard docs (PLAN, PRD, HOW-IT-WORKS) in your own repos, or map an existing repo's docs, plan, and verify commands into a local-only file. |
| [rstack-land](rstack/rstack-land/) | rstack | Merge a finished rstack branch into the default branch in your own projects — rebase, re-verify, fast-forward merge, clean up. Never pushes unless asked. |
| [rstack-next](rstack/rstack-next/) | rstack | Build the next plan item to done on its own branch — verified, audited and refactored, docs and CLAUDE.md updated, plan ticked, committed. Stops at the commit. |

## rstack

A small build loop for planned work. "Done" means correct, clean, documented, and recorded, not just correct.

### `/rstack`: the one command to remember

Say what you want in plain words. `/rstack` reads your request plus the project's plan and git state, picks a route, tells you which in one line, and runs it.

```
/rstack                                  → Next      build the next plan item
/rstack add CSV export to reports        → Feature   build it, record it in the plan
/rstack login 500s on empty password     → Fix       reproduce, test, fix
/rstack clean up the billing follow-up   → Refactor  same behavior, cleaner code
/rstack review my changes                → Review    swe-audit + security-audit, read only
/rstack plan the onboarding rewrite      → Plan      break it into plan items
/rstack land it                          → Land      rebase, re-verify, merge (own projects)
```

The first run in a project sets it up (Setup route) before doing what you asked. Every route that changes code ends the same way: verified, audited, docs and learnings updated, plan ticked, committed on its own branch, then it stops. It never pushes.

### Under the hood

`/rstack` runs these skills for you. Each also works as a command on its own:

```
/rstack-init     once per project: docs layout + map of plan, docs, verify commands
/rstack-next     plan item → branch → build → verify → audit/refactor → docs & learnings → tick plan → commit
/rstack-land     (own projects) rebase → re-verify → merge to main
/rstack-commit   type(component): subject commits, used by next and land
```

### Installing rstack

Install the whole stack, including `swe-audit`, which `/rstack-next` uses for its audit step:

```bash
npx skills add robobooga/skills --skill rstack rstack-init rstack-next rstack-land rstack-commit swe-audit
```

The Review and Plan routes also use `security-audit` and `deep-dive` when they're installed.

Or install a single piece, e.g. just the commit skill:

```bash
npx skills add robobooga/skills --skill rstack-commit
```

## License

MIT
