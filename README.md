# Analytics Brick Studio — governed AI analytics on Snowflake

**Configure once. Ask governed questions. Inspect every answer.**

A governed Snowflake analytics workflow, built solo as **verified consulting proof**
(not a commercial product): it profiles a real table read-only, generates and
**verifies** its semantic contract against Snowflake (verify-only dry run — no object
is ever created), then answers plain-language questions through **Cortex Analyst** —
with every generated query behind a **two-layer read-only SQL safety gate**, every
figure **grounded** against the executed rows before display, and a complete audit
trail (request ID, query ID, latency) on every answer.

## Watch

- **[31-second cut](analytics-brick-studio-sales-short-16x9.mp4)** — the story, caption-first
- **[61-second technical walkthrough](analytics-brick-studio-sales-16x9.mp4)** — the full
  governed chain, recorded live (narration is text-to-speech, disclosed)

Everything on screen is the product's real output against a live Snowflake account —
nothing staged. Session identity is masked (`DEMO-ACCOUNT` / `DEMO_USER`); request and
query IDs are shown deliberately as the traceability proof.

![Grounded revenue answer — result table, deterministic chart, grounding verdict](analytics-brick-studio-sales-short-hero.png)

## What the workflow proves

1. **Read-only profiling** of a compatible Snowflake table or view
2. **Semantic contract** generated from the profile, validated verify-only, sent inline
   via Cortex Analyst's official `semantic_model` field
3. **Two-layer SQL safety gate** — masking tokenizer AND sqlglot AST validation
   (Snowflake dialect, fail-closed); accepted SQL executes verbatim, bounded
4. **Grounding** — every value-like figure checked against the executed rows; charts
   drawn deterministically from the rows, never from the narration
5. **Decision layer** — confidence breakdown, decision-quality scoring, explain-my-answer
6. **Observability** — request ID, query ID, REST + SQL latency; token/credit cost
   reported honestly as *not available* (the Analyst API does not expose it)
7. **Chat surface** reusing the same validated identity, source, and contract per turn

730 offline tests; every merge gated by CI plus a live read-only validation run.

## Explicit limitations

Single-table semantic contracts; demo dataset on my own account; no auth/multi-tenancy;
no cost figures (the API does not expose them). The source lives in a private repository;
this public repo hosts the proof media and summary.

## Working with me

I help teams turn Snowflake data into governed, inspectable analytics products —
semantic contracts, safety-gated text-to-SQL, grounding, and observability on your
tables, your account, your governance.

**Simon Sangla** — analytics engineering · Snowflake Cortex · trustworthy AI ·
remote (Lisbon) · [LinkedIn](https://www.linkedin.com/in/simonsangla)
