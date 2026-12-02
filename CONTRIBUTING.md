# Contributing

Thanks for wanting to help. Issues and pull requests are both welcome.

## Before you start

- For anything bigger than a small fix, open an issue first so we can agree on the approach.
- The factory has no dependencies, and that is on purpose. Please don't add one without discussing it.

## Making a change

```sh
git clone https://github.com/siddharthprakash1/software-factory
cd software-factory
npm test
```

`npm test` runs the real CLI against a scripted agent and a fake GitHub. It needs no network, no Claude login and no money. Every change should keep it passing, and new behaviour should come with a test in `test/`.

- Keep the code plain and readable: it is meant to be read as well as run.
- Behaviour that can be configured belongs in `factory.config.mjs`.
- Checks that decide whether work is good enough (guards, risk rules) should be plain code, not an agent.
- If a change affects what the README or `docs/` claim, update them in the same pull request. Claims about real runs must link to the evidence.

## Reporting a bug

Use the bug report template. The most useful things to include are the command you ran, the run ID, and the output of `npm run factory -- status <run-id>`. Remove any tokens or private paths first.

## Security problems

Please don't open a public issue. See [SECURITY.md](SECURITY.md).
