# How n8SDLC Works

A project moves through a fixed series of steps. Each step has a gate: the next one can't start until this one is actually finished.

```
init → (map) → roadmap → plan → exec → verify → audit → release
                          ↑                     │
                          └──── replan ◄────────┘  (when reality changes the plan)
```

| Step | In plain words |
|---|---|
| **init** | Set the project up |
| **map** | *(existing code only)* Study and document what's already there |
| **roadmap** | Agree on what the product is, in big pieces |
| **plan** | Break each piece into small, precise tasks |
| **exec** | The agent builds the tasks |
| **verify** | A separate, skeptical check that the work really does what was asked |
| **audit** | A whole-codebase sweep for security, quality and accessibility problems |
| **release** | Publish a version |
| **replan** | Repair plans that went out of date |

Most of the rules below exist because something went wrong in a real project. The reasons are included.

---

## 1. GitHub is the plan

**What:** The whole plan lives in GitHub, as issues, milestones, labels and links between issues.
- **Epics** are big features. **Stories** are the pieces of an epic. **Subtasks** are technical steps inside a story.
- **Milestones** are the phases (M0, M1, …).
- **Dependencies** ("this is blocked by that") set the order.

**Why:** Keeping a second copy of the plan in files always drifts out of sync. One plugin we studied spent about 60% of its code just keeping that copy in sync.

**The one exception** is a small `.n8/` folder in the project, for things GitHub has no place for:
- `config.yml`: answers given once (where it deploys, what CI runs, which options you chose)
- `decisions.md`: a log of every judgment call the agent makes. During unattended work, this is your window into its reasoning.
- `memory/`: free-form notes

Even these files go through pull requests. Nothing reaches the main branch without one.

---

## 2. The roadmap asks one topic at a time

**What:** `/n8-roadmap` asks in small batches, at most four questions on a single topic per turn:
1. Who uses it, and what does success look like?
2. What's explicitly out of scope?
3. Performance, security and accessibility needs
4. Deployment and CI *(skipped when the project already has them)*
5. The project's unbreakable rules ("invariants")
6. Anything already open on GitHub

Only when every question is answered does it show the full proposed roadmap. That summary contains **no open questions**; you're approving things you've already decided.

