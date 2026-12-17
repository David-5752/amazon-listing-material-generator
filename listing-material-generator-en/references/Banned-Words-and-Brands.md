# Banned Word List & Brand Handling (on-demand)

> Jumped here from the main file's "Execution Flow step 4" and `Generation-Rules.md`. Contains the original Chapter V and brand rules; chapter numbers kept.

---

## V. Banned Word List (English; compare word by word when scanning)

### 5.1 Absolute claims
`best`, `best seller`, `#1`, `no.1`, `number one`, `top rated`, `perfect`, `ultimate`, `unbeatable`, `greatest`, `superior`, `world-class`, `industry leading`, `guaranteed`, `guarantee`, `100% safe`, `completely safe`, `miracle`, `revolutionary`, `never fails`, `always works`, `highest quality`, `lowest price`, `most effective`

### 5.2 Promotional language
`sale`, `on sale`, `discount`, `clearance`, `limited time`, `buy now`, `order now`, `act now`, `free shipping`, `promo`, `promotion`, `special offer`, `deal`, `flash deal`, `coupon`, `cheap`, `bargain`, `save now`, `Rush`, `Last chance`

### 5.3 Symbols and formatting
- Ban exclamation marks `!`, currency symbols `$`/`¥`, trademark symbols `™`/`®`/`©`
- Ban ALL CAPS (except user-provided brand names and common abbreviations such as USB / BPA / TPE)
- Ban writing "meets XX certification" or "passed XX test" in the copy unless the user explicitly provided it in the product information

### 5.4 Synonym-variant monitoring (soft block, not a hard blacklist)

High-frequency synonym variants are monitored separately and **are not in the 5.1 / 5.2 hard blacklist**:

`top choice`, `premium grade`, `best option`, `ultra high quality`, `top pick`, `premium quality`, `best value`, `highest grade`, `super premium`, `elite quality`, `top quality`, `finest quality`, `unmatched quality`

Handling (on a hit, **do not error or stop generation**):
1. The term **must not be written directly into the copy**; remove or rewrite it as a neutral expression
2. Move it, along with its location (which option · title/which bullet), into the Chinese self-check report's **pending-confirmation list**, marked "synonym variant, needs operator review"
3. Not counted as a self-check failure; continue generating the rest
4. Some variants are acceptable in business (e.g. `premium grade` may be usable if the product genuinely has a grade certification); **the operator decides whether to allow it after review; the Agent must not allow it on its own**

Difference from the hard blacklist:
- 5.1 / 5.2 / 5.3 hit → must delete or rewrite; self-check judged failed
- 5.4 variant hit → quarantined to the pending-confirmation list; self-check can still pass; left to operator review

> Chinese examples (ultra-long battery life, most powerful, promotion, discount, clearance) are only for category illustration; actual scanning and output use the English words in the tables above.

---

## Brand Name Writing Rules (original 6.4)

- **No brand provided → omit by default**: zero brand words in the copy; do not ask, guess, or use a category-generic term as a brand
- **Brand provided → write before each product name**, format `BrandName + product name`, placed at the very front of the product name
- The brand name **counts toward the 75-character product-name budget**, and the total must still be ≤75; if over length, trim the spec description first, never delete or alter the brand name
- Only a user-explicitly-provided brand name may be written; other brand words in the keyword table, product information, or long-tail table are removed per main file IV.4
- Record brand-name status in the self-check report: not provided / provided and prepended (state the brand name and its position)

---

## Keyword Handling Supplementary Rules (original IV.4–6, continuation of main file IV.1–3)

4. Brand-word removal: if competitor brands or any brand not explicitly authorized by the user appear in the keyword table, product information, or long-tail table, remove them from the copy and list them in the **brand-word removal list (Chinese)**; brand terms in the scorecard are scored 0 per XIV Step 1 and are not adopted.
5. Attribute-type keywords follow Hard Boundary 6: if unsupported by product information, remove them and list them in the pending-confirmation list.
6. Never write a "keyword" into the copy as evidence. Example: the user enters keyword `waterproof` but provides no waterproof rating or test information → do not write waterproof.
