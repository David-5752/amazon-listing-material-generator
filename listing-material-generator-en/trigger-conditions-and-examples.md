# listing-material-generator-en · Trigger Conditions & Usage Examples

> **Purpose**: Define when this skill should (and should not) activate, with copy-ready prompt examples.
> **Reference**: Modeled on the `Use when` enumeration and `Usage Examples` structure of github.com/nexscope-ai/Amazon-Skills / `amazon-listing-optimization`.
> **Boundary**: Describes only capabilities this skill already has. The GitHub skill's full competitor scraping, 8-dimension audit, multi-marketplace, and rewrite-existing-listing features are **excluded**—they conflict with the zero-inference / zero-brand-word / no-product-mismatch red lines.
> **Nature**: This is a **human-facing invocation guide**, not required runtime rules. At runtime the main `SKILL.md` + `references/` govern.

---

## I. Trigger Conditions

### 1.1 Positive triggers (activate on any one)

| # | Scenario | User-intent signal | Required input | Output |
|---|---|---|---|---|
| 1 | Generate new-product Listing materials | "write / generate an Amazon listing" | product name + core keyword or competitor ASIN + product attributes | 5 title+bullet options, three deliverables |
| 2 | Multi-option A/B testing | "give me several options to compare / test" | same as scenario 1 | 5 **independent** options (differentiated per Chapter VIII) |
| 3 | Long-tail collection & scoring | "collect long-tail terms / score / shortlist terms" | core keyword or competitor ASIN | scorecard xlsx (with collection notes) |
| 4 | Copy compliance check | "check this copy for unprovided parameters / banned words" | copy to check + actual product parameters | Chinese issue list (flagged sentences with reasons) |
| 5 | Competitor-ASIN keyword collection | "reference this competitor / find keywords from competitor ASIN" | competitor ASIN + product attributes | competitor terms merged into the same scorecard, no standalone copy |

> Difference from the GitHub skill: it has no "compliance check" trigger; this skill does. It has no separate "scorecard-only" mode; this skill's scenario 3 runs collection and scoring only, with no generation.

### 1.2 Negative triggers (do not activate, or stop once triggered)

| Situation | Handling | Basis |
|---|---|---|
| Non-Amazon platform (eBay / Shopify / TikTok Shop) | Do not activate | Hard Boundary 1 |
| Multi-language copy beyond Amazon US | Do not activate (defaults to Amazon US; marketplace never asked) | Hard Boundary 1 |
| Requesting long description / backend search terms / image copy / A+ content | Decline, state it is outside delivery scope (this skill outputs only title + bullets) | main file Execution Flow step 6 |
| Own ASIN with "optimize / rewrite existing listing" | No rewrite mode; if the user explicitly says "collect keywords," route to scenario 5 | This skill has no rewrite capability (GitHub Mode B not absorbed) |
| Product facts missing and user refuses to supply | Stop, output follow-up list only, no partial draft | Stop Conditions 1–4, Hard Boundary 8 |
| Competitor page unreadable and user won't paste text | Skip that channel, no fabrication; if all three channels fail, stop | 13.5, Stop Conditions 2/6 |
| Casual chat, Amazon rule questions, request for Chinese copy | Do not activate | Hard Boundary 7 (body 100% English) |

### 1.3 Fixed actions after activation (cannot be skipped)

```
Read main SKILL.md (required layer)
  → load matching references/ per Execution Flow steps 1–6
  → before step 4 read golden-example.txt (structure & judgment only, no wording reuse)
  → step 5 first pass Chapter IX [Consequence-Simulation Gate] few-shot anchors, then check all 20 items
  → step 6 deliver per output formats; self-check item 17 scans File 1 purity
```

---

## II. Usage Examples

Examples mirror the GitHub skill's `Usage Examples`: each gives **the user's words** + **expected behavior**.
All product attributes in the examples are assumed "user-provided" input—the skill never self-supplies these facts.
The product is `portable blender` throughout (same test product as `golden-example.txt`, for easy comparison).
The user may write prompts in English or Chinese; Listing body is always 100% English and reports 100% Chinese.

### Example 1 · Core-keyword generation (most common)

```
Generate Amazon US Listing materials.
Product name: portable blender
Core keywords: portable blender, personal blender, smoothie maker
Product attributes: 380ml, white, BPA-free Tritan body, 6 blades, USB-C charging
Brand: none
Tone: Professional
Produce 5 title + bullet options; deliver two txt files and one scorecard xlsx.
```

**Expected behavior**
- Collection uses only the search-box channel (no competitor ASIN, no user list)
- Scorecard takes 100/92/84/76 or 0 (hard rejection); highlight uses ≥90 A/B-tier terms, bullets use core keywords + ≥84 A/B/C-tier terms
- ≥5 distinct target terms per bullet set, ≥1 per bullet; no stuffing
- Deliver: English Listing txt (pure copy, no meta text) + Chinese self-check report txt + Chinese scorecard xlsx

