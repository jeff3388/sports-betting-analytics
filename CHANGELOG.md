# Changelog

## [1.0.0] — 2026-04-01

### Added
- Odds formats and conversion: decimal, fractional, and American odds interconversion formulas with worked examples
- Implied probability: raw conversion formula and overround-adjusted (no-vig) fair probability
- Overround (vig) calculation: two-outcome and multi-outcome markets; typical vig by market type table
- Expected Value (EV): EV formula, positive EV identification, closing line value (CLV) as primary edge metric
- Kelly Criterion: full Kelly formula derivation, fractional Kelly (0.25× / 0.5× Kelly), correlated bet adjustment
- Kelly limitations: variance amplification, parameter sensitivity, practical bankroll minimums
- Bankroll management models: flat staking, proportional staking, ruin probability formula (Gambler's Ruin)
- Probability estimation: Poisson match prediction (home/away goals as independent distributions), Dixon-Coles low-score correction
- Elo-based win probability: K-factor selection by sport, home advantage adjustment, expected score formula
- Score regression frameworks: weighted average of form, Elo, and market-implied probabilities
- Market efficiency metrics: closing line value tracking, Pinnacle as sharp-book reference, efficiency test methodology
- Regression to the mean: sport-specific regression rates, sample size requirements for stable estimates
- Monte Carlo match simulation: 10,000-run simulation framework, confidence intervals for outcome probabilities
- Bootstrap confidence intervals: percentile method for betting record evaluation
- Evaluating a betting record: ROI vs. yield distinction, minimum sample size for significance (n ≥ 500 bets)
- Python implementations: implied_probability(), kelly_stake(), poisson_match(), monte_carlo_sim() functions
