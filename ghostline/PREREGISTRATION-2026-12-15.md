# Ghostline-1 v6 — pre-registered claims

Fixed on 15 December 2026 (IST), before Ghostline-1 v6 training and before the sealed final exam is run.

| Document | SHA-256 |
|---|---|
| Protocol amendment 7 (pre-registration) | 70295efebbcfaa6370df69a08897a6bbfafe3a69b810b24031407748b1595215 |

Summary of what it fixes:
- Sealed exam is text-in, JSON-out, with no tools for any model.
- Every model is scored on the first complete schema-valid JSON object in its final answer; strict formatting is reported separately and cannot decide any claim.
- Primary claim: Ghostline-1 beats each frontier model (Claude, GPT, Gemini) by at least 15 of 85 points on families B + G, using one-sided exact paired McNemar tests with Holm correction.
- Overall claim: tested separately on all 200 items with its own Holm correction.
- Tokens and cost per correct answer are descriptive secondary metrics.

Sealed exam fingerprints: see SEALED-EXAM-2026-12-15.md.
