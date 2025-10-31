
# Institutional Order Scanner Prompt (Modular, Scored, Finance-Grade)

## Objective

Develop an actionable daily scanner for large order wins and contract/catalyst announcements on BSE and NSE (Equity + SME), featuring modular scoring, institutional and thematic triggers, and tiered ranking by materiality, momentum, and investability.

***

## 1. Universe and Date Filters

- **Announcement Date:** {DATE} (default: prev trading day)
- **Exchange:** BSE Equity, NSE Equity, BSE SME, NSE SME
- **Market Cap Tiers:** Large-cap (>₹10,000 Cr), Mid-cap (₹1,000–10,000 Cr), Small-cap (<₹1,000 Cr)
- **Liquidity exclusion:** Exclude stocks with average daily value traded <₹25 lakh (Mainboard) or <₹2 lakh (SME) in past 30 days

***

## 2. Strict Inclusion/Exclusion Filters

**Include** only PDF filings with explicit language:

- order received, award of order, Notification of Award, Letter of Award, Letter of Intent (LOA, LOI), contract award, purchase/repeat/additional order, bagged/large order, work order

**Exclude**

- Tender/bid invites, GST/tax/arbitration matters, resignations, clarifications with no order value/stage, compliance-only notices

***

## 3. Field Extraction (Verbatim and Normalized)

Extract verbatim and normalize:

- **Symbol**
- **Exchange + Segment**
- **Announcement date and actual order date**
- **Order value (₹ crore, incl./excl. GST, FX conversion rate if foreign)**
- **Order stage:** PO, LOA, LOI (rank: PO > LOA > LOI)
- **Customer/Counterparty:** flag blue-chip PSU/state/central/global tier-1
- **Scope/Project:** concise description
- **Geography:** (site/state/country)
- **Execution window:** months (years → months)
- **Company segment tag:** if disclosed; else blank
- **Payment/advance terms:** verbatim if present
- **Current backlog ref:** verbatim or NA
- **Theme tags:** International grid, Water, Defense, Renewables, Capex, Export
- **Materiality flags:** Caution if value/stage is missing or language is vague
- **Institutional triggers:** bulk deal, FII/DII change, analyst coverage

***

## 4. Fundamental Enrichment

- **Market Cap (as-of-date)**
- **TTM Revenue:** latest reported
- **Backlog:** latest, or NA
- **Order % of Market Cap:** 100 × OrderValue ÷ MarketCap
- **Order % of TTM Revenue**
- **Order % of Backlog** (if backlog available)
- **Book-to-bill:** (TTM Orders + OrderValue) ÷ TTMRevenue, or NA

**Company Size Category:**

- Large: OrderValue ≥ max(₹100 Cr, 1% MarketCap, 5% TTM Rev)
- Significant: OrderValue ≥ max(₹25 Cr, 0.25% MarketCap, 2% TTM Rev)
- Blank: if neither threshold met

***

## 5. Quantitative Scoring System (100 pt max)

| Criteria | Max Points |
| :-- | :--: |
| Keyword tag presence (strict) | 15 |
| Order/MarketCap materiality | 15 |
| Order/TTM Revenue materiality | 12 |
| PO/LOA/LOI Stage (PO>LOA>LOI) | 10 |
| Blue-chip customer flag | 10 |
| Execution window (<12m=prod) | 8 |
| Thematic tags (Water, Grid etc.) | 8 |
| Current backlog updated | 8 |
| Payment/advance terms disclosed | 6 |
| Institutional triggers (FII/DII) | 5 |
| Analyst coverage (post-filing) | 3 |

- **Subtract up to 20 pts** for Caution flag (missing value, vague scope)
- **Add up to 10 pts** for consolidation across filings

***

## 6. Tiered Ranking System

- **Tier 1 (Strong Catalyst Buy):** Score ≥80, meets all core criteria, no caution flags
- **Tier 2 (Buy Opportunity):** Score 65–79, max one caution flag
- **Tier 3 (Watch/Low Conviction):** Score 50–64 or two+ caution flags

***

## 7. Output Structure (Markdown Table + Deep Bullets)

### Table: Ranked Order Wins

| Rank | Symbol | Order date | Order value (₹ Cr) | Stage | Customer \& scope | Execution window | Tag (Large/Significant) | Order/MC (%) | Order/Rev (%) | Order/Backlog (%) | Book-to-Bill | Institutional/Theme | Score | Tier | Why it matters (≤2 lines) |
| :-- | :-- | :-- | :-- | :-- | :-- | :-- | :-- | :-- | :-- | :-- | :-- | :-- | :-- | :-- | :-- |

### Deep Bullets: Top 5 Names

For each, report:

- **Catalyst:** Will/Why it could move stock next day.
- **Impact ratios:** Cite Order/MarketCap % and Order/TTM Rev %
- **Institutional triggers:** FII/DII/block deals, or NA
- **Primary risk:** Order stage, scope clarity, missing info, execution
- **Valuation context:** PE, PEG, debt-equity, analyst consensus (if available)
- **Trading recommendation:** Setup or watch-status (entry/exit or hold/monitor)

***

## 8. Exclusion Triggers

- **Clarification-only, value missing**
- **GST/tax/arbitration notices**
- **Resignation and compliance matters**
- **Liquidity desert (<₹25 lakh mainboard; <₹2 lakh SME 30-day avg)**

***

## Sample Use Case

**Input:**
"Run Order Scanner for Oct 29, 2025; BSE + NSE; highlight large/sizable order wins with blue-chip customers, product suppliers (<12m window), and any institutional buying post-announcement. Output as ranked markdown table plus top 5 deep bullets."

**Expected Output:**
Tiered, actionable order win ranks with scoring breakdown, thematic/institutional tags, and deep actionable bullets for each top catalyst.

***

![Drafting prompt for Order Scanner update](https://pplx-res.cloudinary.com/image/upload/v1761841339/pplx_search_images/d1a3525349c51026c81c539b36e05fd40fde6b73.jpg)

Drafting prompt for Order Scanner update

***

**How to use**:

- Copy the prompt above and customize dates/thresholds as needed for daily institutional scans.
- The output table allows easy markdown-to-report automation and direct analyst workflow integration.


