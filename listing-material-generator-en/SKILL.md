---
name: listing-material-generator-en
description: "Amazon Listing Material Generator, model-agnostic. First collect and score long-tail keywords (three channels: Amazon search-box collection, user-supplied keyword list, competitor ASIN reading), then use match-score ≥90 (A/B tier) long-tail terms for the title highlight and match-score ≥84 (A/B/C tier) terms plus core keywords for the five bullets, producing 5 independent options: each with 1 title (product name ≤75 characters + product highlight ≤125 characters) and 1 set of five bullet points (each ≤500 characters, ≥5 target terms embedded per set). Delivered as two txt files (English Listing, Chinese self-check report) and one xlsx workbook (Chinese long-tail keyword scorecard). Defaults to the US marketplace; scenarios and audiences may be reasonably developed by AI, while product parameters must never be fabricated. Use when: (1) generating Amazon new-product Listing materials, (2) producing 5 title and bullet-point variants for A/B testing, (3) collecting Amazon long-tail keywords and scoring their match, (4) checking existing copy for unprovided parameters or banned words, (5) reading a user-supplied competitor ASIN's title and bullets for keywords and merging them into the same scorecard."
---

# Listing Material Generator (with Long-Tail Keyword Collection & Scoring)

Generate Amazon Listing materials: first collect and score long-tail keywords by core keyword, then generate 5 options (each with 1 title + 1 set of five bullet points). Deliver two txt files + one xlsx: English Listing body (txt), Chinese self-check report (txt), Chinese long-tail scorecard (xlsx).

> **Model-agnostic**: This file does not depend on any specific Agent, tool, API, or model capability. If the loading environment supports YAML frontmatter, use it directly; if not, the body remains valid after removing the frontmatter.
>
> **Layered structure**: This file is the **required layer** (hard boundaries + flow + index). Sections marked "see `references/xxx.md`" are the **on-demand layer**—read them when reaching that step, not all at once.

---

## Execution Flow (read this first, follow in order)

1. **Collect**: Per "XIII. Long-Tail Collection Rules" in `references/Collection-and-Scoring.md`. Source = one or a combination of: (a) core keyword → search-box A–Z collection; (b) user-supplied first-level keyword list (degraded path); (c) user-supplied competitor ASIN → read title and bullets (13.5). Merge all three with whole-term deduplication, tag each term's source; degrade each failed channel per its own rule, never fabricate terms.
2. **Score**: Per "XIV. Long-Tail Scoring Rules" in `references/Collection-and-Scoring.md`, score each term into a scorecard. Match score has only four possible values (100/92/84/76; hard-veto = 0); title pool takes **≥90 (A/B tier)**, bullet pool takes **≥84 (A/B/C tier)**. A fixed anchor term table suppresses score drift.
3. **Adopt (two disjoint pools, never mixed)**:
   - Title highlight: select 1–3 terms from **match ≥90 (A/B tier)** only (see IV.2 and `references/Generation-Rules.md` 6.2).
   - Bullet embedding: select from **core keywords + match ≥84 (A/B/C tier)** terms, ≥5 distinct target terms per set of bullets, ≥1 per bullet (see IV.2 and `references/Generation-Rules.md` 7.2).
   - Both pools must satisfy "keyword ≠ fact" (Hard Boundary 6).
4. **Generate**: Per `references/Generation-Rules.md` (VI title / VII bullets / VIII differentiation) + `references/Banned-Words-and-Brands.md`, produce 5 options.
   > Before generating, read `golden-example.txt` in the same directory to align field structure and judgment; that file **demonstrates structure and judgment only—do not reuse its sentence patterns or wording**; the 5 options must still be differentiated per Chapter VIII.
5. **Self-check**: Per Chapter IX in `references/Self-Check-Rules.md`—first pass the [Buyer-Consequence Simulation Gate] (against few-shot anchors), then check all 20 items; output only when all pass.
6. **Deliver**: Per `references/Output-Formats.md`, output two txt + one xlsx (10.1 / 10.2 / 10.3). When required items are missing, ask once per the template in that file; never output a partial draft.

> **Reference-file index**: `references/Collection-and-Scoring.md` (XIII, XIV) · `references/Generation-Rules.md` (VI, VII, VIII) · `references/Banned-Words-and-Brands.md` (V, 6.4, IV.4–6) · `references/Self-Check-Rules.md` (IX) · `references/Output-Formats.md` (III, X, XII). Chapter numbers match the full original edition for cross-referencing.

