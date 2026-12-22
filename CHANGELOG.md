# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.13.0] - 2026-12-22

### Changed

- The agents follow Anthropic's docs for the Claude 5.6 models. `tradecraft:reviewer` runs at `medium` instead of `high`, and `tradecraft:oracle` on Opus at `xhigh` instead of Fable at `high`. `tradecraft:deep-reasoner` stays at `high`. Both Opus workers sit above the documented starting level on purpose, so that each thinks harder than a lead at `medium`. In 96 recorded review runs no dearer setting found a bug that Sonnet at `medium` missed; `docs/pr-review-research.md` section 26 has the numbers and `docs/orchestration-best-practices.md` section 3 the sources.
- `deep-reasoner` has a read-only tool list instead of a list of banned tools, so it no longer inherits the session's MCP tools.
- `/tradecraft:pr-review` no longer lowers severity for a rare trigger, so such a defect can now block. The verifier searches the code freely; the limit of one covers test runs only.
- `/tradecraft:pr-review-watch` prints `capped` for a review cut by its timeout or budget, prints the review's `Residual risk:` line, and denies the plain commit, push and merge commands.
- No agent can start subagents of its own: `implementer` and `qa-runner` disallow the `Agent` tool, and the other four do not list it. Claude Code lets a subagent start its own by default.
- `/tradecraft:lead` can give Codex a writing phase when the user asks for it; an opinion from Codex stays read-only.
- `/tradecraft:lead` opens with the test for delegating a phase instead of a blanket order to delegate, keeps a chain of dependent steps that fits in one context with one worker, and checks a worker's warning instead of obeying it.
- `docs/orchestration-best-practices.md` drops the "stop at `high`" rule, drops the comparison with Claude Code's deprecated advisor, and explains from the docs why `Explore` does not run on Haiku.

### Fixed

- `/tradecraft:pr-review-watch` with a clone root as its argument used that root as the directory of every review instead of the PR's clone: Claude Code replaced `$0` in the skill with the argument.
- A worktree left by a killed review no longer blocks the next review of the same PR.

## [0.12.0] - 2026-12-21

### Changed

- `/tradecraft:pr-review` approves, and dismisses its own stale change request, while auto-merge is on; before, a clean review posted COMMENT with `Approval withheld: auto-merge is on.` Only a person with write access can enable auto-merge, so the merge was already asked for. `docs/pr-review-research.md` section 25 has the sources.

## [0.11.2] - 2026-12-09

### Fixed

- `/tradecraft:lead` and `/tradecraft:pr-review` said `Explore` inherits the main model as the reason for banning it. In a recorded run it used Opus under a Fable session with `CLAUDE_CODE_SUBAGENT_MODEL=sonnet`, neither the session's model nor the variable's. The ban stands; the reason is now that `tradecraft:scout` is pinned to Haiku, and `docs/orchestration-best-practices.md` section 12 records the run.

## [0.11.1] - 2026-11-26

### Fixed

- `/tradecraft:pr-review --publish` dismisses its own earlier REQUEST_CHANGES when a re-review ends in COMMENT, no earlier finding at MEDIUM or above is still open, no `[Optional]` finding is HIGH or BLOCKER and auto-merge is off; before, the PR stayed blocked under a body that said `Mergeable`. When the change request is kept or GitHub refuses the dismissal, the body opens with `Change request from <sha> still stands: <reason>.`, and the final output gains a `Change request:` line.
- `/tradecraft:pr-review` opens a LOW-only COMMENT on the high-risk tier with `Approval withheld: high-risk tier.`, and the withheld-approval line names every reason that holds, with the severity of an `[Optional]` finding that blocks the approval.

## [0.11.0] - 2026-11-25

### Added

- `/tradecraft:pr-review` carries a failures table: a named failure, how it shows and what to do, for the `gh` login error, the rate limit, a PR with no CI checks and Codex without credits. `/tradecraft:pr-review-watch` carries one for the `gh` login error and the rate limit. The rate limit row names the resource that ran out.

