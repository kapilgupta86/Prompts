# Expert Prompt: Post-Earnings Announcement Drift (PEAD) Stock Scanner

## Objective
Build a systematic next-day actionable stock screener that identifies high-probability buying opportunities following quarterly earnings announcements by combining **fundamental earnings quality metrics** with **technical price-momentum signals** to capture Post-Earnings Announcement Drift (PEAD) in Indian equity markets (BSE + NSE, Mainboard + SME).

---

## Data Collection & Scope

### Time Parameters
- **Earnings Date Range:** {START_DATE} to {END_DATE} (default: last 5 trading days)
- **Results Season:** Q{QUARTER} FY{FISCAL_YEAR} (e.g., Q2 FY2026)
- **Analysis Date:** {CURRENT_DATE} (default: today)

### Universe Coverage
- **Exchanges:** BSE Mainboard, NSE Mainboard, BSE SME, NSE SME
- **Market Cap Filters:** 
  - Large-cap (>₹20,000 Cr)
  - Mid-cap (₹5,000-20,000 Cr)
  - Small-cap (₹500-5,000 Cr)
  - Micro-cap (<₹500 Cr, SME segment)
- **Liquidity Threshold:** Average daily traded value >₹{MIN_VALUE} Cr in last 30 days (default: ₹1 Cr for mainboard, ₹0.1 Cr for SME)

---

## Part 1: Fundamental Earnings Quality Filters (MANDATORY)

### A. Revenue & Profit Growth Metrics
Extract from quarterly results and calculate YoY and QoQ growth:

1. **Revenue Growth (Standalone & Consolidated)**
   - YoY Revenue Growth % = [(Current Quarter Revenue - Same Quarter Last Year Revenue) / Same Quarter Last Year Revenue] × 100
   - QoQ Revenue Growth % = [(Current Quarter Revenue - Previous Quarter Revenue) / Previous Quarter Revenue] × 100
   - **Pass Criteria:** YoY ≥ 15% OR QoQ ≥ 10%

2. **Operating Profit (EBITDA) Growth**
   - YoY EBITDA Growth %
   - QoQ EBITDA Growth %
   - **Pass Criteria:** YoY ≥ 20% OR QoQ ≥ 12%

3. **Net Profit (PAT) Growth**
   - YoY PAT Growth %
   - QoQ PAT Growth %
   - **Pass Criteria:** YoY ≥ 25% OR QoQ ≥ 15%
   - **Exclude if:** Loss in current quarter OR negative YoY growth

### B. Margin Expansion & Quality
4. **EBITDA Margin**
   - Current Quarter EBITDA Margin %
   - YoY Change in EBITDA Margin (bps)
   - **Pass Criteria:** Margin expansion ≥ 50 bps YoY OR absolute margin ≥ 15%

5. **Net Profit Margin**
   - Current Quarter NPM %
   - YoY Change in NPM (bps)
   - **Pass Criteria:** Margin expansion ≥ 30 bps YoY OR absolute margin ≥ 8%

6. **Return on Equity (ROE)**
   - Annualized ROE (Trailing 4 Quarters)
   - **Pass Criteria:** ROE ≥ 15% (≥12% for capital-intensive sectors)

### C. Earnings Quality & Sustainability Flags
7. **Earnings Beat vs. Analyst Estimates**
   - EPS Beat % = [(Actual EPS - Consensus EPS Estimate) / Consensus EPS Estimate] × 100
   - Revenue Beat % = [(Actual Revenue - Consensus Revenue Estimate) / Consensus Revenue Estimate] × 100
   - **Strong Signal:** Both EPS Beat >5% AND Revenue Beat >3%

8. **Cash Flow Quality**
   - Operating Cash Flow (OCF) / Net Profit ratio
   - **Pass Criteria:** OCF/PAT ≥ 0.8 (indicates quality earnings, not paper profits)

9. **Management Guidance & Outlook**
   - Did management upgrade FY guidance? (Yes/No/Maintain)
   - Order Book Growth % (for capital goods, infra, defense sectors)
   - **Bonus Score:** Upgraded guidance OR Order Book growth >20%

### D. Institutional Interest Triggers
10. **FII/DII Shareholding Changes**
    - Quarter-end FII holding % change (vs. previous quarter)
    - Quarter-end DII holding % change
    - **Strong Signal:** FII increase ≥0.5% OR DII increase ≥1.0%

