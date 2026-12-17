# Three Deliverable Formats (on-demand)

> Jumped here from the main file's "Execution Flow step 6". Contains the original Chapter X + Chapter III follow-up template + Chapter XII invocation examples.

---

## III. One-time Follow-up Template (when required items are missing)

List all missing items **at once**, ask a single round; do not ask in a drip-feed of multiple rounds. Do not generate any copy while asking.

```
The following information is still needed before generating the Listing (please provide it all at once):

[Required]
- Product name: ...
- Core keywords: ... (also used for search-box long-tail collection; either these or a competitor ASIN suffices, both allowed)
- Competitor ASIN: ... (optional; on provision, read its title and bullet words and merge with the core keywords after dedup)
- Product attributes (material/color/size/capacity/quantity, etc.): ...

[Recommended — skip if not given; scenarios and audiences may be reasonably developed by me]
- Selling points (each with its supporting product information; if not given, I extract from provided facts per the rules and list candidate selling points for confirmation): ...
- Target audience (developed by me if not given): ...
- Usage scenario (developed by me if not given; validated if given): ...
- Brand name (omitted by default if not provided): ...
- Package contents: ...
- After-sales terms: ...
- Tone (defaults to Professional if not given): ...

Once complete, I will regenerate. The marketplace defaults to Amazon US; secondary keywords need not be provided by you—the title highlight uses terms with match ≥90 (A/B tier) and bullets use terms with match ≥84 (A/B/C tier), adopted from the scorecard. Keyword collection supports two routes—core-keyword search-box collection and competitor-ASIN reading—provide at least one; if the competitor page cannot be read, I will ask you to paste that competitor's title and bullet text, and will not fabricate terms. If an item truly does not apply, write "none" and I will skip it rather than fabricate product parameters.
```

If required items are still missing after the user replies → list the remaining items once more; still do not generate a partial draft.

---

## X. Output Format

Generate **two txt files + one xlsx file**:
- File 1 `Listing_<product-id>_EN.txt` and File 2 `SelfCheckReport_<product-id>_CN.txt`: Notepad format, UTF-8, plain text, no Markdown table syntax.
- File 3 `LongTailScorecard_<product-id>_CN.xlsx`: Excel workbook (.xlsx), structured per 10.3.

If the environment cannot write files, output two txt code blocks in the conversation (user saves as .txt) plus one table (scorecard as a Markdown table; user pastes into Excel and saves as .xlsx).

> **File 1 cleanliness (mandatory, see Hard Boundary 9)**: `Listing_<product-id>_EN.txt` is the finished product for the user to **copy and paste directly** into the Amazon backend; the body must contain only the copyable English text. **No self-check / meta text of any kind may appear in this file**, including but not limited to: `Characters: ... X/75`, `Title-pool terms used (≥90 A/B tier)`, `Scored-100 terms used`, `core keywords (full score 100)`, `target keyword: XXX`, `[X/500]`, source tags, Chinese translations, scores, self-check conclusions, or any explanatory text. Character counts, title-pool term lists, and keyword-embedding checks go only into File 2 (self-check report) and File 3 (scorecard). File 1 is scanned line by line by self-check item 17; any listed meta text is a failure.

### 10.1 File 1: `Listing_<product-id>_EN.txt` (English Listing body, pure copyable copy)

```
AMAZON LISTING PACKAGE

SECTION 1: TITLE OPTIONS

OPTION 1
Product name: [English product name text, directly copyable]
Product highlight: [English highlight text, directly copyable]

OPTION 2
Product name: [English product name text]
Product highlight: [English highlight text]

OPTION 3
...

SECTION 2: FIVE BULLET POINTS

OPTION 1
1. [English bullet text, directly copyable]
2. [English bullet text]
3. [English bullet text]
4. [English bullet text]
5. [English bullet text]

OPTION 2
...

SECTION 3: END
```

> Note: The two title parts (Product name / Product highlight) are given on two separate lines in the file so the user can copy them separately; to join them into a single backend title, connect with one space. All character counts, scores, and keyword checks are **not written into this file**; see 10.2.

