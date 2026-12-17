# Amazon Listing Material Generator

A **model-agnostic** skill prompt that turns a core keyword (or a competitor ASIN) into Amazon Listing materials: it collects and scores long-tail keywords first, then generates **5 independent title + five-bullet options**. Built for sellers who need copy that is safe to paste into Seller Central — every product claim must come from information you provide, never from the model's imagination.

**Default marketplace:** Amazon US. **Listing language:** 100% English.

---

## What it does

1. **Collect** long-tail keywords from three channels (use one or combine):
   - Amazon search-box autocomplete (core keyword + A–Z)
   - A first-level keyword list you supply
   - A competitor ASIN — reads only its **title and bullets** for keyword terms
2. **Score** every term into a 12-column scorecard. Match score is discrete: `100 / 92 / 84 / 76` (hard-veto = 0). A fixed anchor table keeps scores stable across runs.
3. **Adopt** terms into two disjoint pools:
   - Title highlight: match **≥90** (A/B tier)
   - Five bullets: core keywords + match **≥84** (A/B/C tier), ≥5 distinct target terms per set, ≥1 per bullet
4. **Generate** 5 differentiated options: each = product name (≤75 chars) + highlight (≤125 chars) + five bullets (≤500 chars each).
5. **Self-check** against a 20-item list, gated by a buyer-consequence simulation (would any wrong sentence cause a return, mismatch, or bad review?).
6. **Deliver** three files.

## Deliverables

| # | File | Content |
|---|---|---|
| 1 | `Listing_<product-id>_EN.txt` | Pure, copy-ready English Listing — **no** scores, counts, tags, or annotations |
| 2 | `SelfCheckReport_<product-id>_CN.txt` | Chinese self-check report (sources, keyword adoption, consequence simulation, 20 checks) |
| 3 | `LongTailScorecard_<product-id>_CN.xlsx` | Chinese scorecard with collection notes (12 columns) |

> Note: the Listing is English; the report and scorecard are Chinese. Chinese deliverables are intentional and are not a runtime-language bug.

## Design principles (the red lines)

- **Zero fabrication.** Product facts — name, model, material, specs, functions, dimensions, certifications, package contents, after-sales — come only from what you provide. Even "it probably has this" is not allowed.
- **Competitor terms are keywords, never facts.** A competitor ASIN supplies words only; brand names, models, prices, ratings, certifications, and effect figures are excluded.
- **Keyword ≠ fact.** Terms like `waterproof` or `BPA-free` are not written into copy unless you supply supporting product information.
- **Brand words:** omitted by default; if provided, written before each product name and counted toward the 75-char budget.
- **Stop rather than guess.** Missing required inputs produce a follow-up list, never a half-finished draft.
- **Scenario/audience development is allowed** (who uses it, where, and why) — but never to add or change product parameters.

## Install

This is a plain skill folder, model-agnostic — no dependencies, no API keys, no scripts.

**As a skill (Claude / WorkBuddy / any agent that reads `SKILL.md`):**

```bash
git clone https://github.com/David-5752/amazon-listing-material-generator.git
```

Then copy the folder into your skills directory, e.g.:

```text
~/.claude/skills/listing-material-generator-en/
~/.workbuddy/skills/listing-material-generator-en/
```

If your runtime loads YAML frontmatter, it is used directly; otherwise remove the frontmatter — the body works on its own.

## Usage

Fill in the input template (`input-template.txt`) and paste it to the agent, for example:

```text
Generate Amazon Listing materials:

Product name: portable blender
Core keywords: portable blender, personal blender
Product attributes: 380ml, white, Tritan body, 6 stainless blades, USB-C rechargeable, BPA-free
Brand: (none)
Tone: Professional
```

With a competitor ASIN instead:

```text
Core keywords: (none — use competitor ASIN collection)
Competitor ASIN: B0XXXXXXX
Product attributes: 380ml, white, Tritan body, 6 stainless blades, USB-C rechargeable
```

If the competitor page cannot be read (verification page / incomplete fields), the agent asks **once** for the competitor's title + bullets text; if you cannot provide it, that ASIN is skipped with a note — no fabrication, no full stop.

More prompt examples and activation boundaries: `trigger-conditions-and-examples.md`.

## Repository layout

```text
SKILL.md                              Required layer (hard boundaries + flow + index)
golden-example.txt                    Structure demonstration (do not reuse wording)
input-template.txt                    Input checklist template
trigger-conditions-and-examples.md    Human-facing trigger guide + 6 prompt examples
output-template-listing-en.txt        File 1 structure
output-template-selfcheck-cn.txt      File 2 structure
output-template-scorecard-cn.txt      File 3 structure
scorecard-template.xlsx               Blank 12-column scorecard workbook
references/
  Collection-and-Scoring.md           Ch. XIII collection (incl. competitor 13.5) + XIV scoring
  Generation-Rules.md                 Ch. VI title / VII bullets / VIII differentiation
  Banned-Words-and-Brands.md          Ch. V banned words + brand rules
  Self-Check-Rules.md                 Ch. IX 20-item check + consequence-simulation gate
  Output-Formats.md                   Ch. III follow-up, X deliverables, XII examples
```

## Notes

- Character limits (75 / 125 / 200 / 500) are Amazon rules — do not apply them to eBay, Shopify, TikTok Shop, or other platforms.
- Missing scenarios or audiences do **not** stop generation; AI may reasonably develop them. Missing *product facts* do.
- This project intentionally keeps a strict separation between the English deliverable and the Chinese verification files.