### Changed

- `/tradecraft:pr-review` runs a test from the PR only when the PR is not from a fork; a fork PR gets no test run in either mode, every worker brief says `Test runs: not allowed (fork PR)`, the review body says `Tests not run: fork PR.` and `Residual risk` says `tests not run: fork PR`.
- `/tradecraft:pr-review` withholds an approval on a fork PR when a HIGH or BLOCKER candidate stayed PLAUSIBLE only because the test run was withheld, with `Approval withheld: tests not run on a fork PR.`
- `/tradecraft:pr-review` adds its worktrees with the clone's git hooks off, so a `post-checkout` hook cannot run the PR's code, and hands workers the worktree's absolute path instead of `$TMPDIR`, which differs inside and outside the sandbox.
- `/tradecraft:pr-review` withholds an approval while auto-merge is on, with `Approval withheld: auto-merge is on.`
- `/tradecraft:pr-review-watch` appends cost, lead turns and minutes to each PR's line in the batch report.
- `/tradecraft:lead` worker reports gain a `Friction` field, and the final synthesis lists each one under Found.

## [0.10.2] - 2026-11-24

### Fixed

- `/tradecraft:pr-review-watch` reads the `Mode:` line of a result, which its `not posted` report line needs; the 0.10.1 text read only the three summary lines.

## [0.10.1] - 2026-11-24

### Fixed

- `/tradecraft:pr-review-watch` starts each review with `CLAUDE_CODE_PRINT_BG_WAIT_CEILING_MS=0`, so a headless review is no longer stopped ten minutes after its lead's last turn while the finders still run.
- `/tradecraft:pr-review-watch` caps a review at 25 USD and 90 minutes instead of 10 USD and 60 minutes; the old cap ran out before the verifier on high-risk PRs, and the review posted nothing.
- `/tradecraft:pr-review-watch` reports a review that posted nothing as `not posted` with its `Mode:` line, instead of a line that reads like a finished review.
- `/tradecraft:pr-review` no longer rests on finders running in the foreground, a rule a headless run on 0.10.0 did not keep; the lead waits for every finder's completion notice before the verifier.

## [0.10.0] - 2026-11-18

### Changed

- `/tradecraft:lead` asks before a push, delete or other outward action only when the user's own instructions do not already authorize it.
- `/tradecraft:lead` fills "Blocked on me" with only what the user alone can do, and writes "Nothing" when that is empty.
- `/tradecraft:lead` treats the newest user message as the scope after compaction instead of restarting from its arguments.
- `/tradecraft:lead` briefs one `tradecraft:qa-runner` run per flow, resumes a worker at most three times, runs no gate or polling loop in its own background, and tells workers to wait for what they start and report once.

### Fixed

- `/tradecraft:pr-review` runs its finders in the foreground, so a headless review no longer ends before they report.

## [0.9.0] - 2026-11-17

### Changed

- `/tradecraft:pr-review` approves a PR whose only confirmed findings are LOW, posting them as inline comments, except on the high-risk tier.
- `/tradecraft:pr-review` withholds any APPROVE, posting COMMENT with the reason, when a check has failed, the PR has merge conflicts, or an `[Optional]` finding is MEDIUM or above.

## [0.8.0] - 2026-11-17

### Changed

- `/tradecraft:lead` ends a task that changes a running app's behavior with one `tradecraft:qa-runner` run against the app, and names the repository's `verify` skill in the brief when there is one.
- `tradecraft:qa-runner` opens its own Chrome tab group and closes the tabs it created.

### Fixed

- `/tradecraft:pr-review` reads `REVIEW.md`, `CLAUDE.md`, `AGENTS.md`, and `CONTRIBUTING.md` at the base commit, so a PR cannot change the rules it is reviewed against.

## [0.7.0] - 2026-11-10

### Changed

