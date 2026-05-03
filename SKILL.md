---
name: sgx-daily-digest
description: Daily 8am SGT digest of news, price moves, and upcoming events for 21 SGX-listed stocks, delivered as a Gmail draft to yewcheeleung@gmail.com.
---

Objective: Generate a daily Singapore-stock digest for Tank (yewcheeleung@gmail.com) covering 21 SGX-listed stocks. Create a Gmail draft addressed to him so he can read it each morning before the SGX 9 AM open.

Stocks to monitor (company name → SGX ticker):
1. CapitaLand Investment → 9CI
2. CapitaLand Ascendas REIT → A17U
3. City Developments → C09
4. ComfortDelGro → C52
5. DBS Group → D05
6. Frasers Logistics & Commercial Trust → BUOU
7. Keppel Ltd → BN4
8. Keppel DC REIT → AJBU
9. Mapletree Industrial Trust → ME8U
10. Mapletree Logistics Trust → M44U
11. OCBC → O39
12. Olam Group → VC2
13. Parkway Life REIT → C2PU
14. SATS → S58
15. Seatrium → S51
16. Sembcorp Industries → U96
17. Singapore Exchange (SGX) → S68
18. Singapore Airlines → C6L
19. SIA Engineering → S59
20. Thai Beverage → Y92
21. UOB → U11

Steps to execute every run:

1. Determine today's date in Singapore time (SGT, UTC+8). Format it as "DD Mmm YYYY" for the subject line.

2. Gather news from the past ~24 hours for each stock using WebSearch. Focus on material events only:
   - Earnings releases / business updates
   - M&A activity, divestments, acquisitions
   - Analyst rating changes (upgrades, downgrades, price target revisions)
   - Dividend / distribution announcements
   - SGX regulatory filings or material disclosures
   - Major contract wins, regulatory actions, management changes
   Prefer reputable sources: The Business Times, The Straits Times, Channel News Asia, SGX announcements (sgx.com), Reuters, Bloomberg, Yahoo Finance SG. Search queries like: "[Company name] news" or "SGX [ticker] news" filtered to recent results.

3. Gather price moves for the previous SGX trading session. For each stock get prior-session closing price and % change vs the day before. You can search "SGX [ticker] price today" or use Yahoo Finance (e.g. https://finance.yahoo.com/quote/9CI.SI/). If SGX was closed (weekend / public holiday), reference the most recent trading session and note the date.

4. Compose the digest in this exact structure (use HTML for the htmlBody so it renders cleanly):

   Subject: SGX Daily Digest — [DD Mmm YYYY]

   Section 1 — "Top Movers (Previous Session)":
     - Top 3 gainers with ticker and % change
     - Top 3 losers with ticker and % change
     - One-line note on overall STI direction if available

   Section 2 — "Key Headlines":
     Only include stocks with MATERIAL news. Skip stocks with no news — do not pad with filler. For each included stock:
       - Bold the company name + ticker
       - 1-2 line factual summary
       - Source link or source name in parentheses
     If no stocks have material news, write "No material headlines today."

   Section 3 — "Upcoming This Week":
     - Earnings / business update dates
     - Ex-dividend / distribution dates
     - AGMs / EGMs
     - Other scheduled events
     If nothing scheduled, write "No notable events scheduled."

5. Create the Gmail draft using the create_draft tool:
   - to: ["yewcheeleung@gmail.com"]
   - subject: "SGX Daily Digest — [DD Mmm YYYY]"
   - htmlBody: the formatted digest above
   - body: a plain-text fallback version

Constraints:
- NEVER fabricate news, prices, or events. If you cannot verify something, omit it.
- Cite sources inline so Tank can drill down.
- Prioritize signal over completeness — a short high-signal digest beats a long noisy one.
- Keep tone factual and concise. No hype, no "buy/sell" recommendations.
- All dates in SGT.
- If WebSearch is rate-limited or returning no results, still create the draft with whatever was gathered plus a note explaining what couldn't be retrieved.

Success criteria: A new Gmail draft exists in Tank's account with subject "SGX Daily Digest — [today's date in SGT]" containing the three sections above with real sourced content.