> © 2026 Marianela Bourgault. Methods kept private. Results shown. Sole author.

# Agent Identity Proof (identidad) — Robustness & Cybersecurity Evidence

**Built to the requirements of EU AI Act Article 15 (accuracy, robustness and cybersecurity) and the technical‑documentation structure of Annex IV**, and cross‑walked to OWASP, NIST, MITRE ATLAS, ISO/IEC, and the published evaluation practices of the major AI labs (Anthropic, OpenAI, NVIDIA).

This is self‑produced technical evidence — not a notified‑body conformity assessment. The EU harmonised standards (CEN‑CENELEC JTC 21) are still in development; "built to the requirements of" means the Regulation's own text, not a certificate I do not hold. Every number below is **measured**, never estimated. The behaviour is verifiable by running the test suite; what is **not** published is *how* the tool decides — the engine ships encrypted. Results are shown; the method is kept private.

## 1. Intended purpose (Annex IV §1)

A portable, signed identity for each AI agent. A proof cannot be replayed on another platform or at a later time. Ed25519 by default; optional hybrid Ed25519 + ML-DSA-65 (post-quantum).

## 2. The honest thesis

Identity is only worth anything if a proof cannot be forged, replayed, or made to validate against a decoy key. Every one of those was attacked by my own red team and fixed fail-closed; forgeries measured at zero.

## 3. Results — measured (Annex IV §2–§3; EU AI Act Art. 15)

| Metric | Result | Honest reading |
|---|---:|---|
| Red-team battery (forge / replay / expiry / decoy), reproduced & pinned | **14 cases** | All pinned as permanent regressions. |
| Forgeries after hardening | **0** | Measured; the decoy key no longer validates as real under HMAC. |
| Issues found and fixed fail-closed | **5** | Expiry under invalid clock; tool-binding bypass; anti-replay silently disabled by empty state; signature malleability; decoy-key-equals-real under HMAC. |
| Test suite | **43/43 passing, 0 failing** | Zero runtime dependencies; built in layers; fails closed. |

Each reproduced attack is pinned as a permanent regression test, so the same break cannot return.

## 4. Standards cross‑walk

| Framework | Where identidad maps |
|---|---|
| **EU AI Act Art. 15** | Robustness + cybersecurity against identity spoofing, replay attacks, confidentiality attacks — resilience to third parties exploiting the system's vulnerabilities. |
| **EU AI Act Annex IV / Art. 11** | This document follows the Annex IV technical‑documentation structure. |
| **EU AI Act Art. 9** | Red‑team findings are reproduced, fixed fail‑closed, and pinned — a running risk‑management loop. |
| **OWASP** | OWASP Top 10 for Agentic Applications (agent impersonation / authorization), LLM01. |
| **NIST** | AI RMF 1.0 / AI 600‑1 — Measure & Manage (measured adversarial testing + mitigation). |
| **MITRE ATLAS** | Valid Accounts / Impersonation, Credential access. |
| **ISO/IEC** | 42001 (AI management system), 24029 (robustness), 23894 (AI risk) — practices mirrored. |
| **Anthropic / OpenAI / NVIDIA** | Evaluation practice: measured results, false‑alarm honesty, an own red team, and a reproducible test suite. |

## 5. Limitations, stated plainly (Annex IV §3; Art. 13 transparency)

- The fingerprint accepts several point encodings, but zero forgeries were produced (confirmed) — it is not a break.
- A verifier must supply a finite clock; an invalid clock is rejected rather than trusted.

## 6. How the numbers were produced

The full test suite — **43/43 passing, with 14 red‑team cases pinned as permanent regressions** — runs in the private source repository; every reproduced attack is kept as a test so the same break cannot return. This published repository ships the **armored engine only** (no `lib/`, no test sources), so the method cannot be read; the tool's behaviour is exercisable directly against the published binary using the examples in the README. Methods kept private. Results shown.

Methods kept private. Results shown. Attacked by my own red team — I found and fixed real bugs before you ever ran it.
