# Claude Ads Audit Report

> Run completeness: **Partial** · Evidence status: **Insufficient evidence**

## Run summary

- Run ID: audit\-google\-20260819\-000000
- Started: 2026\-08\-19T00:00:00Z
- Platform: Google
- Account: DENTPAR \(from export; account\-level name not confirmed\)
- Window: 2026\-07\-15 to 2026\-08\-18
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

### [FAIL] G\-KW1 — Unclassified

- Severity: Informational
- Confidence: High
- Source classification: Evidence Based

**Observation:** 23 of 59 keywords \(39%\) in campaign 'DENTPAR' recorded zero impressions over the 2026\-07\-15\.\.2026\-08\-18 window\.

**Diagnosis:** Keywords with no impressions at all are either paused, bidding too low to enter the auction, suppressed by a poor Quality Score, or targeting near\-zero real search volume in this market\. Each one adds account complexity without contributing any delivery\.

**Recommended action:** Review the zero\-impression keywords in Google Ads \(status, bid, Quality Score if available\) and either fix what's suppressing them or remove them to keep the keyword list lean\.

**Evidence:**

1.

        {"ref":"data/GoogleAds_20260715-20260818.csv (manual export, campaign=DENTPAR, keyword-level, 2026-07-15..2026-08-18)","tool":"manual-csv-export","type":"file_read"}

### [FAIL] G\-WS1 — Unclassified

- Severity: Informational
- Confidence: High
- Source classification: Evidence Based

