# Title & Bullet Generation Rules (on-demand)

> Jumped here from the main file's "Execution Flow step 4". Contains the original Chapters V–VIII; chapter numbers kept. Banned-word list is in `Banned-Words-and-Brands.md`.

---

## V. Banned Word List (English; compare word by word when scanning)
Full list and handling flow are in `Banned-Words-and-Brands.md`; scan word by word during generation.

---

## VI. Title Generation Rules

Each title consists of **two separate parts** (i.e. today's Amazon title = product name + product highlight), **total length ≤200 characters (including spaces)**. **The separator is fixed at 1 space** (do not use multi-character separators like ` - ` or ` | `), so: total title length = product-name characters + 1 + highlight characters, and the sum of the two parts must be ≤199:

### 6.1 Product name
- Must contain **at least one user-provided core keyword** (verbatim, not rewritten)
- ≤75 characters (including spaces)
- Customer-facing and readable, ordered per buyer reading habits: product type → key attributes → specifications
- Ban awkward word-stuffing, keyword stuffing, and meaningless symbols

### 6.2 Product highlight
- ≤125 characters (including spaces)
- **A phrase, not a complete sentence** (no subject-predicate structure, no ending period)
- **Must contain 1–3 title-pool terms** (match ≥90 / A-B tier, from the XIV scorecard, embedded verbatim in English, not rewritten, abbreviated, or fabricated). Tier C scenario terms (84) and Tier D weak-intent terms (76) must not be used in the product highlight
- Conveys product features or advantage-driven information; **must not repeat information already in the product name**
- Scenario / audience-type long-tail terms may be reasonably strung together by AI (see main file 1.4), but their English wording must not change, and no parameters the product lacks may be added
- If fewer than 1 match-≥90 A/B-tier long-tail term exists in the scorecard → do not fabricate a term; stop per main file "XI. Stop Conditions" item 7

**Conflict ruling (this section prevails over 6.3 "no repetition" and 7.2 "embedding")**: When "must embed a title-pool term (≥90)" (6.2) conflicts with "must not repeat information in the product name" (6.3), handle in the following order without discarding the title-pool term:
1. **Embedding first**: A title-pool term (≥90, A/B tier) must appear; if a core keyword is itself a title-pool term, it must likewise appear. A core keyword does **not** gain highlight eligibility merely by being a core keyword—Tier C (84) scenario terms and Tier D (76) weak-intent terms must not enter the product highlight even if the user provided them as core keywords (see opening of 6.2). "No repetition" is a soft requirement and yields to embedding on conflict.
2. **Selection to avoid overlap**: First pick title-pool terms that do not overlap the product name for the highlight; only when all candidates overlap the product name, proceed to step 3.
3. **Rephrase to carry over**: A term already in the product name is not repeated verbatim in the highlight; use its synonym / hypernym / scenario continuation instead, without bringing in parameters the product lacks. Example: the product name already contains `portable blender`; the highlight writes `Take this compact mixer on the road` (uses mixer to carry over, not a verbatim repeat of the whole blender phrase).
4. **Prohibited**: Do not delete a title-pool term to achieve "no repetition," do not rewrite the English wording of a title-pool term, and do not repeat the full spec string from the product name (e.g. writing "380ml 6-blade" again in the highlight).
5. Record the ruling in the self-check report: if steps 2/3 occur, note "title-pool term overlaps product name; rephrased to carry over per conflict ruling."

### 6.3 General constraints
- Handle brand names per 6.4; remove all brand words except those explicitly provided by the user
- Do not add absolute words, promotional words, or symbols listed in Chapter V
- Follow buyer reading habits: core terms first, compact specs, no ALL CAPS
- Every character count must be **actually measured** before being written into the self-check report; never estimate

### 6.3.1 Character counting method (mandatory; solves "eyeball counting is inaccurate")
Never estimate character counts visually. Obtain numbers by either method below and write them into the self-check report:
- **Preferred · code counting**: If the environment can execute code, take the character length of each English string one by one (Python: `len(s)`, where s is the verbatim string including spaces and punctuation), and write each number into the report, e.g. `product name 65/75, highlight 63/125, total 129/200`. Example numbers must match the actual string length; never hand-write unverified numbers.
- **No-code environment · block accumulation**: Count word by word then sum—write out `(word) char count + space count` for each block and accumulate the line total; long strings must be counted in blocks, never eyeballed at once.
- Unified counting basis: count by **characters including spaces**; **separator is fixed at 1 space**, total title length = product-name characters + 1 + highlight characters (consistent with 10.1 "joined by one space" and the opening of Chapter VI; do not use ` - ` or ` | ` multi-character separators).
- Self-check items 1/2/3/8 must include the above counts; writing only "pass" without numbers is judged failed. Verify each number with `len()` before writing; demonstration files and the self-check report must not contain miscalculated totals.
- If a string exceeds the limit, trim per 6.1 / 6.2; do not "meet" the limit by skipping the counting step.

### 6.4 Brand name writing rules
- **No brand provided → omit by default**: zero brand words in the copy; do not ask, guess, or use a category-generic term as a brand
- **Brand provided → write before each product name**, format `BrandName + product name`, placed at the very front of the product name
- The brand name **counts toward the 75-character product-name budget**, and the total must still be ≤75; if over length, trim the spec description first, never delete or alter the brand name
- Only a user-explicitly-provided brand name may be written; other brand words in the keyword table, product information, or long-tail table are removed per IV.4
- Record brand-name status in the self-check report: not provided / provided and prepended (state the brand name and its position)

---

## VII. Five-Bullet-Point Generation Rules

Each option has 5 bullets, each **≤500 characters (including spaces)**.

### 7.0 Separation of facts and expression (the prerequisite for writing well)
Do not interpret "use only user-provided information" as "only restate parameters." **The product-fact layer is locked, the scenario/audience layer is open, and the expression layer is open.**

| Layer | Content | Freedom |
|---|---|---|
| Fact layer (locked) | Product parameters, certifications, effects, data, after-sales, package contents, brand words, banned words | Only from user input; no additions, no quantification, no absolutization |
| Scenario / audience layer (open) | Usage scenarios, user groups, pain points | AI may reasonably develop based on the product; must not change or add any product parameter |
| Translation layer (restricted) | Linking a fact to the user value it directly produces | Only one level of translation allowed; no new product attributes, causalities, or claims |
| Expression layer (open) | Sentence structure, opening hooks, information order, tone, word choice, long/short rhythm, emotional emphasis | Completely free, governed by natural English; emotional emphasis only affects intensity, adding no fact |

**One-level translation test ("what justifies saying this?")**: Rewrite the translated sentence as the question "What justifies saying this?"
- If the answer returns only to user-provided facts, or to reasonably developed scenarios/audiences (no product parameters involved) → pass
- If the answer needs a product parameter, effect, or data the user did not provide → fail

| User fact / trigger | Rigid (not recommended) | Vivid and safe (pass) | Over the line (prohibited) |
|---|---|---|---|
| 120 cm pole | The handle is 120 cm. | A 120 cm handle extends your reach. | Clean under sofas without bending. |
| Wrings out | The mop is wringable. | Wring the head out and reuse it. | Keeps your hands completely dry. |
| 3 replacement pads | Three pads are included. | Three replacement pads are included, so a clean pad is ready. | Lasts a full week of cleaning. |
| Net weight 620 g | Net weight is 620 g. | At 620 g net weight, the mop is easy to lift. | The lightest mop on the market. |
| **No scenario / audience provided (AI develops)** | Use it for blending. | Made for morning commutes and small kitchens. | Built for executives who need silent operation. (fabricated silent parameter + audience claim) |
| **Scenario development over the line** | Use it in the office. | A quick smoothie at your desk, then out the door. | Runs for 12 hours on one charge for all-day office use. (fabricated battery-life data) |
| **Synonym variant hit · premium grade** | — | A build made for daily use. (rewrite neutrally; original moved to pending list) | Made with premium grade materials. (soft-blocked term written directly) |
| **Synonym variant hit · best option** | — | A practical pick for everyday blending. (rewrite neutrally + operator review) | The best option for smoothies. (soft-blocked term written directly) |

**7 techniques for opening up the expression layer (none adds product facts)**:
1. Parameter first, value follows: `A 120 cm handle — extended reach for household cleaning.`
2. Start with a verb for a sense of action: `Wring the head out, then reuse it.`
3. Write parameters as noun phrases, fewer copular sentences: prefer `A 40 x 12 cm microfiber head`, avoid `The head is 40 x 12 cm`
4. Alternate long and short sentences across the 5 bullets; never reuse one template
5. Use synonyms to avoid repetition, but keep keywords verbatim
6. **Emotional emphasis**: use adjectives/adverbs to strengthen tone and imagery (e.g. `a handy extra pad`, `a lightweight build`), but the object of emphasis must be a provided fact, its one-level translated value, or a reasonably developed scenario/audience; never add product parameters or exaggerated promises
7. **Emotional-emphasis red line**: after emphasis it must still pass the "what justifies saying this?" test; must not trigger Chapter V absolute words / promotional words / synonym variants; subjective praise such as `you'll love it`, `a must-have`, `game changer` is strictly banned

> Emotional emphasis ≠ adding information. It only changes the reader's feeling intensity, not the fact set. Test: after deleting the emphasis words, the product-fact content of the sentence must be completely unchanged.

**Input determines the ceiling of expression**: When the user provides only product parameters and no scenario/audience, AI may reasonably develop scenarios and audiences, but how "moving" the copy can be is still limited by product facts. In this case write in the self-check pending list: "Scenarios / audiences were reasonably developed by AI; providing real target audience and usage scenarios could further improve precision." Never add any product parameter to make the copy look better.

### 7.1 Structure
The 5 bullets correspond to 5 angles, in order:

| # | Angle | Hard constraint |
|---|---|---|
| 1 | Core selling point | If the user provided selling points, write them directly; if not, extract from given facts per 7.5, do not invent new selling points |
| 2 | Buyer pain point | Pain points may be reasonably developed by AI (see 1.4, 7.6); do not fabricate product parameters or effects to support the pain point |
| 3 | Product features | Write only attributes and parameters provided by the user |
| 4 | Usage scenario | Scenarios may be reasonably developed by AI (see 1.4, 7.6); if provided by the user, validate first—if implausible, switch to AI development or a function introduction |
| 5 | Function introduction | Write only functions provided by the user; if none, use package contents instead (must be user-provided) |

### 7.1.1 Buyer perspective and the "hook → scenario → selling point" structure
- **Core premise (writing starting point)**: Write every bullet from the buyer's perspective, first asking—"if this bullet is wrong, what happens to the buyer?" Anything that, if written wrong, would cause mispurchase, after-sales issues, product mismatch, or negative reviews must not be written (same origin as the Chapter IX [Consequence-Simulation Iron Law / Gate], used here as an upfront judgment in the writing stage).
- **Recommended structure: hook → scenario → selling point** (order within a single bullet; applies to bullet 2 buyer pain point and bullet 4 usage scenario, other bullets may borrow as needed):
  1. **Hook**: one sentence naming the buyer's current problem / need / discomfort, inviting self-identification.
  2. **Scenario**: state in what situation / by whom it is used (scenario and audience may be reasonably developed by AI, see 7.6).
  3. **Selling point**: carry the hook and scenario with a **user-provided fact**, giving the direct user value of that fact (one-level translation only, see 7.0).
- **Red line**: Hook and scenario are for "building resonance" and **must not carry product facts**; the selling point is for "delivery" and may only use user-provided information. Never fabricate effects, certifications, parameters, or data to make the hook more striking.
- This structure can be combined with the 7 expression techniques of 7.0; it is not mandatory for all 5 bullets to use the same structure—differentiation still follows Chapter VIII.

### 7.2 Keywords (embedding quantity and quality)
- **Target term pool** = user-provided core keywords + bullet secondary keywords (long-tail terms with match **≥84 / A-B-C tier** and confidence high / medium, see main file IV.2). Title-pool ≥90 (A/B tier) terms need not all enter the bullets, but may be part of the bullet pool. Tier D match-76 weak-intent terms enter no pool.
- **Hard quantity target (per set of five bullets)**: embed **at least 5 distinct target terms** in total (core terms + ≥84-tier terms, counted as whole-term deduplication), and **each bullet contains at least 1 target keyword** (the same term may repeat across bullets but is not double-counted toward the "5 distinct terms").
- **Handling fewer than 5**: if the number of compliant target terms is under 5 (including attribute terms removed per Hard Boundary 6), embed as many as are actually available and state the actual count and shortfall in the self-check report; **never fabricate terms to fill the count, never enable confidence-"low" or unsupported attribute terms**. In this case the embedding target is judged passed on "actual available count" and does not trigger a stop.
- **Hard quality target**: embedded terms must conform to product facts (Hard Boundary 6), be embedded naturally, and read smoothly. Never break a sentence, break grammar, or create awkward reading to place a keyword. After writing, read each bullet aloud: if any spot reads like a forced keyword, rewrite until natural—never sacrifice fluency for quantity.
- **No word-stuffing**: Binding two core keywords together in one sentence with a structure like `this A and B` is textbook stuffing (e.g. `define this portable blender and personal blender`). Test: if deleting one keyword leaves the sentence complete and natural, it was forced in and must be deleted, with that keyword carried naturally by another sentence. Each keyword needs to appear only once across the whole set; it need not be crammed into one sentence.
- No fixed assignment or repetition strategy per bullet; a keyword may repeat across bullets, and embedding density depends on expression needs.
- Attribute-type keywords follow Hard Boundary 6: if a core / secondary keyword is attribute-type and unsupported by facts, do not embed it; move it to the pending-confirmation list and note in the self-check report that this embedding requirement is waived.

### 7.3 Source tagging
- Tag the source of each selling point: `user-provided` / `user-provided (attribute extraction)` / `keyword` / `scenario development` / `audience development` / `inference` / `candidate pending confirmation`
- **Source tags go in the Chinese "Selling-Point Source Table," not in the English copy**
- Selling points tagged `inference` or `candidate pending confirmation` **never enter the copy**; list them only in the pending-confirmation list
- Points tagged `scenario development` / `audience development` must pass the 7.6 check and must not carry product parameters
- Points tagged `keyword` / `user-provided (attribute extraction)` must still satisfy "keyword ≠ fact" and the extraction boundary in 7.5, otherwise they do not enter the copy

### 7.4 Banned words
Same as Chapter V; scan word by word.

### 7.5 Two-level handling when selling points are not provided
When the user provides no selling points, **do not stop generation and do not ask for selling points**; handle in two levels:

**Level 1 · Attribute extraction (may enter the copy)**
1. Extract objective facts as bullet material only from attributes, package contents, and specs the user already provided; scenarios / audiences are not in this level, handle per 7.6
2. Extraction is "selecting and organizing," not "creating": do not repackage a parameter as a new function and do not infer unstated effects
3. Tag each extracted item `user-provided (attribute extraction)` in the source table and note in the pending list "selling points not provided; bullet material comes from attribute extraction"

**Level 2 · Candidate selling-point list (does not enter the copy)**
1. Based on given facts, AI lists an additional **candidate selling-point list** (for the user to choose from in the next round)
2. Each candidate must state the user-provided fact it is based on and be tagged `candidate pending confirmation`
3. Candidates **are never written into this round's copy**; list them only in the Chinese self-check pending-confirmation list
4. Only after the user confirms a candidate does it become `user-provided` and may enter the copy in a later version

> Never bypass the two-level handling with "I identified the product" or "typically, products like this..." AI judgment is used only to select given facts, reasonably develop scenarios/audiences, and generate the candidate list—not to expand the product-fact set.

### 7.6 Scenario and audience development rules
1. **Product-fact check (hard)**: Any product parameter, function, certification, or data written into the copy can only come from user input; scenario/audience development must not serve as its source.
2. **Scenario provided by the user** → validate first: judge scenario fit using only attributes, functions, and specs the user provided; if plausible, write it verbatim into bullet 4 without expanding into unprovided sub-scenarios; if implausible / indeterminate → do not write that scenario, switch to AI development or a function introduction, and explain the conflict in the pending list.
3. **No scenario / audience provided by the user** → AI develops reasonably based on the product and writes into bullets 2 and 4; tag `scenario development` / `audience development` in the source table and note in the self-check report "scenarios / audiences reasonably developed by AI."
4. **Development red line**: Development may only cover "who uses it under what circumstances"; do not write parameters, functions, certifications, or data the product lacks. Example: write `for commuters who need a compact tool`; do not write `with a 12-hour battery`.
5. **Scenario terms in long-tail keywords**: Scenario-type long-tail terms adopted from the scorecard (with scenario/audience components) are handled per the rules above—they may be reasonably strung together but their English wording must not change and no parameters the product lacks may be added thereby.

---

## VIII. Differentiation Rules for the 5 Options

The 5 options must be mutually independent; changing only word order is banned. Differentiation no longer relies on "assigning a different primary keyword to each option"—every option's bullets must cover the core keywords and secondary keywords (see 7.2); differentiation is carried by the following dimensions instead:

| Option | Bullet priority angles | Expression focus |
|---|---|---|
| 1 | Core selling point + product features | Parameters first, clear specs |
| 2 | Buyer pain point + usage scenario | Value-oriented, scenario immersion |
| 3 | Product features + function introduction | Fine-grained breakdown, information density |
| 4 | Usage scenario + core selling point | Verb-first, sense of action |
| 5 | Function introduction + package contents | Checklist style, complete-delivery feel |

Between options, at least two of the following must differ:
- Different priority-angle order for the bullets
- Different opening hooks / sentence structures
- Different emotional-emphasis intensity (still constrained by the 7.0 red line)

The self-check report must state the differentiation dimension for each option.
