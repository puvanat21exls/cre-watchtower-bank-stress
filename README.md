# 🏢 CRE Watchtower: Regional Bank Commercial Real Estate Stress Pipeline

A primary-source macro research and signal-detection system tracking Commercial Real Estate (CRE) exposure concentration and nonaccrual credit deterioration across **the 167 companies (196 bank charters)** in the KRE Regional Banking ETF on 30 November 2026, using quarterly FDIC Call Report data (**2019Q1–2026Q3**; 6,286 bank-quarters, including banks the companies later merged away and two names that have since left the index). It adds Trepp's monthly CMBS distress data, and **backtests its own warning flags** against what happened next.

> This is an independent research project. It shows where stress is building. It is not financial or investment advice.

---

## 📌 Research Question & Core Empirical Findings

With cheap 2021-vintage CRE loans maturing into the 2026–2027 "maturity wall" at elevated interest rates, this project measures bank-level exposure and the velocity of credit deterioration to identify systemic vulnerabilities, and then tests whether its flags actually foresee losses.

**Read the full story:** [2026 Q3 write-up](results/cre_watchtower_2026Q3_writeup.md)

### Key Empirical Results (2026Q3 Data, N=164 Measurable KRE Names)

* **The Concentration Landscape:** The median regional bank holds a refined CRE concentration of **243.1%**. **35 banks (21%)** exceed the interagency 300% supervisory concentration guidance, and **74 banks (45%)** sit at or above the 250% watch line. On the regulators' own current basis (below) the counts are **40** and **80**.
* **Exposure $\neq$ Deterioration ($r = -0.02$):** Within the flagged cohort ($\ge 250\%$, n = 74), the Spearman rank correlation between concentration level and nonaccrual deterioration slope is $r = -0.02$ ($p \approx 0.87$). Among these 74 banks there is no clear link between *how* concentrated a bank is and its current bad-loan trend. Over time concentration does matter: quiet banks above 300% were flagged within a year far more often than those at 250–300% (45% against 17%, below).
* **Bad Loans: No Clear Change Lately (0.13% in 2023Q2, 0.55% in 2026Q3):** For the 74 concentrated banks, the median nonaccrual rate was 0.13% in 2023Q2 and 0.55% in 2026Q3 (no 95% range is worked out for that longer change). Neither the latest quarter (−1.9 bp, 95% range −11.5 to +7.0) nor the last three quarters (+8.9 bp, −5.8 to +22.3) shows a clear change. A higher level reached this slowly is *consistent with* loan extension activity ("extend & pretend") spreading recognition over time; the data here do not prove that mechanism.
* **Flagged Banks Write Off More (backtest):** Banks tagged *High vs peers, trending up* or *Low vs peers, turning up* went on to record **higher CRE net charge-offs** than other concentrated banks: **+5.0 bp** over the next 4 quarters (95% interval 2.3 to 8.2), still clear after allowing for the 24 tests run (0.9 to 11.8), and higher in 13 of the 14 quarters tested. The first new quarter agrees (+11.8 bp, 2.0 to 30.1), but it is only partly unseen data. Details below.
* **Foreclosures Can Hide Behind a Falling Bad-Loan Rate:** Foreclosed CRE property is not in the nonaccrual rate. It rose from $1,164m to $1,408m in the quarter across all 167 companies. At Bank OZK, nonaccrual CRE loans fell from $231m to $45m while foreclosed property rose from $288m to $416m. Foreclosure also takes a loan out of the concentration figure, but the effect is small: adding all foreclosed CRE property back would move none of the 164 companies across 250% or 300%. The project keeps tracking foreclosed property and paper losses on bonds every quarter, beside the main figures.

![Median CRE nonaccrual rate of the 74 concentrated banks, 2019Q1 to 2026Q3](results/charts/2_bad_loans_over_time.png)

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

It moves 14 scored names to another tier at 2026Q3 (the largest move: Axos 188.2% $\rightarrow$ 328.3%). The tags, counts and backtest stay on the refined measure.

### 2. Multi-Bank Holding Company Aggregation

Multi-bank holding companies (nine today, including BancFirst, International Bancshares, Popular, QCR, M&T and Wintrust; Wintrust alone has 16 charters) are aggregated across all member certificates in a given quarter **before** computing ratios. Looking at Wintrust's lead bank alone would cover only about 14% of the group's assets. Banks a company owned and later merged away are counted for the quarters it owned them, dated from the Federal Reserve's ownership records, and where a merger kept the partner's charter, the company's own bank is followed until the merger quarter.