### 10.2 File 2: `SelfCheckReport_<product-id>_CN.txt` (Chinese report)

```
LISTING SELF-CHECK REPORT

Self-check result: 20/20 passed (or failed item: #X, reason)

I. Input echo
Product name:
Core keywords (user-provided, verbatim echo):
Competitor ASIN collection (write "not enabled" if not enabled; if enabled, list each ASIN, collected-term count, competitor-source adopted count, brand-word removal count):
Title secondary keywords (adopted from match-≥90 A/B-tier long-tail terms, stating source term, score, and tier for each):
Bullet secondary keywords (adopted from match-≥84 A/B/C-tier long-tail terms, stating source term, score, tier, and confidence for each):
User-provided selling points: (if none, write "not provided, handled per 7.5")
User-provided product attributes:
User-provided usage scenario: (if none, write "not provided, reasonably developed by AI")
User-provided audience: (if none, write "not provided, reasonably developed by AI")
Marketplace: Amazon US (default)
Tone: Professional (default / user-specified)

II. Brand-name status and removal list
Brand status: [not provided, omitted by default / provided: XXX, prepended to product name, counted toward characters]
[Removed brand words, listed one by one; if none, write "none"]

III. Selling-point source table
| Selling point | Source | Enters copy |
[Source: user-provided / user-provided (attribute extraction) / keyword / scenario development / audience development / inference / candidate pending confirmation; inference and candidate pending confirmation always write "no"]

IV. Pending-confirmation list (not written into the copy)
[Unsupported attribute-type keywords, inference items, content skipped because user did not provide it]
[7.5 Level 2 candidate selling-point list: each states the provided fact it is based on, tagged "candidate pending confirmation"]
[7.6 scenario check: implausible / indeterminate scenarios and conflict points]
[5.4 synonym variant hits: original term / location / "needs operator review" mark]
[Scenario / audience development note: reasonably developed by AI; providing real information could further improve precision]

V. Character-count statistics
[List the actual character counts of product name / highlight / total / 5 bullets for all 5 options]
[List the title-pool terms (≥90 / A-B tier) used in each highlight with score and tier]

VI. Keyword-embedding check (per set of five bullets)
[For each option: distinct target terms actually embedded (dedup, ≥5 or shortfall reason) / core-keyword occurrences / ≥84-tier (A/B/C) term occurrences with score and confidence / which target terms in each bullet / embedding fluency check / waivers and reasons]

VII. Buyer-consequence simulation audit (gate, pre-output)
[High-risk sentences and rewrite results; write "none" if there are none]
[Conclusion: passed / failed (list sentences triggering after-sales risk and their handling)]

VIII. Banned-word scan
Absolute claims hit: [none / list]
Promotional words hit: [none / list]
Symbols hit: [none / list]
Synonym variants hit (moved to pending list, not written into copy): [none / list original term + location + "needs operator review"]

IX. Self-check item results
1. Product name ≤75 characters: pass / fail
... (20 items listed one by one, including #6 highlight title-pool term ≥90 check, #7 bullet embedding ≥5 and ≥1-per-bullet check, #13 scenario/audience development check, #20 English proofreading)

X. Option differentiation note
Option 1: priority angles ..., expression focus ..., sentence structure / emotional-intensity difference ...
... (5 options listed one by one)
```

### 10.3 File 3: `LongTailScorecard_<product-id>_CN.xlsx` (Chinese scorecard, Excel workbook)

**File format**: .xlsx (Excel workbook); worksheet named `长尾词打分表`. The same-directory `scorecard-template.xlsx` is a ready-to-copy blank template (with headers, example rows, and a collection-notes sheet); when generating, copy it, delete the example rows, and fill in term by term; column definitions and filling rules are also in `output-template-scorecard-cn.txt`.

**First worksheet `长尾词打分表`**: header row first, one row per term, column order fixed at 12 columns:

