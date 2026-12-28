Estimate 3 to 5 year expected annualized returns for US and China A-share equity indices using John Bogle's total return formula (initial dividend yield + EPS growth + PE mean reversion). Use when the user asks to evaluate index valuations, forecast 3 to 5 year stock market or ETF returns, compare US and A-share index attractiveness, run a Bogle or Changying (长赢投资) return breakdown, check 10-year PE percentiles and median reversion impacts, or generate an interactive HTML valuation dashboard.

Instructions

Bogle Return Forecast

Estimate medium-term (3 to 5 year) expected annualized total returns for major US and China A-share indices using John Bogle's return decomposition framework, combining live authoritative valuation data, multi-scenario earnings assumptions, structural reality checks, and an optional interactive HTML dashboard.

When to Use

The user wants to forecast 3 to 5 year expected returns for equity indices or broad ETFs using the Bogle / Changying (长赢投资) formula.
The user asks to compare valuation percentiles, dividend yields, EPS growth, and PE mean reversion across US and China A-share indices.
The user requests a periodic refresh of their index valuation scorecard or an interactive HTML dashboard to inspect index attractiveness.

Default Scope and Methodology

Use these defaults unless the user specifies different indices, horizons, or markets:

Default US basket (4): S&P 500, Nasdaq 100, Dow Jones Industrial Average, and SCHD (Dow Jones U.S. Dividend 100).
Default China A-share basket (4): CSI 300 (沪深300), CSI 500 (中证500), ChiNext (创业板指), and CSI Dividend (中证红利).
Forecast horizon: 3 to 5 years. Avoid 1-year forecasts because short-term sentiment dominates fundamentals over 12 months.
PE benchmark window: Trailing 10-year PE-TTM percentile and 10-year median (50th percentile). Ten years typically spans a full macro, interest-rate, and bull-bear cycle without distorting the anchor with distant market eras; a 5-year window is too short and often mistakes a single-regime trend for normal valuation.

Steps

1. Confirm or Adapt the Scope

If the user specifies a custom list of indices, markets, or parameters, adopt them immediately. Otherwise, proceed directly with the default 8-index basket and 10-year PE window rather than stalling with redundant questions.

1. Gather Fresh Data from Authoritative Sources

Search for the latest available data for every index in scope and record the exact as-of date for each metric. Keep valuation methodology consistent across peers within the same market (do not mix GAAP PE for one index with forward operating PE for another without flagging it).

Preferred authoritative sources:

US indices and ETFs: GuruFocus (Market Valuation Ratios for PE-TTM and 10-year median), FactSet Earnings Insight (operating EPS consensus, forward PE, sector net margins), Siblis Research (historical PE and CAPE series), Slickcharts or Macrotrends (trailing dividend yield), Robert Shiller Data (CAPE), ETF issuer fact sheets (such as Schwab Asset Management for SCHD), and Morningstar (long-term earnings growth consensus).
China A-share indices: Lixinger (理杏仁) for market-cap weighted PE-TTM and 10-year percentiles, Xueqiu Fund Valuation Center (雪球基金估值中心) for PE, percentile, ROE, and dividend yield, and major Chinese brokerage quant reports or Eastmoney for cross-checks.

Collect for each index:

Current PE-TTM, 10-year PE percentile, and 10-year median PE (50% percentile)
Current trailing dividend yield (and 30-day SEC yield for ETFs where helpful)
Historical 5 to 10 year EPS or dividend growth plus institutional forward EPS growth consensus
Cross-check metrics where relevant (such as Shiller CAPE, ROE, payout ratio, or index turnover)

1. Compute the Bogle Return Decomposition

Apply the formula for each index across three EPS growth scenarios (Conservative, Neutral, and Optimistic):

Expected Annualized Return = Initial Dividend Yield + Expected Annualized EPS Growth + Annualized PE Reversion

Calculate the annualized PE mean reversion term for both a 3-year and 5-year convergence back to the 10-year median PE:

