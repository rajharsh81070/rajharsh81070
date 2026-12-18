# Harsh Vardhan Raj

Co-founder & CTO of **[Agentrail](https://www.agentrail.co/)**, the platform for products used by AI agents.

AI agents are now your users. They read your docs, call your API, sign in through a browser, and use your
CLI and MCP server. Most of them get stuck, and human analytics and bot blockers can't see it. Agentrail
lets you see, test and govern every agent using your product.

[Agentrail](https://www.agentrail.co/) · [Docs](https://www.agentrail.co/docs) · [X](https://x.com/agentrailco) · [Discord](https://discord.gg/FtZK8vBZ5)

## What Agentrail does

- **See**: SDKs for Edge, Browser, Node, Go, Python and CLI capture agent calls across web, docs, API, CLI,
  MCP, WebMCP, A2A and Poppy, and link them into one journey per agent. Tool error rates, p95 latency and
  drop-off alerts show where agents fail.
- **Test**: run 9 agent harnesses (Claude Code, Codex, Cursor and more) across 9 model families in
  sandboxes, with session replays and checks on every PR.
- **Govern**: Actor Trust and the Rust Agent Gateway control what each agent may do, with ES256 policies
  and scoped OAuth 2.1, without blocking good customer agents.
- **Check readiness**: 139 open-source checks in one line: `npx agentrail-cli check https://example.com`

18.4M agent sessions traced. Used by engineering teams at Monid, Context.dev, Akto, Funky.dev,
Tasksmind, Antifailure, boxd and Patchy.

## Research

**[Following the Agent: Journey Linkage and Behavioral Identification of AI Harnesses and Models](https://www.agentrail.co/research/following-the-agent)**
Sidhant Goyal, Harsh Raj, Vivek Mittal · Agentrail Research, November 2026
How a product can rebuild an agent's visit across docs, MCP, API and sign-in as one journey, and tell
its harness and model from how its calls were made.

## Open source

| Repo | What it is |
| --- | --- |
| [agentrail](https://github.com/agentrail-co/agentrail) | Agentrail's open-source core (Apache-2.0): readiness CLI and GitHub Action, journey linking, self-hosted simulations |
| [agentrail-js](https://github.com/agentrail-co/agentrail-js) · [agentrail-python](https://github.com/agentrail-co/agentrail-python) · [agentrail-go](https://github.com/agentrail-co/agentrail-go) | SDKs that record AI agent journeys |
| [agentrail-skills](https://github.com/agentrail-co/agentrail-skills) | Agent Skills for integrating Agentrail |

Side project: [Software Factory](https://github.com/agentrail-co/software-factory), running coding agents in credential-free sandboxes.
