# Command Reference

Sixteen commands, listed in workflow order. Each is a skill in the plugin; `/n8-help` prints a live version of this list annotated with your project's current state.

## Setup

### `/n8-init`
The first command in any project. Detects or scaffolds the shell project (first-class support: .NET, TypeScript/Node, Python, Unity, Flutter; anything else handled generically), initializes git and wires the GitHub remote you supply (it never creates repos for you), creates the label set and `area:*` labels derived from your directory structure, installs typed issue forms, checks/seeds the wiki (optional — opting out is respected everywhere), enables security features on public repos (Dependabot, CodeQL, secret scanning, private vulnerability reporting, a PR-required ruleset on main), asks how security findings should be logged (public issues vs. maintainer-only draft advisories), writes the `.n8/` state directory, and installs the CLAUDE.md section that powers drift capture. On a repo with an existing homegrown workflow, it scans for conflicts first, harvests anything valuable, and removes only what you approve, item by item.

### `/n8-map`
For existing codebases, between init and roadmap (or mid-project after big changes). Four parallel agents document the stack, architecture, conventions, and concerns directly into the wiki (or `docs/codebase/` when the wiki is opted out), written prescriptively for future executor agents — file paths, patterns with real code excerpts, current state only. Concerns are verified (behavioral claims must be demonstrated, not inferred) and filed as backlog issues with your approval, so existing debt competes for milestones alongside new features.

## Planning

### `/n8-roadmap`
You describe the goal, features, and acceptance criteria; it asks what's genuinely open — including where the app deploys, what CI looks like, and which project invariants matter — then creates epics (with epic-level AC only) and the milestone skeleton: M0 Infrastructure first, CI early, feature milestones, and an Audit milestone always last.