A bank inside a group can be hot while the group's combined figure is not; these **hidden hot spots** are listed separately (3 at 2026Q3, e.g. two QCR banks above 380% inside a 298% group).

### 3. Nonaccrual Trajectory, Tags and Watchlist Order

$$\text{Nonaccrual Rate (\%)} = \frac{\text{NARECONS} + \text{NARENRES} + \text{NAREMULT}}{\text{LNRECONS} + \text{LNRENRES} + \text{LNREMULT}} \times 100$$

For banks $\ge 250\%$ concentration, an Ordinary Least Squares (OLS) slope of the nonaccrual rate is computed across the latest 13 quarters (2023Q3–2026Q3). The watchlist is listed in the order of a composite score. This is a display order only: no tag, count or alarm uses it, and the backtest does not test it, so it is not a ranking of risk.

$$\text{Composite Score} = 0.50 \times \text{Pctile(Slope)} + 0.30 \times \text{Pctile(Level)} + 0.20 \times \text{Pctile(Acceleration)}$$

Each bank then receives a tag (2026Q3 counts in brackets):

| Tag | Meaning | Rule |
|---|---|---|
| **High vs peers, trending up** (31) | Taking losses now | Nonaccrual level at or above the cohort median **and** slope above zero and at least the cohort median slope or 3 bp/quarter |
| **Low vs peers, turning up** (1) | Bad loans starting to rise | Level below the median, slope in the cohort's top quarter, and level up versus the prior quarter |
| **High vs peers** (6) | High bad loans, not rising fast | Level at or above the median, slope flat, falling or slow |
| **No bad-loan flag** (36) | Exposed, bad loans low and steady | Everything else in the cohort |

"Peers" means the other banks at 250% or more. Until 2026-12-30 these tags were called BURNING, IGNITING, SMOLDERING and QUIET, and the 300% note below was called LOADED; the rules are unchanged. The published 2026Q3 files (write-up, watchlist, backtest, dashboard and charts) keep the old names.

*High vs peers, trending up* is a ranking, not a danger level: it compares a bank with the middle of its own group, so some banks get it even in calm times, and with a low bad-loan rate. In 2026Q3, 19 of the 31 banks with this tag have a bad-loan rate below 1%, and only 3 reach the alarm's fixed 3% line.

A bank with no bad-loan flag but above 300% gets the note **Over 300%, no bad-loan flag** (15 at 2026Q3): high fuel, no fire yet. In the backtest, 45% of these banks were tagged *High vs peers, trending up* or *Low vs peers, turning up* within 4 quarters, against 17% of banks with no bad-loan flag at 250–300% (difference +28 points, 95% interval 16 to 41).

### 4. Dashboard

| Reading | Source | Rule | Reading (2026-12-28) |
|---|---|---|---|
| **BANKS** | FDIC Call Reports (quarterly) | Quarter-on-quarter change in the cohort's median nonaccrual rate: RISING $\ge$ +5 bp, EASING $\le$ −5 bp; a slow reading adds up the last 3 quarters | STABLE (−1.9 bp); slow reading RISING (+9.6 bp), but its 95% range (−11.2 to +26.6) includes zero, so no clear change |
| **ALARMS** | FDIC Call Reports (quarterly) | Every KRE name, whatever its concentration: CRE bad-loan rate $\ge$ 3%; any bank's CET1 ratio below the 4.5% legal minimum; hidden hot spots inside groups | 7 bad-loan alarms (Triumph 11.06%, Flagstar 7.58%, Banc of California, Amalgamated, Preferred, Live Oak, Eagle); 0 capital; 3 hidden hot spots |
| **TREPP** | Trepp's public monthly CMBS reports | 6- and 12-month changes in the delinquency, office and special servicing rates; *workout gap* = special servicing rate − delinquency rate, last 3-month average versus the prior 3. Numbers only, no label | November 2026: delinquency 7.73% (+0.47 pp over 12 months); gap 3.92 pp, 3-month average 3.75 vs 3.55 pp |

Each quarterly reading is printed with a 95% range from resampling the banks, so a change that chance alone could produce is shown as such. When its inputs are missing, BANKS reads **UNKNOWN** and TREPP **INSUFFICIENT DATA** instead of guessing.

---

## 📊 Backtest: Do the Flags Foresee Anything?

