# Changelog

## 0.3.0 (3 December 2026)

The first tagged release. Everything below was built between 23 November and 3 December 2026.

### The pipeline
- Triage, optional spec, implement in a git worktree, verify with the repository's own tests, review by a second agent, and a pull request that closes the issue.
- GitHub triggers: label an issue `factory` and `factory poll` picks it up, several at a time.
- Steering by comment: replies on parked issues, posted specs and factory PRs send the run back with the feedback.
- Lessons from failed checks, reviews and comments are proposed in `memory/` and reach later runs only after a person approves them.

### Checks that an agent can't talk past
- Guard: blocks changes to CI config, agent instruction files and protected paths, and deleted, skipped or weakened tests.
- Fail-to-pass: new tests must fail on the original code.
- Risk labels (`risk:low`, `medium`, `high`) from fixed rules, with opt-in auto-merge of low-risk PRs, off by default.
- Optional browser check: an agent tries the change in the running app.

### Safety
- Agents and tests run in a throwaway Docker sandbox that sees only the worktree.
- Agents hold no keys: GitHub tokens are removed, `gh` is logged out and git credential helpers are off.
- A dollar cap on every agent call and every run.

### Measurement
- `factory metrics`: delivery and merge rates, reverts, cost per delivered and merged change, and why PRs were closed.
- `factory eval` with hidden acceptance tests, `factory replay` of past runs under a new configuration, and `factory retro` on the factory's own friction.
- A live dashboard with a "Running now" view.
- `--variant cheapest`: Haiku for every agent step, with small limits.

### Proof
- Real pull requests on [surety](https://github.com/siddharthprakash1/surety), including [surety#6](https://github.com/siddharthprakash1/surety/pull/6): issue to PR in 2 min 38 s in the sandbox on Haiku, then merged. See [docs/proof](docs/proof/README.md).
- 47 offline tests with a scripted agent and a fake GitHub, on Linux and Windows.