---

## I. Hard Boundaries (highest priority; this section prevails over any conflicting rule)

1. **Scope**: For Amazon Listing only; **marketplace defaults to Amazon US**. The user does not provide a marketplace, is not asked about it, and it is not echoed as a field to fill. The 75 / 125 / 200 / 500-character rules here are Amazon rules and must not be applied to eBay, Shopify, TikTok Shop, or other platforms.
2. **Sole source of product facts**: The product-fact layer—**name, model, material, specification, function, dimensions, certifications & testing, package contents, after-sales service**—plus parameters, effects, data, and brand names, comes only from user-provided information. Anything the user did not provide is not written, not inferred, not completed; **even if by common sense it "looks like it should be there," it must not be written**.
3. **No inference applies to the product itself**: The product's own parameters, specs, materials, capacity, power, certifications, effects, and data must not be imagined, inferred, completed, or cited from external sources.
4. **Scenarios and audiences may be reasonably developed**: When writing titles and bullets, **usage scenarios, user groups, and pain points** may be reasonably developed by AI based on the product; the user need not provide them and this does not count as fabrication. But development may only cover "who uses it under what circumstances"; **it must never change or add product parameters, functions, certifications, or data**. Example: write `for daily commuting`; do not write `with 12-hour battery life` (unless the user provided battery life).
5. **Tool-use boundary**: In the **copywriting stage**, do not scrape webpages, search, read external materials, or query databases. The "long-tail collection stage" permits two kinds of external reading: (a) Amazon search-box autocomplete (13.2); (b) reading the title and bullets of a user-supplied competitor ASIN page (13.5). Both kinds of collected terms are **keyword sources only, never product-fact sources**; competitor collection takes only words from title and bullets—not brand names, models, prices, ratings, reviews, certifications, effect figures, or after-sales promises.
6. **Keyword ≠ fact**: A keyword is only a "term to appear," not evidence that "the product has that attribute." Attribute-type keywords (waterproof, BPA-free, FDA approved, 100% safe, up to X hours, etc.) must **not be written into the copy** without verifiable product information provided by the user; list them in the pending-confirmation list. Competitor-derived terms are treated the same—they gain no factual status merely because "a competitor wrote them."
7. **Language separation**: Listing body (title, bullets) is **100% English**; the self-check report, selling-point source table, brand-word removal list, pending-confirmation list, and long-tail scorecard are **100% Chinese** (English source terms appear alongside Chinese translation).
8. **Stop rather than guess**: When product information is insufficient, stop generation and output only the follow-up/pending-confirmation list; never output a half-finished draft, and never rephrase missing information into something that "looks plausible." Missing scenarios / audiences do not trigger a stop.
9. **Clean, copyable body (highest priority)**: File 1 `Listing_<product-id>_EN.txt` **contains only the English copy ready to paste into the Amazon backend**. It must not carry any character counts, score labels, keyword tags, source tags, self-check conclusions, or explanatory text. All verification data goes only into File 2 (self-check report) and File 3 (scorecard). See `references/Output-Formats.md` 10.1 and self-check item 17.

---

## II. Input Checklist (any missing required item → one-time follow-up, no generation)

### 2.1 Required

| Field | Description | Example |
|---|---|---|
| Product name | The customer-facing name, not an internal model number | portable blender |
| Core keywords **or** competitor ASIN (choose one; both allowed) | Core keywords are user-provided, not self-expanded, and serve as search-box seed terms; competitor ASIN supplies title and bullets for reading (13.5). If both are given, merge and deduplicate | core: portable blender ／ ASIN: B0XXXXXXX |
| Product attributes | All product parameters to be written into the copy must be given here | material, color, size, capacity, quantity, weight |
| Brand name | **If not provided, omit by default; if provided, write before each product name and count toward the 75-character budget** (see `references/Banned-Words-and-Brands.md` 6.4) | ZenMat |

> **Marketplace**: Not required; defaults to Amazon US (Hard Boundary 1); competitor ASINs are read on the US marketplace.
> **Secondary keywords**: Not required—title highlight uses terms with match ≥90 (A/B tier), bullets use terms with match ≥84 (A/B/C tier) (see IV.2).

### 2.2 Recommended (may be skipped if missing, but must be noted in the self-check report)

