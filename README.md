# 🏢 CRE Watchtower: Regional Bank Commercial Real Estate Stress Pipeline

A primary-source macro research and signal-detection system tracking Commercial Real Estate (CRE) exposure concentration and nonaccrual credit deterioration across **all 167 constituents (196 bank charters)** of the KRE Regional Banking ETF, using quarterly FDIC Call Report data (**2019Q1–2026Q2**; 6,090 bank-quarters, including banks the companies later merged away and two names that have since left the index). It adds Trepp's monthly CMBS distress data, and **backtests its own warning flags** against what happened next.

> Detection tool only: it shows where stress is building. It does not trade and is not investment advice.

---

## 📌 Research Question & Core Empirical Findings

With cheap 2021-vintage CRE loans maturing into the 2026–2027 "maturity wall" at elevated interest rates, this project measures bank-level exposure and the velocity of credit deterioration to identify systemic vulnerabilities, and then tests whether its flags actually foresee losses.

### Key Empirical Results (2026Q2 Data, N=165 Measurable KRE Names)

* **The Concentration Landscape:** The median regional bank holds a refined CRE concentration of **237.9%**. **34 banks (21%)** exceed the interagency 300% supervisory concentration guidance, and **77 banks (47%)** sit at or above the 250% watch line. On the regulators' own current basis (below) the counts are **41** and **81**.
* **Exposure $\neq$ Deterioration ($r = 0.06$):** Within the flagged cohort ($\ge 250\%$, n = 77), the Spearman rank correlation between concentration level and nonaccrual deterioration slope is $r = 0.06$ ($p \approx 0.6$). Among already-concentrated banks, *how* concentrated a bank is says nothing about whose loans are going bad.
* **The Persistent Grind (0.14% $\rightarrow$ 0.57%):** For the 77 flagged banks, the median nonaccrual rate rose from 0.14% in 2023Q2 to 0.57% in 2026Q2, a steady grind rather than a cliff. It eased slightly in the latest quarter (0.60% $\rightarrow$ 0.57%, −3.3 bp), within the range chance alone could produce. This pattern is *consistent with* loan extension activity ("extend & pretend") spreading recognition over time; the data here do not prove that mechanism.
* **The Flags Foresee Losses (backtest):** Banks tagged BURNING or IGNITING went on to record **higher CRE net charge-offs** than other concentrated banks: **+5.0 bp** over the next 4 quarters (95% interval 2.3 to 8.2), still clear after allowing for the 12 tests run (1.2 to 10.6), and higher in 13 of the 14 quarters tested. Details below.

![Median CRE nonaccrual rate of the 77 concentrated banks, 2019Q1 to 2026Q2](results/charts/2_bad_loans_over_time.png)

---

## 🔬 Methodology & Formula Definitions

### 1. Refined vs. Inclusive Concentration

$$\text{Refined Concentration (\%)} = \frac{\text{LNRECONS} + \text{LNREMULT} + \text{LNRENROT}}{\text{RBC}} \times 100$$

* **`LNRECONS`**: Construction & land development loans
* **`LNREMULT`**: Multifamily property loans
* **`LNRENROT`**: Non-owner-occupied nonfarm nonresidential loans
* **`RBC`**: Total Risk-Based Capital ($)

> **Why Refined?** Excluding owner-occupied CRE (`LNRENROW`) prevents distortion from businesses that own their premises (like dental offices), isolating tenant-reliant commercial property risk. The inclusive measure (using `LNRENRES` = `LNRENROW` + `LNRENROT`) is stored alongside it for comparison.

**Regulators' basis (shown alongside, display only).** Since their 2020 joint statement (Federal Reserve SR 20-8), the banking agencies measure the 300% test against Tier 1 capital plus the loan-loss allowance, and they also count CRE loans that are not secured by real estate:

