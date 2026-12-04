# How I Analyze Stocks with Claude

3 prompts. Run them in order in the same chat. About 10 minutes for a full analysis of any market theme.

## You need

- A free account at [claude.ai](https://claude.ai/)
- A market theme you want to research

---

## Prompt 1: The Stock Scanner

Builds a watchlist of 25 large-cap stocks tied to your theme, each with one line on its exposure.

**Copy this into Claude:**
```
Build me a watchlist of 25 large-cap stocks based on a theme.

THEME: [Pick a number, or write your own]

1. AI infrastructure
2. Semiconductors
3. Cybersecurity
4. GLP-1 / obesity
5. Defense primes
6. Credit-card networks
7. Software at a discount
8. Re-shoring industrials

For each stock include the ticker, full company name, and one-line description of their specific exposure to this theme.

Output: clean numbered list of 25 tickers, sorted by relevance to theme.
```

**Example output (AI infrastructure, first 10 of 25):**

| # | Ticker | Exposure |
|---|---|---|
| 1 | NVDA | Dominant GPU + CUDA software ecosystem |
| 2 | AVGO | Custom AI ASICs + networking silicon |
| 3 | TSM | Foundry for every leading-edge AI chip |
| 4 | AMD | MI300X / MI350 GPU + EPYC server CPU |
| 5 | ASML | EUV lithography monopoly, 5nm and below |
| 6 | MU | HBM3E memory, AI training bottleneck |
| 7 | ANET | 800G ethernet for AI clusters |
| 8 | MRVL | Custom silicon + optical interconnects |
| 9 | AMAT | Front-end deposition equipment, advanced nodes |
| 10 | LRCX | Etch + deposition for HBM and advanced logic |

---

## Prompt 2: The Quality Filter

Scores every stock out of 100: 80 points for business quality, 20 for valuation discount. Cuts the list down to names worth owning.

**Copy this into Claude (after Prompt 1):**
```
Score every name on a 100-point Conviction Score.

QUALITY GATE — +20 each (80 pts max):
- ROIC ≥ 15%
- Positive Free Cash Flow
- Net debt / EBITDA < 2x
- Revenue growing year over year

DISCOUNT GATE — +10 each (20 pts max):
- 15%+ below 52-week high
- Forward P/E below trailing P/E

Tier system:
- BEST: 80+
- STRONG: 65–79
- WATCH: 50–64
- AVOID: <50

Output: one ranked table.
Columns: Rank | Ticker | ROIC | FCF Mgn | Debt/EBITDA | Growth | Off High | Score | Tier | Thesis
```

**Example output (top 5, from when I ran it):**

| Rank | Ticker | ROIC | FCF Mgn | Debt/EBITDA | Growth | Off High | Score | Tier | Thesis |
|---|---|---|---|---|---|---|---|---|---|
| 1 | ASML | 31% | 28% | −0.4x | +12% | −22% | 100 | BEST | EUV monopoly, orders re-accelerating |
| 2 | AMAT | 38% | 26% | −0.6x | +9% | −18% | 100 | BEST | Front-end leverage to AI capex |
| 3 | LRCX | 41% | 29% | −1.1x | +14% | −16% | 100 | BEST | HBM etch + advanced node ramp |
| 4 | AMD | 17% | 15% | −0.3x | +24% | −28% | 90 | BEST | MI350 ramp + data center reaccelerating |
| 5 | TSM | 28% | 38% | −1.4x | +18% | −19% | 90 | BEST | Foundry monopoly, China overhang = entry |

---

## Prompt 3: The Deep Thesis

A deep dive on the top 3: the moat, why it's on sale, what unlocks upside, and the exact trigger to exit.

**Copy this into Claude (after Prompt 2):**
```
For the top 3 names from the ranked table, give me a deep thesis on each.

For each ticker:

1. THE MOAT — what makes this business durably dominant?
2. THE DRAWDOWN — why is the stock on sale right now?
3. THE CATALYST — what unlocks the upside in the next 12 months?
4. THE EXIT — specific price level or fundamental trigger that kills the thesis.

Cite the source for each claim.
Format: three short cards, one per ticker.
```

You get one card per ticker covering moat, drawdown, catalyst and exit, each with sources you can check.

---

## The one thing Claude can't do

Claude handles fundamentals and valuation well. **Knowing when to get in** still takes chart reading and your own judgment. Use these prompts to find the right names, then do your own entry work. Always check the numbers against the filings before acting on them.

---

**Disclaimer:** Educational purposes only. Not financial advice. Example outputs are illustrative and go stale fast. Do your own research before investing.

Made by [@et_jimenez](https://instagram.com/et_jimenez). More guides: [back to the full list](../README.md).