| Column | Header | Description |
|---|---|---|
| A | 序号 (No.) | 1, 2, 3... continuous |
| B | 关键词 (Keyword) | English source term, verbatim |
| C | 中文翻译 (Chinese translation) | Accurately matches the English source term |
| D | 硬否决原因 (Hard-rejection reason) | Empty if not rejected; required for 0 score |
| E | 本体40 (Body 40) | Number or empty |
| F | 参数30 (Parameter 30) | Number or empty |
| G | 意图30 (Intent 30) | Number (30/22/14/6 for A/B/C/D tiers) or empty |
| H | 匹配度 (Match score) | Tier single point 100/92/84/76, hard rejection 0; other dimension columns empty when 0 |
| I | 置信度 (Confidence) | high / medium / low |
| J | 需补参数 (Parameters needed) | Required for low confidence, otherwise optional |
| K | 建议动作 (Suggested action) | Low confidence → "defer, pending parameters" |
| L | 评分理由 (Scoring reason) | Required every row; state tier-classification basis and pluses/minuses; scenario judgments go into the confidence note |

> No search-volume / competition columns: this Skill's collection method only reads Amazon search-box autocomplete terms, with no data source for search volume, competition, CPC, or conversion rate; hard constraints also ban fabricating data, so such columns could only ever contain "not provided" and carry no decision value—hence removed. If opportunity data is needed, the operator supplements it externally during the advertising stage, outside this Skill's output scope.

**Second worksheet `采集说明`** (optional; if the environment cannot build multiple sheets, fold into comment rows atop the first sheet): records product name, core keywords, competitor ASIN (if any), product attributes used as scoring basis, collection method (Amazon US search box: core term + space + A–Z letter-by-letter autocomplete + core term alone, no search button clicked; if the competitor channel is enabled, also record per-ASIN collected-term counts from title/bullets and any read-failure degradation), number of terms collected (including competitor-source count), count with match ≥90 (A/B tier), count with match ≥84 (A/B/C tier), and the title-pool and bullet-pool adoption lists (English terms verbatim).

**Format requirements**: bold headers, frozen top row, reasonable column widths (wider reason column); conditional formatting may highlight 100 and 0 scores (optional). Scoring-rule source goes in the notes sheet, not in each data row.

---

## XII. Minimal Usable Invocation Examples

```
Product name: portable blender
Core keywords: portable blender, personal blender, USB rechargeable blender
Selling points: 380ml capacity; USB-C charging; BPA-free Tritan body; 6 stainless blades
Product attributes: 380ml, white, Tritan, 6 blades, rechargeable
Brand name: none
Tone: Friendly
Target audience: none (reasonably developed by AI)
Usage scenario: none (reasonably developed by AI)
Package contents: none
After-sales terms: none

Generate per SKILL.md: first collect and score long-tail terms, then use match-≥90 (A/B-tier) terms for the highlight and core keywords + match-≥84 (A/B/C-tier) terms for the bullets (≥5 distinct terms per set, ≥1 per bullet); output two txt files + one xlsx scorecard.
Marketplace defaults to Amazon US; secondary keywords need not be provided.
```

**Invocation with competitor ASIN (only a competitor ASIN may be given, either-or)**:
```
Product name: portable blender
Core keywords: none (use competitor ASIN collection instead)
Competitor ASIN: B0XXXXXXX, B0YYYYYYY
Selling points: 380ml capacity; USB-C charging; BPA-free Tritan body; 6 stainless blades
Product attributes: 380ml, white, Tritan, 6 blades, rechargeable
Brand name: none
Tone: Friendly
Target audience: none (reasonably developed by AI)
Usage scenario: none (reasonably developed by AI)
Package contents: none
After-sales terms: none

Generate per SKILL.md: first read competitor title and bullets to collect keywords (ask me for text if unreadable), then score per Chapter XIV; use match-≥90 (A/B-tier) terms for the highlight and core keywords + match-≥84 (A/B/C-tier) terms for the bullets (≥5 distinct terms per set, ≥1 per bullet); output two txt files + one xlsx scorecard.
Remove competitor brand words; do not write into the copy parameters that the competitor has but I do not.
```
