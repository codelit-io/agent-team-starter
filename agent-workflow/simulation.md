# Simulation - LocalBrief: Private Workspace Review Team

Dry-run LocalBrief: Private Workspace Review Team from trigger to final output without calling external tools.

Trigger: Local workspace: manual run

| Step | Actor | Model | Tools | Gate | Output |
| --- | --- | --- | --- | --- | --- |
| 1 | Evidence Reader | Fast long-context model | None | No tool calls | Evidence ledger with source paths and confidence notes |
| 2 | Pattern Analyst | Reasoning model | None | No tool calls | Ranked findings with evidence references |
| 3 | Brief Editor | High-quality writing model | None | No tool calls | Owner-ready brief and next-step checklist |

## Trace Events

- trigger.received - Local workspace: manual run
- step.1.model_route - Fast long-context model
- step.1.reasoning - Evidence Reader
- step.1.audit_logged - Evidence Reader
- step.1.artifact_ready - Evidence ledger with source paths and confidence notes
- step.2.model_route - Reasoning model
- step.2.reasoning - Pattern Analyst
- step.2.audit_logged - Pattern Analyst
- step.2.artifact_ready - Ranked findings with evidence references
- step.3.model_route - High-quality writing model
- step.3.reasoning - Brief Editor
- step.3.audit_logged - Brief Editor
- step.3.artifact_ready - Owner-ready brief and next-step checklist
- workflow.completed - final output ready
