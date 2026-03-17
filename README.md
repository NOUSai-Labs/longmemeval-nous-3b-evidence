# NOUSai LongMemEval Evidence — Ollama 3B Run

**Published:** 2026-03-17  
**Model:** `ollama/llama3.2:3b` (local inference)  
**Benchmark:** LongMemEval (500-item oracle set)  
**Judge:** GPT-4o (2024-08-06)  
**Score:** **0.730 (365/500)**

## Summary

NOUSai achieved **73% accuracy** on the LongMemEval benchmark using a **local 3B parameter model** (Ollama llama3.2:3b).

This result demonstrates that **system architecture + deterministic reasoning modules** can achieve competitive long-context QA performance without relying on frontier API models.

## Key Points

- **Local inference:** No external API dependency for the answer model.
- **Cost:** Zero per-query API costs (local execution only).
- **Privacy:** All processing happens on-device.
- **Latency:** Sub-second per-query inference (local 3B).
- **Framework:** NOUSai custom harness with deterministic math/reasoning modules (non-native LongMemEval framework).

## Comparison Context

Published LongMemEval results (as of March 2026):
- **SOTA (Mastra Observational Memory):** 84.23% (GPT-4o)
- **TiMem (Temporal Memory Tree):** 76.88% (GPT-4o-mini)
- **Strong RAG systems:** 72–80%
- **Naive RAG:** 52%
- **Long-context LLMs (no memory):** 30–60%

NOUSai at **73% with Ollama 3B** sits in the competitive tier, but with:
- **Massively lower model size** (3B vs 100B+ frontier models)
- **Local execution** (vs cloud API dependency)
- **Zero marginal cost** (vs $0.01–0.10 per query for API inference)

## Disclosure

- This run used a **custom NOUSai harness** with deterministic math/reasoning modules.
- The framework is **non-native** to LongMemEval (not using Letta native runtime).
- Judge model (GPT-4o) used for final answer grading, as per benchmark protocol.
- Raw benchmark questions/data sourced from: https://github.com/xiaowu0162/LongMemEval

## Integrity Note

This is a **results disclosure only**. NOUSai architecture details are not included in this evidence package. This package contains:
- Overall score
- Model/judge metadata
- Benchmark protocol disclosure

Full architectural details will be published separately when public launch readiness is confirmed.

## Citations

- LongMemEval benchmark: https://xiaowu0162.github.io/long-mem-eval/
- LongMemEval paper: https://arxiv.org/abs/2410.10813
- NOUSai: (public launch pending)

## Files

- `README.md` — this file
- `results-summary.json` — structured score breakdown