`backtest` goes back to every past quarter with a full 13-quarter window (2022Q1 onward), recomputes the tags using **only the quarters up to that date**, and compares outcomes over the following 4 and 8 quarters. Intervals are 95% bootstrap intervals of the median difference, resampling whole banks. The main test (tags vs. the rest, write-offs over 4 quarters) was named on 11 November 2026; the others are secondary.

**Main test**

| Flag dates | Extra write-offs (bp of CRE loans) | 95% interval | Allowing for 24 tests |
|---|---|---|---|
| Fixed period, 2022Q1–2025Q2 | **+5.0** | 2.3 to 8.2 | 0.9 to 11.8 |
| First new quarter alone, 2025Q3 | +11.8 | 2.0 to 30.1 | −1.8 to 45.4 |
| All 15 quarters together | +5.4 | 2.7 to 8.8 | clear |

The new quarter agrees but is not a fully independent test: three of its four outcome quarters were already public when the main test was named, and it is one quarter. The first fully unseen result needs the 2027Q2 filings.

**All quarters**

| Test | Outcome | 4 quarters | 8 quarters |
|---|---|---|---|
| Flagged (the first two tags) vs. rest of the cohort | CRE net charge-offs (bp of CRE loans) | +5.4 [2.7, 8.8] | +8.0 [2.2, 17.3] |
| Flagged (the first two tags) vs. rest of the cohort | Change in nonaccrual rate (bp) | −13.6 [−24.3, −7.6] | −21.1 [−34.3, −4.3] |
| $>300\%$ vs. $\le 300\%$, all banks | Change in nonaccrual rate (bp) | +4.8 [0.2, 9.7] | +9.6 [1.1, 22.8] |
| $>300\%$ vs. $\le 300\%$, all banks | CRE net charge-offs (bp) | +0.6 [−1.4, 2.8] | +1.9 [−2.1, 9.2] |

After allowing for the 24 tests (three main tests and three simpler rules, on two outcomes at two horizons), the 8-quarter write-off result is not clear (−0.3 to 26.0), so it is not claimed as a finding. Simpler rules also point to higher write-offs over 4 quarters, but by less: a high bad-loan rate alone +3.3 bp, high past write-offs alone +2.7 bp.

![Median CRE net charge-offs after the flag date, flagged banks versus other concentrated banks, all 15 quarters](results/charts/6_headline_writeoffs.png)

**Reading it:** flagged banks' bad-loan share falls compared with the others' while their write-offs run higher. The tag marks banks in the *loss-taking phase*: the damage is being booked, not still building. The plain 300% rule points to banks whose bad loans grow more, but it does not separate who takes losses.

**Failed banks:** of 20 FDIC failures since 2020, 14 are testable for the tags. Counting a filing only once it was public (60 days after its report date), the tags flagged **5** before they failed: Signature Bank (286 days ahead), Republic Bank (332), Community Bank & Trust – West Georgia (245), Tioga-Franklin (265) and Nano Banc (300). None of those five is attributed mainly to CRE lending. Three failures are, and no tag caught any of them in time: First City Bank of Florida (2020, before the tags can be tested) and Small Business Bank were caught by an alarm, 230 and 322 days ahead. United Fidelity was tagged *No bad-loan flag* until one filing took its bad-loan rate from 0.06% to 76.9%, too late to count; only the plain 300% line pointed to it in time (271 days). Silicon Valley Bank and First Republic were **not** flagged, as expected: they failed from deposit runs and interest-rate losses, not CRE. (Causes come mostly from FDIC, Treasury and Federal Reserve reviews; three of the 2026 failures are labelled provisionally until their reviews are published: Small Business Bank, Nano Banc and United Fidelity.)

**Limits:** only companies in the index since July 2026 are tested (survivorship); observations from the same bank overlap, so the 14 quarters of the fixed period hold about 3.5 independent windows; the sample covers one stress episode; figures include amendments banks made before the data were downloaded.

---

## 🧮 Stress Test: What If CRE Losses Were Severe?

Arithmetic on today's balance sheets, not a forecast. Two cases are shown side by side, and neither is called the likely one:

