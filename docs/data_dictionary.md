# Data dictionary: Medicare Part D Prescribers by Provider and Drug (New Jersey, 2023–2024)

## Source
- **Publisher:** Centers for Medicare & Medicaid Services (CMS).
- **Dataset:** *Medicare Part D Prescribers – by Provider and Drug*. Official definitions: [CMS data dictionary](https://data.cms.gov/resources/medicare-part-d-prescribers-by-provider-and-drug-data-dictionary) and [methodology](https://data.cms.gov/resources/medicare-part-d-prescribers-methodology).
- **Scope used here:** prescribers located in New Jersey, data years 2023 and 2024, loaded into the Postgres table `prescriber_drug`.
- **Why these years:** 2024 is the latest year CMS has published (as of Dec 2026). CMS waits for claims submitted through June 30 of the following year, then cleans and publishes, so each year arrives about 18 months late. Two years are needed to measure year-over-year change.
- **What it covers:** prescriptions filled under Medicare Part D (Medicare's outpatient drug benefit, run by private plans). It does not include commercial insurance, Medicaid, cash purchases or over-the-counter drugs.

## Grain: what one row is
**One row = one prescriber × one drug (brand name + generic name) × one year.**

| | 2023 | 2024 |
|---|---|---|
| Rows | 672,296 | 698,389 |
| Distinct prescribers (`prscrbr_npi`) | 28,842 | 29,901 |
| Distinct molecules (`gnrc_name`) | 1,361 | 1,396 |
| Claims (`SUM(tot_clms)`) | 33.9M | 36.1M |
| Gross drug cost (`SUM(tot_drug_cst)`) | $5,958.3M | $6,263.6M |

- **Key:** `data_year + prscrbr_npi + brnd_name + gnrc_name` is unique (0 duplicates, checked with `GROUP BY … HAVING COUNT(*) > 1`).
- **Average:** about 23 rows per prescriber, one for each drug they prescribed.
- **Why it matters:** `COUNT(*)` counts prescriber-drug pairs, not prescribers. To count prescribers, use `COUNT(DISTINCT prscrbr_npi)`. Treating a row as a prescriber would overstate prescribers about 23 times.
- **Example:** prescriber 1003001678, a Nurse Practitioner, has 9 rows in 2024, one per drug. Their largest is Estradiol: 63 claims, $6,322.72.

## Columns (table `prescriber_drug`)
| Column | Meaning | Type | Example | Notes |
|---|---|---|---|---|
| `data_year` | Calendar year the prescriptions were filled | smallint | 2024 | Added by the loader, from the file name |
| `prscrbr_npi` | National Provider Identifier: the prescriber's unique 10-digit ID | bigint | 1003001678 | Joins to other provider datasets |
| `prscrbr_last_org_name` | Last name (individual) or organization name | text | | From the national provider registry (NPPES) |
| `prscrbr_first_name` | First name (individuals only) | text | | |
| `prscrbr_city` | City of the prescriber's practice | text | Newark | From NPPES |
| `prscrbr_state` | State of the prescriber's practice | char(2) | NJ | All rows are NJ here |
| `prscrbr_type` | Prescriber specialty, e.g. Internal Medicine, Nurse Practitioner (91 types in 2024) | text | Nurse Practitioner | Taken from the specialty on the prescriber's Medicare Part B claims (the one with the most services); otherwise from NPPES. **Used as the peer group for prescriber flags.** |
| `prscrbr_type_src` | Where the specialty came from | text | Claim-Specialty | 2024: Claim-Specialty 94%, NPPES-Specialty 5%, NPPES-Taxonomy 1% |
| `brnd_name` | Brand (trademarked) name of the drug filled. For a generic product, usually the molecule name itself | text | Yuvafem | Names come from CMS linking each claim's drug code (NDC) to a drug database |
| `gnrc_name` | Generic name: the active chemical ingredient | text | Estradiol | Same molecule can appear under several brand names |
| `tot_clms` | Number of Part D claims (prescription fills), **original fills plus refills** | integer | 63 | Never below 11 (see Privacy) |
| `tot_30day_fills` | Fills standardized to 30-day lengths: days supplied ÷ 30, with each claim counted as at least 1.0 and at most 12.0 | numeric | 173.9 | Puts 90-day and 30-day fills on the same scale |
| `tot_day_suply` | Total days of medicine dispensed across all these claims | integer | 5,212 | Basis for cost per day of therapy |
| `tot_drug_cst` | Total drug cost paid for these claims. **Gross**, see "What cost means" | numeric(14,2) | 6,322.72 | Use for spend, cost per claim, cost per day |
| `tot_benes` | Number of distinct Medicare patients with at least one claim for this drug from this prescriber | integer | 37 | **NULL = hidden (1–10 patients)**. Don't add up. |
| `is_brand` | `true` if the product is a brand, `false` if generic | boolean | false | **Derived**: not from CMS. Generated column; see "Brand flag rule" |

Columns in the CMS file that are **not loaded:** `Prscrbr_State_FIPS` (numeric state code; redundant) and the `GE65_*` columns (the same measures restricted to patients aged 65+, with their own suppression flags). Not used in this analysis.

## What's missing on purpose (privacy)
CMS applies two rules so individual patients can't be identified:

1. **Rows with fewer than 11 claims are removed entirely.** `MIN(tot_clms) = 11` in both years. Rare prescriptions (a prescriber writing a drug 1–10 times a year) aren't in the file at all.
2. **Patient counts from 1 to 10 are blanked.** `tot_benes` is NULL in **385,340 rows (55.2%) in 2024** and 56.0% in 2023.

**What this means for analysis:**
- **Claims, days and cost are complete for every row that exists.** Totals are reliable for what's in the file, but CMS warns they slightly **underestimate** true Part D totals, because of rule 1.
- **Patient counts can't be summed or averaged** without bias. A blank means 1–10, not 0. Most tools treat blanks as zero or skip them, which understates patients. This project doesn't analyze patient counts.
- `COUNT(tot_benes)` counts only non-blank rows. `COUNT(*)` counts all rows.

## What "cost" means: gross vs net
`tot_drug_cst` is the **total amount paid at the pharmacy**. It includes:
- **Components:** ingredient cost, dispensing fee, sales tax, and vaccine administration fee.
- **Payers:** the Part D plan, the patient (copays), government subsidies, and other third parties.

It does **not** include **manufacturer rebates**: the confidential payments drug makers send PBMs and plans *after* the prescription is filled, mostly for brand drugs, in exchange for a good place on the formulary. CMS states these costs "do not reflect any manufacturer rebates".

**Consequences:**
- **Gross vs net:** this is a **gross** cost. The **net** cost a plan finally bears is lower, especially for brands.
- **Brand share:** brand costs look higher than what plans really pay, so "brands = 88% of 2024 cost" overstates brands' share of *net* spend.
- **Savings:** generic-substitution savings computed from this data are an **upper bound**. A heavily rebated brand can even be cheaper *net* than its generic.
- **Not program spending:** costs at the prescriber or drug level can't be read as Medicare program spending.

## Brand flag rule
CMS gives brand and generic *names* but no brand/generic field, so `is_brand` is computed in `sql/01_schema.sql` as a **generated column**: Postgres calculates it on every insert, so it can't fall out of sync.

**Rule:** a product is **generic** if its brand name *starts with the first word* of its generic name; otherwise it's a **brand**.

| brnd_name | gnrc_name | is_brand | Why |
|---|---|---|---|
| Eliquis | Apixaban | true | "Eliquis" doesn't start with "Apixaban" |
| Yuvafem | Estradiol | true | Brand of estradiol |
| Estradiol | Estradiol | false | Same name |
| Metformin Hcl Er | Metformin Hcl | false | Starts with "Metformin" (form/salt added) |
| Albuterol Sulfate Hfa | Albuterol Sulfate | false | Starts with "Albuterol" |

**Why not "names differ = brand"?** That first version counted generics like `Metformin Hcl Er` as brands and roughly **doubled** the brand share of claims (about 24% instead of 12.8% in 2024).

**Current split (2024):** brands are **12.8% of claims** but **87.9% of gross cost**.

## Known issues and limitations
- **Bug: brand flag mislabels some generics (found Dec 15, fix planned in step 2).** The rule splits the generic name on spaces, `/` and `-`, but not on commas. A generic name like `Progesterone, Micronized` gets a first word of `Progesterone,` (with the comma), so `Progesterone` doesn't match and is wrongly marked **brand**. Other examples: `Cyclosporine, Modified`, `Meloxicam, Submicronized`, `Sodium, Potassium,mag Sulfates`. **2024 impact:** 788 rows have a comma in the generic name (38,187 claims, $5.76M). Of those, the true generics (about $2.6M) are wrongly counted as brand. That's small against 36.1M claims, but every brand/generic result shifts slightly. Fix: add `,` to the characters replaced by `TRANSLATE` in `sql/01_schema.sql`, then reload and rerun. True brands such as Premarin and Suprep stay brands.
- **Branded generics count as brand:** generics sold under a trade name (e.g. some contraceptives) are labeled brand by the rule. They're low-cost, so cost results barely move.
- **No dosage form or strength:** one generic name can mix tablets and injections, or immediate- and extended-release products. That matters for brand-vs-generic price comparisons; see the exclusion list in `sql/02_business_queries.sql`.
- **Part D only:** a prescriber's patients with other insurance aren't included, so the data shows part of a prescriber's practice, and nothing about quality of care.
- **Attribution errors:** CMS notes some claims may be credited to an organization's NPI instead of the individual, or misattributed from typing errors at the pharmacy.