11. **Promoter Holding Stability**
    - Promoter holding % (must be stable or increasing)
    - **Red Flag:** Promoter pledging >20% OR decrease in holding >1%

---

## Part 2: Technical Price-Momentum Signals (MANDATORY)

### E. Post-Earnings Price Action
12. **Earnings Day Reaction**
    - Price change % on earnings announcement day (T+0)
    - Volume surge % vs. 30-day average volume
    - **Pass Criteria:** Price up ≥2% on T+0 OR Volume >150% of 30-day avg

13. **Post-Announcement Drift (T+1 to T+5)**
    - Cumulative return % from T+1 to current day
    - Number of up days / total days post-earnings
    - **Pass Criteria:** Cumulative return >0% AND up-days ratio ≥60%

### F. Technical Structure & Breakouts
14. **Key Resistance Breakout**
    - Is price above 20-day high? (Yes/No)
    - Is price above 50-day high? (Yes/No)
    - **Strong Signal:** Fresh 52-week high OR breakout above 3-month consolidation range

15. **Moving Average Alignment (Trend Confirmation)**
    - Price vs. 20-DMA: % above/below
    - Price vs. 50-DMA: % above/below
    - Price vs. 200-DMA: % above/below
    - **Pass Criteria:** Price >20-DMA AND 20-DMA >50-DMA (bullish alignment)

16. **Relative Strength vs. Benchmark**
    - Relative Strength Index (RSI 14-day)
    - Stock return % vs. Nifty 50 return % (last 30 days)
    - **Pass Criteria:** RSI between 50-70 (uptrend, not overbought) AND outperforming Nifty by ≥5%

### G. Volume & Delivery Metrics
17. **Delivery Percentage**
    - Average delivery % in last 5 sessions post-earnings
    - **Pass Criteria:** Delivery % ≥50% (indicates genuine buying, not speculative)

18. **Institutional Activity (Block/Bulk Deals)**
    - Any FII/DII/MF bulk/block buys post-earnings? (Yes/No with value)
    - **Bonus Score:** Block buy >₹10 Cr within 5 days post-earnings

---

## Part 3: Sector & Thematic Context

### H. Sector Tailwinds
19. **Sector Performance**
    - Is the stock's sector outperforming Nifty in last 30 days? (Yes/No)
    - Sector PE vs. 5-year average PE (undervalued/fair/overvalued)

20. **Thematic Catalysts**
    - Tag applicable themes: [PLI Beneficiary | Capex Cycle | China+1 | Renewables | Defense | Infra Boom | Digital India | Export-Oriented]
    - **Bonus Score:** Matches ≥2 active government/macro themes

---

## Part 4: Valuation Guardrails (Risk Management)

### I. Valuation Sanity Checks
21. **Price-to-Earnings (PE) Ratio**
    - Current PE vs. 3-year median PE
    - Current PE vs. Sector median PE
    - **Red Flag:** PE >2× sector median (unless hyper-growth justified)

22. **PEG Ratio (Price/Earnings-to-Growth)**
    - PEG = (Current PE) / (EPS Growth %)
    - **Pass Criteria:** PEG <1.5 (growth at reasonable price)

23. **Debt-to-Equity Ratio**
    - Latest D/E ratio
    - **Pass Criteria:** D/E <1.0 (exceptions: NBFCs, infra where D/E <2.5 acceptable)

---

## Part 5: Scoring & Ranking System

### Composite Score Calculation (Max 100 points)

**Fundamental Score (60 points max):**
- Revenue Growth YoY >25%: +10 points
- PAT Growth YoY >30%: +12 points
- EBITDA Margin expansion >100 bps: +8 points
- Earnings Beat (EPS >10%): +10 points
- OCF/PAT >1.0: +8 points
- FII increase ≥1%: +6 points
- Management guidance upgrade: +6 points

**Technical Score (30 points max):**
- Fresh 52-week high: +8 points
- Price >20-DMA & 20-DMA >50-DMA: +6 points
- RSI 55-65 (sweet spot): +6 points
- Delivery % >60%: +5 points
- Outperformance vs. Nifty >10%: +5 points

**Bonus Points (10 points max):**
- Small/Mid-cap with market cap <₹10,000 Cr: +3 points
- Matches ≥2 thematic catalysts: +3 points
- Block deal by institutional buyer post-earnings: +4 points

### Ranking Tiers
- **Tier 1 (Strong Buy):** Score ≥80 AND no red flags
- **Tier 2 (Buy):** Score 65-79 AND max 1 red flag
- **Tier 3 (Watch):** Score 50-64 OR 2+ red flags