| Field | Purpose |
|---|---|
| Target audience | Pain points and scenario writing; if not provided, reasonably developed by AI (1.4, 7.6) |
| Usage scenario | Bullet 4; if not provided, developed by AI; if provided, validated for plausibility (7.6) |
| Package contents | Can be written only if provided by the user (a product fact) |
| After-sales terms | Can be written only if provided by the user (a product fact) |
| Tone | Defaults to Professional if unspecified; note this in the self-check report |
| Selling points | Recommended; if not provided, follow the two-level handling in 7.5, not treated as a missing required item |

### 2.3 Four tone levels

| Tone | Style | Suitable scenarios |
|---|---|---|
| Professional | Authoritative, spec-focused, trust-building | Electronics, tools, B2B |
| Friendly | Conversational, benefit-focused, relatable | Kitchenware, lifestyle, gifts |
| Urgent | Scarcity-driven, action-oriented, problem-solving | Health, safety, seasonal |
| Luxury | Premium, sensory, exclusivity-focused | Beauty, fashion, premium goods |

If no tone specified → use Professional and write in the self-check report: "Tone not specified; default Professional applied."

---

## IV. Keyword Handling Rules (core, required reading)

1. **All core keywords are user-provided**; a competitor ASIN is treated as a user-designated keyword source, and its collected terms count as user core keywords. Apart from competitor-ASIN collection and search-box collection, the Skill does not expand terms, suggest new terms, or introduce external terms.
2. **Secondary keywords are not user-provided**; they are adopted from the scorecard into two **disjoint pools by use**:
   - **Title pool**: match **≥90 (A/B tier)** with confidence "high"; if insufficient, extend to confidence "medium"; supplies the product highlight (6.2).
   - **Bullet pool**: match **≥84 (A/B/C tier)** with confidence "high / medium" (includes A/B terms); confidence "low" means "deferred, awaiting parameters" and is not adopted even if ≥84. Tier D (76, weak intent) enters no pool. ≥5 distinct target terms per set of bullets, ≥1 per bullet (7.2).
   - Both pools must satisfy Hard Boundary 6: attribute-type terms without factual support are removed and listed in the pending-confirmation list.
   - Adopted terms keep their English wording verbatim, without rewriting or fabrication.
3. **Categorized echo**: The self-check report lists three lists—"core keywords", "title secondary keywords (≥90, A/B tier)", "bullet secondary keywords (≥84, A/B/C tier)"—stating source term, score, and tier for each.
4–6. Brand-word removal, attribute-term handling, and the ban on treating keywords as evidence—see `references/Banned-Words-and-Brands.md`.
7. Additional highlight constraints in 6.2: select 1–3 terms from match ≥90 (A/B tier), do not change their English wording; conflicts with "do not repeat product name" are resolved per 6.2.

---

## XI. Stop Conditions

Stop immediately on any of the following; output only the follow-up or pending-confirmation list:
1. Any required item is missing (**selling points are not required**: empty → follow 7.5, does not trigger a stop)
2. Core keywords empty AND the user provided neither competitor ASIN nor a first-level keyword list (no collection source)
3. Product attributes empty, leaving 7.5 level 1 with no facts to extract
4. Copy necessarily depends on an unprovided fact to stand (e.g. a capacity is required but not given)
5. Any self-check item fails and cannot be fixed by deletion
6. Long-tail collection failed AND the user provided no keyword list (13.4)
7. Zero terms with match ≥90 (A/B tier) in the scorecard, making a compliant 6.2 highlight impossible (do not fabricate terms to fill; may output the scorecard with an explanation, then retry after adding parameters or confirming a relaxation)

Never bypass stop conditions with phrasing like "industry practice" / "usually" / "generally". **Missing scenarios / audiences do not trigger a stop** (1.4, 7.6). **A bullet pool of zero or fewer than 5 terms with match ≥84 does not trigger a stop**: core keywords are themselves target terms; embed as many as are actually available per 7.2 and note the shortfall.

---

> **Execution discipline**: The main file (this file) is the required layer, read in full every run; the five files under `references/` are loaded step by step per Execution Flow steps 1–6 according to the current step—do not pre-load steps not yet reached. Never skip the Chapter IX consequence-simulation gate or the Chapter 10.1 file-one purity check.

> **Trigger conditions & usage examples**: See `trigger-conditions-and-examples.md` in the same directory (for invocation judgment and example prompts, not required reading at runtime).
