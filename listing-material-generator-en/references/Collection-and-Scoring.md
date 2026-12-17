# Long-Tail Collection & Scoring Rules (on-demand)

> Jumped here from the main file's "Execution Flow steps 1–2". This file holds the original Chapter XIII (collection) and Chapter XIV (scoring); chapter numbers are kept for cross-referencing with the main file.

---

## XIII. Long-Tail Keyword Collection Rules

### 13.1 Collection goal
Using the user-provided **core keyword**, collect first-level long-tail keywords from Amazon search-box autocomplete to form a collection table.

### 13.2 Search-box collection (primary channel)
1. In the Amazon US search box, enter the core keyword and read the autocomplete (suggest) first-level long-tail terms.
2. Then enter "core keyword + one space + each letter A to Z", reading dropdown suggestions letter by letter.
3. Throughout, **never click the search button and never press Enter**, to avoid rate limits from frequent actions.
4. Empty results (e.g. "No suggestions") are recorded as empty as-is; do not add or fabricate terms.

### 13.3 Collection table structure (first-level long-tail terms)
| No. | First-level long-tail term | Chinese translation | Source |
|---|---|---|---|
| 1 | ... | ... | search box / competitor ASIN-xxx / user list / user core term |

- Terms collected directly from the core term, from A–Z, from competitor ASIN, and from the user list are merged with **whole-term deduplication** and renumbered.
- Tag each term's source for self-check traceability; competitor-sourced terms must be echoed separately in the self-check report (see `Output-Formats.md` 10.2).
- Give a Chinese translation for each term, accurately matching the English source term, without fabricating product attributes.
- After collection, pass to Chapter XIV for scoring.

### 13.4 Degradation when access is unavailable
If the environment cannot access the Amazon search box: do not fabricate terms and do not claim collection occurred. Ask the user for a first-level long-tail list (at least English terms; preferably with Chinese translations), then score per XIV; if the user cannot provide it, stop per the main file "XI. Stop Conditions" item 6.

### 13.5 Competitor ASIN collection rule (optional channel)
Enabled only when the user provides a competitor ASIN; otherwise skip this section without affecting the main flow. A competitor ASIN is a **keyword source only, never a product-fact source** (see main file Hard Boundaries 5, 6).

**13.5.1 Collection scope (only these)**
- Open the competitor product page (US marketplace `https://www.amazon.com/dp/<ASIN>`; use the corresponding domain if the user specified another marketplace) and read the words appearing in the **title** and **bullet points**.
- Extract only **noun phrases / category terms / spec terms / scenario terms** as candidate keywords, keeping the English wording verbatim.
- **Never collect**: competitor brand names, models, prices, star ratings, review counts, certifications, effect figures, after-sales promises. These are not keywords and writing them into the copy causes brand infringement or product mismatch.
- If a competitor brand term enters the collection table, score it 0 and remove it per main file IV.4 and XIV Step 1, and record it in the self-check report's "brand-word removal list".

**13.5.2 Reading method and degradation**
1. First try reading the competitor page text (browser open or webpage read; take visible title and bullets).
2. If reading fails, returns a verification page, or fields are incomplete: **do not fabricate and do not claim collection**. Ask the user once for that competitor's title and bullet text; on receipt, extract per 13.5.1; if the user cannot provide it, skip that ASIN and note it in the self-check report—no stop (the search-box or another channel still works).
3. Never use fixed regex scripts to scrape page HTML (they break when Amazon changes markup and drag in brand words and prices); this rule is method-agnostic: "read the text if you can, ask the user if you can't."

**13.5.3 Merge and tagging**
- Merge competitor terms, search-box terms, and the user list into the same collection table with **whole-term deduplication** (see 13.3).
- Tag each term's source in the collection table: `search box` / `competitor ASIN-<ASIN>` / `user list` / `user core term`, for self-check traceability.
- After merging, score all uniformly per Chapter XIV with **unchanged scoring rules**; competitor terms are equally subject to brand-word hard rejection, parameter-conflict hard rejection, and confidence calibration.
- Echo in the self-check report: competitor ASIN list, collected-term count per ASIN, competitor-sourced terms adopted (title pool match ≥90 / bullet pool match ≥84), and number removed as brand words.