### `/n8-plan M0` · `/n8-plan M1,M2` · `/n8-plan *`
Granular planning, run as a fixed sequence of turns. Writes the milestone's **outcomes** first — five to ten user-observable truths you confirm before any story exists — enumerates the milestone's surface (a spec's elements, or for infrastructure and CI the roadmap's own environments, triggers, gates and guards), then asks **round one**. From the drafted stories, a fresh agent per story lists every decision the issue leaves open (the **executor simulation** — the "implementable from the issue alone" bar, tested by a reader who can't know what the planner meant); those become **round two**. A fresh coverage checker then reports items and outcomes no story owns. Only then does it create stories (vertical slices with testable AC, a must-haves contract, a test plan, and a Demo script where a human will verify), subtasks only where the *how* genuinely needs prescribing, spikes where a question needs investigation before commitment, and the dependency graph. Presents the full breakdown and the coverage map for your approval before creating anything; on a milestone that already has stories, the existing set is the starting slate and only the delta is presented. Afterward it analyzes the whole plan and suggests specialized audit emphases and project-specific skills worth building.

### `/n8-replan` · `/n8-replan M4,M5`
Repairs plans that reality has invalidated. Gathers evidence from the drift ledger, git history since planning, and the codebase; classifies each affected issue (stale how / stale what / invalidated / missing / re-wire); proposes one complete change set; applies it only on your approval, leaving an audit-trail comment on every touched issue. Executed milestones are history — drift affecting shipped work becomes new stories, never retroactive edits.

## Building

### `/n8-exec M0` · `/n8-exec M1,M2` · `/n8-exec *`
Autonomous execution. Every state-changing command is captured to a log and its *effect* asserted — never just the exit code, because the failures that matter exit 0. Hard preconditions (milestones planned, in order, not stale), then per milestone: a branch, stories in dependency order, plan-comment before code, implementation plus the promised tests, evidence-bearing completion comments, and one PR listing `Closes #N` for every finished story, merged only when CI is green. Discovered work follows the deviation rulebook; blockers get labeled and skipped, never stalled on; every judgment call lands in the decision log and the closing report. Never closes milestones — that's verify's job.

### `/n8-verify` · `/n8-verify M1 --auto` · `/n8-verify M1 --testplan`
The skeptical pass, run in a fresh context: each story is verified by a subagent with no memory of executing it, because the session that wrote the code is the one reader that can't check it. Verifies the milestone's outcomes as truths in their own right, reads the coverage map, cashes each story's must-haves contract (exists → substantive → wired) and asserts the *complement* of every AC that depends on something not happening, runs the full suite, confirms promised tests actually exist, treats regenerated snapshots as claims requiring justification, and exercises AC against the running software. `--auto` verifies everything an agent can; `--testplan` (and any genuinely un-agent-checkable step) becomes a one-test-at-a-time conversation with you. Failures become confirmed bugs in the same milestone with an offered fix pass. Passing verification closes the milestone and any fully proven epics, and suggests `/n8-release` when the result is shippable.

### `/n8-audit` · `/n8-audit security` · `/n8-audit all`
Nine dimensions — security, authorization, stability, performance, cleanup, 508 accessibility, test coverage, integration wiring, and **docs** (project skills, the wiki, CLAUDE.md and developer docs checked against what the code actually does, including a cold follow of each skill by a fresh agent) — each with a concern checklist, run against the whole codebase with a shared severity rubric. Every finding must state a concrete failure path and survive the agent's own verification before you see it. Reports first (punch list / checked-and-clean / out-of-scope), then files only what you approve, fingerprinted for idempotent re-runs. Security findings route to issues or draft advisories per your init-time choice.

### `/n8-release` · `/n8-release 1.2.0` · `/n8-release minor`
Tags a verified commit on main and produces the GitHub release. Preconditions: contributing milestones verified-closed, CI green, no open confirmed bugs. Reads your CI first to learn what a tag *does* (deploy? publish? create the release itself?) and stays out of its way; watches the triggered workflow to completion and reports honestly if a deploy fails. Never runs unasked.

## Anytime

### `/n8-stat`
Where you are, live from GitHub: a per-milestone planned/executed/verified table, an Attention section (blocked issues with their actual questions inline, drift warnings, failed verifications, triage pile-ups) that appears only when something needs you, and the single most useful next command. Like every workflow command since `0.5.0`, it ends on one bare `➡ Next: /n8-…` line: the strongest hint the plugin can give Claude Code's Tab-to-accept prompt suggestion, and a one-line copy/paste when no suggestion appears.

### `/n8-file`
Quick capture. One minute: duplicate check, find the code anchor, file with `needs-triage`, reply with the number, back to what you were doing. The next planning pass triages it.

### `/n8-debug`
Systematic debugging with a GitHub issue as the persistent brain — Symptoms and Current Focus in the body (updated *before* each action), Evidence and Eliminated as append-only comments. A context reset costs nothing: reading the issue reconstitutes the investigation, including the dead ends not to retry. Concluding "works as designed" is a legitimate ending; a fix requires a regression test that reproduces the bug.

### `/n8-wiki`
Full reconciliation of the project wiki against the backlog and codebase — fixes stale claims, adds missing pages, keeps the status current. Written in a human, informational voice that is honest by default: planned things are "planned", limitations get stated, and there are no marketing adjectives. Applies changes directly, then summarizes what it corrected.

### `/n8-skill`
Builds a project-specific skill into the repo's own `.claude/skills/` — grounded in the project's real paths and conventions, **cold-tested as a gate** — a fresh agent with only the skill's files and a realistic task must produce the work and a critique with no STALL or WRONG before it lands — and carrying the maintenance rules that keeps it alive (fix the skill in the same commit as the code change that invalidates it; edit corrections into the body, never append them; cite symbols, never line numbers). Planning suggests candidates; you can also invoke it directly.

### `/n8-help`
The command list, live, annotated with what's done, what's next, and what doesn't apply to your project — bracketed by the reminder that `/n8-stat` always knows where you are.

### `/n8-feedback`
Feeds a learning about the plugin itself back upstream. When a skill's instructions failed, misled, or were silent on something, this packages it as a `field-report` issue on the plugin repo — written generically from the first word (the skill's text is quotable; your project's specifics never appear), deduped by fingerprint against existing reports, and shown to you **complete and verbatim** before anything is sent. Nothing files without your explicit approval in that session — it posts under your own GitHub account — and declining still saves the learning to your project's `.n8/memory/`. This loop is how the plugin improves: every project's stumbles become everyone's fixes.
