# AI Agent QA & Evaluation Portfolio

**Dakshith Kumar** | Bengaluru, India | [LinkedIn](https://www.linkedin.com/in/dakshith-k) | dakshithmkumar@gmail.com

I test AI voice agents, support bots, and multi-turn LLM workflows to find where models break against real policies and fix them with tighter rubrics and prompt guardrails.

Because my paid evaluation work (LLM benchmarks, ~20ms ASR/audio alignment, and multimodal localization QA) is covered under client NDAs, this repository holds **synthetic, reproducible QA audits** alongside an honest telemetry review of my own voice assistant prototype (**DOT**).

## Case Studies

| # | Case Study | What It Covers | Files |
| :--- | :--- | :--- | :--- |
| **01** | **Voice AI Clinic Receptionist Audit** | TTS text-normalization bugs, barge-in context drops, policy hallucination, escalation failure, prompt patch | [Audit](./01-voice-agent-qa/README.md) · [Rubric JSON](./01-voice-agent-qa/rubric.json) |
| **02** | **SaaS Billing & Refund Bot Audit** | KB policy drift, premature closing, Tier 2 escalation routing, missing macro detection | [Audit](./02-support-bot-qa/README.md) · [Rubric JSON](./02-support-bot-qa/rubric.json) |
| **03** | **DOT Voice Assistant Architecture & QA** | Sequential Gemini fallback cascade, mutating-tool safety latch, `performance.jsonl` latency & TTS audit | [Audit](./03-dot-voice-assistant/README.md) · [Telemetry JSON](./03-dot-voice-assistant/telemetry-summary.json) |

## Evaluation Background (Summary)
- **LLM Benchmarking & Rubrics:** Designed multi-turn workflows with synthetic input files and negative constraints (Top 15 out of 300+ global contributors; 4.25/5.00 avg QA rating).
- **Speech & Audio QA:** 44+ hours of Gold-Tier verbatim ASR transcription auditing, ~20ms acoustic boundary alignment, and multi-speaker overlap triage.
- **Multimodal & Functional QA:** 140+ localized video/display QA audits (100% client acceptance) and certified functional regression QA (Testlio) using Chrome DevTools HTTP/console diagnostics.
