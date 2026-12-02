# Security

Software Factory runs AI agents that read untrusted text (issues and comments) and edit code. Security problems matter here.

## Reporting a problem

Please report security problems privately through GitHub: on this repository's **Security** tab, choose **Report a vulnerability**. Don't open a public issue.

Examples of what to report:
- a way for an agent, an issue or a comment to read or leak credentials
- a way past the guard or the fail-to-pass check
- a way for someone without write access to steer a run
- a way out of the Docker sandbox

You should get a reply within a week.

## Known limits

These are documented and don't need a report:
- The sandbox's network is open, so an agent can send what it reads in the worktree to any host.
- With the sandbox turned off, agents run directly on the machine, isolated only by a git worktree.
- The browser check runs outside the sandbox.

Point the factory only at repositories and issues you trust.