- **2009-10 repeat:** what banks above $10 billion lost on average in [2009](https://www.fdic.gov/analysis/quarterly-banking-profile/qbp/2009dec/qbp.pdf) and [2010](https://www.fdic.gov/analysis/quarterly-banking-profile/qbp/2010dec/qbp.pdf) together: 11.73% on construction loans, 2.41% on apartment loans and 2.36% on other commercial property.
- **Fed's severe case:** the 8.8% loss on all CRE loans, over nine quarters, that the Federal Reserve projected for large banks in its [2026 severely adverse scenario](https://www.federalreserve.gov/publications/files/2026-dfast-results-20260624.pdf).

There are three capital lines, and falling below any one of them counts. "Well capitalized" needs core capital (CET1) of 6.5%, Tier 1 capital of 8% and total capital of 10% of risk-weighted assets. The legal minimums are 4.5%, 6% and 8%.

| Companies below a capital line, of 164 | Today | If 2009-10 losses came again | Fed's severe case |
|---|---|---|---|
| Not "well capitalized" | 0 | 4 | 77 |
| of which below the legal minimum | 0 | 0 | 13 |
| Not "well capitalized", if loss reserves absorb losses first | 0 | 3 | 75 |
| of which below the legal minimum | 0 | 0 | 13 |

Earnings and tax relief are left out, which makes this look worse than it would be. Paper losses on bonds are left out too; with losses on held-to-maturity bonds the counts are 14 and 0 in the 2009-10 repeat, and 95 and 29 in the Fed's case. No banks are named, because this does not predict which banks fail.

---

## 📋 Current Watchlist (2026Q3: the first five of 74 concentrated banks in display order, and the one *Low vs peers, turning up* bank)

| # | Bank | Refined conc. | Nonaccrual | Slope (bp/qtr) | Tag |
|---|---|---|---|---|---|
| 1 | Banc of California | 268.1% | 4.93% | +34.5 | High vs peers, trending up |
| 2 | Preferred Bank (Los Angeles) | 344.2% | 3.95% | +28.1 | High vs peers, trending up |
| 3 | Shore Bancshares | 319.3% | 1.90% | +14.8 | High vs peers, trending up |
| 4 | Flagstar Bank | 322.1% | 7.58% | +63.6 | High vs peers, trending up |
| 5 | Beacon Financial | 329.6% | 0.90% | +6.6 | High vs peers, trending up |
| 29 | Southern Missouri Bancorp | 277.8% | 0.54% | +6.2 | Low vs peers, turning up (the only one) |

The full list of all 74 banks, in the same display order, with the regulators' basis and the 300% and merger notes, is in `results/watchlist_2026Q3.csv` (under the old tag names).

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
│   │   ├── 1_backtest_results.png           # The 12 main tests (4 and 8 quarters)
│   │   ├── 2_bad_loans_over_time.png        # Median nonaccrual rate of the 74 concentrated banks, 2019Q1–2026Q3
│   │   ├── 3_tag_map.png                    # Each concentrated bank by bad-loan level and trend, with its tag
│   │   ├── 4_fuel_bands.png                 # Catching fire and later bad loans, by concentration band
│   │   ├── 5_bootstrap_headline.png         # The main result, resampled 2,000 times
│   │   └── 6_headline_writeoffs.png         # Later charge-offs, flagged banks vs. the rest
│   ├── 2026Q2/                              # The previous quarter's results, as published in November 2026
│   ├── bank_heatmap_2026Q3.png              # Every KRE bank by concentration and bad-loan rate
│   ├── cre_watchtower_2026Q3_writeup.md     # Current write-up (2026 Q3)
│   ├── cre_watchtower_research_writeup.md   # First write-up (July 2026) with its two addenda, kept as history
│   ├── watchlist_2026Q3.csv                 # All 74 concentrated banks: concentration, nonaccrual, slope, tag
│   ├── backtest_2026Q3.txt                  # Full backtest output, including the failed-bank check
│   └── dashboard_2026-12-28.txt             # Latest dashboard snapshot
└── README.md
```

---

## 🔒 Code & Data Availability

This repository publishes the **results**. The pipeline code (six Python files: entry point, data collection, charts, stress test, analysis, shared settings) and the full bank-level dataset are kept in a private repository and are **available on request**.

Everything here is built from public primary sources, so the results can be checked independently: FDIC BankFind Suite (Call Reports and bank failures), the Federal Reserve's National Information Center (bank ownership records), State Street's KRE holdings file, Trepp's public monthly CMBS reports, the Federal Reserve's stress test results, and the FDIC, Treasury and Federal Reserve reviews of failed banks. The formulas and rules above are complete.
