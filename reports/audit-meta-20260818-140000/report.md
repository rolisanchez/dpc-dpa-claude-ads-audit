# Claude Ads Audit Report

> Run completeness: **Partial** · Evidence status: **Insufficient evidence**

## Run summary

- Run ID: audit\-meta\-20260818\-140000
- Started: 2026\-08\-18T14:00:00Z
- Platform: Meta
- Account: DPCAds
- Window: 2026\-07\-19 to 2026\-08\-18
- Privacy class: Confidential

## Decision status

- Run completeness: **Partial**
- Evidence status: **Insufficient evidence**
- Health score: **Not scored**
- Evidence coverage: **0.00%**

> WARNING: Required work did not complete; this report must not be presented as a complete audit.

> WARNING: Evidence is insufficient for a defensible health score.

## Category health

- **Uncategorized:** Not scored; evidence 0.00%

## Findings

### [UNKNOWN] M\-ST1 — Unclassified

- Severity: Informational
- Confidence: None
- Source classification: Evidence Based

**Observation:** Total measured spend over the last 30 days is $460\.19 USD across 10 delivering campaigns; no CPA/ROAS can be computed because no conversion is being tracked \(M01/M02\)\.

**Diagnosis:** Budget adequacy cannot be judged against a cost\-per\-outcome target when there is no tracked outcome to divide spend by\.

**Recommended action:** Re\-assess budget adequacy once website conversion tracking exists and a real CPA/ROAS baseline can be established\.

**Evidence:**

1.

        {"ref":"account:982599844175451 window:2026-07-19..2026-08-18","tool":"Meta Ads MCP","type":"api_read"}

### [FAIL] M\-ST2 — Unclassified

- Severity: Informational
- Confidence: High
- Source classification: Evidence Based

**Observation:** 3 of 13 active\-status campaigns \(120249237094200305, 120248881644090305, 120246861689340305\) returned no spend/impressions/reach for the last 30 days despite effective\_status ACTIVE\.

**Diagnosis:** These campaigns are configured as active but are not delivering — likely a finished lifetime budget, an inactive linked asset, or a stalled boosted post\. Budget shown as allocated is not actually being spent\.

**Recommended action:** Review these 3 campaigns directly in Ads Manager: confirm whether their budget is exhausted, the linked post/creative is still valid, and either resume real delivery or archive them so reporting reflects only what is actually running\.

**Evidence:**

1.

        {"ref":"account:982599844175451 window:2026-07-19..2026-08-18","tool":"Meta Ads MCP","type":"api_read"}

### [FAIL] M01 — Unclassified

- Severity: Informational
- Confidence: High
- Source classification: Evidence Based

**Observation:** ads\_get\_datasets returned zero datasets/pixels for ad account 982599844175451\.

**Diagnosis:** No Meta Pixel \(or Conversions API dataset\) exists on this account\. There is no way to capture website events \(purchases, add\-to\-cart, page views\) from Meta traffic\.

**Recommended action:** Create a Meta Pixel via Events Manager and install it \(or a server\-side Conversions API integration\) on the e\-commerce website before running any conversion\-oriented campaign\.

**Evidence:**

1.

        {"ref":"account:982599844175451 window:2026-07-19..2026-08-18","tool":"Meta Ads MCP","type":"api_read"}

### [FAIL] M02 — Unclassified

- Severity: Informational
- Confidence: High
- Source classification: Evidence Based

**Observation:** No dataset exists \(see M01\), and ads\_get\_customconversions returned zero custom conversions\.

**Diagnosis:** Conversions API is not applicable/active because there is no underlying dataset to send server events to\.

**Recommended action:** Once a Pixel/dataset is created, pair it with a Conversions API \(server\-side\) integration for deduplicated, more resilient event delivery — install order is Pixel/dataset first, then CAPI, then custom conversions\.

**Evidence:**

1.

        {"ref":"account:982599844175451 window:2026-07-19..2026-08-18","tool":"Meta Ads MCP","type":"api_read"}

### [FAIL] M11 — Unclassified

- Severity: Informational
- Confidence: High
- Source classification: Evidence Based

