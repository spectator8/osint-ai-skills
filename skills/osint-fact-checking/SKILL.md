---
name: osint-fact-checking
description: Structured AI agent skill for analyzing claims, verifying sources, detecting manipulation or out-of-context framing, and producing neutral OSINT fact-check summaries.
---

# OSINT Fact-Checking & Claim Verification

Use this skill to audit general posts, statements, screenshots, statistics, and links before publishing or relying on them.

## 1. Claim Extraction & Separation

- Separate the post into **atomic claims** (who, what, where, when, numbers, attribution).
- Distinguish **explicit claims** from **implied framing** (headlines, captions, hashtags, selective crops).
- Flag unverifiable opinions or value judgments separately from factual assertions.

## 2. Verification Workflow

1. **Source & Provenance Check:** Identify the primary source, author, publication time, and whether the item is a repost, translation, or paraphrase.
2. **Corroboration:** Cross-check key claims against independent, credible primary or institutional sources; note where only single-side or anonymous reporting exists.
3. **Context & Temporal Check:** Verify whether quotes, photos, charts, or statistics are reused from an earlier event or stripped of denominators/timeframes.
4. **Media & Text Consistency:** Check if attached screenshots, charts, or captions actually support the claim; if a mismatch is detected, report it explicitly rather than filling gaps.
5. **Math & Unit Audit:** Recompute percentages, totals, conversions, and comparisons; flag missing baselines or cherry-picked ranges.

## 3. Verdict Scale

Assign one verdict per claim (and an overall summary if needed):

- **Verified:** Supported by independent, reliable evidence matching the claim's scope.
- **Partially Verified / Missing Context:** Core element exists, but dates, numbers, attribution, or framing are distorted or incomplete.
- **Unverified:** Insufficient or conflicting evidence to confirm or refute.
- **Disputed / Contradicted:** Credible evidence directly refutes the claim.
- **Manipulated / Fabricated:** Altered media, forged attribution, or invented figures/sources.

## 4. Guardrails & Output Rules

- **No Fabrication:** Never invent URLs, quotes, citations, archives, or confirmation status.
- **Confidence & Limits:** State what was checked, what could not be accessed (paywalls, deleted posts, private accounts), and why.
- **Neutral Tone:** Keep language matter-of-fact and free of partisan labels.
- **Output Structure:**
  - **Claim Summary:** Short list of extracted claims with verdicts.
  - **Evidence & Checks:** Key corroboration, contradictions, or context gaps per claim.
  - **Open Questions / Next Steps:** Specific queries or primary records needed to resolve `Unverified` items.

## 5. AI Disclaimer

Always append the following disclaimer at the very end of the fact-check summary:

`Analytically processed via Gemini AI (claim extraction, source verification, context auditing, and neutral OSINT fact-check reporting).`
