# n8SDLC

**n8SDLC is a plugin for Claude Code that runs a whole software project for you, from idea to release, using GitHub Issues as the plan.**

You describe what you want. It then:

1. **Plans** it into small, well-defined pieces of work
2. **Builds** them, milestone by milestone, with the AI agent writing the code and tests
3. **Checks** the work skeptically, separately from the builder
4. **Audits** the whole codebase for security, quality and accessibility problems
5. **Releases** it

**Why it exists:** AI coding agents are very good at *doing* work, and unreliable at *remembering*, *sequencing* and *finishing* it. n8SDLC supplies those three things: a written plan, a fixed order of steps, and a clear definition of "done".

> **If you only remember one thing:** `/n8-stat` always tells you where your project is and what to run next. It only reads, so it's safe to run any time.

---

## Where things stand (v0.9.0)

**What's proven**
- The full pipeline (plan → build → check → audit → release) has run end to end.
- Multi-milestone orchestration with auto-retry and clearing works unattended.
- Live-tested on real projects with edge cases found and fixed.

**What's not proven yet**
- It hasn't been used on a long-running production project. Expect rough edges.
- Some paths have had little or no real use:
  - Adopting n8SDLC into a project that already has its own homegrown workflow
  - Sending security findings to private "draft advisories" instead of public issues
  - The human-led test-plan mode of `/n8-verify`
  - Re-planning a milestone that already has stories

**Recent versions**

| Version | What changed |
|---|---|
| **0.9.0** | Fixes from eight field reports. `/n8-workflow` stops retrying when a milestone is blocked on you or stops making progress. `/n8-verify` re-checks stories whose code changed and verifies the commit that actually ships. `/n8-exec`'s CI wait adapts to slow CI, and its merge handles held PRs and stray issue links. Optional pipelined test runs (`exec.full_suite`). |
| 0.8.0 | `/n8-workflow` orchestrates multi-milestone exec→verify→retry loops with automatic context clearing. Solves token bloat in large autonomous builds. Exec and verify now suggest clearing between phases. |
| 0.7.0 | `/n8-subs` shows everything running in the background. `/n8-upgrade` brings projects up to date after a plugin update. Existing projects no longer rebuild CI they already have. `/n8-roadmap` asks one topic at a time. A regression test suite started. |
| 0.6.0 | Builds look up current versions of third-party tools instead of writing them from memory. |
| 0.5.0 | Every command ends with one clear `➡ Next:` line. |
| 0.4.0 | Planning's questions became a required sequence, tested by a fresh agent. |
| 0.3.0 | Checks were redesigned so they can genuinely fail ([why](How-n8SDLC-Works#6-a-check-only-counts-if-it-could-have-failed)). A docs audit was added. Custom project skills must pass a test by a fresh agent before use. |

Full notes: [Releases](https://github.com/nathanpond/n8SDLC-Skills/releases)

---

## Start here

| Page | Read it if you want to… |
|---|---|
| **[How n8SDLC Works](How-n8SDLC-Works)** | understand the ideas, and why each step exists |
| **[Command Reference](Command-Reference)** | look up what a command does and when to use it |
| **[Walkthrough: Zero to Release](Walkthrough-Zero-to-Release)** | see a real project go through every step, with links |
| **[Glossary](Glossary)** | decode a term (epic, milestone, PR, CI…) |

---

## Install

```bash
claude plugin marketplace add nathanpond/n8SDLC-Skills
claude plugin install n8sdlc@n8sdlc-skills
```

- **Needs:** the [GitHub CLI](https://cli.github.com) (`gh`, version 2.94.0 or newer), logged in with `gh auth login`.
- **Recommended:** the context7 MCP server, which lets planning check current documentation.
- **Per-project install** (so everyone who opens the repo gets it): see the [README](https://github.com/nathanpond/n8SDLC-Skills#install).

## Updating

1. Run `claude plugin update n8sdlc@n8sdlc-skills`, then restart Claude Code.
2. Open a session in each n8SDLC project. It will suggest **`/n8-upgrade`**.
3. Run it. It shows what's new and offers the project-side changes the new version needs, applied only when you approve.