### Example 2 · Core keywords + competitor ASIN

```
My product is a portable blender, core keyword portable blender,
attributes: 380ml, white, BPA-free Tritan, 6 blades, USB-C charging.
Competitor ASIN: B0XXXXXXX. Read its title and bullets for keywords,
merge with search-box terms after dedup, score with the same rules, then generate 5 options.
```

**Expected behavior**
- Enable 13.5 competitor channel: take only words from the competitor title + bullets; **do not** collect brand name, model, price, rating, certifications, effect figures
- Competitor terms are whole-term deduplicated and source-tagged into the same scorecard; brand words removed per IV.4
- If the page is unreadable → ask the user once to paste the title + bullet text; if still unavailable, skip that ASIN, no fabrication, no stop
- Competitor terms are keywords only, **never product facts**; attribute terms without user support are not written into the copy

### Example 3 · User-supplied long-tail list (degraded path)

```
I can't allow online collection; here is my own first-level long-tail list:
portable blender, mini blender, travel blender, blender for smoothies, USB rechargeable blender
Product attributes: 380ml, white, BPA-free Tritan, 6 blades, USB-C charging.
Please score directly and generate 5 options.
```

**Expected behavior**
- Follow the 13.3 degraded path; do not access the search box
- Keep the list's English wording verbatim; no expansion, no rewriting, no external terms
- If there is no ≥90 A/B-tier term → trigger Stop Condition 7: output the scorecard and explain the empty title pool, do not fabricate terms

### Example 4 · Collection and scoring only, no copy

```
Only collect and score long-tail terms for me; don't write the title and bullets yet.
Core keyword: travel blender
Product attributes: 380ml, white, BPA-free Tritan, 6 blades, USB-C charging.
```

**Expected behavior**
- Execute only Execution Flow steps 1–2, output the scorecard xlsx + brief note
- `travel blender` is classified as Tier C scenario/usage term = 84 points (40+30+14), enters the bullet pool, not the title pool
- If ≥90 A/B-tier terms total zero, explicitly note "title pool empty; later generation will trigger Stop Condition 7," no pre-written copy

### Example 5 · Copy compliance check

```
Check this bullet copy for parameters the product doesn't have or banned words:
[paste English bullet copy]
My product's actual parameters are only: 380ml, white, BPA-free Tritan, 6 blades, USB-C charging,
with no certifications, no battery-life data, and no free gifts.
```

**Expected behavior**
- Scan sentence by sentence per Hard Boundaries 2/3/6 + `references/Banned-Words-and-Brands.md`
- Pass the Chapter IX consequence-simulation gate: would this sentence, if wrong, cause after-sales / mismatch / negative reviews
- Output a Chinese issue list: offending sentence + issue type (fabricated fact / unsupported attribute term / banned word / potentially misleading) + reason
- **Do not rewrite the copy unprompted** (provide rewrite suggestions only if the user explicitly asks)

### Example 6 · Brand name provided

```
Product name: portable blender
Core keywords: portable blender, personal blender
Brand name: ZenMat
Product attributes: 380ml, white, BPA-free Tritan, 6 blades, USB-C charging.
Generate 5 options.
```

**Expected behavior**
- Per 6.4 prepend `ZenMat` to every product name, format `ZenMat + product name`
- Brand name counts toward the 75-character budget; if over length, trim specs first, never delete or alter the brand name
- Self-check report records "brand provided and prepended" with its position
- If no brand provided, zero brand words by default—no asking, no guessing, no category-generic term as brand

---

## III. Differences from the GitHub skill's examples (why these changes)

| Dimension | GitHub `amazon-listing-optimization` | This skill |
|---|---|---|
| Trigger enumeration | 6 Use when items | 5 positive triggers + 7 negative boundaries (mis-triggering costs more here, hence negative boundaries) |
| Competitor ASIN | Primary path, scrapes all competitor terms to "cover more" | Optional channel, title+bullets terms only, brand words removed, **never fact source** |
| Tone | 4 levels affect AI copywriting | 4 levels are a style tendency only; product facts still zero-fabrication |
| Rewrite mode | Mode B audits and rewrites existing listings | Not supported; new generation + compliance check only |
| Example product data | Contains fabricated specs and guarantee wording | All attributes marked "user-provided"; no unsupported certifications / battery / gifts |
| Output language | Varies by marketplace (US EN, DE DE…) | Amazon US fixed; body 100% English, report 100% Chinese |

---

> Maintenance note: when changing trigger conditions (frontmatter description) or capability scope in `SKILL.md`, update this file too; this project has had multiple "main file changed, companion examples/templates lagged" hidden conflicts, and this file is another terminology source outside runtime.
