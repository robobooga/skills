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
| [task-first-ui](design/task-first-ui/) | design | Design, build, and review UI starting from the job the screen does for a real person — then structure, system, surface, behavior, and proof. Grounded in UX principles, WCAG 2.2 AA by success criterion, modern HTML/CSS, and patterns for AI features. Build, review, and polish modes. |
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

## rstack

rstack, a plan-driven build loop with a `/rstack` router, now lives in its own repo: [robobooga/rstack](https://github.com/robobooga/rstack).

## License

MIT
