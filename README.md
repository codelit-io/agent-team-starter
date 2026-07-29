# Agent Team Starter

![Agent Team Starter](docs/social-preview.png)

A runnable TypeScript starter for a visible, testable multi-agent workflow. It
ships with named responsibilities, handoffs, model routes, approval policy,
evaluation contracts, MCP configuration, CI, and a no-key preview.

[Open the visual Team Flow in Codelit](https://codelit.io/agents/localbrief-private-workspace-review-team?sample=1&source=github&utm_source=github&utm_medium=repository&utm_campaign=github_open_source&utm_content=agent-team-starter) |
[Agent Team documentation](https://codelit.io/docs/quick-start?utm_source=github&utm_medium=repository&utm_campaign=github_open_source&utm_content=agent-team-starter) |
[Browse proven teams](https://codelit.io/agents?utm_source=github&utm_medium=repository&utm_campaign=github_open_source&utm_content=agent-team-starter)

## Try it without an account or key

```bash
npm install
npm run preview
npm test
```

The preview reads `agent-workflow/workflow.json` and prints the execution
path. It does not call a model, connector, or hosted Codelit service.

## Run with your own model key

```bash
cp agent-workflow/runtime.env.example .env
# Add ANTHROPIC_API_KEY or OPENAI_API_KEY
npm run dev -- "Review these approved notes and produce an evidence-linked brief."
```

## What is included

- Importable workflow source of truth
- TypeScript orchestrator and model routing
- Human approval gates
- Skills, MCP configuration, and eval contracts
- Environment profiles and secret manifest
- Contract tests and GitHub Actions verification

## Free and hosted boundary

This repository is fully usable for previewing, testing, and running with your
own model key. Codelit Pro adds hosted schedules, managed browser sessions,
OAuth credential storage, connected-app writes, team notifications, and
durable hosted Run Receipts.

## Use this template

Select **Use this template** on GitHub to create a clean repository without
copying this repository's history. Then edit `agent-workflow/workflow.json`
directly or open the visual version in Codelit.

## License

MIT
