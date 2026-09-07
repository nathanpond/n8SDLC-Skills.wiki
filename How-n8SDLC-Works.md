# How n8SDLC Works

The workflow is a pipeline with hard gates:

```
init → (map) → roadmap → plan ⇄ replan → exec → verify → audit → release
                                  ↑______ drift detection ______↓
```

Everything below explains the machinery behind that picture — and the reasoning, because most of these choices were made in reaction to something that failed in a real project.

## GitHub is the only source of truth

Plans live entirely in GitHub: epics → stories → subtasks as native sub-issues, phases as milestones, ordering as `blocked-by` dependencies, severity and area as labels. There is no ROADMAP.md, no plan directory, no state files that mirror the backlog — parallel plan stores drift from reality and then need their own repair tooling (we studied a plugin where roughly 60% of the code existed to maintain exactly that mirror).

The one exception is a small tracked `.n8/` directory holding what GitHub can't: the project config answers (deployment targets, CI shape, chosen options), an append-only **decision log**, and free-form memories. During autonomous runs the decision log is your only window into the agent's judgment — every choice between alternatives gets written there and displayed after the run.

Because `/n8-init` protects `main` with a PR-required ruleset, even these state files land through short-lived branches and PRs. Nothing reaches main without a pull request, including the workflow's own bookkeeping.

## Planning front-loads every question

The bar for `/n8-plan` is explicit: an agent with no access to you must be able to implement every story from its issue alone. A question during execution is treated as a planning failure. The planner cannot judge that bar itself — it knows what it meant — so since `0.4.0` the bar is *tested*: after drafting, a fresh agent per story reads only the issue and the codebase and lists every decision the issue leaves open; that list is the agenda for a mandatory second round of questions. To hit the bar, planning:

- writes the milestone's **outcomes** first — five to ten user-observable truths, confirmed by you before any story exists — and enumerates the milestone's surface from its defining source, so coverage is checked against a list rather than a feeling;
- derives its questions from the *shape* of what's being built (something users SEE → states and interactions; something users RUN → flags and output; something that DEPLOYS or GATES → what puts a build on each environment, what blocks a merge, who approves production), never generic categories;
- runs two rounds by design — the second is the executor simulation's guess list — and a fresh coverage checker reports every item and outcome no story owns before you see the slate;
- slices vertically — one story per shippable slice through all layers, because only vertical slices can be verified on their own;
- records every "you decide" answer in a **Claude's Discretion** section, so execution knows exactly where it may improvise without raising a blocker;
- writes a **must-haves contract** into each story: 3–7 user-observable truths, the artifacts that realize them, and the key links where stubs hide. This block is what verification checks later;
- gives stories a human will verify a concrete ~60-second **Demo** script; agent-verifiable stories skip it.

Roadmapping, one level up, also captures a handful of **project invariants** — constraints no story may breach (dependency policy, API surface, warnings-as-errors) — each backed by an executable guard test where one is expressible. Prose rules rot; a guard test fails the build and makes a deliberate breach visible in the diff.

## Execution is deliberately unattended

`/n8-exec` works milestone branches, one PR per milestone, stories in dependency order, tests written and passing as part of every story. It follows a strict working discipline (plan-comment on the issue before code, `Refs #N` in commits, evidence-bearing completion comments, push before close), and a **deviation rulebook** for the work every plan misses:

- Bugs, missing correctness (validation, error handling, authz), and blockers *inside the story's scope* get fixed automatically and logged.
- Architectural changes (new table, swapped library, changed contract) stop the story — that's the blocker path. Unsure which? It's a blocker.
- Problems *outside* the story's scope get filed as issues, never fixed inline — that's silent scope creep.

Blockers don't stall the run: the issue gets labeled (`blocked`, plus `needs-owner-action` when only you can resolve it), the question gets logged, and execution moves to work that doesn't depend on it. You get every blocker and every decision in the closing report.

## Done is earned twice