- `/tradecraft:lead` sends two more questions to `tradecraft:oracle` without waiting for two failures: the plan for a major architecture, migration, or performance change, and a question `tradecraft:deep-reasoner` could not settle.
- The orchestration rules cite Anthropic's guidance for Fable 5.2, Opus 5.5, Sonnet 5.5, and Haiku 5.5: the escalation order, no effort above `high`, fast mode off for delegated runs, and model and effort chosen when a task starts.

## [0.6.0] - 2026-11-08

### Added

- A `prompts/` library of standalone prompts, starting with one that finds implicit state machines.

## [0.5.0] - 2026-11-07

### Added

- Plugin manifests, so the repo installs in one command and updates with `/plugin update`.
- An MIT license, a contributing guide, this changelog, and a `.gitignore`.
- A six-part brief and a return format for the `/tradecraft:pr-review` verifier.
- README sections for install, prerequisites, state locations, and headless use.
- A social preview card for the GitHub repository page, in the same palette as the flowcharts.

### Changed

- The repository is renamed from agent-playbook to claude-code-tradecraft.
- The repo ships as the `tradecraft` plugin. Commands are now `/tradecraft:lead`, `/tradecraft:pr-review`, and `/tradecraft:pr-review-watch`, and agents are `tradecraft:<name>`. This is a breaking change: the bare names no longer exist.
- Slash commands moved from `commands/<name>.md` to `skills/<name>/SKILL.md`.
- `deep-reasoner` can no longer edit files.
- `reviewer` may copy tests into a throwaway worktree that the brief names.
- The `oracle` description now opens with "Use when".
- The retry rule names the stronger worker.
- The review event for a MEDIUM finding follows the submission policy, so a MEDIUM whose impact blocks merge can request changes.
- From the third review round, a round whose only confirmed findings are LOW posts a comment review with their count instead of approving.
- The review event is defined once, in the submission policy section.
- The finder brief uses the shared brief vocabulary and the bare status token.
- The research doc marks superseded gates and records limits that were set without a measurement.
- The flowcharts are redrawn in a new palette, saved as the `tradecraft` diagram-design profile, with the accent on one step each and the full command names in the watcher flow.
- Flowcharts and docs are ASCII only, and the review flow label shows both PLAUSIBLE thresholds.

### Fixed

- The watcher lock failed on a fresh machine because its parent directory did not exist.
- Two PRs with the same number in different repositories shared one worktree path.
- A dry-run exception in the eligibility check could never apply and is removed.
- Three cross-references in the review skill pointed at the wrong section.
- The trivial review tier had nobody to issue a verdict.
- The research doc's line limits were off by one against the skill.
- Two non-ASCII multiplication signs are replaced.

## [0.4.0] - 2026-11-05

### Added

- `/pr-review-watch`: one pass finds open PRs that requested your review and runs `/pr-review --publish` on each in its own headless `claude -p` session, three at a time.
- Clone roots come from the arguments or from `~/.config/pr-review-watch/roots`.
- Flowcharts for `/pr-review` and `/pr-review-watch`, and a `CLAUDE.md` for contributors.
- `/pr-review` posts comments in a fixed shape (Trigger, Effect, Checked), reads from a detached worktree at the head commit, and fetches `pull/<n>/head` so fork PRs work.

### Changed

- The watcher reviews only requests made in the last 24 hours, checks live PR state because the search index lags on merges, and makes one review attempt per PR head.
- `/pr-review` derives the review event from the findings at publish time.
- A re-review covers only the commits the author added since the last reviewed head. A rebase or a merge of the base no longer reopens reviewed code. From the third review only MEDIUM and above post.
- `/lead` allows ten workers in parallel.
- On a disputed verdict, `/lead` and `/pr-review` ask Codex through the plugin's companion script instead of `/codex:rescue`.
- A run with an unfinished phase publishes nothing, and one request creates the review and its comments together.

### Fixed

- A bare watcher run skipped every PR as "no local clone" and then reported that no requests were found.
- A watcher pass no longer picks up an old review request on a PR that got a comment today.
- `/pr-review` retries a fetch once when another review of the same clone holds a ref lock.

