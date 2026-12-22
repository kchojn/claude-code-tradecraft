# claude-code-tradecraft

A Claude Code plugin for two groups:

- People who want long tasks run by cheaper models under one lead.
- Maintainers who want a PR review that posts only verified defects.

It has three skills (`/tradecraft:lead`, `/tradecraft:pr-review`, `/tradecraft:pr-review-watch`) and six model-routed subagents.

Every rule in them traces to a cited source or a recorded run, or is listed as unmeasured in `docs/pr-review-research.md` section 17.

## Install

```
/plugin install tradecraft --marketplace kchojn/claude-code-tradecraft
```

The two-step form works on older versions of Claude Code:

```
/plugin marketplace add kchojn/claude-code-tradecraft
/plugin install tradecraft@claude-code-tradecraft
```

Update with `/plugin update tradecraft@claude-code-tradecraft`. Remove with `/plugin uninstall tradecraft@claude-code-tradecraft`.

Prerequisites:

- Claude Code 2.1.275 or later for the one-step install. The agents use `omitClaudeMd`, which needs 2.1.271 or later.
- `git`, `jq`, and `gh`. `gh` must be authenticated with access to the repositories you review.
- On macOS, GNU coreutils for `timeout`. The watcher uses it.
- Optional: the OpenAI Codex plugin for Claude Code, for the disputed-verdict escalation.

## Quick start

1. Dry-run a review from a local clone of the PR's repository. It prints findings and touches nothing on GitHub:

   ```
   /tradecraft:pr-review <PR>
   ```

2. Hand a task to the lead. It splits the task into phases and delegates each to a worker:

   ```
   /tradecraft:lead <task>
   ```

3. Review PRs on a timer. Each pass publishes a review on every PR that requested your review, and needs your clone roots first (see the watcher section below):

   ```
   /loop 15m /tradecraft:pr-review-watch
   ```

## What you get

| Command | What it does |
|---------|--------------|
| `/tradecraft:lead <task>` | Runs a task as bounded phases, delegating each to a worker on the cheapest model that can do it. |
| `/tradecraft:pr-review <PR>` | Reviews a PR with finders and a verifier. Dry run by default. |
| `/tradecraft:pr-review-watch [clone root]...` | One pass of a watcher that reviews PRs that requested your review. |

| Agent | Model | Effort | Access | Role |
|-------|-------|--------|--------|------|
| `tradecraft:scout` | haiku | medium | read-only, no CLAUDE.md, 40 turns | Finds files and symbols, reads logs, runs existing checks. |
| `tradecraft:qa-runner` | haiku | high | no edits, no CLAUDE.md, 80 turns | Runs manual and end-to-end steps, reports pass/fail. |
| `tradecraft:implementer` | sonnet | medium | writes | Writes code from a spec and runs the existing checks. |
| `tradecraft:reviewer` | sonnet | medium | read-only, no CLAUDE.md | Finds or verifies defects with `file:line` evidence. |
| `tradecraft:deep-reasoner` | opus | high | no edits | Designs and debugs by reading code. |
| `tradecraft:oracle` | opus | xhigh | read-only | One decision call. |

`tradecraft:oracle` takes a major design, a question `tradecraft:deep-reasoner` could not settle, or a phase that failed twice.

Models and efforts follow Anthropic's docs for the Claude 5.6 models, with two deliberate steps above the documented starting level: `tradecraft:deep-reasoner` at `high` and `tradecraft:oracle` at `xhigh`, so that each thinks harder than a lead at `medium`. Run the lead session itself on Opus at `medium`; pick Fable with `/model fable` for a lead that runs many agents for hours. `docs/orchestration-best-practices.md` section 3 has the sources, and `docs/pr-review-research.md` section 26 the runs behind the review settings.

Commands never pass `model`; the agent's frontmatter decides. The one exception is `model: opus` to retry a failed implementer phase.

## How /tradecraft:lead runs

![The /tradecraft:lead orchestration flow](docs/lead-flow.svg)

