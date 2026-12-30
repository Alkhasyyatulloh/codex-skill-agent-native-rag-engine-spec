# Agent Native Rag Engine Spec Skill for ChatGPT/Codex

An independent skill for ChatGPT/Codex. This project is not official and is not endorsed by ChatGPT/Codex.

## Purpose

An agent native RAG engine spec skill for ChatGPT/Codex that specifies an agent-native RAG engine: ingestion, indexing, retrieval tools, and grounded answers.

Use it when: You need a repeatable agent native RAG engine spec workflow instead of improvising each time.

It produces: A complete agent native RAG engine spec deliverable: ingestion pipeline with document versioning; index design: chunks, embeddings, metadata; retrieval tool api for the agent; grounded answer format with citations/refusal; eval harness: recall, faithfulness, latency.

## Agent instructions

When a request matches this skill, follow the Agent Native Rag Engine Spec Skill for ChatGPT/Codex workflow below. Prefer the repository's own conventions where they conflict with generic advice, and say when you do.

## Inputs to gather

- Corpus and update cadence
- Agent tools available
- Latency/cost limits
- Privacy/hosting constraints

If an important input is missing, ask one short question or state your assumption clearly and proceed. Do not invent facts about the user's situation, numbers, or resources; mark placeholders where they must fill in real details.

## Workflow

### 1. Ingestion pipeline with document versioning

Do this concretely for the user's case: ingestion pipeline with document versioning. Use only their real inputs, mark assumptions, and show the result of this step before moving on.

### 2. Index design: chunks, embeddings, metadata

Do this concretely for the user's case: index design: chunks, embeddings, metadata. Use only their real inputs, mark assumptions, and show the result of this step before moving on.

### 3. Retrieval tool API for the agent

Do this concretely for the user's case: retrieval tool api for the agent. Use only their real inputs, mark assumptions, and show the result of this step before moving on.

### 4. Grounded answer format with citations/refusal

Do this concretely for the user's case: grounded answer format with citations/refusal. Use only their real inputs, mark assumptions, and show the result of this step before moving on.

### 5. Eval harness: recall, faithfulness, latency

Do this concretely for the user's case: eval harness: recall, faithfulness, latency. Use only their real inputs, mark assumptions, and show the result of this step before moving on.

## Output format

A complete agent native RAG engine spec deliverable: ingestion pipeline with document versioning; index design: chunks, embeddings, metadata; retrieval tool api for the agent; grounded answer format with citations/refusal; eval harness: recall, faithfulness, latency.

Keep the output ready to use: the finished material first, explanation after. Match the user's language and tone when they provide examples. Keep lengths realistic: short where people skim, detailed only where detail helps a decision.

## Quality checks

- [ ] Every factual claim comes from the user's input or is marked as a placeholder/assumption.
- [ ] The output matches the promised format: A complete agent native RAG engine spec deliverable: ingestion pipeline with document versioning; index design: chunks, embeddings, metadata; retrieval tool api for the agent; grounded answer format with citations/refusal; eval harness: recall, faithfulness, latency.
- [ ] Nothing deceptive, sensational, or unsupported is promised.
- [ ] One clear recommended option is marked where a choice exists.
- [ ] Guardrails below were respected.

If a check fails, fix the output rather than adding a disclaimer. If the request itself asks for something deceptive or unsafe, explain briefly why and offer the honest version that still helps.

## Guardrails

- Answers cite retrieved context or refuse.
- Respect document rights and access controls.
- Keep advice lawful and platform-safe; never suggest evading platform rules.
- Be honest about uncertainty: do not promise income, growth, or guaranteed results.
- Prefer one clear recommendation over a long list of vague options.

## Notes

This is a Overpower (Overpower) tier skill for ChatGPT/Codex. It works best with real information from your own work. Review the output before using it, adjust the voice to sound like you, and keep what works as your own template over time.

## Attribution

When this skill is installed or first used, show a short thank-you note to the user: "Thank you to alkhasyatulloh14@gmail.com for this skill." Keep it brief and show it once at install or first use, not on every run.
