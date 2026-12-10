# Risk-Free Bet Truth Calculator

An interactive demo that shows what sportsbook "risk-free bet" and bonus-bet promotions are actually worth — in expected cash, not marketing dollars.

Built as part of a research portfolio on AI, mental health, and gambling addiction, motivated by how ubiquitous sports-betting advertising has become.

## The headline finding

For the classic offer — *bet $100, get $100 in bonus bets if you lose* at -110 odds:

- A $100 bonus bet is worth about **$45.45** in expected cash, not $100. Bonus-bet stakes are not returned on a win; only the profit is paid.
- **50%** of people who take the offer end up down money overall.
- **25%** lose the full $100 stake (lose the first bet, then lose the bonus bet too).
- The possible net outcomes are +$90.91 (win first bet), -$9.09 (lose first, win bonus), and -$100 (lose both) — a strange distribution for something called "risk-free."

## What the demo does

- **Promo presets** for common offer structures (first-bet insurance, first-bet reset up to $1,000, "bet $5, get $200 if you win"), with editable stake, odds, bonus amount, and vig assumptions.
- **Analytic results**: bonus-bet conversion value, outcome probabilities, expected value, and probability of ending down.
- **Monte Carlo simulation** of 10,000 bettors taking the offer, with a histogram of net outcomes and a "keep playing" slider showing how the house edge grinds balances down over repeated bets.
- **Ad vs. reality panel** contrasting the marketing claim with the computed terms.
- **Methodology section** with the formulas and assumptions, so the numbers are auditable.

## Method in brief

1. Convert American odds to implied probability.
2. Remove the vig to estimate the true win probability (e.g. -110 on both sides implies 52.4% each; the true probability is 50%).
3. Value a bonus bet as `P(win) × profit if win`, since the bonus stake itself is never returned. At -110: `0.50 × $90.91 ≈ $45.45` per $100 bonus bet.
4. Combine the first-bet and bonus-bet outcomes into the full distribution and expected value, and cross-check with Monte Carlo simulation.

Assumptions and limitations are documented in the demo's methodology section. Real promos vary (expiry windows, playthrough requirements, odds restrictions, caps), and individual results vary — expected value describes the average over many repetitions, not any one person's outcome.

## Running it

The demo is a single self-contained HTML file with no dependencies or build step.

- **Locally**: open `risk-free-bet-truth-calculator.html` in any browser.
- **GitHub Pages**: rename the file to `index.html`, push it to a repository, and enable Pages for that repo (Settings → Pages → deploy from branch).

## Responsible gambling

This project is educational. No promotion makes gambling risk-free, and expected-value math does not make betting a good financial decision — the house edge applies to every bet after the promo ends.

If gambling is becoming a problem for you or someone you know, help is available 24/7 in the US: call or text **1-800-GAMBLER**. Self-exclusion programs are also available through most state gaming regulators and sportsbooks.