**Observation:** 10 of 59 keywords generated spend with zero recorded conversions, totaling $2\.93 USD \(3\.1% of the campaign's $93\.54 total spend in this window\)\.

**Diagnosis:** Dollar impact is currently small, but zero\-conversion keywords with recurring spend are the standard early\-warning signal for keywords that should be paused, rebid, or moved to a different match type before they scale into meaningful waste\.

**Recommended action:** Track these 10 keywords \(led by 'materiales dentales' at $0\.89 and 'venta de productos dentales' at $0\.71\) over the next reporting window; pause any that keep accumulating spend with zero conversions\.

**Evidence:**

1.

        {"ref":"data/GoogleAds_20260715-20260818.csv (manual export, campaign=DENTPAR, keyword-level, 2026-07-15..2026-08-18)","tool":"manual-csv-export","type":"file_read"}

### [UNKNOWN] G04 — Unclassified

- Severity: Informational
- Confidence: None
- Source classification: Evidence Based

**Observation:** Only one campaign \('DENTPAR'\) appears in this export\. Whether the Google Ads account contains additional campaigns \(Shopping, Performance Max, Display, Demand Gen, or other Search campaigns\) cannot be determined from this file alone\.

**Diagnosis:** Campaign fragmentation, budget allocation across campaigns, and objective coverage \(e\.g\., whether any campaign targets the stated website\-purchase or store\-visit goals\) cannot be assessed without a full campaign list\.

**Recommended action:** Export or share a full Campaigns report \(name, type, status, objective, budget\) for the whole account, not just this one campaign, before the next audit pass\.

**Evidence:**

1.

        {"ref":"data/GoogleAds_20260715-20260818.csv (manual export, campaign=DENTPAR, keyword-level, 2026-07-15..2026-08-18)","tool":"manual-csv-export","type":"file_read"}

### [UNKNOWN] G14 — Unclassified

- Severity: Informational
- Confidence: None
- Source classification: Evidence Based

**Observation:** No negative\-keyword list \(campaign\-level or account\-level/shared\) was included in this export\.

**Diagnosis:** Negative\-keyword governance, recency of the last negative\-keyword review, and whether account\-level negative lists are applied cannot be assessed without this data\.

**Recommended action:** Export the campaign's negative keywords and any shared/account\-level negative\-keyword lists \(Tools \> Shared library \> Negative keyword lists\)\.

**Evidence:**

1.

        {"ref":"data/GoogleAds_20260715-20260818.csv (manual export, campaign=DENTPAR, keyword-level, 2026-07-15..2026-08-18)","tool":"manual-csv-export","type":"file_read"}

### [FAIL] G16 — Unclassified

- Severity: Informational
- Confidence: Medium
- Source classification: Evidence Based

**Observation:** The added keyword 'andres h arce' \(23 impressions, 1 click, $0\.54 spend, 0 conversions\) reads as a personal name with no apparent connection to dental/oral\-care products or the business name\.

**Diagnosis:** An added keyword unrelated to the business's product category is a likely candidate for accidental addition, a stale test keyword, or a mismatched auto\-applied recommendation, none of which serve the account's stated goals\.

**Recommended action:** Confirm the intent behind 'andres h arce' \(e\.g\., a competitor, local personality, or past promotion\) and remove it if it has no defensible connection to the business; low spend impact today, but worth cleaning up\.

**Evidence:**

1.

        {"ref":"data/GoogleAds_20260715-20260818.csv (manual export, campaign=DENTPAR, keyword-level, 2026-07-15..2026-08-18)","tool":"manual-csv-export","type":"file_read"}

### [UNKNOWN] G19 — Unclassified

- Severity: Informational
- Confidence: None
- Source classification: Evidence Based

**Observation:** This export is an added\-Keywords performance report \(one row per configured keyword\), not a Search Terms report \(actual user queries\)\. Match type is also not included\.

**Diagnosis:** Without the raw search\-terms report and match\-type column, close\-variant pollution, broad\-match drift, and true irrelevant\-query spend cannot be evaluated — only the keyword text itself, which is what informed the G16 finding above\.

**Recommended action:** Export the Search Terms report \(Search terms tab, same date range\) and the Keywords report with a Match type column, so query\-to\-keyword matching can be reviewed directly\.

**Evidence:**

1.

        {"ref":"data/GoogleAds_20260715-20260818.csv (manual export, campaign=DENTPAR, keyword-level, 2026-07-15..2026-08-18)","tool":"manual-csv-export","type":"file_read"}

### [UNKNOWN] G20 — Unclassified

- Severity: Informational
- Confidence: None
- Source classification: Evidence Based

**Observation:** Quality Score is not present as a column in this export\.

**Diagnosis:** Average Quality Score, and specifically which keywords are QS\-critical \(high spend, low score\), cannot be evaluated without this data\.

**Recommended action:** Add the Quality Score, Expected CTR, Ad relevance, and Landing page experience columns when re\-exporting the Keywords report\.

**Evidence:**

1.

        {"ref":"data/GoogleAds_20260715-20260818.csv (manual export, campaign=DENTPAR, keyword-level, 2026-07-15..2026-08-18)","tool":"manual-csv-export","type":"file_read"}

### [UNKNOWN] G26 — Unclassified

- Severity: Informational
- Confidence: None
- Source classification: Evidence Based

**Observation:** No ad\-group or ad\-level data \(Responsive Search Ad count, headlines, descriptions, Ad Strength\) was included in this export\.

**Diagnosis:** Ad copy quality, RSA coverage per ad group, and Ad Strength cannot be assessed from a keyword\-only report\.

**Recommended action:** Export the Ads report \(ad group, headlines, descriptions, Ad Strength, status\) for the same campaign and date range\.

**Evidence:**

1.

        {"ref":"data/GoogleAds_20260715-20260818.csv (manual export, campaign=DENTPAR, keyword-level, 2026-07-15..2026-08-18)","tool":"manual-csv-export","type":"file_read"}

### [PASS] G42 — Unclassified

- Severity: Informational
- Confidence: Medium
- Source classification: Evidence Based

**Observation:** The export shows 131 conversions recorded across 641 clicks in the window, confirming at least one conversion action is configured and actively reporting data for this campaign\.

**Diagnosis:** Unlike the Meta account \(which has no Pixel/CAPI at all\), Google Ads conversion tracking is at least partially live\. This is a meaningfully better starting position, though the specific action\(s\) being counted are not visible from this export\.

**Recommended action:** Confirm which conversion action\(s\) feed this 'Conversions' total \(Tools \> Conversions\) so the next audit pass can separate primary/macro actions \(e\.g\., purchases\) from secondary/micro actions\.

**Evidence:**

1.

        {"ref":"data/GoogleAds_20260715-20260818.csv (manual export, campaign=DENTPAR, keyword-level, 2026-07-15..2026-08-18)","tool":"manual-csv-export","type":"file_read"}

### [UNKNOWN] G47 — Unclassified

- Severity: Informational
- Confidence: Low
- Source classification: Evidence Based

**Observation:** Overall click\-to\-conversion rate in this export is 20\.4% \(131 conversions / 641 clicks\), well above typical e\-commerce or lead\-gen search benchmarks\.

**Diagnosis:** A conversion rate this high is plausible but also consistent with 'Conversions' summing multiple actions \(e\.g\., a macro purchase action plus a micro action like a click\-to\-call or page\-scroll\), or a duplicate\-counting issue between accounts/tags\. Cannot be resolved without the conversion\-action breakdown\.

**Recommended action:** Pull the per\-conversion\-action breakdown from Tools \> Conversions and confirm the 20%\+ rate is genuine \(e\.g\., a legitimate branded/high\-intent campaign\) rather than an artifact of stacked or duplicated conversion actions\.

**Evidence:**

1.

        {"ref":"data/GoogleAds_20260715-20260818.csv (manual export, campaign=DENTPAR, keyword-level, 2026-07-15..2026-08-18)","tool":"manual-csv-export","type":"file_read"}

## Contradictions

No contradictions were reported.

## Prioritized actions

1. Review the zero\-impression keywords in Google Ads \(status, bid, Quality Score if available\) and either fix what's suppressing them or remove them to keep the keyword list lean\. \(Confidence: high; Control Id: G\-KW1\)
2. Track these 10 keywords \(led by 'materiales dentales' at $0\.89 and 'venta de productos dentales' at $0\.71\) over the next reporting window; pause any that keep accumulating spend with zero conversions\. \(Confidence: high; Control Id: G\-WS1\)
3. Export or share a full Campaigns report \(name, type, status, objective, budget\) for the whole account, not just this one campaign, before the next audit pass\. \(Confidence: none; Control Id: G04\)
4. Export the campaign's negative keywords and any shared/account\-level negative\-keyword lists \(Tools \> Shared library \> Negative keyword lists\)\. \(Confidence: none; Control Id: G14\)
5. Confirm the intent behind 'andres h arce' \(e\.g\., a competitor, local personality, or past promotion\) and remove it if it has no defensible connection to the business; low spend impact today, but worth cleaning up\. \(Confidence: medium; Control Id: G16\)
6. Export the Search Terms report \(Search terms tab, same date range\) and the Keywords report with a Match type column, so query\-to\-keyword matching can be reviewed directly\. \(Confidence: none; Control Id: G19\)
7. Add the Quality Score, Expected CTR, Ad relevance, and Landing page experience columns when re\-exporting the Keywords report\. \(Confidence: none; Control Id: G20\)
8. Export the Ads report \(ad group, headlines, descriptions, Ad Strength, status\) for the same campaign and date range\. \(Confidence: none; Control Id: G26\)
9. Pull the per\-conversion\-action breakdown from Tools \> Conversions and confirm the 20%\+ rate is genuine \(e\.g\., a legitimate branded/high\-intent campaign\) rather than an artifact of stacked or duplicated conversion actions\. \(Confidence: low; Control Id: G47\)

---

Generated deterministically from ReportBundle JSON. Scores were not recalculated.