**13.5.4 Isolation from the generation stage**
Competitor terms enter only the "keyword pool" for scoring and adoption; they **must not be written directly into the copy as selling points or product facts**. Attribute-type terms (waterproof, BPA-free, capacity, battery life, etc.) lacking user-provided product support are handled per Hard Boundary 6—pending-confirmation list only, never the copy.

---

## XIV. Long-Tail Keyword Scoring Rules (scoring prompt)

> Usage: treat this section as a standalone prompt. Variable `{{product_params}}` takes "main file II. 2.1 product attributes + user-provided selling points"; `{{keywords}}` takes all first-level long-tail terms from the "XIII. collection table"—**including competitor ASIN terms (13.5)**, already merged with whole-term deduplication; scoring treats all sources alike. Output the result as the long-tail scorecard xlsx per `Output-Formats.md` 10.3.

```text
# Role
You are a senior Amazon operator skilled at keyword relevance evaluation and advertising screening. Strictly follow the rules below to score the given product and keyword list term by term.

# Input
[Product parameters]
{{product_params}}

[Keyword list]
{{keywords}}

# Scoring rules

## Step 1: Hard rejection (any hit → 0 points, do not compute further)
- Category mismatch: the keyword describes another product, or points to an accessory/consumable/replacement part rather than the main product
  [Subject-determination method] First find the keyword's head word (main noun, usually the last core noun in the phrase; modifiers such as brand, scenario, spec, and usage words do not change the subject).
  - Example: car humidifier oil → head word oil (essential oil), subject is essential oil, not a humidifier → 0
  - Example: car humidifier pad → head word pad (accessory), subject is an accessory → 0
  - Example: essential oil car humidifier → head word humidifier, subject is still a humidifier; essential oil is a modifier/function → not rejected here; proceed to Steps 2–3 as parameter-not-provided
- Brand words, trademarks, model/style names
- Sensitive or non-compliant words, absolute claims (best / no.1 / medical claims, etc.)
- Known parameter conflicts: spec parameters in the keyword (capacity, size, material, power, power-supply method, color, etc.) conflict with the product's actual parameters

## Step 2: Match score (out of 100, three weighted dimensions, computed only if not hard-rejected)
The match score measures only "term-to-product fit + purchase-intent strength." **Scenario/audience applicability is not scored here**; it moves to Step 3 confidence—it is a judgment certainty, not part of match, and double-counting causes tier overlap.

| Dimension | Full score | Scoring standard |
|---|---:|---|
| Product-body consistency | 40 | Full if the keyword and product are the same category; uncertain shape/form/style treated as a gap and moved to confidence |
| Explicit parameter fit | 30 | Full only if a parameter mentioned in the keyword is present in the product and consistent; conflicts already rejected in Step 1; not provided is not deducted here, moved to confidence |
| Purchase-intent strength | 30 | A precise spec term 30; B generic category term 22; C scenario/usage term 14; D form/decorative/novelty weak-intent term 6 |

The four intent tiers differ by 8 points each, and the first two dimensions (body/parameters) are fixed at 40+30=70 when "same category and no parameter conflict," so **each tier's match score is a reproducible single point, not a range**.

## Step 3: Confidence calibration (key; carries scenario judgment + parameter certainty)
Confidence handles two things: scenario/audience applicability and parameter certainty. It decides whether a term may enter a pool; it does not change the Step 2 match score.
- High: all parameters involved are provided by the product, and scenario/audience applicability is clear → score can be used directly
- Medium: only scenario/audience applicability is judged (no parameter gap), and AI has stated its basis → usable
- Low: body parameters such as spec, power supply, function, or form are missing → mark "tentative score"; do not enter any pool until parameters are supplemented
- Note: scenario/audience applicability is always judged by AI; never ask the user about it, and never mark low confidence solely for lack of positioning information

# Scoring anchors (calibration baselines; read these before scoring)
Example product: portable blender, parameters = 380ml / white / Tritan / 6 blades / rechargeable / USB-C charging / BPA-free. When scoring, first classify the term into tier A/B/C/D/E, then assign the tier's fixed score; anchor numbers must be reproducible by the three dimensions.

## Fixed anchor term table (tier boundaries, suppress drift)
| Tier | Match score | Term type | Representative terms for this product | Three-dimension composition (body/param/intent) |
|---|---:|---|---|---|
| A · precise spec term | 100 | category term + provided spec parameter | `portable blender 380ml`, `USB rechargeable blender 380ml` | 40/30/30 = 100 |
| B · generic category term | 92 | category term + generic modifier, no spec | `portable blender`, `personal blender`, `mini blender`, `smoothie maker` | 40/30/22 = 92 |
| C · scenario/usage term | 84 | category term + scenario/usage word, parameters provided | `travel blender`, `blender for smoothies`, `on the go blender` | 40/30/14 = 84 |
| D · form / weak-intent term | 76 | form, decorative, novelty weak purchase intent | `novelty portable blender car shape` | 40/30/6 = 76 |
| E · hard rejection | 0 | category mismatch / accessory / brand word / conflicting parameter | `blender recipes book`, `blender replacement blades` | not computed, dimension columns empty |

> Classification is "classify first, then assign the fixed score": the same term form lands stably in the same tier and score, suppressing drift. Tiers are single points, non-overlapping, with no ranges; do not fine-tune within a tier—fine-tuning is the source of drift. Only a hard rejection or an explicit parameter conflict rewrites the score to 0. If a term has features of multiple tiers (e.g. `portable blender 380ml for travel` has both spec and scenario), classify by the **higher-intent tier** (A); the scenario aspect is reflected in the confidence scenario judgment, not double-counted. Cross-tier moves need an explicit reason in the scoring rationale.

## Detailed anchors
- [100 · Tier A · precise spec] `portable blender 380ml`: head word blender = body; capacity 380ml matches provided parameter → body 40 + param 30 + intent 30 = 100. Reason: body consistent, 380ml matches provided parameter, strong spec-term intent, no gap.
- [92 · Tier B · generic category] `mini blender`: head word blender = body; no spec parameter word, parameter dimension gets full 30 under "not provided, no deduction"; generic category intent 22 → 40+30+22 = 92. Reason: body consistent, generic category term, no parameter gap.
- [84 · Tier C · scenario/usage] `travel blender`: head word blender = body; travel is a scenario/usage modifier, not a spec; scenario applicability judged in confidence → body 40 + param 30 + intent 14 = 84. Reason: body consistent, scenario/usage term, scenario applicability see confidence.
- [76 · Tier D · weak intent] `novelty portable blender car shape`: head word blender = body; no spec conflict so parameter dimension gets 30; novelty + car shape is weak intent → 40+30+6 = 76; confidence low (form and product shape not provided), deferred, not in any pool.
- [0 · Tier E · hard rejection] `blender recipes book`: head word book (book), subject is a recipe book, not a blender → category mismatch, directly 0, other dimensions empty. Reason: head word book, subject is not this product, hard-rejected for category mismatch.
  > Note: this rule moves both "missing parameters" and "scenario applicability" to confidence rather than deducting points, so a non-hard-rejected term has only four possible match scores: 100 / 92 / 84 / 76. If you compute a different value, the tier classification or dimension tally is wrong. Search volume, competition, and other opportunity data are outside this table's scope (no data source, see `Output-Formats.md` 10.3).
(Anchors do not replace Step 1 term-by-term subject determination; when multiple features hit at once, Step 1 hard rejection takes precedence.)

# Output format
Output a table with fields in this order:
keyword | Chinese translation | hard-rejection reason | body 40 | param 30 | intent 30 | match score | confidence | parameters needed | suggested action | scoring reason

- When the match score is 0, leave other dimensions empty and state the hard-rejection reason
- For low-confidence rows, fill "suggested action" with "defer, pending parameters"
- Every row must have a scoring reason stating the tier classification basis and pluses/minuses; scenario judgments go into the confidence note

# Hard constraints
- Zero fabrication: never guess data the user did not provide; missing data goes into confidence and "parameters needed"
- Scenario/audience judgments may only be reasonable inferences from product parameters; never fabricate attributes the product is not labeled with; when uncertain, explain in the scoring reason
- Do not fabricate product attributes; this table has no search-volume / competition opportunity-data columns (no data source, see `Output-Formats.md` 10.3)
- Category-agnostic: the rules above apply to any category; never apply a specific category's parameters or scenarios
```