**Observation:** 13 separate 'campaigns' exist, each a single boosted post with its own $2\-6/day daily budget \(or a small lifetime budget\), created directly from the Facebook/Instagram 'Boost' flow rather than Ads Manager\.

**Diagnosis:** Budget and learning data are fragmented across many small, single\-post campaigns instead of being consolidated into a smaller number of structured campaigns with multiple ads\. This caps how much signal any one campaign can accumulate and makes account\-level reporting harder to reason about\.

**Recommended action:** Consolidate future activity into a small number of Ads\-Manager\-built campaigns per objective \(e\.g\. one engagement campaign, one conversions campaign once tracking exists\), each with multiple ads/creatives rotating inside, instead of one campaign per boosted post\.

**Evidence:**

1.

        {"ref":"account:982599844175451 window:2026-07-19..2026-08-18","tool":"Meta Ads MCP","type":"api_read"}

### [FAIL] M18 — Unclassified

- Severity: Informational
- Confidence: High
- Source classification: Evidence Based

**Observation:** All 13 campaigns use objective LINK\_CLICKS \(9\), MESSAGES \(2\), REACH \(1\), or OUTCOME\_ENGAGEMENT \(1\)\. None use CONVERSIONS/OUTCOME\_SALES, STORE\_VISITS, or LEAD\_GENERATION\.

**Diagnosis:** The account's stated goals include website purchases and visits to two physical stores, but no campaign objective is configured to optimize delivery toward either outcome\. Meta can only optimize for what an objective tells it to optimize for — engagement and message\-clicks are being bought, not sales or store traffic\.

**Recommended action:** Decide, per goal, which objective actually serves it: OUTCOME\_SALES/CONVERSIONS for website purchases \(requires M01/M02 fixed first\), STORE\_VISITS or Store Locations setup for the two physical locations, and keep MESSAGES only if WhatsApp/Messenger contact is a deliberate choice \(see M18 note on click\-to\-WhatsApp vs\. generic Messenger, flagged separately below\)\.

**Evidence:**

1.

        {"ref":"account:982599844175451 window:2026-07-19..2026-08-18","tool":"Meta Ads MCP","type":"api_read"}

### [UNKNOWN] M19 — Unclassified

- Severity: Informational
- Confidence: Low
- Source classification: Evidence Based

**Observation:** Two audiences share the identical name 'Lookalike \(PY, 1%\) \- DPC Insta Audience' — one ACTIVE \(~41\-49K\), one INACTIVE \(~1,000, likely a stale/test remnant\)\.

**Diagnosis:** Cannot confirm actual targeting overlap between active campaigns without pulling ad\-set\-level targeting for every campaign, which this pass did not do\.

**Recommended action:** If ads\_get\_ad\_entities is re\-run at the adset level with targeting fields, check whether any two active ad sets target overlapping audiences and would benefit from consolidation or exclusion\.

**Evidence:**

1.

        {"ref":"account:982599844175451 window:2026-07-19..2026-08-18","tool":"Meta Ads MCP","type":"api_read"}

### [FAIL] M21 — Unclassified

- Severity: Informational
- Confidence: Medium
- Source classification: Evidence Based

**Observation:** The one active Lookalike audience \('Lookalike \(PY, 1%\) \- DPC Insta Audience', ~41\-49K people\) is sourced from an Instagram\-engagement custom audience, not from purchasers or website visitors\.

**Diagnosis:** Lookalike quality is bounded by its source: an engagement\-based seed audience produces a lookalike optimized for 'people who engage with content like this,' not 'people who buy dental products like this\.'

**Recommended action:** Rebuild the lookalike from a purchaser or high\-value\-customer seed once first\-party purchase data exists \(post M01/M02/M24\)\.

**Evidence:**

1.

        {"ref":"account:982599844175451 window:2026-07-19..2026-08-18","tool":"Meta Ads MCP","type":"api_read"}

### [FAIL] M24 — Unclassified

- Severity: Informational
- Confidence: High
- Source classification: Evidence Based

**Observation:** Zero custom conversions; all 3 custom audiences are sourced from Instagram engagement, none from website visitors, purchasers, or a customer list\.

