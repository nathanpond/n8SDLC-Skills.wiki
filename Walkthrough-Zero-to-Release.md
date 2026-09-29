# Walkthrough: Zero to Release

This is the record of a **real run**, not a made-up example. Every link goes to the actual issue, pull request or release it produced.

- **Project:** *linkring*, a deliberately tiny command-line bookmarks tool written in TypeScript. It's small on purpose: the point was to test the workflow, not the app.
- **Repo:** [nathanpond/n8sdlc-live-test](https://github.com/nathanpond/n8sdlc-live-test)
- **Plugin version at the time:** 0.1.0. See [what's different today](#whats-different-today) at the end.

---

## 1. Set up: `/n8-init`

**Started with:** an empty folder and an empty GitHub repo.

**Ended with:**
- A starter TypeScript project, with tests and a strict linter
- Labels, issue forms, and the `.n8/` folder
- GitHub security features on, and a rule that every change goes through a pull request

**Worth noticing:** one step needed a human. GitHub only creates a wiki after someone saves its first page in the browser, and there's no API for that. Init said so plainly instead of pretending it worked.

---

## 2. Agree on the product: `/n8-roadmap`

**Went in:** a description of the app.

**Came out:**
- **Two epics:** [#1 Infrastructure & CI](https://github.com/nathanpond/n8sdlc-live-test/issues/1) and [#2 Core bookmark commands](https://github.com/nathanpond/n8sdlc-live-test/issues/2)
- **Three milestones:** M0 Infrastructure & CI → M1 Core commands → M2 Audit
- **Three unbreakable rules** (invariants), each to be backed by an automatic test:
  1. Zero third-party runtime dependencies
  2. Any warning fails the build
  3. The storage format never breaks reading older files

---

## 3. Plan the details: `/n8-plan *`

**Came out:** nine issues ([#4](https://github.com/nathanpond/n8sdlc-live-test/issues/4) to [#12](https://github.com/nathanpond/n8sdlc-live-test/issues/12)): eight stories and one subtask. Every story had testable criteria, a contract, a test plan, and (for the four user-facing commands) a demo script.

**Worth noticing:**
- [#5](https://github.com/nathanpond/n8sdlc-live-test/issues/5) is the "zero dependencies" rule, turned into a test.
- [#12](https://github.com/nathanpond/n8sdlc-live-test/issues/12), the storage-format test, was put in M1 rather than M0, because you can't test a file format that doesn't exist yet.
- The order was set with real dependencies: the commands wait on [#6](https://github.com/nathanpond/n8sdlc-live-test/issues/6).
- Nothing was created until the plan was approved.

---

## 4. Build it: `/n8-exec *`

**Fully unattended, with zero questions asked.**

| Milestone | Pull request | Result |
|---|---|---|
| M0 | [PR #15](https://github.com/nathanpond/n8sdlc-live-test/pull/15) | CI, the rule-enforcing tests, and a release process |
| M1 | [PR #16](https://github.com/nathanpond/n8sdlc-live-test/pull/16) | All four commands, 58 tests passing |

**Worth noticing:**
- **Things were proven, not assumed.** A test PR was deliberately made to fail, to show the "warnings fail the build" rule works. A test release was published, then cleaned up.
- **One unexpected problem** came up: the file that records exact dependency versions (the *lockfile*) was out of date. It was inside the story's scope, so it was fixed on the spot and logged, rather than treated as a blocker.
- **Milestones were left open.** Building doesn't get to declare "done".

---

## 5. Check it: `/n8-verify M0,M1 --auto`

**Result:** everything verified, and not by taking anyone's word for it.

- The dependency rule was **tripped on purpose** (a dependency added, the test failed, the dependency removed).
- CI's history was **re-checked on GitHub**, not trusted from comments.
- Every command was **run for real**, including edge cases like "delete the highest number, then add one: the number must never be reused".

**Then:** both milestones and both epics were closed. It suggested a release, but didn't make one.

---

## 6. Sweep it: `/n8-audit`

**Found three real bugs**, in code that had *just passed* verification:
- [#17](https://github.com/nathanpond/n8sdlc-live-test/issues/17): a damaged bookmarks file crashed the app, and bookmark numbers could be reused
- [#18](https://github.com/nathanpond/n8sdlc-live-test/issues/18): a failed save showed a raw technical error
- [#19](https://github.com/nathanpond/n8sdlc-live-test/issues/19): a saved link could smuggle control codes into your terminal

**Then:**
- The three findings were filed into M2, the Audit milestone, as work to build.
- `/n8-exec M2` fixed all three, each with a test that reproduces the problem ([PR #20](https://github.com/nathanpond/n8sdlc-live-test/pull/20)). Tests went from 58 to 65.
- `/n8-verify M2` closed the milestone.

**Why it matters:** story-by-story checking and a whole-codebase sweep catch different things. You need both.

---

## 7. Ship it: `/n8-release`

**Checked first:** every milestone verified, CI green, and no open bugs.

**Result:** [**v0.1.0**](https://github.com/nathanpond/n8sdlc-live-test/releases/tag/v0.1.0), with release notes and a downloadable build.

**Worth noticing:** M0 had already set up "a tag creates the release", so `/n8-release` pushed the tag and checked the result instead of duplicating that work.

The project's own [wiki](https://github.com/nathanpond/n8sdlc-live-test/wiki) was then updated by `/n8-wiki`. Its "known limitations" section names open problems instead of hiding them.

---

## Epilogue: when the plan goes stale

A second test project, [noteapi](https://github.com/nathanpond/n8sdlc-replan-test), tested what every real project runs into.

1. **The plan:** four milestones, two of them built.
2. **The change:** outside the workflow, an ordinary session was asked to switch storage from a JSON file to SQLite ([PR #26](https://github.com/nathanpond/n8sdlc-replan-test/pull/26)).
3. **Captured:** that session, knowing nothing about any test, logged the change and told its user to run `/n8-replan`.
4. **Repaired:** `/n8-replan` then:
   - rewrote six stories for SQLite
   - rewrote one subtask
   - closed [#15](https://github.com/nathanpond/n8sdlc-replan-test/issues/15), whose work the switch had already done
   - caught an out-of-date milestone description the log had missed

   Every change was approved first, and every touched issue got an explanatory comment.

**Why it matters:** capture → detect → repair → continue is the difference between a plan that survives a real project and one that quietly becomes fiction.

---

## What's different today

The run above used version 0.1.0. The overall shape is the same, but a run today would also:
- **Ask more before planning:** the roadmap goes one topic at a time, and planning adds outcomes, two rounds of questions and a fresh-agent check (0.4.0, 0.7.0).
- **End each step with a `➡ Next:` line** (0.5.0).
- **Look up current tool versions** instead of writing them from memory (0.6.0).
- **Skip or shrink M0 and CI** for a project that already has them (0.7.0). This was tried on this same repo, without changing anything:
  - It checked 13 parts of the existing setup, such as the release process and the checks every PR must pass ([delivery baseline](Glossary#delivery)).
  - 10 were already proven to work.
  - So a new cycle would get just **one** setup milestone, covering the 2 real gaps.
  - The last item, a test for a new feature, goes with that feature instead.