Merging is not done. `/n8-verify` is a separate, deliberately skeptical pass — its founding rule is that completion comments document what the executor *said* it did, and verification checks what actually exists. It runs in a fresh context, one subagent per story, because the session that executed the milestone is the one reader that cannot check it. It verifies the milestone's outcomes as truths, and for every acceptance criterion that depends on something *not* happening — a cancellation, a refusal, a scope boundary — it looks for the test that asserts the complement, since a test of only the positive half passes against code that does the thing unconditionally. It cashes each story's must-haves contract with a three-level check (does the artifact exist → is it substantive, not a stub → is it actually wired to anything) and exercises acceptance criteria against the running software. Steps an agent genuinely can't check become a short conversational test script for you — one test at a time, "here's what should happen; does it?" — and your answers are logged with severity inferred from your own words. Only a passed verification closes a milestone.

Then `/n8-audit` hunts what story-by-story verification structurally can't see: cross-cutting security, authorization gaps, wiring orphans ("existence ≠ integration"), performance shapes, accessibility, coverage holes — and, in the `docs` area, whether the project's own skills, wiki and CLAUDE.md still describe what the code does, because in an agent-driven project a wrong document is executed, not merely misread. Findings carry a stable **fingerprint**, so re-running an audit produces deltas — an open match gets a comment, a closed match reopens as a regression, only genuinely new findings get filed. Approved findings land in the Audit milestone and flow back through the same exec → verify loop. In the live test, the audit found three real bugs in code that had just passed verification — that layering is the point.

## Checks that can fail

One rule runs under all of this, written down in `reference/verification.md` after a project's field reports converged on it: a check is only evidence if its result would differ when the thing is broken. An exit code is not an effect. A symbol that exists is not a behaviour that holds. A reader who wrote the document cannot test it. The gates above — the executor simulation, the fresh-context verifier, the cold test for skills, the coverage checker — are all the same move: hand the check to something that can actually come back with no.

## Change is expected

When any session — inside the workflow or not — changes something the plan assumed, a standing instruction in the project's CLAUDE.md has it append an entry to the **drift ledger** (`.n8/decisions.md`) naming the change and the milestones it likely affects. `/n8-stat` flags unreconciled entries; `/n8-exec` refuses to build on a substantively stale plan; and `/n8-replan` repairs it using three evidence sources — the ledger, git history since planning, and the codebase itself — proposing every rewrite, closure, and new story to you before touching anything. In testing, a plain session with no knowledge of the test wrote the ledger entry unprompted, and replan then correctly reclassified all eight downstream issues, including staleness the ledger entry itself had missed.

## Releases are tags on main

Milestone PRs merge continuously, so `main` is always the integrated, CI-green state. `/n8-release` stamps a verified commit with a tag, generates notes from the merged PR titles (which carry their issue numbers for exactly this reason), and watches whatever your CI wired to tags — a production deploy, a package publish, or nothing. Preconditions are hard: contributing milestones verified-closed, CI green, no open confirmed bugs. Releases never happen unasked.

## The feedback loop

The skills got good by having their failures fed back in — the live-test rounds alone fixed about sixty defects. `/n8-feedback` keeps that loop open from every project: a session that hits a skill defect offers to file it upstream, sanitized of everything project-specific and previewed in full before your explicit approval sends it. The plugin repo's `field-report` issues are the queue the skills improve from.

## Every command ends on a Next line

Since `0.5.0`, every workflow command's final line is one explicit, runnable recommendation — `➡ Next: /n8-exec M1` — with the reasoning in the sentence above it and nothing after it. The line does two jobs. Claude Code generates its own grayed-out "next prompt" suggestion after each response by reading the transcript, and a plugin cannot set that suggestion directly; a bare, final, unambiguous command is the strongest hint the plugin can give it, so that Tab accepts the right thing. And when Claude Code makes no suggestion — it skips a cold prompt cache, an error response, plan mode, and sessions near a usage limit — the same line is a single copy-pasteable command rather than a recommendation buried in prose. `/n8-stat` has always ended this way; the other nine commands with a fixed follow-on (init, map, roadmap, plan, exec, verify, replan, release, audit) now do too.

## Design record

Every decision above — and the alternatives that were considered and rejected, with reasons — is written down in [SPEC.md](https://github.com/nathanpond/n8SDLC-Skills/blob/main/SPEC.md). If you change a behavior, change the record.
