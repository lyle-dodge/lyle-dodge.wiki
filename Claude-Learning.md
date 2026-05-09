# Claude Code Fast Ramp — A 2-Week Learning Path for Full-Stack Engineers
 
A focused path for going from zero to highly productive with Claude Code. Built for engineers doing greenfield product work, legacy modernization, and DevOps / infra. The goal isn't to memorize features — it's to internalize the workflows that compound. By the end of week two you'll be using Claude Code the way a senior engineer uses an IDE: as muscle memory.
 
**How to use this guide**
 
Each "day" is a 1–2 hour block, not a full workday. Do them in order — later days assume the earlier ones. After each day, do the "ship it" exercise on a real project, not a toy repo. Real friction is where the learning lives.
 
**The mental model first**
 
Claude Code is not autocomplete. It's a teammate with file access, a shell, and the ability to spawn other teammates. Your job shifts from "writing code" to *briefing, reviewing, and steering*. The engineers who get a 5–10x boost are the ones who learn to:
 
1. Give Claude rich context (CLAUDE.md, file refs, clear briefs).
2. Plan before acting (let Claude propose a plan, you edit it, then execute).
3. Delegate breadth to subagents and depth to themselves.
4. Encode their team's rules as hooks, skills, and slash commands so they apply automatically.
5. Verify everything — diffs, tests, screenshots — before merging.
---
 
## Week 1 — Foundations
 
### Day 1 — Install, first session, and CLAUDE.md
 
**Learn**
 
Install Claude Code with the native installer (no Node required):
 
- macOS / Linux: `curl -fsSL https://claude.ai/install.sh | bash`
- Windows: `irm https://claude.ai/install.ps1 | iex`
Run `claude` inside a real project. On first launch you'll authenticate via OAuth. Get familiar with these basics:
 
- `/help` lists every slash command available right now.
- `/model` swaps between Opus, Sonnet, and Haiku. Default to Sonnet for day-to-day work; reach for Opus for hard reasoning, Haiku for cheap bulk operations.
- `/clear` wipes the conversation. `/compact` summarizes it so you keep the gist while freeing tokens.
- `/init` is the most important command of your first day. It scans your repo and writes a `CLAUDE.md` describing build commands, test commands, code conventions, and key directories.
**Why CLAUDE.md matters more than you think**
 
CLAUDE.md is loaded as the system prompt at the start of every session. Anything in it is "free context" — Claude knows it without you typing it. Treat it like a README written for a new hire who joins every morning with amnesia. Include: how to run tests, how to run the app, what *not* to touch, code style rules, commit message format, deployment notes.
 
You can also have user-level memory at `~/.claude/CLAUDE.md` for things that apply to all your projects (your name, your editor, your conventions).
 
**Ship it**
 
Run `/init` on a real project. Edit the resulting CLAUDE.md to add three things: (1) the *one* command you want Claude to run before declaring work done (e.g. `npm run typecheck && npm test`), (2) anything in the codebase that's load-bearing or fragile, (3) your preferred dependency manager (pnpm vs npm, uv vs pip, etc).
 