**Why:** The roadmap defines the product. A long numbered list with suggested answers makes it too easy to approve important decisions in bulk without really looking. (Planning, the next step, is different: there, long lists of recommendations are fine, because they're mostly technical details.)

**Also:**
- **"Every" and "all" get extra care**, because they mean two different things:
  - **A fixed list** ("support *every* page of the tax form"): the plan must prove it covers each item on that list.
  - **Whatever's there at the time** ("check *every* saved link"): no list to cover; it becomes a rule for how the feature behaves, including when there's nothing there.
- **Invariants** are a handful of rules no story may break, such as "zero third-party dependencies". Each one gets an automatic test where possible, because written rules get forgotten and tests don't.

---

## 3. Planning answers every question up front

**The bar:** someone with no way to reach you must be able to build every story from the issue alone. A question during building counts as a *planning* failure.

**How planning gets there:**
- **Outcomes first.** Five to ten things a user will be able to see or do, which you confirm before any story exists.
- **Questions shaped by the work.** Something users *see* gets questions about states and interactions; something users *run* gets questions about options and output; something that *deploys* gets questions about environments and approvals.
- **A tested bar.** After drafting, a fresh AI agent reads each story cold and lists every decision it would still have to guess. Those guesses become the second round of questions.
- **A coverage check.** Another fresh agent confirms the stories actually add up to the milestone's promises.
- **Small, whole slices.** Each story delivers one complete thing a user can try (screen, logic and storage together), so it can be checked on its own.
- **"You decide" is written down.** Anything you leave to the agent goes in a *Claude's Discretion* list, so building knows where it may improvise.
- **A checklist per story** (the "contract"): what must be true, what must exist, and what must be connected. Verification checks exactly this later.
- **A demo script** (about 60 seconds) for stories a human will check by hand.

---

## 4. Building runs unattended

**What:** `/n8-exec` builds a milestone with nobody watching.
- One branch and one pull request per milestone
- Stories in dependency order, each with its tests
- A comment on the issue before any code, and one with evidence after
- Merged only when CI is green

**When it finds something the plan missed:**

| Situation | What happens |
|---|---|
| A bug or missing safety check *inside* the story | Fixed, and logged |
| A big design change (a new database table, a different third-party library, a changed interface other code relies on) | The story stops; it's a blocker |
| Not sure which of the two it is | Treated as a blocker |
| A problem *outside* the story | Filed as a new issue, never fixed on the side |

**Blockers never stall the run.** The issue gets a `blocked` label (plus `needs-owner-action` if only you can fix it), the question is logged, and building moves on. You see every blocker and decision in the final report.

**Versions are looked up, not remembered.** When the agent uses someone else's tool, it looks up the current version and locks ("pins") it to exactly that version.
- *Why:* on one project, an agent wrote tool versions from memory and they were three major versions out of date.
- Separately, a tool set to "always download the latest" broke every build overnight when its maker published a faulty release.

---

## 5. "Done" has to be earned twice

### Verify: did we build what was asked?
- Runs in a **fresh session**: a new agent per story, with no memory of building it. The builder is the one reader who can't check its own work.
- Checks each story's contract at three levels: **exists** → **real, not a stub** → **actually connected** to the rest of the app.
- **Tests the opposite too.** If a rule says "cancelling stops the export", there must be a test showing the export *doesn't* happen, or code that always exports would pass.
- Runs the software itself.
- Anything an agent truly can't check becomes a short **test script for you**: one step at a time, "here's what should happen, did it?"
- **Only a passed verify closes a milestone.**

### Audit: what can't a story-by-story check see?
- **Nine areas**, from security to accessibility: see the [list with explanations](Command-Reference#n8-audit).
- Every finding must show a concrete way it fails, and survive the agent's own re-check.
- Findings are **fingerprinted**, so re-running an audit reports only what's new or has come back.
- You choose which findings get filed.

**Why both:** in the live test, the audit found **three real bugs** in code that had *just passed* verification. Different lenses catch different things.

---

## 6. A check only counts if it could have failed

One rule sits under everything above:

- A program reporting "success" is not proof it did the job.
- A function existing is not proof it's used.
- The author of a document can't be its tester.

So every important check is handed to something that can genuinely say **no**: a fresh agent, a real run, or a test written to fail when the thing is broken.

---

## 7. Plans are expected to change

**The problem:** someone changes something the plan assumed ("switch login from Google to Okta"), and every later story is now wrong.

**How n8SDLC handles it:**
1. **Capture.** An instruction in the project's `CLAUDE.md` makes *any* session, even one outside the workflow, log the change in `.n8/decisions.md`.
2. **Detect.** `/n8-stat` flags unreconciled changes, and `/n8-exec` refuses to build on a stale plan.
3. **Repair.** `/n8-replan` compares the log, the git history and the code, then proposes every fix to the plan for your approval.

*In testing, an ordinary session with no idea it was a test logged the change by itself, and replan correctly fixed all eight affected issues.*

---

## 8. Existing projects: what already works counts

**The problem:** a project that already has CI and deployment doesn't need a milestone rebuilding them.

**What happens:** `/n8-map` checks each piece of delivery against evidence, not just config files:

| Piece | Counts as working when… |
|---|---|
| A deployment (e.g. "tag → production") | its **latest** run succeeded, not just an old one |
| The merge gate (what blocks a bad PR) | the last merged PR actually ran the required checks |
| Build, lint and tests | they ran green on the last merged PR |
| Production approval | there's a rule limiting who can release, plus a way to roll back |

Each piece ends up in one of three buckets:
- ✅ **Established**: working, with proof
- ⚠️ **Gap**: missing, or set up but not proven to work
- 🚫 **Not wanted**: you say the project deliberately doesn't need it (e.g. no staging environment)

**Result:** the roadmap either **skips** the infrastructure and CI milestones or **shrinks** them to one milestone with just the gaps. Anything marked established is re-checked at verify time, so if it breaks later, that's caught.

---

## 9. Background work never hangs silently

**The problem:** an agent starts something in the background (a test run, a log watcher), it hangs, and nobody notices until you ask.

**The rules every session follows:**
- **Every background task has an end.** Nothing runs forever by accident.
- **Every launch is announced**, with what it is, how long it should take, and what ends it:
  `⏳ running the tests · expect ~4 min · ends when they finish · then report any failures`
- **Overdue means check, not wait.** Past twice its estimate, the agent looks at the output and stops or re-estimates it.
- **No task is left unnamed.** If something's still running when a reply ends, the reply says so.

**`/n8-subs`** lists everything running at any moment, with how long it's been going and whether anything looks stuck.

---

## 10. Releases are tags on the main branch

- Milestones merge continuously, so `main` is always the latest working state.
- `/n8-release` marks a checked commit with a version tag, writes release notes from the merged pull requests, and watches whatever the tag triggers (a deploy, a package publish), with a time limit.
- **Required first:** milestones verified, CI green, no open confirmed bugs.
- **Never runs unless you ask.**

---

## 11. Staying current

A plugin update changes the commands immediately, but not the setup already written into your projects.

- When a new session starts in a project set up with an older version, it **reminds you** to run `/n8-upgrade`.
- **`/n8-upgrade`** shows what's new, lists the project-side changes the new version expects, and applies them only with your approval.
- It also flags old project notes that describe ways of working the new version replaced.

---

## 12. Every command ends with a "Next" line

Each command's last line is one runnable suggestion, like:

> ➡ Next: /n8-exec M1

**Why:** Claude Code offers a grey "next prompt" suggestion you can accept with Tab. A plugin can't set it directly, but a clear final command is the strongest hint. And when no suggestion appears, it's one line to copy.

---

## 13. How the plugin improves (and is tested)

- **Feedback from real projects.** When a command's instructions fail or mislead, `/n8-feedback` offers to report it to the plugin repo. The report is stripped of anything about your project and shown to you in full first; nothing is sent without your approval.
- **Fresh-agent testing.** New behaviour is tested by agents that know only the instructions and try to follow them literally. Wherever they get stuck or guess, the instructions get fixed.
- **Regression tests** (since 0.7):
  - **Script tests** run automatically on every change.
  - **Behaviour evals** (scripted scenarios graded automatically) run before each release.

---

## Design record

Every decision above, plus the alternatives that were rejected and why, is in [SPEC.md](https://github.com/nathanpond/n8SDLC-Skills/blob/main/SPEC.md).
