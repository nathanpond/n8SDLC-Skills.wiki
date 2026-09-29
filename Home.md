# n8SDLC

n8SDLC is a Claude Code plugin that runs a complete software development lifecycle on top of GitHub Issues: describe what you want, get a fully planned backlog, let the agent execute it milestone by milestone, and have the results adversarially verified, audited, and released. It exists because coding agents are excellent at doing and unreliable at remembering, sequencing, and finishing — the workflow supplies the memory, the sequence, and the definition of finished.

## Where things stand

The plugin is at **v0.7.0**. The sixteen commands that predate 0.7 have all been exercised for real — the full pipeline (init → roadmap → plan → exec → verify → audit → release) ran end to end on live test repos, and a dedicated drift test proved the replan loop — but it has not yet been used on a long-lived production project. Expect rough edges; the skills improve every time one is found (roughly sixty defects were found and fixed during live testing alone). The feedback loop has since run for real: seven `field-report` issues from one project's first milestones became `0.3.0` — verification gates that can actually fail, a `docs` audit area, cold-testing as a gate for project skills — `0.4.0` turned planning's interrogation from advice into a gated sequence, and `0.5.0` made every command end on a single explicit `➡ Next:` command line — a hint to Claude Code's prompt suggestion and a copy-pasteable fallback when it offers none. Both were cold-tested before landing by fresh agents that read only the skill text and tried to follow it. `0.6.0` made `/n8-exec` resolve third-party versions before pinning them. `0.7.0` added three things. `/n8-subs` lists everything a session has running in the background, and a set of rules keeps background tasks from hanging silently. `/n8-upgrade`, with a session-start check, brings existing projects up to the installed version. And a delivery baseline lets projects that already ship skip or shrink the infrastructure and CI milestones. It also started a regression suite: script tests in CI, and `claude plugin eval` cases.

There are four paths that have had little or no real exercise: adopting the plugin into a repo with an existing homegrown workflow (the init conflict scan), routing security findings through draft advisories, the human-driven `--testplan` verification flow, and re-planning a milestone that already has stories (`/n8-plan M<N>` on planned work — the `0.4.0` gates were tested on fresh plans only). The 0.7 additions add four more. The delivery baseline and the reworked roadmap questioning were tested live but read-only, against a clone of the demo repo, so they've never created milestones. `/n8-upgrade` has been exercised only through its session-start hook. `/n8-subs` has been tested only as its process sweep, never on a real session's stuck tasks. And most of the new eval cases can't run on the maintainer's machine yet.

## Reading guide

- **[How n8SDLC Works](How-n8SDLC-Works)** — the design: why GitHub is the only source of truth, how autonomous execution stays honest, how drift gets caught and repaired.
- **[Command Reference](Command-Reference)** — all fifteen commands, what each does and when.
- **[Walkthrough: Zero to Release](Walkthrough-Zero-to-Release)** — a real project run through the whole workflow, with links to the actual issues, PRs, and release it produced.

## Install

```bash
claude plugin marketplace add nathanpond/n8SDLC-Skills
claude plugin install n8sdlc@n8sdlc-skills
```

Needs the `gh` CLI (2.94.0+) authenticated. Per-project install and prerequisites are covered in the [README](https://github.com/nathanpond/n8SDLC-Skills#install).

If you only remember one thing: **`/n8-stat` always tells you where you are and what to run next.** It only reads — run it whenever you're lost.
