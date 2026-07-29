# Approval Policy - LocalBrief: Private Workspace Review Team

## High-Risk Tools

- No high-risk tools currently defined.

## Guardrails

- Reviewed files only (high): Use only the excerpts and paths explicitly approved in the active local workspace.
- Secret exclusions (high): Never use, reconstruct, or reveal files excluded by secret detection.
- No invented evidence (high): Label missing evidence and uncertainty instead of inventing facts or access.

## Minimum Rule

Any tool call that writes customer, billing, production, security, or repository state must request approval and write an audit event before execution.