Work goes one of three ways:

- Trivial work stays with the lead.
- Work of size S goes to one worker with a minimal brief and no phases.
- Everything else runs as bounded phases: define the phase, delegate it to one worker, and check the report against "done when".

When a phase fails:

- It retries on the same worker or a stronger one.
- A second failure goes once to `tradecraft:oracle`. So do the plan for a major architecture, migration, or performance change, and a question `tradecraft:deep-reasoner` could not settle.
- A disputed verdict can go to the Codex companion script when the OpenAI Codex plugin is installed. Codex writes code only when you ask for it.

Limits and reports:

- At most ten workers run in parallel, and a worker is resumed at most three times.
- The lead asks before a push or another outward action only when the user's instructions do not already authorize it.
- The lead runs no gate or polling loop in its own background.
- A worker report opens with `DONE`, `DONE_WITH_CONCERNS`, `NEEDS_CONTEXT`, or `BLOCKED`.
- A worker report has a Friction field for a tool, flag or doc that did not behave as documented; the lead lists each one under Found.
- The final synthesis ends with Blocked on me, which lists only what the user alone can do, then Changed and Found.

## How /tradecraft:pr-review runs

![The /tradecraft:pr-review flow](docs/pr-review-flow.svg)

Usage:

```
/tradecraft:pr-review <PR number, URL, or branch> [--publish] [--deep] [--focus <text>]
```

Run it from a local clone of the PR's repository. It adds a detached worktree at the head commit under `$TMPDIR`, with the clone's git hooks off, and gives the workers its absolute path.

- `--publish` posts one GitHub review with the inline comments. Without it the run prints findings and dropped candidates and touches nothing on GitHub.
- `--deep` forces the high-risk tier.
- `--focus <text>` points the finders at a topic.

Headless, the same command runs under `claude -p`. The watcher starts its reviews this way:

```sh
CLAUDE_CODE_PRINT_BG_WAIT_CEILING_MS=0 claude -p "/tradecraft:pr-review <url>"
CLAUDE_CODE_PRINT_BG_WAIT_CEILING_MS=0 claude -p "/tradecraft:pr-review <url> --publish"
```

The variable matters: finders and the verifier run as background subagents, and without it `claude -p` stops them after ten minutes of idle waiting and exits with nothing posted. Put a `timeout` around the run, as the watcher does.

### Tiers

The lead sorts the PR into a tier:

| Tier | Who reviews |
|------|-------------|
| Trivial | The lead. |
| Normal | One recall-biased finder. |
| High-risk | Two finders, the second reading the files in reverse order, and one verifier on `tradecraft:deep-reasoner`. |
| Large | One finder per subsystem. |

The verifier starts only when every finder has reported.

One precision-biased verifier tries to disprove each candidate and must cite `file:line`. Verdicts are CONFIRMED, PLAUSIBLE, or REFUTED. Confidence (does the defect exist) is kept apart from severity (does it block).

### What gets posted

- A CONFIRMED finding posts at any severity.
- A PLAUSIBLE finding posts as `[Optional]` at confidence 70 or more, or at confidence 60 or more when its severity is MEDIUM or higher.
- From the third round only MEDIUM and above post.

A review runs a test from the PR only when the PR is not from a fork. A branch in the repository can only be pushed by someone the repository gave write access, and the review trusts the repository's writers. A fork PR is code from anyone, and a test run executes it on your machine under your credentials; the verdict then rests on reading, the workers are told `Test runs: not allowed (fork PR)`, the review body says `Tests not run: fork PR.`, and `Residual risk` says `tests not run: fork PR`.

A re-review covers only the commits the author added since the last reviewed head, so a rebase or a merge of the base does not reopen reviewed code.

### Review event

| Case | Event |
|------|-------|
| HIGH or BLOCKER | REQUEST_CHANGES |
| MEDIUM | COMMENT |
| MEDIUM whose impact blocks merge | REQUEST_CHANGES |
| Nothing confirmed, or only LOW | APPROVE |
| LOW only, on the high-risk tier | COMMENT, opening with `Approval withheld: high-risk tier.` |