## [0.3.0] - 2026-10-26

### Added

- `/pr-review` reads `REVIEW.md` for ignored paths, priorities, and nitpick limits.
- `/pr-review` narrows later review rounds to CONFIRMED findings, asks the author to re-evaluate the approach, and treats threads the author resolved as final. With `--publish` it resolves its own threads.
- Triage of CI workflows, release, deploy, and auto-update code as high-risk.

### Fixed

- Posted comments rendered as plain text. They now keep the blank lines GitHub needs around `<details>`, bold the severity title, and quote evidence in a language-tagged fence.

## [0.2.0] - 2026-10-21

### Added

- The `oracle` agent: a one-shot, read-only escalation on Fable at high effort.
- The `reviewer` agent: read-only, for the find and verify phases.
- The `/lead` flow diagram in the README.
- Token-test findings on delegation, briefs, and clearing history in the docs.
- `/pr-review` checks fix PRs at the base commit and reports sibling defects.
- Incremental re-reviews and a cached brief prefix shared by parallel agents.

### Changed

- `/lead`, the agents, and `/pr-review` are rewritten and tightened against the docs.
- `/pr-review` drops private rule files when it reviews someone else's PR.
- `/pr-review` posts PLAUSIBLE items inline as `[Optional]` and uses an empty body for an approval.

### Removed

- An environment-specific `gh` note.

## [0.1.0] - 2026-10-15

### Added

- `/lead`, a delegation-first command, with the agent roster and the orchestration best practices doc.
- `/pr-review`, a review that splits recall-biased finders from a precision-biased verifier and widens the scope of what it examines.

### Changed

- `/pr-review` scores confidence on whether the defect exists, and posts CONFIRMED findings at every severity.
- High-confidence PLAUSIBLE items appear in the review body, and a gap between what is shown and what is executed rates MEDIUM.

[Unreleased]: https://github.com/kchojn/claude-code-tradecraft/compare/v0.13.0...HEAD
[0.13.0]: https://github.com/kchojn/claude-code-tradecraft/compare/v0.12.0...v0.13.0
[0.12.0]: https://github.com/kchojn/claude-code-tradecraft/compare/v0.11.2...v0.12.0
[0.11.2]: https://github.com/kchojn/claude-code-tradecraft/compare/v0.11.1...v0.11.2
[0.11.1]: https://github.com/kchojn/claude-code-tradecraft/compare/v0.11.0...v0.11.1
[0.11.0]: https://github.com/kchojn/claude-code-tradecraft/compare/v0.10.2...v0.11.0
[0.10.2]: https://github.com/kchojn/claude-code-tradecraft/compare/v0.10.1...v0.10.2
[0.10.1]: https://github.com/kchojn/claude-code-tradecraft/compare/v0.10.0...v0.10.1
[0.10.0]: https://github.com/kchojn/claude-code-tradecraft/compare/v0.9.0...v0.10.0
[0.9.0]: https://github.com/kchojn/claude-code-tradecraft/compare/v0.8.0...v0.9.0
[0.8.0]: https://github.com/kchojn/claude-code-tradecraft/compare/v0.7.0...v0.8.0
[0.7.0]: https://github.com/kchojn/claude-code-tradecraft/compare/v0.6.0...v0.7.0
[0.6.0]: https://github.com/kchojn/claude-code-tradecraft/compare/v0.5.0...v0.6.0
[0.5.0]: https://github.com/kchojn/claude-code-tradecraft/compare/v0.4.0...v0.5.0
[0.4.0]: https://github.com/kchojn/claude-code-tradecraft/compare/v0.3.0...v0.4.0
[0.3.0]: https://github.com/kchojn/claude-code-tradecraft/compare/v0.2.0...v0.3.0
[0.2.0]: https://github.com/kchojn/claude-code-tradecraft/compare/v0.1.0...v0.2.0
[0.1.0]: https://github.com/kchojn/claude-code-tradecraft/releases/tag/v0.1.0
