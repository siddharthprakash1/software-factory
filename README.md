<div align="center">

# Software Factory

**Label a GitHub issue. Get back a tested, reviewed pull request.**

A small, readable loop of AI agents (Claude Code) that takes an issue from triage to pull request,<br>
checks that its tests mean something, logs what every step cost, and takes direction from your comments.

[![Tests](https://github.com/siddharthprakash1/software-factory/actions/workflows/test.yml/badge.svg)](https://github.com/siddharthprakash1/software-factory/actions/workflows/test.yml)
![Dependencies: none](https://img.shields.io/badge/dependencies-none-388bfd)
[![License: MIT](https://img.shields.io/badge/license-MIT-3fb950)](LICENSE)
[![Proof: real PRs](https://img.shields.io/badge/proof-real%20pull%20requests-d29922)](docs/proof/README.md)

**[Website](https://siddharthprakash1.github.io/software-factory/)** · **[Quick start](#quick-start)** · **[How it works](#how-it-works)** · **[Proof](docs/proof/README.md)** · **[All features](docs/features.md)**

<a href="docs/proof/video/software-factory-16x9.mp4"><img src="docs/proof/video/poster.jpg" alt="Play the 83-second video: one real issue to merged pull request in 2 minutes 38 seconds" width="85%"></a>

**▶ [Watch the 83-second video](docs/proof/video/software-factory-16x9.mp4)** ([with narration](docs/proof/video/software-factory-16x9-narrated.mp4), [vertical cut](docs/proof/video/software-factory-9x16.mp4))

</div>

## One real run, start to finish

On 26 November 2026 the factory took issue [surety#5](https://github.com/siddharthprakash1/surety/issues/5) on a real Python codebase to pull request [surety#6](https://github.com/siddharthprakash1/surety/pull/6), which the owner then merged.

| Issue to PR | Usage, at API list prices | Model | Where it ran | Tests | Risk |
|---|---|---|---|---|---|
| **2 min 38 s** | **$0.007** | Haiku, every step | Docker sandbox | new tests `2 failed` before the change, `185 passed` after | `risk:low`, [merged](https://github.com/siddharthprakash1/surety/commit/6fecbdaf7a98204506538a7b82f8d82ba15e63f1) |

The usage was drawn from a Claude plan, so nothing was billed separately. Every number links back to a public issue, PR, commit or log in **[docs/proof](docs/proof/README.md)**, together with a plain list of what has not been proven.

## Quick start

You need Node 22+, git, the [`claude` CLI](https://claude.com/claude-code) signed in, and [`gh`](https://cli.github.com) for anything that touches GitHub. There is nothing to install.

```sh
git clone https://github.com/siddharthprakash1/software-factory
cd software-factory
npm run demo
```

`npm run demo` creates two throwaway repositories under `.factory/` and runs a sample issue through the pipeline. Agent calls use your Claude plan or API key; a small issue is a few cents at list prices, and `--variant cheapest` keeps every step on Haiku.

## How it works

<img src="docs/images/pipeline.svg" alt="Pipeline: issue, triage, optional spec, implement in a worktree, guard, verify, fail-to-pass, optional browser check, review, deliver with a risk label, learn. Any failed check sends the change back to implement with the reason; PR comments steer a revision." width="100%">

| Stage | What runs | Outcome |
|---|---|---|
| **Triage** | read-only agent, cheap model | `automate`, `needs_spec` or `park`, plus a complexity rating |
| **Spec** | read-only agent, only when needed | writes a spec, then waits for a person to approve it |
| **Implement** | agent with edit and shell tools, in its own git worktree | model chosen by complexity; the factory commits |
| **Guard** | plain code, no agent | blocks changes to CI config, agent instruction files and protected paths, and deleted, skipped or weakened tests |
| **Verify** | your repo's test commands, no agent | failure output goes back to implement |
| **Fail-to-pass** | plain code, no agent | runs the new tests against the original code; tests that pass there too prove nothing and go back once |
| **Browser check** | optional; an agent uses the running app in a real browser | pass, or problems that go back to implement |
| **Review** | read-only agent that did not write the code | `approve`, or comments that go back to implement |
| **Deliver** | no agent | a pull request that closes the issue, labelled `risk:low`, `medium` or `high` |
| **Learn** | cheap agent, after a run that received feedback | proposes lessons for a person to approve |

## Why you can trust what it delivers

- **Tests must fail first.** New tests are run on the original code. If they pass there too, they prove nothing, and the change goes back.
- **No cheating on tests.** Deleted, skipped or weakened tests are blocked in plain code, not by another agent.
- **Agents run in a sandbox** and **hold no keys**: a throwaway Docker container that sees only the work folder, with no logins. The factory itself pushes and comments.
- **You stay in charge.** Comment on the PR and it revises. Lessons from mistakes reach later runs only after you approve them.
- **Every call has a dollar cap**, and every run logs its cost. `factory metrics` counts what happened after delivery: merged, closed or reverted.
- **Risk labels come from fixed rules**, not an AI. Auto-merge of low-risk PRs is opt-in and off by default.

Details for each, with screenshots, are in **[docs/features.md](docs/features.md)**.

## Use it on your own repository

1. Clone the repository somewhere and add it to `repos` in [`factory.config.mjs`](factory.config.mjs):

   ```js
   myapp: {
     path: '../myapp',
     github: 'you/myapp',
     verify: ['npm test'],
   },
   ```

2. Label an issue `factory`.
3. Start the poller:

   ```sh
   npm run factory -- poll --watch 60
   ```

The factory comments on the issue at every stop: the PR link, the spec to approve, the questions that got it parked, or why it is stuck. To run agents in the Docker sandbox, see [Agents run in a sandbox](docs/features.md#agents-run-in-a-sandbox).

## Commands

| Command | What it does |
|---|---|
| `run <issue> [--repo <name>] [--pr] [--variant <name>]` | Take one issue through the pipeline. The issue is a markdown file, `<repo>#123`, or `gh:owner/repo#123`. `--variant cheapest` uses Haiku for everything with small limits. |
| `poll [--watch <seconds>] [--variant <name>]` | Pick up labelled GitHub issues (several at once), new human comments, and merged or closed PRs. |
| `resume <run-id> [--feedback "..."]` | The local way to comment: answer, approve, unblock or revise a run. |
| `monitor [--repo <name>] [--auto]` | Check repo health and propose issues. `--auto` lets the factory pick them up itself. |
| `eval <suite.json> [--variant a,b]` | Run a suite against named variants from the config and compare them. |
| `replay <run-id> [--variant name]` | Redo a past run's issue from the same commit under a variant. Posts nothing to GitHub. |
| `lessons [repo] [--approve\|--reject]` | Show proposed lessons next to the current ones, or approve or reject them. |
| `retro [--last <n>]` | Count what sent work back across recent runs, and have an agent propose changes to the factory itself. |
| `status [run-id]` | List runs, or show one run's step-by-step log. |
| `metrics` | Delivery and merge rates, cost per delivered change, cost by stage and repo. |
| `dashboard [--serve <port>]` | Write the dashboard, and optionally serve it live. |

Run any of them as `npm run factory -- <command>`.

## Track record so far

As of 26 November 2026, on the factory's own `metrics`: 14 work runs, 71% delivered, 57% delivered without human help, $0.173 of usage per delivered change at API list prices. Of the 3 pull requests a person has decided on, 1 has been merged. That is a small sample, and the proof page says what each run was.

## Tested without spending anything

`npm test` runs the real CLI against a scripted agent and a fake GitHub: 47 tests covering the pipeline, the guards, the fail-to-pass check, lesson approval, agent credentials, risk ratings, auto-merge, merge and revert metrics, the sandbox arguments, comment steering, parked issues, spec approval, the monitor and replay. They need no network and no model calls, and run on Linux and Windows in CI.

## Honest limits

- The sandbox isolates files and credentials, not the network: an agent in it can still send what it reads in the worktree to any host. Point the factory only at repositories and issues you trust.
- With the sandbox off, agents run directly on the machine, isolated only by a git worktree. The browser check always runs outside the sandbox.
- One factory PR has been merged ([surety#6](https://github.com/siddharthprakash1/surety/pull/6)). The other two ([#3](https://github.com/siddharthprakash1/surety/pull/3), [#4](https://github.com/siddharthprakash1/surety/pull/4)) are open and not yet reviewed by a maintainer.
- Auto-merge has been tested only against the fake GitHub. So have replies to parked issues and specs, and the monitor filing issues.
- Not yet exercised at all: the GitHub Actions workflow for target repositories, and non-Claude harnesses.
- The browser check needs the Playwright MCP server available to the `claude` CLI, and has only been tried on a demo page.

## Where this is going

[docs/RESEARCH.md](docs/RESEARCH.md) compares this factory with what Stripe, Spotify, Warp, OpenAI, Anthropic and others describe doing, and lists what to build next. The design follows Zach Lloyd's "The guide to software factories"; the memory loop follows the "knowledge factory" idea from LangChain.

## Contributing

Issues and pull requests are welcome. See [CONTRIBUTING.md](CONTRIBUTING.md); security problems go to [SECURITY.md](SECURITY.md). Changes are listed in [CHANGELOG.md](CHANGELOG.md).

## License

MIT. See [LICENSE](LICENSE).
