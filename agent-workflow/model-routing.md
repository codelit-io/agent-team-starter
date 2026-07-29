# Model Routing - LocalBrief: Private Workspace Review Team

| Task | Provider | Model | Reason | Fallback |
| --- | --- | --- | --- | --- |
| Evidence extraction | OpenRouter | Fast long-context model | Efficient structured reading of bounded excerpts. | Gemini Flash class |
| Cross-document analysis | OpenAI | Reasoning model | Reliable synthesis and uncertainty handling. | Anthropic Sonnet class |
| Brief writing | Anthropic | Claude Sonnet class | Concise, audience-aware final writing. | OpenAI flagship model |