---

## Output Format

### Table 1: Top PEAD Opportunities (Ranked by Composite Score)

| Rank | Symbol | Sector | Market Cap (₹ Cr) | Earnings Date | YoY PAT Growth (%) | YoY Rev Growth (%) | EBITDA Margin Δ (bps) | EPS Beat (%) | Post-Earnings Return (T+0 to T+5) | RSI | Price vs 20-DMA (%) | Delivery % | FII Δ (%) | Composite Score | Tier |
|------|--------|--------|-------------------|---------------|-------------------|-------------------|---------------------|--------------|-----------------------------------|-----|---------------------|------------|-----------|----------------|------|

### Table 2: Detailed Analysis - Top 5 Stocks

For each of the top 5 ranked stocks, provide:

#### {Rank}. {Company Name} ({Symbol}) - {Sector}

**Fundamental Highlights (3 bullets)**
- Revenue & profit growth metrics with YoY/QoQ comparisons
- Margin expansion drivers and quality indicators (OCF/PAT, ROE)
- Earnings beat magnitude vs. estimates and management commentary

**Technical Setup (3 bullets)**
- Post-earnings price action and volume behavior
- Key technical levels (support/resistance, moving averages)
- Relative strength vs. benchmark and delivery percentage trends

**Institutional & Thematic Catalysts (2 bullets)**
- FII/DII shareholding changes and any block/bulk deals
- Relevant sector tailwinds and thematic alignment

**Valuation & Risk Assessment (2 bullets)**
- Current PE, PEG, and comparison to sector/historical averages
- Key risks: debt levels, promoter pledging, valuation stretch, execution risks

**Trading Strategy Recommendation**
- Entry Zone: ₹{PRICE_RANGE}
- Stop Loss: ₹{SL_LEVEL} (below key support/20-DMA)
- Target 1: ₹{T1} (5-8% upside)
- Target 2: ₹{T2} (10-15% upside)
- Time Horizon: {DAYS} trading sessions
- Position Size: {%} of portfolio (based on tier and risk)

---

## Exclusion Criteria (Automatic Disqualification)

1. **Accounting Red Flags:** Auditor qualifications, restatements, related-party transaction concerns
2. **Regulatory Issues:** SEBI/exchange warnings, surveillance actions, GST/tax disputes >10% of market cap
3. **Corporate Governance:** Promoter pledging >50%, frequent management changes, related-party loans
4. **Liquidity Desert:** Avg daily turnover <₹50 lakh (mainboard) or <₹5 lakh (SME)
5. **Negative Surprises:** YoY revenue decline >5% OR PAT decline OR worse-than-expected guidance
6. **Technical Breakdown:** Price <200-DMA with death cross (50-DMA <200-DMA)

---

## Research Depth Requirements

- **Minimum Sources per Stock:** 15-25 sources (exchange filings, results PDFs, concalls, analyst notes, price data)
- **Mandatory Documents:** 
  - Quarterly results PDF (financial statements)
  - Earnings call transcript or press release
  - Shareholding pattern (latest quarter)
  - Corporate announcement on exchange (BSE/NSE)
- **Enrichment Data:**
  - Analyst consensus estimates (if available from Bloomberg/Reuters/MoneyControl)
  - Sector comparison data (peer PE, growth rates)
  - FII/DII daily activity data post-earnings

---

## Execution Notes

1. **Timing:** Run this scan daily during earnings season; focus on T+1 to T+3 window post-announcement (captures drift before broader market realizes)
2. **Portfolio Construction:** Max 3-5 positions from scan; diversify across market caps and sectors
3. **Risk Management:** 
   - Stop loss mandatory at 6-8% below entry or 20-DMA breach
   - Book 50% profits at Target 1; trail stop for remaining
   - Exit if fundamentals deteriorate or technical breakdown
4. **Review Cadence:** Re-evaluate on next earnings (quarterly); exit if growth decelerates significantly

---

## Sample Use Case

**Input:** "Run PEAD scanner for Q2 FY2026 results announced between Oct 25-29, 2025. Focus on mid-cap and small-cap stocks with YoY PAT growth >30% and post-earnings price momentum."

**Expected Output:** Ranked table + top 5 detailed stock reports with entry/exit levels, covering companies like EIEL (infrastructure), VOLTAMP (power equipment), or sector leaders that beat estimates with strong technical follow-through.