# Glossary

Plain-language meanings for the terms used across this wiki.

## The tools

| Term | Meaning |
|---|---|
| **Claude Code** | Anthropic's app for working with Claude on software projects, in a terminal, editor or browser |
| **Plugin** | An add-on for Claude Code. n8SDLC is one: a bundle of commands and instructions. |
| **GitHub** | The website that hosts the project's code, plan and history |
| **GitHub Issues** | GitHub's to-do tracker. n8SDLC keeps the whole plan here. |
| **Repo** (repository) | One project's folder of code, plus its full history, on GitHub |
| **Git** | The tool that records every change to the code |
| **Commit** | One saved change in git's history |
| **GitHub CLI (`gh`)** | GitHub's command-line tool. n8SDLC uses it to read and update issues. |
| **MCP server** | An add-on that gives Claude an extra ability. *context7*, for example, lets it look up current documentation. |
| **Dependabot** | A GitHub bot that opens pull requests to update outdated or vulnerable dependencies |
| **Draft security advisory** | A private GitHub note about a security problem, visible only to maintainers until published |

## Planning

| Term | Meaning |
|---|---|
| **Roadmap** | The big picture: which features, in which order |
| **Epic** | A big feature, e.g. "Export bookmarks". Tracked as a GitHub issue. |
| **Story** | One small, finished-in-itself piece of an epic, e.g. "Export as CSV" |
| **Subtask** | A technical step inside a story, only used when *how* to do it matters |
| **Spike** | A short investigation to answer a question before committing to a plan |
| **Milestone** | A phase of the project (M0, M1, …), made up of stories |
| **Acceptance criteria (AC)** | The checklist that defines when a story is done |
| **Outcomes** | What a user will be able to see or do once a milestone is finished |
| **Dependency** | "This can't start until that's done." It sets the building order. |
| **Invariant** | A project rule no change may break without an explicit conversation, e.g. "no third-party dependencies" |
| **Guard** | An automatic test that enforces an invariant |
| **Contract** (must-haves) | A story's checklist of what must be true, what must exist, and what must be connected |

## Building and checking

| Term | Meaning |
|---|---|
| **Agent** | The AI (Claude) doing the work |
| **Subagent / fresh agent** | A separate AI session with no memory of the main one, used so a check can't share the builder's blind spots |
| **Branch** | A separate line of changes, kept apart from the main code until it's ready |
| **Pull request (PR)** | A proposal to merge a branch into the main code, where checks run |
| **`main`** | The main branch: the current, working version of the project |
| **CI** (continuous integration) | Automatic checks (build, tests, lint) that run on every change |
| **Merge gate** | The checks a pull request must pass before it can be merged |
| **Lint / linter** | A tool that flags suspicious or badly styled code |
| **Stub** | Placeholder code that looks finished but doesn't really work |
| **Blocker** | Something that stops a story from being finished until a person decides or acts |
| **Regression** | Something that used to work and broke again |
| **Dependency** (code) | Someone else's code the project uses, e.g. a library |
| **Lockfile** | A file recording the exact version of every dependency, so every build uses the same ones |
| **Pin** | Lock a tool or dependency to one exact version, instead of "latest" |
| **Background task** | Something the agent started that keeps running while it does other work, e.g. a long test run |

## Delivery

| Term | Meaning |
|---|---|
| **Deploy** | Put a version of the app somewhere it runs |
| **Environment** | A place the app runs: dev, stage (a rehearsal copy), production (the real one) |
| **Release / tag** | A named version (e.g. v1.2.0) marking a specific point in the code |
| **Version numbers** | `major.minor.patch`, e.g. 1.2.0. **Major**: breaking changes. **Minor**: new features. **Patch**: fixes only. |
| **Rollback** | Going back to the previous working version when a release goes wrong |
| **Delivery baseline** | For existing projects: which parts of CI and deployment already work, with proof |

## n8SDLC-specific

| Term | Meaning |
|---|---|
| **`.n8/` folder** | The project's small n8SDLC folder: configuration, the decision log, and notes |
| **Decision log** | `.n8/decisions.md`, a record of every judgment call the agent made |
| **Drift** | When a change makes the plan out of date |
| **Needs-triage** | A quickly captured issue that hasn't been sorted into the plan yet |
| **Fingerprint** | A stable ID on an audit finding, so re-runs recognise it |
| **Field report** | A problem with the plugin itself, reported upstream with `/n8-feedback` |
| **Skill** | A packaged set of instructions Claude follows. Each `/n8-*` command is one. |
| **CLAUDE.md** | A file in the project that Claude reads at the start of every session |
