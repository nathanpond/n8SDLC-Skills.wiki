# Walkthrough: Zero to Release

This isn't a hypothetical — it's the record of a real run, on `0.1.0`. Planning has since gained the outcomes list, the two-round interrogation and the executor simulation (`0.4.0`), so a run today asks more before it creates anything; the shape of the pipeline below is unchanged. During live testing, the entire workflow was executed on a throwaway project, and everything below links to the actual issues, pull requests, and release it produced in [nathanpond/n8sdlc-live-test](https://github.com/nathanpond/n8sdlc-live-test). (A second repo, [n8sdlc-replan-test](https://github.com/nathanpond/n8sdlc-replan-test), exercised the drift-repair loop — that story is at the end.)

The project: **linkring**, a deliberately tiny zero-runtime-dependency TypeScript CLI that manages a bookmarks file. Small on purpose — the workflow, not the app, was the point.

## 1. `/n8-init`

Starting from an empty folder and a freshly created empty GitHub repo, init scaffolded the TypeScript CLI (tsc, vitest, eslint with `--max-warnings 0`), initialized git, wired the remote, created the label set plus `area:cli/ci/docs`, installed typed issue forms, enabled the security features (Dependabot, CodeQL, secret scanning, private vulnerability reporting, a PR-required ruleset on `main`), wrote `.n8/` and the CLAUDE.md section, and pushed. One thing needed a human: GitHub wikis only come into existence when a first page is saved in the web UI — there is no API for it — so init reported that as a pending manual step rather than pretending.

## 2. `/n8-roadmap`

The project description went in; epics [#1 (Infrastructure & CI)](https://github.com/nathanpond/n8sdlc-live-test/issues/1) and [#2 (Core bookmark commands)](https://github.com/nathanpond/n8sdlc-live-test/issues/2) came out, along with three milestones: `M0: Infrastructure & CI`, `M1: Core commands`, and `M2: Audit` (always last, deliberately storyless). Three project invariants were recorded: zero runtime dependencies, warnings-fail-CI, and a versioned storage format that never breaks reading older files — each destined for an executable guard.

## 3. `/n8-plan *`

Planning interrogated both milestones and produced nine issues — every story with testable AC, a must-haves contract, a test plan, and (for the four user-facing commands) a Demo script. Highlights: [#5](https://github.com/nathanpond/n8sdlc-live-test/issues/5) is the zero-dependencies invariant guard as a test; [#12](https://github.com/nathanpond/n8sdlc-live-test/issues/12) is the storage-format compat guard, placed in M1 rather than M0 because you can't freeze a fixture of a format that doesn't exist yet. Dependencies were wired (`#7` blocked by `#4`; the M1 commands blocked by [#6](https://github.com/nathanpond/n8sdlc-live-test/issues/6)), and the breakdown was presented for approval before anything was created.

## 4. `/n8-exec *`

Fully autonomous — zero questions asked. M0 landed via [PR #15](https://github.com/nathanpond/n8sdlc-live-test/pull/15): the CI workflow, the invariant guards, and a tag-triggered release path, each *proven* rather than assumed (a scratch PR was deliberately made red to demonstrate the warning gate, then green; a test tag produced a real release with a downloadable artifact, then was cleaned up). M1 landed via [PR #16](https://github.com/nathanpond/n8sdlc-live-test/pull/16): all four commands, 58 tests passing. One genuine blocker appeared mid-run — a lockfile out of sync with `package.json` — and was fixed inline under the deviation rulebook (Rule 3: fix blockers) and logged. Every story got its plan-comment before code, `Refs #N` commits, and an evidence-bearing completion comment; the milestones were left open, because execution doesn't get to declare done.

## 5. `/n8-verify M0,M1 --auto`

The skeptical pass. Both milestones came back with all-VERIFIED truth tables, but not by taking anyone's word: the invariant guard was re-tripped live (a dependency added → test failed → removed), CI's red/green history was re-confirmed as API facts rather than trusted from comments, and every command was exercised against the built binary — including checks like "delete the highest id, then add: the id is never reused" and byte-identical stores after rejected writes. Verification closed both milestones and both epics, and suggested `/n8-release` — which waited, because verification doesn't ship things.

## 6. `/n8-audit`

Security and stability passes over the freshly verified code found **three real bugs** — [#17](https://github.com/nathanpond/n8sdlc-live-test/issues/17) (malformed store entries crash with a raw TypeError, and ids can be reissued), [#18](https://github.com/nathanpond/n8sdlc-live-test/issues/18) (write failures escape as raw stack traces), and [#19](https://github.com/nathanpond/n8sdlc-live-test/issues/19) (stored URLs can carry terminal escape sequences to your terminal via `list`). That code had just passed verification — which is exactly why the audit layer exists: a story-by-story lens can't see cross-cutting classes of problem. Each finding was filed with a severity label and a fingerprint (so future audits dedupe against it), then `/n8-exec M2` fixed all three with attack-as-test regressions ([PR #20](https://github.com/nathanpond/n8sdlc-live-test/pull/20), 58 → 65 tests), and `/n8-verify M2` closed the milestone.

## 7. `/n8-release`

Preconditions all green (every milestone verified-closed, CI green on the target SHA, no open bugs), version confirmed, tag pushed — and because M0 had wired release creation into the tag workflow itself, the skill's job was to push the tag and verify the workflow's work rather than colliding with it. The result: [**v0.1.0**](https://github.com/nathanpond/n8sdlc-live-test/releases/tag/v0.1.0), notes generated from the merged PR titles, artifact attached.

The project's own [wiki](https://github.com/nathanpond/n8sdlc-live-test/wiki) was then reconciled by `/n8-wiki` — worth a look as an example of the honest voice: the Home page's "known limitations" section names the open issues instead of hiding them.

## Epilogue: when the plan goes stale

The second test repo tells the part every real project hits. [noteapi](https://github.com/nathanpond/n8sdlc-replan-test) was planned across four milestones, two were executed — and then, outside the workflow entirely, an ordinary session was asked to swap storage from a JSON file to SQLite ([PR #26](https://github.com/nathanpond/n8sdlc-replan-test/pull/26)). The CLAUDE.md instruction init had installed did its job: that session, knowing nothing about any test, appended a drift-ledger entry naming the change and the milestones it likely affected, and told its user to run `/n8-replan`.

Replan then gathered its three evidence sources and repaired the plan: six stories' acceptance criteria rewritten for the SQLite reality, one subtask rewritten and retitled, and one ([#15](https://github.com/nathanpond/n8sdlc-replan-test/issues/15)) closed outright because the swap's migration code had already absorbed its work — every change proposed for approval first, every touched issue carrying an audit-trail comment. It also caught staleness the ledger entry had missed, in the Audit milestone's description. The drift warning cleared, and the next `/n8-stat` pointed at the newly trustworthy plan.

That loop — capture, detect, repair, continue — is the difference between a plan that survives a real project and one that silently becomes fiction.