$$\text{Regulators' Basis (\%)} = \frac{\text{LNRECONS} + \text{LNREMULT} + \text{LNRENROT} + \text{LNCOMRE}}{\text{RBCT1J} + \text{LNATRES}} \times 100$$

It moves 11 names to another tier at 2026Q2 (the largest: Axos 187.9% $\rightarrow$ 318.4%). The tags, counts and backtest stay on the refined measure.

### 2. Multi-Bank Holding Company Aggregation

Multi-bank holding companies (nine today, including BancFirst, International Bancshares, Popular, QCR, M&T and Wintrust; Wintrust alone has 16 charters) are aggregated across all member certificates in a given quarter **before** computing ratios. Looking at Wintrust's lead bank alone would cover only about 13% of the group's assets. Banks a company owned and later merged away are counted for the quarters it owned them, dated from the Federal Reserve's ownership records, and where a merger kept the partner's charter, the company's own bank is followed until the merger quarter.

A bank inside a group can be hot while the group's combined figure is not; these **hidden hot spots** are listed separately (4 at 2026Q2, e.g. two QCR banks above 375% inside a 290% group).

### 3. Nonaccrual Trajectory & Composite Scoring

$$\text{Nonaccrual Rate (\%)} = \frac{\text{NARECONS} + \text{NARENRES} + \text{NAREMULT}}{\text{LNRECONS} + \text{LNRENRES} + \text{LNREMULT}} \times 100$$

For banks $\ge 250\%$ concentration, an Ordinary Least Squares (OLS) slope of the nonaccrual rate is computed across the latest 13 quarters (2023Q2–2026Q2). Banks are ranked via a composite score:

$$\text{Composite Score} = 0.50 \times \text{Pctile(Slope)} + 0.30 \times \text{Pctile(Level)} + 0.20 \times \text{Pctile(Acceleration)}$$

Each bank then receives a tag (2026Q2 counts in brackets):

| Tag | Meaning | Rule |
|---|---|---|
| **BURNING** (31) | Taking losses now | Nonaccrual level at or above the cohort median **and** slope above zero and at least the cohort median slope or 3 bp/quarter |
| **IGNITING** (1) | Bad loans starting to rise | Level below the median, slope in the cohort's top quarter, and level up versus the prior quarter |
| **SMOLDERING** (8) | High bad loans, not rising fast | Level at or above the median, slope flat, falling or slow |
| **QUIET** (37) | Exposed, bad loans low and steady | Everything else in the cohort |

A QUIET bank above 300% is marked **LOADED** (13 at 2026Q2): high fuel, no fire yet. In the backtest, 46% of LOADED banks were tagged BURNING or IGNITING within 4 quarters, against 16% of QUIET banks at 250–300% (difference +30 points, 95% interval 17 to 43).

### 4. Dashboard

| Reading | Source | Rule | Reading (2026-11-17) |
|---|---|---|---|
| **BANKS** | FDIC Call Reports (quarterly) | Quarter-on-quarter change in the cohort's median nonaccrual rate: RISING $\ge$ +5 bp, EASING $\le$ −5 bp; a slow reading adds up the last 3 quarters | STABLE (−3.3 bp); slow reading RISING (+11.7 bp) |
| **ALARMS** | FDIC Call Reports (quarterly) | Every KRE name, whatever its concentration: CRE bad-loan rate $\ge$ 3%; any bank's CET1 ratio below the 4.5% legal minimum; hidden hot spots inside groups | 5 bad-loan alarms (Flagstar 7.38%, Triumph, Banc of California, Amalgamated, Live Oak); 0 capital; 4 hidden hot spots |
| **TREPP** | Trepp's public monthly CMBS reports | 6- and 12-month changes in the delinquency, office and special servicing rates; *workout gap* = special servicing rate − delinquency rate, last 3-month average versus the prior 3, band ±0.20 pp | Delinquency 8.02% (+0.79 pp over 12 months); gap NARROWING (3.42 vs 3.67 pp) |

Each quarterly reading is printed with a 95% range from resampling the banks, so a change that chance alone could produce is shown as such. Any reading reports **INSUFFICIENT DATA** instead of guessing when its inputs are missing.

---

## 📊 Backtest: Do the Flags Foresee Anything?

`backtest` goes back to every past quarter with a full 13-quarter window (2022Q1 onward), recomputes the tags using **only data available then**, and compares outcomes over the following 4 and 8 quarters. Intervals are 95% bootstrap intervals of the median difference, resampling whole banks. The main test (tags vs. the rest, write-offs over 4 quarters) was named before any new quarter came in; the others are secondary.

| Test | Outcome | 4 quarters | 8 quarters |
|---|---|---|---|
| BURNING + IGNITING vs. rest of the cohort | CRE net charge-offs (bp of CRE loans) | **+5.0** [2.3, 8.2] | **+6.1** [0.5, 15.7] |
| BURNING + IGNITING vs. rest of the cohort | Change in nonaccrual rate (bp) | −13.4 [−23.4, −6.5] | −15.5 [−33.9, +0.1] |
| $>300\%$ vs. $\le 300\%$, all banks | Change in nonaccrual rate (bp) | +4.6 [0.1, 9.7] | +9.4 [1.2, 22.5] |
| $>300\%$ vs. $\le 300\%$, all banks | CRE net charge-offs (bp) | +0.3 [−1.5, 2.5] | +1.7 [−2.5, 8.2] |

Allowing for the 12 tests read in each run, the 4-quarter write-off result stays clear (1.2 to 10.6); the 8-quarter one does not (−1.5 to 21.0). Simpler rules also point to higher write-offs, but by less: a high bad-loan rate alone +3.1 bp, high past write-offs alone +2.3 bp.

![Median CRE net charge-offs after the flag date, flagged banks versus other concentrated banks](results/charts/6_headline_writeoffs.png)

**Reading it:** flagged banks' bad-loan share stops rising while their write-offs run higher. The tag marks banks in the *loss-taking phase*: the damage is being booked, not still building. The plain 300% rule points to banks whose bad loans grow more, but it does not separate who takes losses.

**Failed banks:** of 17 FDIC failures since 2020, 11 are testable for the tags. Counting a filing only once it was public (60 days after its report date), the tags flagged **3** before they failed: Signature Bank (286 days ahead), Republic Bank (332) and Community Bank & Trust – West Georgia (245). Of the four failures attributed to CRE lending, three were caught in time by a tag or an alarm, including Small Business Bank (bad-loan alarm, 322 days ahead), which the tags missed; Metropolitan Capital was caught only in a filing that was not yet public when it failed. Silicon Valley Bank and First Republic were **not** flagged, as expected: they failed from deposit runs and interest-rate losses, not CRE. (Causes come from FDIC and Treasury Inspector General reviews; the three 2026 failures are labelled provisionally until their reviews are published.)

**Limits:** only today's KRE constituents are tested (survivorship); observations from the same bank overlap, so the 14 quarters hold about 3.5 independent windows; the sample covers one stress episode; figures use today's FDIC data, including later amendments. From the 2026Q3 data on, each new quarter is logged as an out-of-sample result.

---

## 📋 Current Watchlist (2026Q2, top of 77 flagged banks)

| # | Bank | Refined conc. | Nonaccrual | Slope (bp/qtr) | Tag |
|---|---|---|---|---|---|
| 1 | Banc of California | 291.3% | 4.24% | +27.0 | BURNING |
| 2 | Preferred Bank (Los Angeles) | 357.3% | 2.33% | +22.1 | BURNING |
| 3 | Shore Bancshares | 325.5% | 1.78% | +11.8 | BURNING |
| 4 | Bank OZK | 259.5% | 1.27% | +9.7 | BURNING |
| 5 | Flagstar Bank | 327.5% | 7.38% | +70.2 | BURNING |
| 33 | Bank of Marin Bancorp | 365.9% | 0.50% | +8.1 | IGNITING (the only one) |

The full ranked list of all 77 banks, with the regulators' basis and the LOADED and merger notes, is in `results/watchlist_2026Q2.csv`.

> Tags are mechanical screens computed from public FDIC Call Report filings. They describe a pattern in reported numbers, not an opinion on any bank's soundness, and they are not investment advice.

---

## 🧪 Validation & Sanity Anchors

Re-checked on every data pull, from 2022Q4 Call Reports filed before the 2023 failures (inclusive-basis concentration; refined in brackets):

* **Signature Bank (CERT 57053):** **318.4%** (299.5%). High CRE concentration, correctly identified.
* **First Republic Bank (CERT 59017):** **193.8%** (186.1%). Elevated exposure.
* **Silicon Valley Bank (CERT 24735):** **15.7%** (13.4%). Low CRE exposure.

> **Sanity Check Note:** SVB's low reading shows the model isolates CRE credit risk and does not confuse it with duration mismatch or deposit-run risk.

The nonaccrual formula is checked against hand-computed rates for PNC Bank (not a KRE member) at four dates, and every formula is run on stored reference records before any download. Each pull also checks that the CET1 capital and risk-weighted assets it downloads reproduce the CET1 ratio the bank reports.

Data-integrity rules built into the code: every FDIC field code is verified against the FDIC data dictionary before use; a missing value stays blank and is never treated as zero; every report states how many items it processed out of how many it tried; history files are append-only, and the data files are audited against their own rules at the start and end of every pull. Every bank-to-company match was checked against the bank's FDIC parent and size; three wrong matches and six mergers that kept the partner's charter were found this way and corrected, each with a documented rebuild.

---

## 📁 Repository Architecture

```text
├── results/
│   ├── charts/
│   │   ├── 1_backtest_results.png           # All 12 backtest tests at 4 and 8 quarters
│   │   ├── 2_bad_loans_over_time.png        # Median nonaccrual rate of the 77 concentrated banks, 2019Q1–2026Q2
│   │   ├── 3_tag_map.png                    # Each concentrated bank by bad-loan level and trend, with its tag
│   │   ├── 4_fuel_bands.png                 # Catching fire and later bad loans, by concentration band
│   │   ├── 5_bootstrap_headline.png         # The main result, resampled 2,000 times
│   │   └── 6_headline_writeoffs.png         # Later charge-offs, flagged banks vs. the rest
│   ├── bank_heatmap_2026Q2.png              # Every KRE bank by concentration and bad-loan rate
│   ├── cre_watchtower_research_writeup.md   # Research write-up (July 2026) with October and November 2026 addenda
│   ├── watchlist_2026Q2.csv                 # All 77 flagged banks: concentration, nonaccrual, slope, tag
│   ├── backtest_2026Q2.txt                  # Full backtest output, including the failed-bank check
│   └── dashboard_2026-11-17.txt             # Latest dashboard snapshot
└── README.md
```

---

## 🔒 Code & Data Availability

This repository publishes the **results**. The pipeline code (five Python files: entry point, data collection, charts, analysis, shared settings) and the full bank-level dataset are kept in a private repository and are **available on request**.

Everything here is built from public primary sources, so the results can be checked independently: FDIC BankFind Suite (Call Reports and bank failures), the Federal Reserve's National Information Center (bank ownership records), State Street's KRE holdings file, Trepp's public monthly CMBS reports, and FDIC and Treasury Inspector General failure reviews. The formulas and rules above are complete.
