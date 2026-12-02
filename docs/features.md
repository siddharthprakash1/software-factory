# What the factory does

The [README](../README.md) has the short version. This page has the detail.

- [People stay in charge](#people-stay-in-charge)
- [It remembers](#it-remembers)
- [Its tests have to mean something](#its-tests-have-to-mean-something)
- [Agents run in a sandbox](#agents-run-in-a-sandbox)
- [Risk ratings and auto-merge](#risk-ratings-and-auto-merge)
- [Agents hold no keys](#agents-hold-no-keys)
- [It can be measured](#it-can-be-measured)
- [It checks the real app](#it-checks-the-real-app)
- [It reviews itself](#it-reviews-itself)
- [It watches for breakage](#it-watches-for-breakage)
- [A dashboard for the whole thing](#a-dashboard-for-the-whole-thing)
- [The factory is code](#the-factory-is-code)
- [Running it in GitHub Actions](#running-it-in-github-actions)

## People stay in charge

- A reply on a **parked issue** re-triages it with the added details.
- A reply to a **posted spec** approves or amends it.
- A comment or review on a **factory PR** sends it back to implement and updates the same PR.
- A run stops and asks for help after 3 failed attempts or when it hits its budget.
- Only people with write access to the repository can steer. Comments from anyone else are ignored, and hidden text is stripped from issues and comments before an agent sees them.

This is what steering looked like on [surety#4](https://github.com/siddharthprakash1/surety/pull/4). A person asked for a rename, the factory pushed new commits to the same PR, and a second comment told it to finish:

<img src="images/steering.jpg" alt="Pull request 4 conversation: a human review comment, followed by the factory's new commit and its reply" width="75%">

## It remembers

Failed checks, review rejections and human comments are distilled into short rules in [`memory/`](../memory/), one plain markdown file per repository. Later runs read them.

New lessons are only proposed. `factory lessons` shows them next to the current ones, and they reach later runs only after `factory lessons <repo> --approve`. A lessons file is instructions to every later run, so a run must not be able to change it on its own: one prompt injection could otherwise steer all the runs after it.

## Its tests have to mean something

Agents under pressure to pass a check take the easy way when they can. The factory checks for that in plain code, not with another agent:

- **Fail-to-pass.** New and changed test files are copied onto the original code and run there. If they pass without the change, they do not show the change did anything, and the run goes back once. After that the change is delivered with a note for the reviewer and the human.
- **No weakened tests.** Deleted test files, newly skipped tests, fewer assertions, and source code that checks whether it is running under tests all send the attempt back. Assertions that were edited are listed for the review agent.

## Agents run in a sandbox

Every agent, and every test command, runs in a throwaway Docker container that sees only the run's worktree. It has no access to your home folder, your files or your logins, no Linux capabilities, and limits on memory, CPU and processes. The container is deleted after each call. Its network is open, because the agent needs the model API and tests need packages.

The container needs its own model access, so it never sees your login file. Create a dedicated token once and give it to the factory:

```powershell
claude setup-token
```

```powershell
setx CLAUDE_CODE_OAUTH_TOKEN "<the token it printed>"
```

```powershell
npm run sandbox:build
```

Set `sandbox.enabled` to `false` in `factory.config.mjs` to run agents directly on the machine instead.

## Risk ratings and auto-merge

Every PR gets a `risk:low`, `risk:medium` or `risk:high` label, computed in plain code, not by an agent. Low means: a low-complexity issue, delivered on the first attempt with no human steering, small, no sensitive paths (dependencies, auth, migrations, CI), a test that fails without the change, and nothing flagged by review or the test checks. The PR description lists the reasons for anything above low.

A repository can opt in with `autoMerge: true`. Low-risk PRs then get GitHub auto-merge, so they merge once the repository's required checks pass, and are labelled `factory:auto-merge`. It is off by default and off for surety.

## Agents hold no keys

Agents never need GitHub access; the factory itself pushes and comments. So each agent starts with GitHub tokens and other secret-looking variables removed, an empty `gh` login, and git's credential helpers switched off. Every agent call also has a hard dollar cap (`--max-budget-usd`), and agents refuse to start on a Claude Code older than 2.1.163, which fixed a data-leak bug.

## It can be measured

`factory metrics` counts what happens after delivery, because "PR opened" says little. It shows the merge rate of PRs a person has decided on, the merge rate by kind of work (bug, feature, docs and so on, from triage), how many merged changes were later reverted, the cost per merged PR, the median time to merge, and why PRs were closed, taken from the last comment a collaborator left. The dashboard shows the headline numbers.

`factory eval` runs a suite of issues against several configurations, each with a hidden acceptance test the agents never see. `factory replay` redoes a real past run from the same commit under a different configuration. Change a model or a prompt, and compare before you trust it.

## It checks the real app

For repos with a UI, an agent opens the running app in a browser and tries the change. This is the screenshot it took after clicking Reset on a demo counter:

<img src="proof/images/browser-check-counter-reset.png" alt="Demo counter page showing 0 after the agent clicked Reset" width="60%">

## It reviews itself

`factory retro` reads the factory's own run logs, counts what sent work back (failed checks, review, people), and proposes changes to its prompts and settings, with the evidence for each.

## It watches for breakage

`factory monitor` runs your health checks and reads failed CI runs. When something fails, an agent finds the cause and files an issue for it.

## A dashboard for the whole thing

What is running now (each step, its model and its cost so far, refreshed every 5 seconds), what is waiting on a person, every run, cost by stage and by repository, and the lessons learned. Run `npm run factory -- dashboard --serve 4300` and open http://localhost:4300 to watch usage while a run is going.

<img src="images/dashboard.jpg" alt="Dashboard showing run counts, delivery rate, total cost, runs waiting on a person, cost by stage and cost by repository" width="80%">

## The factory is code

Everything that shapes behaviour is in one file, [`factory.config.mjs`](../factory.config.mjs): the repositories, the limits, and for each stage the harness, model and tools. `implement` and `review` pick a model from the complexity that triage assigned. `variants` are named overrides you can test with `eval` before adopting them.

```
factory.config.mjs      repos, limits, stages, eval variants
memory/<repo>.md        lessons learned per repository (approved)
memory/<repo>.pending.md  proposed lessons waiting for a person
src/
  cli.mjs               command-line entry point
  pipeline.mjs          the stages, the loop, resume
  agents/harness.mjs    launches agents (claude built in; others via config)
  agents/prompts.mjs    the prompt for each stage
  poll.mjs              GitHub trigger and comment steering
  github.mjs            issues, comments, labels, PRs through gh
  notify.mjs            reports run outcomes on the issue and PR
  memory.mjs            reads, proposes and approves lessons
  integrity.mjs         test guards and the fail-to-pass check
  risk.mjs              risk ratings
  sandbox.mjs           the Docker sandbox
  monitor.mjs           health signals -> proposed issues
  retro.mjs             friction in the factory's own runs -> proposed changes
  evals.mjs             suites, variants, acceptance checks
  ui-verify.mjs         starts and stops the app for the browser check
  dashboard.mjs         HTML dashboard
  workspace.mjs  deliver.mjs  issues.mjs  runs.mjs  metrics.mjs  config.mjs  paths.mjs
scripts/setup-demo.mjs  creates the demo repositories
templates/              GitHub Actions workflow for target repositories
examples/               demo-repo, demo-site, sample issues, an eval suite
docs/proof/             evidence from real runs
docs/RESEARCH.md        what other factories do, and the roadmap
docs/index.html         the project's web page (GitHub Pages)
test/                   offline test suite with a scripted agent and a fake GitHub
.factory/               generated, not committed: runs, worktrees, clones, eval results
```

## Running it in GitHub Actions

[`templates/github-workflow.yml`](../templates/github-workflow.yml) runs the factory on a GitHub runner when an issue is labelled. Copy it into the target repository and add the secrets it names. It has not been run yet, and it handles the first run only: comment steering needs the poller on a machine that keeps `.factory/`.