**Docs:** [Setup](https://code.claude.com/docs/en/setup) · [Best Practices](https://code.claude.com/docs/en/best-practices)
 
---
 
### Day 2 — Plan mode, file references, and the edit/review loop
 
**Learn**
 
The single biggest productivity unlock is *planning before acting*. Press `Shift+Tab` to enter plan mode. In plan mode Claude proposes a plan but doesn't touch files. You read it, push back, and only when you approve does it execute.
 
The pattern that compounds:
 
1. Give Claude a brief that names files: "Read `src/auth/session.ts` and `src/api/login.ts`. Add refresh-token rotation following the pattern in `src/auth/csrf.ts`. Don't change the public API."
2. Enter plan mode. Read the plan. *Edit* the plan in your head before approving — push back on anything wrong.
3. Execute. Watch the diffs as they stream.
4. Run your tests. Read the actual diff (don't just trust the summary).
Use `@filename` to reference files inline. Use the **Esc key** to interrupt Claude mid-stream when it's going off the rails — it's faster than letting it finish and undoing.
 
**Context discipline**
 
Long sessions get expensive and lossy. Two habits:
 
- Run `/clear` between unrelated tasks.
- Run `/compact` when a session is good but getting long.
If a session spirals, stop, write down what you learned in CLAUDE.md, and start a new session. Restarting is almost always faster than rescuing.
 
**Ship it**
 
Pick a real bug or small feature. Brief Claude with named file paths, enter plan mode, iterate on the plan twice, then execute. Read every line of the resulting diff before accepting.
 
---
 
### Day 3 — Slash commands, custom commands, and your first hook
 
**Learn**
 
Built-in commands worth knowing on day three: `/init`, `/clear`, `/compact`, `/help`, `/model`, `/review` (analyze a PR), `/agents`, `/mcp`, `/plugin`, `/hooks`, `/memory`, `/resume`.
 
**Custom slash commands** are markdown files in `.claude/commands/<name>.md` (project) or `~/.claude/commands/<name>.md` (personal). The body is the prompt. Anywhere you find yourself typing the same instructions twice, make a slash command.
 
Example `.claude/commands/ship.md`:
 
```markdown
Run the full pre-commit gauntlet:
1. `pnpm typecheck`
2. `pnpm test --run`
3. `pnpm lint --fix`
Then summarize what changed in this branch since main, in commit-message format.
Stop and ask me before running anything destructive.
```
 
Now `/ship` runs that whole flow.
 
**Hooks** are the security/quality net. Configure them in `.claude/settings.json`. The two you want on day three:
 
- **PostToolUse on Edit/Write** → run your formatter automatically (`prettier --write`, `ruff format`, `gofmt`). Claude never commits unformatted code again.
- **PreToolUse on Bash** → block destructive commands like `rm -rf`, `git push --force`, or production database commands. Hooks can deny actions before they run.
**Ship it**
 
Write one custom slash command for a workflow you do weekly (e.g. `/pr-description`, `/run-migration`, `/staging-deploy`). Add a PostToolUse hook that runs your formatter on every file edit.
 
**Docs:** [Hooks Reference](https://code.claude.com/docs/en/hooks)
 
---
 
### Day 4 — Permissions, settings, and how not to nuke your repo
 
**Learn**
 
Settings live in two places — `~/.claude/settings.json` (user) and `.claude/settings.json` (project). Project overrides user. Inside, the `permissions` object has three lists evaluated in order: `deny`, `ask`, `allow`.
 
Practical patterns:
 
- `allow`: `Read(*)`, `Edit(src/**)`, `Bash(npm test*)`, `Bash(git status*)`, `Bash(git diff*)`. Things you'd happily let Claude do unattended.
- `ask`: `Bash(git push*)`, `Bash(npm publish*)`. Claude pauses for confirmation.
- `deny`: `Bash(rm -rf*)`, `Edit(.env*)`, `Bash(*production*)`. Hard stop.
Commit `.claude/settings.json` to your repo so the whole team gets the same guardrails.
 
**The flag to know about and rarely use**
 
`--dangerously-skip-permissions` bypasses every permission check. It exists for sandboxed CI runs and locked-down VMs. **Don't use it on your laptop on a real codebase.** When you do use it (e.g. inside a Docker container in CI), pair it with `--max-turns` and `--max-budget-usd` so a runaway loop can't cost you a fortune.
 
**Ship it**
 
Write a `.claude/settings.json` for your current project with explicit allow/ask/deny lists. Commit it. Notice how much less you have to click "approve" for routine work.
 
**Docs:** [Configure Permissions](https://code.claude.com/docs/en/permissions)
 
---
 
### Day 5 — Subagents (the Task tool) and parallel work
 
**Learn**
 
A subagent is an isolated Claude instance with its own context window, system prompt, and tool allowlist. Claude can spawn them via the Task tool, including several in parallel. This is the feature that turns "10x" from a meme into a measurable thing.
 
Define agents in `.claude/agents/<name>.md` with YAML frontmatter:
 
```markdown
---
name: code-reviewer
description: Use proactively after any non-trivial code change. Reviews for bugs, security issues, and consistency with surrounding code.
tools: Read, Grep, Glob, Bash
---
 
You are a senior engineer doing a code review. Read the changed files in
context of the rest of the codebase. Be specific. Cite line numbers.
Distinguish "must fix" from "nit". If you find nothing wrong, say so directly.
```
 
Anywhere Claude sees a task that matches the description, it'll delegate. You can also force delegation: "Use the code-reviewer agent on the diff."
 
**The patterns that matter**
 
- **Exploration agent**: when the codebase is unfamiliar. "Spawn an agent to find every place we read from `users.email` and report which assume non-null. Don't fix anything yet."
- **Parallel research**: "In parallel, spawn three agents to investigate (a) our current auth flow, (b) Auth0's SDK, (c) Clerk's SDK. Each reports tradeoffs in under 200 words."
- **Independent reviewer**: spawn an agent to review your own work — it doesn't share your assumptions, so it catches things you missed.
- **Cheap bulk work**: route a long mechanical task (e.g. "rename `userId` → `accountId` in 80 files") to a Haiku-powered agent so it doesn't burn your Sonnet/Opus budget.
The mental model: agents protect your main context window. Anything that requires reading lots of files to produce a small answer (a verdict, a path, a list) belongs in an agent.
 
**Ship it**
 
Create two agents in `.claude/agents/`: a `code-reviewer` and an `explorer`. On your next real task, run a parallel call: "Explorer, find all the call sites of X. Reviewer, check this diff. In parallel."
 
**Docs:** [Create Subagents](https://code.claude.com/docs/en/sub-agents)
 
---
 
### Day 6 — Skills
 
**Learn**
 
A skill is a packaged capability: a folder with a `SKILL.md` and (optionally) supporting scripts and reference docs. Claude auto-discovers skills based on their `description` frontmatter — you don't manually invoke them. They live in `~/.claude/skills/` (personal) and `.claude/skills/` (project).
 
Why skills, not slash commands? Slash commands are *manual* — you type `/foo`. Skills are *autonomous* — Claude reaches for them when it notices a matching task. Skills also support **progressive disclosure**: only the frontmatter loads at startup, the body loads on demand. So you can have 30 skills installed without bloating your context.
 
Real-world skills worth having:
 
- A skill that knows how to write your team's database migration files (template, naming, rollback rules).
- A skill that knows the shape of your team's PR description format and produces it from a diff.
- A skill that knows your incident-response runbook and can draft the postmortem.
The pattern: anywhere your team has a "how we do X" doc, that's a candidate for a skill.
 
**Ship it**
 
Pick one repeatable engineering ritual you do — writing a migration, opening a PR, drafting a deploy plan, writing a unit test in your project's specific style — and turn it into a skill. Test that Claude reaches for it without you naming it.
 
**Docs:** [Extend Claude with Skills](https://code.claude.com/docs/en/skills)
 
---
 
### Day 7 — MCP servers
 
**Learn**
 
MCP (Model Context Protocol) lets Claude talk to external systems through a standard interface. Each MCP server exposes tools (functions Claude can call) and/or resources (data Claude can read). Adding one is usually a single command:
 
```
claude mcp add github
claude mcp add postgres
claude mcp list
claude mcp remove <name>
```
 
The MCP servers that pay for themselves immediately:
 
- **GitHub** — read PRs, file issues, comment on diffs, manage labels. Claude can now do real PR work end-to-end.
- **Postgres / your DB** — read schema, run scoped queries. Claude understanding your actual data model beats it guessing from the ORM.
- **Sentry** — pull recent errors and stack traces. "What's broken in production right now? Show me the top 3 errors and where they're thrown."
- **Linear / Jira / Asana** — fetch ticket context so Claude can implement against the real spec, not your paraphrase.
- **Filesystem** — controlled access outside the project directory (use sparingly).
- **Playwright / browser** — let Claude actually test the UI it just built.
A note on context: tool definitions used to load at startup and bloat your prompt. Modern Claude Code uses lazy/deferred tool loading, so you can have many MCPs installed with minimal cost. Still, only install what you use.
 
**Ship it**
 
Add the GitHub MCP and one tool-of-record MCP for your stack (DB, error tracker, or ticket system). Use Claude to triage your top open issue end-to-end: read the ticket, find the relevant code, propose a fix.
 
**Docs:** [Connect Claude Code to Tools via MCP](https://code.claude.com/docs/en/mcp)
 
---
 
## Week 2 — Force multipliers and real workflows
 
### Day 8 — Plugins and marketplaces
 
**Learn**
 
A plugin bundles skills, agents, MCP servers, hooks, and slash commands into one installable package. Run `/plugin` to open the manager. You can install plugins from a marketplace, a GitHub repo, or a local directory.
 
```
/plugin marketplace add <owner/repo>
/plugin install <name>
/reload-plugins
```
 
Plugin scope: user (default, follows you across projects), project (committed to the repo so the whole team gets it), or local (just this machine).
 
What this means for your team: anywhere you'd previously share a "set up your dev env this way" doc, ship a plugin instead. Standardizing how your team uses Claude Code is a force multiplier — everyone's CLAUDE.md, hooks, and agents stay in sync.
 
**Ship it**
 
Browse the public marketplaces, install one plugin that's relevant to your stack, and uninstall it if it doesn't earn its place. Then create a `.claude/` directory in your repo with the agents, hooks, and slash commands you've built so far — that *is* your team's plugin.
 
**Docs:** [Discover & Install Plugins](https://code.claude.com/docs/en/discover-plugins)
 
---
 
### Day 9 — The greenfield workflow
 
A reference loop for building new features fast, end-to-end.
 
**Setup (one time)**
 
- CLAUDE.md describing the stack, commands, and conventions.
- An `explorer` agent for navigating unfamiliar parts of the codebase.
- A `code-reviewer` agent for double-checking your own diffs.
- Hooks that auto-format on write and run typecheck on stop.
- Permissions that allow tests/typecheck/lint without prompting.
**Per feature**
 
1. **Brief** — write a 5–10 line spec. Paste it. Reference relevant files with `@`.
2. **Plan** — `Shift+Tab`. Read the plan. Push back. Iterate until the plan is right.
3. **Execute** — let it run. Watch the diff stream. Interrupt with Esc the moment it veers.
4. **Verify** — run tests. Read the diff yourself. Spawn the `code-reviewer` agent for an independent pass.
5. **Refine** — "Tighten the error handling in `apiClient.ts` lines 40–80." Small, surgical follow-ups beat re-prompts.
6. **Ship** — `/pr-description` (your custom command) drafts the PR. Push.
**The discipline** is that step 4 is non-negotiable. AI-generated code that nobody reads is how regressions ship.
 
---
 
### Day 10 — The legacy modernization workflow
 
Modernization is where Claude Code is unreasonably effective, because the bottleneck has always been *understanding* old code, not writing new code.
 
**Phase 1: Cartography**
 
Spawn exploration agents in parallel to map what you've inherited.
 
> Spawn three agents in parallel. Agent A: list every external service this app talks to and where the calls live. Agent B: identify the data models and which are load-bearing vs vestigial. Agent C: find all the auth/permission checks and report inconsistencies. Each agent reports in under 300 words with file paths.
 
Save their reports into `docs/inventory/`. This is now context for every future session.
 
**Phase 2: Pin the behavior with tests before you change it**
 
Old codebases usually have weak test coverage. Have Claude write characterization tests *first* — tests that capture current behavior even if it's wrong. Now refactors have a safety net.
 
> Read `src/billing/legacy-invoice.ts`. Write characterization tests covering its current behavior, including the weird parts. Don't change `legacy-invoice.ts`. Use the patterns in `tests/billing/`.
 
**Phase 3: Migrate in slices, not big bangs**
 
Pick the smallest migrate-able slice. Brief Claude on the *destination* state, not the journey.
 
> We're migrating from Express to Fastify. Today's slice: the `/api/users/*` routes. Constraints: same JSON shapes, same status codes, same auth middleware contract. Write a plan that lists every file you'll touch before changing anything.
 
**Phase 4: Continuous verification**
 
After each slice, run characterization tests, run the new tests, and spawn the `code-reviewer` agent. Commit small. Migrations die in big PRs nobody reads.
 
**The trap to avoid**
 
Don't ask Claude to "modernize the codebase". Ask for a slice. Define the slice's contract. Verify. Repeat. The agents are the leverage; *your* job is to scope.
 
---
 
### Day 11 — The DevOps / infra workflow
 
**Headless mode (`claude -p`)**
 
`claude -p "<prompt>"` runs non-interactively. This is your CI/cron entrypoint.
 
```bash
claude -p "Review the diff in this PR. Comment inline on any issue. Approve only if no issues found." \
  --allowed-tools "Read,Grep,Bash(gh pr*)" \
  --max-turns 15
```
 
Useful flags for unattended runs:
 
- `--bare` skips skill/plugin/MCP discovery for reproducible CI.
- `--max-turns N` caps how many tool calls Claude can make.
- `--max-budget-usd N` caps spend per run.
- `--allowed-tools` constrains what Claude can do (use this *instead of* `--dangerously-skip-permissions` whenever you can).
**High-leverage automations**
 
- **PR triage bot** — runs on every PR, posts review comments, labels by area.
- **On-call assistant** — runs every 15 minutes on a cron, checks Sentry MCP for new errors, summarizes them in Slack with the likely cause and the file to look at.
- **Dependency hygiene** — weekly run that bumps minor versions, runs the test suite, opens PRs for green ones, opens issues for red ones.
- **Doc drift detector** — on every merge to main, checks whether any of `docs/` references files that changed and proposes updates.
**Infra-as-code**
 
Claude is excellent with Terraform, Pulumi, Helm, Kubernetes manifests, and CI YAML — *if* you give it the surrounding context. Add an `infra` agent with read access to `infra/` and your provider docs. Have it propose plans, not applies.
 
**Ship it**
 
Pick one toil task you do weekly (PR triage, dependency bumps, log review). Encode it as a `claude -p` script. Schedule it. Reclaim the hour.
 
**Docs:** [Run Claude Code Programmatically](https://code.claude.com/docs/en/headless)
 
---
 
### Day 12 — IDE integration and the inner loop
 
**Learn**
 
Claude Code has first-class IDE integrations:
 
- **VS Code** — install the extension. You get a chat panel docked next to your editor, file references via `@`, plan review with diff inspection, and checkpoints you can roll back to.
- **JetBrains** (IntelliJ, PyCharm, GoLand, etc.) — install the plugin. Cmd/Ctrl+Esc opens chat. Selection and diagnostics are auto-shared.
Both share `~/.claude/settings.json`, so your hooks, agents, and permissions apply everywhere.
 
The real win is the inner loop: select code → ask Claude → see the diff inline → accept or revise → tests run automatically (via hooks) → done. The faster that loop, the more you ship.
 
**Ship it**
 
Install the integration for your IDE. Re-do yesterday's bug fix using the IDE workflow instead of the terminal. Notice the difference.
 
---
 
### Day 13 — Building your first plugin
 
**Learn**
 
By now you've accumulated CLAUDE.md content, agents, hooks, slash commands, and maybe a skill or two. Bundle them into a plugin so your team gets them all at once and so you can version them.
 
Minimum plugin layout:
 
```
my-team-plugin/
  plugin.json
  agents/
    code-reviewer.md
    explorer.md
  commands/
    ship.md
    pr-description.md
  skills/
    write-migration/SKILL.md
  hooks/
    settings.json
```
 
`plugin.json` declares the name, description, and entry points. Install locally with `/plugin install ./my-team-plugin`. Once it's good, push to GitHub and add it to your team's marketplace.
 
**Ship it**
 
Take everything you've built across days 3–7 and package it as a plugin. Install it on a fresh machine to verify it stands alone.
 
---
 
### Day 14 — The Claude Agent SDK (a teaser)
 
**Learn**
 
When your "automation" outgrows `claude -p`, you graduate to the Claude Agent SDK. It's a Python and TypeScript library that gives you the same agent loop, tool system, and context management Claude Code uses internally — programmatically. You write code that drives Claude.
 
Use cases that justify the SDK:
 
- A Slack bot that does real engineering work in your repo when @-mentioned.
- A scheduled job that ingests your error tracker, triages issues, opens PRs for the easy ones.
- A multi-agent system where a coordinator agent spawns specialists for design, implementation, review, and deployment.
- Any product feature that wants Claude-as-a-collaborator embedded in your own UI.
The SDK is overkill for "I want to automate my CI step" — `claude -p` is fine for that. Reach for the SDK when the orchestration logic is non-trivial.
 
**Ship it**
 
Read [the SDK overview](https://platform.claude.com/docs/en/agent-sdk/overview). Sketch (don't build yet) one agent you'd want for your team that doesn't fit in a `claude -p` script. Park it as your day-30 stretch goal.
 
---
 
## What "10x" actually looks like
 
Two weeks in, the engineers who level up most are the ones who:
 
- **Stopped typing code by hand for routine work.** They brief, plan, review.
- **Encoded their team's tribal knowledge** into CLAUDE.md, agents, skills, and hooks. Their Claude *knows things* their teammates' Claudes don't.
- **Run agents in parallel.** Exploration, implementation, and review happen simultaneously instead of sequentially.
- **Verify aggressively.** Read diffs. Run tests. Spawn an independent reviewer. AI-generated code without verification is technical debt with extra steps.
- **Automated their toil.** PR triage, dependency bumps, error triage, doc drift — all running headlessly.
- **Treat their Claude setup like dotfiles.** Versioned, shared with the team, continuously refined.
The plateau is real and most engineers stop at "Claude as autocomplete." Get past it.
 
## Quick reference
 
| Task | Tool |
|---|---|
| Onboard Claude to a new repo | `/init`, then edit CLAUDE.md |
| Reset / shrink context | `/clear`, `/compact` |
| Plan before acting | `Shift+Tab` (plan mode) |
| Stop a runaway response | `Esc` |
| Reusable command you type | `.claude/commands/<name>.md` |
| Auto-discovered capability | `.claude/skills/<name>/SKILL.md` |
| Specialized helper Claude | `.claude/agents/<name>.md` |
| Block / format / guard rails | hooks in `.claude/settings.json` |
| External tool access | `claude mcp add <name>` |
| Lock down what Claude can do | `permissions` in `.claude/settings.json` |
| Run unattended / in CI | `claude -p` |
| Bundle and share your setup | a plugin |
 
## Canonical docs
 
- [Claude Code overview](https://code.claude.com/docs/en/overview)
- [Setup](https://code.claude.com/docs/en/setup)
- [Best practices](https://code.claude.com/docs/en/best-practices)
- [Subagents](https://code.claude.com/docs/en/sub-agents)
- [Skills](https://code.claude.com/docs/en/skills)
- [MCP](https://code.claude.com/docs/en/mcp)
- [Hooks](https://code.claude.com/docs/en/hooks)
- [Permissions](https://code.claude.com/docs/en/permissions)
- [Headless / programmatic use](https://code.claude.com/docs/en/headless)
- [Plugins](https://code.claude.com/docs/en/discover-plugins)
- [Claude Agent SDK](https://platform.claude.com/docs/en/agent-sdk/overview)