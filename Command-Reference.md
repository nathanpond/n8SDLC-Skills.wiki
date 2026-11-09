# Command Reference

All 18 commands, in the order you'd normally use them. Type them into Claude Code.

> Lost? **`/n8-stat`** tells you where you are and what to run next. **`/n8-help`** shows this list, marked up for your project.

## At a glance

| Stage | Command | One line |
|---|---|---|
| **Setup** | [`/n8-init`](#n8-init) | Set up a project for n8SDLC |
| | [`/n8-map`](#n8-map) | Study and document an existing codebase |
| **Planning** | [`/n8-roadmap`](#n8-roadmap) | Agree on the product: big features and phases |
| | [`/n8-plan`](#n8-plan) | Break a phase into precise, buildable stories |
| | [`/n8-replan`](#n8-replan) | Fix plans that went out of date |
| **Building** | [`/n8-exec`](#n8-exec) | Build a phase, unattended |
| | [`/n8-verify`](#n8-verify) | Check the work really does what was asked |
| | [`/n8-workflow`](#n8-workflow) | Build and verify multiple phases with auto-retry and clearing |
| | [`/n8-audit`](#n8-audit) | Sweep the whole codebase for problems |
| | [`/n8-release`](#n8-release) | Publish a version |
| **Anytime** | [`/n8-stat`](#n8-stat) | Where am I, and what's next? |
| | [`/n8-subs`](#n8-subs) | What's running in the background? |
| | [`/n8-file`](#n8-file) | Jot down a bug or idea in a minute |
| | [`/n8-debug`](#n8-debug) | Track down a bug methodically |
| | [`/n8-wiki`](#n8-wiki) | Bring the project wiki up to date |
| | [`/n8-skill`](#n8-skill) | Build a custom skill for this project |
| | [`/n8-upgrade`](#n8-upgrade) | Update a project after a plugin update |
| | [`/n8-help`](#n8-help) | List the commands |
| | [`/n8-feedback`](#n8-feedback) | Report a problem with the plugin itself |

**About the arguments:** milestone commands accept one milestone (`M1`), several (`M1,M2`), or all of them (`*`).

---

## Setup

### `/n8-init`
**For:** setting up a project. Always the first command.

**What it does:**
- Creates a starter project if the folder is empty. It fully supports .NET, TypeScript/Node, Python, Unity and Flutter, and handles others more generally.
- Sets up git and connects the GitHub repo **you** created (it never creates repos for you)
- Creates labels, including `area:` labels named after the parts of your project (e.g. `area:api`), and forms for filing issues
- Sets up the wiki, or respects your choice not to use one
- On public repos, turns on GitHub's security features:
  - alerts for known-vulnerable dependencies, with automatic update PRs (Dependabot)
  - automatic scanning of the code for security bugs
  - blocking of passwords and keys accidentally committed
  - a rule that every change goes through a pull request
- Asks where security findings should go: public issues, or private "draft advisories" only maintainers can see
- Writes the `.n8/` folder and adds instructions to the project's `CLAUDE.md`

**Good to know:** if the project already has its own workflow, init looks for conflicts first, saves anything valuable, and removes only what you approve, one item at a time.

### `/n8-map`
**For:** existing codebases. Run it after init and before the roadmap, or mid-project after big changes.

**What it does:**
- Four agents study the code in parallel and write seven pages covering the tech stack, architecture, coding conventions, testing, and known problems.
- The pages are written as instructions for future builders, with file paths and real code examples.
- Known problems are checked, then filed as issues with your approval.
- **Checks your existing CI and deployment** against evidence (see [How it works §8](How-n8SDLC-Works#8-existing-projects-what-already-works-counts)), so the roadmap can skip or shrink the infrastructure and CI milestones.

---

## Planning

### `/n8-roadmap`
**For:** agreeing on what the product is, before any detailed planning.

**What happens:**
1. You describe the goal, the features, and what success looks like.
2. It asks **one topic at a time** (up to four questions per turn): users and success, scope, non-functional needs, deployment and CI, the project's unbreakable rules, and anything already open on GitHub.
3. It shows the complete proposed roadmap, with no open questions left, for your OK.
4. It creates the **epics** (big features) and **milestones** (phases).

**The usual milestone shape:**
- **M0: Infrastructure**, with **CI** either folded into M0 or as the next milestone
  - *existing projects:* skipped, or shrunk to just the gaps
- **Feature milestones**
- **Audit**, always last

**Good to know:** on a project with an earlier n8SDLC cycle, milestone numbers carry on from where the last cycle stopped (M3, M4…).

### `/n8-plan`
`/n8-plan M1` · `/n8-plan M1,M2` · `/n8-plan *`

**For:** turning a milestone into stories an agent can build without asking anyone.

**What happens:**
1. **Outcomes:** five to ten things a user will see or do, which you confirm first.
2. **Round one questions**, shaped by what's being built
3. **Round two:** a fresh agent reads each drafted story cold and lists what it would have to guess. Those guesses become questions.
4. **Coverage check:** a fresh agent confirms the stories cover everything the milestone promised.
5. It shows the full plan for your approval, then creates the stories, dependencies and any subtasks.

**Each story gets:** testable acceptance criteria, a contract of what must be true, a test plan, and a short demo script if a human will check it.

**Afterwards:** it suggests audits worth running and custom skills worth building.

### `/n8-replan`
`/n8-replan` · `/n8-replan M4,M5`

**For:** repairing plans after something changed that they assumed (a new library, a different provider, dropped scope).

**What happens:**
- It gathers evidence from the change log, git history and the code.
- It sorts every affected issue:

  | Category | Example |
  |---|---|
  | The *how* is out of date | the story still says "use Google login" |
  | The *what* is out of date | the acceptance criteria describe the old behaviour |
  | No longer needed | the change already did this work |
  | Missing | the change needs work no story covers |
  | Needs re-linking | the order of work has changed |
- It proposes **one complete set of changes**, and applies it only with your approval.

**Good to know:** finished milestones are history. Changes that affect them become new stories, never edits to old ones.

---

## Building

### `/n8-exec`
`/n8-exec M1` · `/n8-exec M1,M2` · `/n8-exec *`

**For:** building a planned milestone, unattended.

**What happens:**
- One branch and one pull request per milestone
- Stories built in dependency order, each with its tests
- A plan comment on the issue before coding, and an evidence comment after
- The pull request is merged only when CI is green.

**When something unexpected comes up:**
- **Small fixes inside the story:** fixed and logged
- **Big design changes:** the story stops as a blocker
- **Problems elsewhere:** filed as new issues
- **Blockers:** labelled and skipped, never stalled on

**Good to know:** it never closes milestones. Only `/n8-verify` does that.

### `/n8-workflow`
`/n8-workflow M1` · `/n8-workflow M1,M2` · `/n8-workflow *`

**For:** building and verifying multiple milestones end to end, unattended.

**What happens:**
- For each milestone:
  1. Runs `/n8-exec` to build it
  2. Clears context to save tokens
  3. Runs `/n8-verify` to check it
  4. If verification finds bugs and retries remain: loops back to exec, which picks up the open bugs only
  5. Repeats until verification passes, max retries are exhausted, or nothing more can change: every open bug waits on you (`blocked` / `needs-owner-action`), or a round made no new commit
  6. Clears context and moves to the next milestone

**Flags:**
- `--max-retries=N` — Number of retry cycles per milestone (default 5)
- `--no-auto` — Skip automatic retry loops; run exec+verify once per milestone and return for user decision
- `--no-clear` — Disable automatic context clearing between phases

**Example:** `/n8-workflow M0,M1,M2` runs a three-milestone build with automatic fixing and clearing, unattended. For a quick pilot: `/n8-workflow M0 --no-auto --no-clear`.

**Good to know:**
- This is the recommended way to build multiple milestones in one session; it avoids token bloat from accumulating context.
- Each milestone runs complete exec→verify cycles before moving on, so bugs are fixed and verified before continuing.
- After `/n8-workflow` completes, the milestone(s) that passed are closed and ready for `/n8-release`.
- Each milestone ends as **passed**, **blocked on owner** (with the issues and the decision each needs), **stalled**, or **failed after N retries**. A blocked milestone's next step is your decision, not a re-run.
- It never stops to ask mid-run: it carries on to the next milestone and reports everything at the end.

### `/n8-verify`
**For:** a skeptical check that the milestone really does what was asked.

| Type | Does |
|---|---|
| `/n8-verify` | checks every milestone that's built but not yet checked |
| `/n8-verify M1` | checks M1, with the agent checking everything it can (same as `--auto`) |
| `/n8-verify M1 --testplan` | walks **you** through the checks instead |

**What happens:**
- A fresh agent checks each story, with no memory of building it.
- Each story's contract is checked: **exists** → **real, not a stub** → **connected** to the app.
- It looks for tests of what should *not* happen, not just what should.
- It runs the full test suite and the software itself.
- Anything an agent truly can't check (a real device, a payment, an email) is always handed to you, one step at a time.

**Outcome:** failures become bug issues with an offer to fix them. A pass **closes the milestone**, and it suggests `/n8-release` if the result is shippable.

### `/n8-audit`
**For:** finding problems that story-by-story checks can't see.

| Type | Does |
|---|---|
| `/n8-audit` | shows the list of areas and asks which to run |
| `/n8-audit security` | runs one area |
| `/n8-audit all` | runs every area |

**The nine areas:**
- **Security:** ways an attacker could get in or leak data
- **Authorization:** can each user only do what they're allowed to?
- **Stability:** crashes, hangs, bad handling of errors
- **Performance:** slow paths and wasteful work
- **Cleanup:** dead code and leftover mess
- **Accessibility (508):** usable by people with disabilities (Section 508 is the US government standard)
- **Test coverage:** important code with no tests
- **Integration wiring:** pieces that exist but aren't actually connected to anything
- **Docs:** do the project's docs and instructions still match the code?

**What happens:**
- Every finding must show a concrete way it fails, and pass the agent's own re-check.
- You get a report first: problems found, areas checked and clean, and what was out of scope.
- **You choose** which findings to file.
- Re-running an audit reports only new or returning problems.

### `/n8-release`
`/n8-release` · `/n8-release 1.2.0` · `/n8-release minor`

**For:** publishing a version.

**Before it will run:** milestones verified, CI green, and no open confirmed bugs.

**What happens:**
- Tags a checked commit on `main` and creates the GitHub release, with notes from the merged pull requests.
- Watches whatever the tag triggers (a deploy, a package publish), with a time limit, and reports honestly if it fails.

**Good to know:** it never runs unless you ask.

---

## Anytime

### `/n8-stat`
**For:** "where are we, and what's next?"

**Shows:**
- A table of every milestone: planned, built, verified
- An **Attention** section, only when something needs you. It covers blocked issues (with their actual question), failed checks, out-of-date plans, a pile of untriaged notes, and a project whose setup is behind the plugin.
- One recommended next command

It only reads, so run it whenever you like.

### `/n8-subs`
**For:** seeing everything running in the background: helper agents, long-running commands (like a test run), watchers waiting for something to happen, and scheduled check-ins.

**Shows, for each one:** what it's doing, how long it's been running, when it should finish, and a status:

| Status | Meaning |
|---|---|
| ok | on track |
| overdue | past twice its expected time |
| silent | a watcher with no output for too long |
| orphan | still running, but the agent had lost track of it (often after a long conversation was summarised) |
| done, unreported | finished, but you never heard the result |

**Good to know:**
- It checks what's actually running on the computer, not just what the agent remembers, so it finds work the agent forgot about.
- It offers to stop stale tasks, and only stops them if you say yes.

### `/n8-file`
**For:** jotting down a bug or idea in about a minute, without losing your place.

It checks for duplicates, files the issue with a `needs-triage` label, and hands you the number. The next planning session sorts it.

### `/n8-debug`
**For:** tracking down a bug methodically.

- A GitHub issue acts as the investigation's memory: symptoms, current focus, evidence, and dead ends already ruled out.
- If the conversation is reset, reading the issue picks the investigation back up.
- "Works as designed" is an acceptable conclusion. A fix always comes with a test that reproduces the bug.

### `/n8-wiki`
**For:** bringing the **project's** wiki up to date with the backlog and the code.

It fixes stale claims, adds missing pages, and updates the status, in a plain, honest voice: planned things are called "planned", and limitations are stated. It applies the changes, then summarises them.

### `/n8-skill`
**For:** building a custom skill for **this** project (for example, "how to add a plugin to our app").

- It's grounded in the project's real files and conventions.
- **It must pass a cold test first:** a fresh agent, given only the skill and a realistic task, has to complete the task without getting stuck or going wrong.
- Planning suggests candidates, or you can ask directly.

### `/n8-upgrade`
**For:** bringing a project up to date after you update the plugin.

**What happens:**
1. It compares the version the project was set up with to the plugin you have.
2. It shows what's new since then.
3. It checks the project-side setup the new version expects: the `CLAUDE.md` instructions, config, Dependabot (automatic dependency updates), labels and issue forms.
4. It flags old project notes that describe ways of working the new version replaced.
5. It applies the fixes **only with your approval**, then records the new version.

**Good to know:**
- A new session in an out-of-date project reminds you to run it.
- It never changes GitHub security settings. It only reports them.

### `/n8-help`
**For:** listing the commands, marked with what's done, what's next, and what doesn't apply to your project.

### `/n8-feedback`
**For:** reporting a problem with the **plugin itself**, when a command's instructions were wrong, confusing, or silent on something.

- It writes the report without any detail about your project.
- It shows you the **complete** report before anything is sent. It's filed under your own GitHub account, and only with your OK.
- If you decline, the lesson is still saved in your project's notes.