An APPROVE turns into COMMENT, with a one-line reason, when any of these holds:

- A check has failed.
- The PR has merge conflicts.
- An `[Optional]` finding is MEDIUM or above.
- The PR is from a fork and a HIGH or BLOCKER candidate stayed PLAUSIBLE only because the test run was withheld (`tests not run on a fork PR`).

GitHub keeps an earlier REQUEST_CHANGES from the same account in force after a COMMENT or a push. When a re-review ends in COMMENT, the command dismisses its own change request before it posts, unless an earlier finding at MEDIUM or above is still open or an `[Optional]` finding is HIGH or BLOCKER. When it keeps the change request, or GitHub refuses the dismissal, the review body opens with `Change request from <sha> still stands: <reason>.`

## How /tradecraft:pr-review-watch runs

![The /tradecraft:pr-review-watch flow](docs/pr-review-watch-flow.svg)

One pass:

1. Finds open, non-draft PRs that requested your review in the last 24 hours.
2. Skips PRs already reviewed at their head commit and PRs with a result file for that head.
3. Finds the local clone under your roots. It never clones.
4. Runs one `claude -p "/tradecraft:pr-review <url> --publish"` per PR, three at a time, in a background batch.

Each review is capped at 90 minutes and 25 USD. The batch report ends each PR's line with the review's cost, lead turns and minutes. A review that posted nothing shows up as `not posted`; one cut by a cap shows up as `capped` with the reason. Delete its result file to let the next pass try that head again.

Run it on a timer with `/loop 15m /tradecraft:pr-review-watch`. A `/loop` expires after seven days and must be started again.

Roots come from the arguments or from `~/.config/pr-review-watch/roots`, one directory per line, `~` allowed. That file does not exist until you write it.

### Where its state lives

- `~/.cache/pr-review-watch/lock` exists while a batch runs.
- `~/.cache/pr-review-watch/results/<owner>/<repo>/<number>-<head7>.json` and `.err` hold the one attempt at that head.
- To retry a PR at the same head, delete its result file.

## Layout

| Path | Contents |
|------|----------|
| `skills/lead/SKILL.md` | The `/tradecraft:lead` command. |
| `skills/pr-review/SKILL.md` | The `/tradecraft:pr-review` command. |
| `skills/pr-review-watch/SKILL.md` | The `/tradecraft:pr-review-watch` command. |
| `agents/` | The six subagent definitions. |
| `docs/orchestration-best-practices.md` | Sourced rules behind `/tradecraft:lead` and the agents. |
| `docs/pr-review-research.md` | What published review systems do, what `/tradecraft:pr-review` adopts, recorded runs. |
| `docs/lead-review.md` | Each practice mapped to the line in the lead skill that implements it. |
| `docs/*-flow.html`, `docs/*-flow.svg` | The three flowcharts above. The HTML is the source. |
| `docs/social-preview.html`, `docs/social-preview.png` | The GitHub social preview card and its 1280x640 export. |
| `prompts/` | Prompts worth keeping, to paste into a session. Not loaded by the plugin. |
| `.claude-plugin/` | The plugin and marketplace manifests. |
| `CHANGELOG.md`, `CONTRIBUTING.md`, `LICENSE` | Release notes, how to contribute, and the license. |

## Why these rules

Prompt rules drift when nobody can say where they came from. Here each rule sits in a doc with its source: an official reference, a published system, or a measured run.

- The rules set without a source are listed in `docs/pr-review-research.md` section 17.
- `docs/orchestration-best-practices.md` holds the rules for delegation, model routing, and briefs.
- `docs/pr-review-research.md` holds what published review systems do and what the real runs showed.

A skill changes only after its rule changes in the doc.

## Contributing

See `CONTRIBUTING.md`.

## License

MIT. See `LICENSE`.
