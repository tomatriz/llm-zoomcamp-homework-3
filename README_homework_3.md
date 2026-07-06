# LLM Zoomcamp 2026 — Homework 3: Orchestration

This repository contains my solution for Homework 3 of the LLM Zoomcamp 2026 by DataTalks.Club.

## Homework topic

The homework focuses on AI orchestration with Kestra.

The main goal is to understand how AI workflows can be orchestrated in a reproducible, observable, and auditable way using Kestra.

The homework covers:

1. Context engineering with Kestra AI Copilot.
2. Comparing an LLM response without RAG versus a response with RAG.
3. Measuring token usage in a simple multi-step agent workflow.
4. Modifying a Kestra flow prompt.
5. Understanding when deterministic workflows are preferable to autonomous agents.

## Environment

The homework was executed locally using:

- Windows
- Docker Desktop
- Docker Compose
- Kestra running on `localhost:8080`
- Gemini API key configured through a local `.env` file
- Imported Kestra flows from the course repository

The `.env` file is not included in this repository because it contains private API credentials.

## Imported flows

The following flows were imported into Kestra under the `zoomcamp` namespace:

- `1_chat_without_rag`
- `2_chat_with_rag`
- `3_rag_with_websearch`
- `4_simple_agent`
- `5_web_research_agent`
- `6_multi_agent_research`

## Homework answers

| Question | Answer |
|---|---|
| Q1 | AI Copilot has access to current Kestra plugin documentation |
| Q2 | Vague, generic, or fabricated — the model guesses from training data |
| Q3 | 60–100 tokens |
| Q4 | 2–5x more |
| Q5 | 2–4x more |
| Q6 | Use traditional task-based workflows for predictability and auditability |

## Q1 — AI Copilot

I tested Kestra AI Copilot with the prompt:

```text
Create a Kestra flow that loads NYC taxi data from CSV to BigQuery
```

Kestra AI Copilot generated a valid Kestra YAML flow using Kestra-specific structure and plugins.

The main reason AI Copilot performs better than a generic ChatGPT answer is that it has access to current Kestra plugin documentation and Kestra-specific YAML syntax.

## Q2 — RAG vs no RAG

I executed the following flows:

```text
1_chat_without_rag
2_chat_with_rag
```

The flow without RAG produced a plausible but vague/generic answer about Kestra 1.1 features.

The flow with RAG retrieved relevant release-note context first and produced a more accurate and grounded answer.

This shows why RAG is useful: it grounds the LLM response in retrieved context instead of relying only on model memory.

## Q3 — Token usage with short summary

I executed:

```text
4_simple_agent
```

with:

```text
summary_length = short
```

The log showed:

```text
Multilingual Agent:
- Input tokens: 282
- Output tokens: 134
- Total tokens: 416
```

The closest homework option for the multilingual agent output tokens is:

```text
60–100 tokens
```

## Q4 — Token usage with long summary

I executed the same flow again:

```text
4_simple_agent
```

with:

```text
summary_length = long
```

The log showed:

```text
Multilingual Agent:
- Input tokens: 282
- Output tokens: 203
- Total tokens: 485
```

Compared with the short version:

```text
203 / 134 = 1.51x
```

The closest homework option is:

```text
2–5x more
```

## Q5 — Modified prompt

For Q5, I edited the `english_brevity` task in the `4_simple_agent` flow.

The prompt was changed from asking for exactly one sentence to asking for exactly three sentences.

Original behavior:

```text
English Brevity Agent:
- Output tokens: 46
```

After the modification:

```text
English Brevity Agent:
- Output tokens: 87
```

Comparison:

```text
87 / 46 = 1.89x
```

The closest homework option is:

```text
2–4x more
```

## Q6 — Best practices

For deterministic, repeatable, and auditable workflows in regulated industries such as finance, banking, or compliance, the best approach is to use traditional task-based workflows.

Reason:

- They are predictable.
- They are easier to audit.
- They have clearer control flow.
- Inputs, outputs, logs, and failures are easier to trace.
- They are better suited for compliance-heavy processes.

Agents are useful when flexibility is needed, but deterministic workflows are preferable when reliability, auditability, and governance are the priority.

## Final answers

```text
Q1: AI Copilot has access to current Kestra plugin documentation
Q2: Vague, generic, or fabricated — the model guesses from training data
Q3: 60–100 tokens
Q4: 2–5x more
Q5: 2–4x more
Q6: Use traditional task-based workflows for predictability and auditability
```

## Notes

This repository intentionally excludes:

- `.env`
- API keys
- Docker volumes
- Local Kestra metadata
- Screenshots containing private or sensitive information
