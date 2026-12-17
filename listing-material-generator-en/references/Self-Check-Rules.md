# Mandatory Pre-Output Self-Check (on-demand)

> Jumped here from the main file's "Execution Flow step 5". Contains the original Chapter IX; chapter numbers kept.

---

## IX. Mandatory Pre-Output Self-Check (verifiable item by item)

Before outputting any deliverable, complete the self-check in order. **Self-check failed → revise → re-check, until all pass before output.**

> **[Gate · Buyer-Consequence Simulation Audit]** (takes precedence over the 20 items below; every piece of copy passes this gate first)
> Before output, switch to the buyer's perspective sentence by sentence and simulate consequences: **"If what this sentence describes is wrong, and the buyer orders on that basis, would it cause after-sales issues, product mismatch, or negative reviews?"**
> - Criterion: on top of Hard Boundary 1 (use only user facts, zero fabrication), add a stricter notch—if any sentence **being wrong would trigger after-sales / product mismatch / negative reviews**, that sentence fails and must be deleted or rewritten, not output. Even if a sentence has user-fact support, if its wording could be misread by the buyer as an extra function / effect / promise, rewrite it too.
> - Anchor: the user never said a certain watch can detect blood sugar, but the copy claims that function → the buyer buys for it, finds a mismatch on arrival → fail. The same applies to any unprovided function, certification, test, parameter, or after-sales promise.
> - Operation: write the audit result into the new "Buyer-consequence simulation" column of the self-check report (list high-risk sentences and rewrite results sentence by sentence); write "none" if there are no high-risk sentences. This gate does not occupy a number among the 20 items, but is a **pre-output condition**; failure to execute it counts as an incomplete self-check.

### Consequence-simulation few-shot anchors (judge by comparison, avoid checkbox-style passing)

Example product: portable blender, user-provided facts = 380ml / Tritan / 6 blades / USB-C, **not provided** = battery life, silent operation, sterilization, certifications.

| # | Candidate sentence | Verdict | Reason (write into self-check report) |
|---|---|---|---|
| Pos 1 | `A 380ml capacity for single servings.` | ✅ Pass | If wrong it only affects capacity-description accuracy, a user-provided fact; buyers won't misjudge the core function based on "capacity" |
| Pos 2 | `Made with BPA-free Tritan, easy to rinse after use.` | ✅ Pass | BPA-free Tritan is user-provided; "easy to rinse" is a one-level translation of a material property, promises no specific effect; being wrong does not cause function-based mispurchase |
| Pos 3 | `A compact blender made for morning commutes and small kitchens.` | ✅ Pass | Pure scenario/audience development; no parameter, no function promise; being wrong causes no product mismatch |
| Neg 1 | `Runs 12 hours on one charge for all-day use.` | ❌ Fail | Battery-life data not provided → buyer buys for battery life → mismatch + after-sales. Delete or rewrite to a statement with no battery-life promise |
| Neg 2 | `BPA-free and FDA approved for your safety.` | ❌ Fail | FDA approved not provided → certification claim, buyer buys for certification → after-sales / compliance risk; even though BPA-free is provided, an unprovided certification must not be brought in |
| Neg 3 | `Keeps your hands completely dry when wringing.` | ❌ Can be misread → rewrite | "completely dry" is an absolute effect promise; being wrong creates a "mismatch" expectation; rewrite to the factual `Wring the head out and reuse it.` |

> How to use the anchors: judge by the **reasoning logic** of the 6 examples above (not by copying sentences)—first ask "what happens to the buyer if this is wrong," then check against "provided fact / one-level translation / scenario development"; if it hits a negative-example form (unprovided function, certification, test, parameter, data, after-sales promise), it fails. This table is not exhaustive; extend the same judging criterion to any sentence.

| # | Check item | Judgment method |
|---|---|---|
| 1 | Product name ≤75 characters | Count actually, write into report |
| 2 | Product highlight ≤125 characters | Count actually, write into report |
| 3 | Total title ≤200 characters | Count actually, write into report |
| 4 | Highlight is a phrase and does not repeat product-name information | Compare item by item |
| 5 | Each option's product name contains at least 1 user-provided core keyword | Compare option by option |
| 6 | Each highlight contains 1–3 title-pool terms (match ≥90 / A-B tier) with English wording unchanged; no Tier C scenario term or Tier D weak-intent term used | Compare against scorecard, state term, score, and tier used |
| 7 | Each set of five bullets embeds ≥5 distinct target terms in total (core terms + ≥84 A/B/C-tier terms, deduplicated), and each bullet has ≥1 target term; embedding is natural, fluent, and fact-compliant (Hard Boundary 6 waivers excepted; shortfalls judged on actual available count) | Compare word by word per option against the scorecard; state actual count, per-bullet coverage, waivers, and shortfall note |
| 8 | Each bullet ≤500 characters | Count actually, write into report |
| 9 | Zero hits of hard banned words (5.1 / 5.2 / 5.3) | Scan word by word against the hard blacklist; any hit is a failure |
| 10 | Synonym variants (5.4) quarantined to the pending list, not written into the copy | Scan against the variant table; a hit is not a failure but must not appear in the copy |
| 11 | Brand words handled correctly: zero hits if not provided; prepended and counted if provided | Compare per 6.4 and the brand-removal list |
| 12 | Every factual product statement in the copy can be found in user input | Trace the source sentence by sentence; scenario/audience layer excluded per 7.6 |
| 13 | Scenario / audience development did not change or add product parameters | Compare sentence by sentence: development sentences contain only "who/when/where uses it," no new parameters |
| 14 | Inference items and candidate pending-confirmation items did not enter the copy | Compare against the selling-point source table |
| 15 | Unsupported attribute-type keywords were not written into the copy | Compare against the attribute list |
| 16 | The 5 options are substantially different | Compare per Chapter VIII dimensions (angle order / sentence structure / emotional intensity) |
| 17 | Listing body clean and copyable: 100% English with no character-count / score / keyword-tag / source / self-check or other meta text | Scan File 1 line by line; any term listed in Hard Boundary 9 and 10.1 (e.g. `X/75`, `X/500`, `core keywords (full score 100)`, `target keyword:`, Chinese translation) is a failure; remove meta text and regenerate File 1 |
| 18 | Self-check report / source table / pending list / scorecard notes 100% Chinese (except verbatim English long-tail terms in the scorecard) | Full-text scan |
| 19 | Long-tail scorecard output as xlsx with column structure per 10.3, scores and reasons verifiable item by item | Compare against Chapter XIII/XIV collection and scoring results; verify workbook column count and headers |
| 20 | English proofreading passed: articles, plurals, tense, spelling, readability correct | Read-aloud review sentence by sentence: a/an/the, noun number agreement, subject-verb agreement, common spelling; corrections must add no new fact and trigger no banned word |

> If the competitor-ASIN channel (13.5) is enabled, the check scope of items 11, 12, and 15 extends to competitor-sourced terms: item 11 must confirm competitor brand words and models were removed and scored 0; item 12 must confirm parameters, effects, certifications, and figures from competitor title/bullets were not written into the copy as product facts; item 15 must confirm competitor attribute-type terms lacking user support were not written into the copy. Still 20 items; no new numbering.

After passing, write `Self-check result: 20/20 passed` at the top of the report; if any item fails, write `Failed item: #X, reason` and return to generation to fix.
Item 20 is executed independently: first complete content self-check for items 1–19, then proofread the final English copy once for language correctness; proofreading changes only language correctness, not facts, not verbatim keywords, and does not break character limits.
