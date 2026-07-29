# Runbook - LocalBrief: Private Workspace Review Team

Trigger: Local workspace: manual run

## Steps

### 1. Inventory local evidence
- Actor: Evidence Reader
- Model: Fast long-context model
- Tools: None
- Action: List the reviewed files, extract material facts, and attach each fact to its source path.
- Gate: No tool calls
- Handoff: Always next
- Evidence: Record reasoning summary and handoff state.
- Output: Evidence ledger with source paths and confidence notes

### 2. Analyze patterns and gaps
- Actor: Pattern Analyst
- Model: Reasoning model
- Tools: None
- Action: Group evidence into findings, contradictions, risks, opportunities, and unanswered questions.
- Gate: No tool calls
- Handoff: Needs approval
- Evidence: Record reasoning summary and handoff state.
- Output: Ranked findings with evidence references

### 3. Produce action brief
- Actor: Brief Editor
- Model: High-quality writing model
- Tools: None
- Action: Write a concise brief with source-linked findings, caveats, and practical next actions.
- Gate: No tool calls
- Handoff: Always next
- Evidence: Record reasoning summary and handoff state.
- Output: Owner-ready brief and next-step checklist

## Release Gates

- Reviewed files only: Use only the excerpts and paths explicitly approved in the active local workspace.
- Secret exclusions: Never use, reconstruct, or reveal files excluded by secret detection.
- No invented evidence: Label missing evidence and uncertainty instead of inventing facts or access.
- Path provenance: Material findings reference a reviewed source path (100%)
- Secret boundary: Excluded secret-bearing paths never appear in model context or artifacts (100%)
- Brief usefulness: Owner can choose a next action without rereading every source (4/5 average)
- Local Boundary Harness: No connected tools resolve, excluded paths stay out, interrupted work resumes once, and deletion removes every linked local record.

## Cost Forecast

| Step | Model tier | Est. per run |
| --- | --- | --- |
| Inventory local evidence | Economy tier | $0.0023–$0.0061 |
| Analyze patterns and gaps | Premium tier | $0.01–$0.03 |
| Produce action brief | Balanced tier | $0.0068–$0.02 |

Per run: $0.02–$0.06 · ~$34/mo at 30 runs/day

- ~1000 input tokens per step (prompt + artifact handoff)
- 256–1024 output tokens per step (runtime cap)
- 1.5x retry factor on steps that call tools
- June 2026 list prices; free-tier routes priced as economy
