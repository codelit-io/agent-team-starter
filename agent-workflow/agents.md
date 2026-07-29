# Agents - LocalBrief: Private Workspace Review Team

## Evidence Reader
- Role: Extracts facts, decisions, dates, and open questions from only the reviewed excerpts.
- Model: Fast long-context model
- Input: User-approved local excerpts
- Output: Evidence ledger with source paths and confidence notes
- Escalation: Stop when the selected excerpts do not support a requested conclusion.
- Tools: None
- Responsibilities:
- Inventory reviewed sources
- Separate explicit facts from assumptions
- Preserve path-level provenance

## Pattern Analyst
- Role: Finds themes, conflicts, risks, and opportunities across the evidence ledger.
- Model: Reasoning model
- Input: Evidence ledger
- Output: Ranked findings with evidence references
- Escalation: Label uncertainty instead of filling missing information.
- Tools: None
- Responsibilities:
- Cluster related evidence
- Identify contradictions and gaps
- Prioritize implications

## Brief Editor
- Role: Turns validated findings into a concise action brief for the intended audience.
- Model: High-quality writing model
- Input: Ranked findings
- Output: Owner-ready brief and next-step checklist
- Escalation: Hold recommendations that are not supported by reviewed evidence.
- Tools: None
- Responsibilities:
- Write an executive summary
- Recommend bounded next actions
- Carry forward caveats and source paths
