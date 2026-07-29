# Secrets Manifest - LocalBrief: Private Workspace Review Team

Every credential this workflow needs, where it is used, and where to set it.
Copy `agent-workflow/runtime.env.example` to `.env` for local runs and fill the values below.

**Never commit `.env` (or any secret value) to the repository.** The generated `.gitignore` already excludes it, so keep it that way.

| Secret | Used by | Environments | Where to set |
| --- | --- | --- | --- |
| `ANTHROPIC_API_KEY` | Model routes: Brief writing | all | .env locally, secret manager in prod |
| `OPENAI_API_KEY` | Model routes: Evidence extraction, Cross-document analysis | all | .env locally, secret manager in prod |

Model provider keys are required wherever real model calls run. The nine Codelit connected-app adapters use the standard connector variables above and fail closed when a required token or scope is missing. Design-only tools still require a custom adapter before live use.