3-year PE reversion: (Median_PE / Current_PE)^(1/3) - 1
5-year PE reversion: (Median_PE / Current_PE)^(1/5) - 1

Combine the 3-year and 5-year reversion rates with the dividend yield and each EPS scenario to form a 3 to 5 year expected annualized return range for Conservative, Neutral, and Optimistic cases. Note that when an index is overvalued, 3-year reversion creates a steeper annual drag than 5-year reversion; when undervalued, 3-year reversion creates higher annual upside.

1. Apply Structural Reality Checks

Never present mechanical mean-reversion outputs without checking whether structural shifts break the naive 10-year median assumption. Explicitly inspect and call out these four patterns when relevant:

Peak profit margin / CAPE distortion: A seemingly moderate trailing PE can mask record-high corporate profit margins. Cross-check against Shiller CAPE; if CAPE is near historical extremes, warn that future EPS growth may skew toward the Conservative range.
Valuation regime step-down in maturing growth indices: Growth indices whose constituent weight has shifted from small high-growth firms to mature large-cap leaders (such as ChiNext) may no longer revert to their old 10-year median PE. Provide a sanity-checked adjusted median alongside the raw figure.
Interest-rate repricing in high-dividend indices: Dividend indices (such as CSI Dividend) trade primarily on spread over local 10-year government bond yields. In a persistently low-rate environment, show a flat-valuation scenario (dividend yield + EPS growth) alongside strict mean reversion.
Index mechanics and investor friction: Flag methodology effects such as annual reconstitution resetting PE and yield (for example, SCHD each March), loss-making constituents skewing raw PE (such as small-cap indices), and cross-border dividend withholding tax (10% or 30% on US dividends).

1. Present the Structured Analysis

Deliver the analysis in the user's language with three clear sections:

Summary tables by market: Columns for Index Name, Current PE-TTM, 10Y PE Percentile, 10Y Median PE, Initial Dividend Yield, Expected EPS Growth (Conservative / Neutral / Optimistic), PE Reversion Contribution (3Y / 5Y), and 3 to 5 Year Expected Annualized Return (Conservative / Neutral / Optimistic).
Structural adjustments and key takeaways: Concise bullet points highlighting the reality checks from Step 4 and each index's portfolio role.
Authoritative data source table: List every source used, exact metrics covered, as-of dates, and methodology notes.

1. Build the Interactive HTML Dashboard (When Requested)

When the user asks for an HTML output, visual report, or interactive dashboard, generate a self-contained single-file HTML dashboard using the web canvas tool with these components:

Sticky control bar: EPS scenario toggle (Conservative / Neutral / Optimistic), PE reversion horizon (3Y / 5Y / 3-5Y average), market filter (All / US / A-share), structural adjustment toggle (raw 10-year median vs. adjusted valuation anchors), and US dividend withholding tax toggle (0% / 10% / 30%).
Linked charts: A horizontal stacked return-attribution bar chart sorted by expected return (distinguishing positive drivers from negative PE drag) and a valuation-percentile vs. expected-return quadrant scatter plot highlighting the low-valuation, high-return sweet spot.
Interactive breakdown table: Sortable columns and expandable rows showing cross-check indicators (CAPE, ROE), structural commentary, and source attribution.

Gotchas

Mixing valuation bases breaks comparisons: Comparing operating forward PE for one index against GAAP trailing PE for another creates false valuation gaps. Always match the current PE methodology with the exact same methodology for its 10-year median.
Blindly trusting raw medians on outlier indices: Indices with heavy loss-making components (such as small caps) can have extreme or negative historical PE readings. Normalize or exclude distressed outlier years and document the adjustment clearly.
Treating 5-year medians as permanent anchors: Do not replace the 10-year anchor with a 5-year median during prolonged bull or bear runs; use 5-year data only as supplementary context.
Forgetting live data freshness: Never reuse stale valuation figures from memory or previous conversations. Always pull current figures and state the exact data cutoff date.