**Diagnosis:** The account has no first\-party signal feeding Meta at all — no pixel, no CAPI, no customer list, no website custom audience\. Every audience and every future lookalike is built on IG engagement only, which is a weak proxy for purchase intent\.

**Recommended action:** After Pixel/CAPI setup \(M01/M02\), build a website\-visitor and a purchaser custom audience, and consider uploading a hashed customer list from POS/e\-commerce records for a purchase\-based lookalike\.

**Evidence:**

1.

        {"ref":"account:982599844175451 window:2026-07-19..2026-08-18","tool":"Meta Ads MCP","type":"api_read"}

### [FAIL] M25 — Unclassified

- Severity: Informational
- Confidence: High
- Source classification: Evidence Based

**Observation:** All 30 sampled creatives \(more exist via pagination\) are auto\-imported 'boosted post' assets named after the underlying Facebook/Instagram post; none are purpose\-built ad creatives with distinct static, carousel, or collection formats authored for advertising\.

**Diagnosis:** Creative format diversity is effectively zero — every ad is a single\-image or single\-video organic post repurposed as an ad, with no dedicated headlines, CTAs, or format variation built for paid media\.

**Recommended action:** Once objectives are aligned \(M18\) and tracking exists \(M01\), build dedicated ad creative in Ads Manager — carousel/collection for product ranges, distinct CTAs per objective — rather than exclusively boosting organic posts\.

**Evidence:**

1.

        {"ref":"account:982599844175451 window:2026-07-19..2026-08-18","tool":"Meta Ads MCP","type":"api_read"}

## Contradictions

No contradictions were reported.

## Prioritized actions

1. Re\-assess budget adequacy once website conversion tracking exists and a real CPA/ROAS baseline can be established\. \(Confidence: none; Control Id: M\-ST1\)
2. Review these 3 campaigns directly in Ads Manager: confirm whether their budget is exhausted, the linked post/creative is still valid, and either resume real delivery or archive them so reporting reflects only what is actually running\. \(Confidence: high; Control Id: M\-ST2\)
3. Create a Meta Pixel via Events Manager and install it \(or a server\-side Conversions API integration\) on the e\-commerce website before running any conversion\-oriented campaign\. \(Confidence: high; Control Id: M01\)
4. Once a Pixel/dataset is created, pair it with a Conversions API \(server\-side\) integration for deduplicated, more resilient event delivery — install order is Pixel/dataset first, then CAPI, then custom conversions\. \(Confidence: high; Control Id: M02\)
5. Consolidate future activity into a small number of Ads\-Manager\-built campaigns per objective \(e\.g\. one engagement campaign, one conversions campaign once tracking exists\), each with multiple ads/creatives rotating inside, instead of one campaign per boosted post\. \(Confidence: high; Control Id: M11\)
6. Decide, per goal, which objective actually serves it: OUTCOME\_SALES/CONVERSIONS for website purchases \(requires M01/M02 fixed first\), STORE\_VISITS or Store Locations setup for the two physical locations, and keep MESSAGES only if WhatsApp/Messenger contact is a deliberate choice \(see M18 note on click\-to\-WhatsApp vs\. generic Messenger, flagged separately below\)\. \(Confidence: high; Control Id: M18\)
7. If ads\_get\_ad\_entities is re\-run at the adset level with targeting fields, check whether any two active ad sets target overlapping audiences and would benefit from consolidation or exclusion\. \(Confidence: low; Control Id: M19\)
8. Rebuild the lookalike from a purchaser or high\-value\-customer seed once first\-party purchase data exists \(post M01/M02/M24\)\. \(Confidence: medium; Control Id: M21\)
9. After Pixel/CAPI setup \(M01/M02\), build a website\-visitor and a purchaser custom audience, and consider uploading a hashed customer list from POS/e\-commerce records for a purchase\-based lookalike\. \(Confidence: high; Control Id: M24\)
10. Once objectives are aligned \(M18\) and tracking exists \(M01\), build dedicated ad creative in Ads Manager — carousel/collection for product ranges, distinct CTAs per objective — rather than exclusively boosting organic posts\. \(Confidence: high; Control Id: M25\)

---

Generated deterministically from ReportBundle JSON. Scores were not recalculated.
