# Sports Betting Analytics

A reference library of quantitative models, probability frameworks, and decision-theory tools used in sports betting analysis. Covers odds conversion, Kelly Criterion, Expected Value calculation, market efficiency, Poisson prediction models, and portfolio management.

**Purpose:** This is an educational mathematics and statistics reference for analysts, researchers, and developers building betting analytics tools. It is not financial or gambling advice.

All formulas include variable definitions, assumptions, and primary source citations.

---

## Contents

1. [Odds Formats and Conversion](#odds-formats-and-conversion)
   - [Decimal, Fractional, and American Odds](#decimal-fractional-and-american-odds)
   - [Implied Probability](#implied-probability)
   - [Overround (Vig) Calculation](#overround-vig-calculation)
   - [No-Vig Fair Odds](#no-vig-fair-odds)
2. [Expected Value (EV)](#expected-value-ev)
   - [EV Formula](#ev-formula)
   - [Closing Line Value (CLV)](#closing-line-value-clv)
3. [Kelly Criterion](#kelly-criterion)
   - [Full Kelly Formula](#full-kelly-formula)
   - [Fractional Kelly](#fractional-kelly)
   - [Kelly with Correlated Bets](#kelly-with-correlated-bets)
   - [Kelly Limitations](#kelly-limitations)
4. [Bankroll Management Models](#bankroll-management-models)
   - [Flat Staking](#flat-staking)
   - [Proportional Staking](#proportional-staking)
   - [Ruin Probability Model](#ruin-probability-model)
5. [Probability Estimation Models](#probability-estimation-models)
   - [Poisson Match Prediction](#poisson-match-prediction)
   - [Elo-Based Win Probability](#elo-based-win-probability)
   - [Score Regression Frameworks](#score-regression-frameworks)
6. [Market Efficiency Metrics](#market-efficiency-metrics)
   - [Market Efficiency Tests](#market-efficiency-tests)
   - [Pinnacle as Closing Line Reference](#pinnacle-as-closing-line-reference)
7. [Regression to the Mean in Sports](#regression-to-the-mean-in-sports)
8. [Simulating Outcomes](#simulating-outcomes)
   - [Monte Carlo Match Simulation](#monte-carlo-match-simulation)
   - [Bootstrap Confidence Intervals](#bootstrap-confidence-intervals)
9. [Evaluating a Betting Record](#evaluating-a-betting-record)
   - [ROI and Yield](#roi-and-yield)
   - [Statistical Significance of Results](#statistical-significance-of-results)
10. [Tools and Calculators](#tools-and-calculators)
11. [Software and Libraries](#software-and-libraries)
12. [Key Literature](#key-literature)

---

## Odds Formats and Conversion

### Decimal, Fractional, and American Odds

Three dominant odds formats used in global sports betting:

#### Conversion Table

| Format | Example | Implied Probability | Profit on £1 stake |
|---|---|---|---|
| Decimal | 2.50 | 1 / 2.50 = 40% | £1.50 profit |
| Fractional | 3/2 | 2 / (3+2) = 40% | £1.50 profit |
| American (positive) | +150 | 100 / (150+100) = 40% | £1.50 profit |
| American (negative) | −167 | 167 / (167+100) = 62.5% | £0.60 profit |

#### Conversion Formulas

```
Decimal → Implied probability:
  P = 1 / decimal_odds

Fractional → Decimal:
  decimal = (numerator / denominator) + 1

American (positive) → Decimal:
  decimal = (american / 100) + 1

American (negative) → Decimal:
  decimal = (100 / abs(american)) + 1

Decimal → American (if decimal ≥ 2.0):
  american = (decimal − 1) × 100

Decimal → American (if decimal < 2.0):
  american = −100 / (decimal − 1)
```

---

### Implied Probability

```
Implied_probability = 1 / decimal_odds
```

Example: odds 1.80 → implied probability = 1/1.80 = 55.6%

---

### Overround (Vig) Calculation

The bookmaker's margin, also called the "juice," "vig," or "overround." It is the excess above 100% when summing implied probabilities across all outcomes.

```
Overround (%) = (Σ implied_probabilities − 1) × 100

For a 2-way market:
Overround = (1/odds_home + 1/odds_away − 1) × 100
```

**Example:** Home 1.90, Away 1.90
```
1/1.90 + 1/1.90 = 0.526 + 0.526 = 1.053
Overround = 5.3%
```

Typical overrounds:
| Market Type | Typical Overround |
|---|---|
| Pinnacle (sharp) match result | 2–3% |
| UK bookmaker match result | 5–8% |
| Accumulator / parlay | 10–25%+ |
| In-play market | 3–6% |

**Source:** Levitt SD (2004). *Why are gambling markets organised so differently from financial markets?* Economic Journal, 114(495), 223–246. [DOI](https://doi.org/10.1111/j.1468-0297.2004.00207.x)

---

### No-Vig Fair Odds

Removing the bookmaker's margin to estimate the true implied probability:

```
fair_probability_home = implied_probability_home / (implied_probability_home + implied_probability_away)
fair_probability_away = implied_probability_away / (implied_probability_home + implied_probability_away)

fair_decimal_home = 1 / fair_probability_home
```

For a 3-way market:

```
sum_implied = P_home + P_draw + P_away    (where P = 1/odds)

fair_P_home = P_home / sum_implied
fair_P_draw = P_draw / sum_implied
fair_P_away = P_away / sum_implied
```

---

## Expected Value (EV)

### EV Formula

Expected Value quantifies the expected return per unit staked, given an estimated probability:

```
EV = (p × (decimal_odds − 1)) − (1 − p)
   = p × decimal_odds − 1
```

**Variables:**
- `p` — your estimated true probability of the outcome
- `decimal_odds` — bookmaker's decimal odds

**EV interpretation:**
- `EV > 0` — positive expected value (+EV); the bet has theoretical long-run profit
- `EV = 0` — fair bet at true odds
- `EV < 0` — negative expected value; the house has the edge

**Example:** You estimate a team has a 50% win probability. Bookmaker offers 2.10 odds.
```
EV = 0.50 × 2.10 − 1 = 1.05 − 1 = +0.05 (+5%)
```

---

### Closing Line Value (CLV)

CLV measures the quality of a bet relative to where the market settles at kick-off. Markets are most efficient at closing time (post-sharp-money action). Consistently beating the closing line is the strongest evidence of genuine edge.

```
CLV = (1 / closing_odds) − (1 / opening_bet_odds)

CLV% = (closing_fair_prob − bet_fair_prob) / bet_fair_prob × 100
```

A CLV > 0 means you obtained better odds than where the market closed — a positive indicator of model accuracy.

**Source:** Pinnacle (2017). *Why Closing Line Value is the Most Significant Indicator of Long Term Profitability.* [Pinnacle betting resources]

**Source:** Kaunitz L, Zhong S & Kreiner J (2017). *Beating the bookies with their own numbers — and how the online sports betting market is rigged.* arXiv:1710.02824. [arXiv](https://arxiv.org/abs/1710.02824)

---

## Kelly Criterion

### Full Kelly Formula

The Kelly Criterion is the optimal fixed-fraction betting strategy that maximises the logarithm of bankroll growth (geometric mean) without risk of ruin. It was derived by J.L. Kelly Jr. in 1956.

```
f* = (b × p − q) / b
   = (p × b − (1 − p)) / b
   = p − (1 − p) / b
```

Where:

```
f* = fraction of bankroll to bet
p  = estimated probability of winning
q  = 1 − p (probability of losing)
b  = net odds received per unit staked (decimal_odds − 1)
```

**Alternatively**, using decimal odds directly:

```
f* = (p × decimal_odds − 1) / (decimal_odds − 1)
   = EV / (decimal_odds − 1)
```

**Example:** p = 0.55, decimal odds = 2.00 (b = 1.0):
```
f* = (0.55 × 1.0 − 0.45) / 1.0 = 0.10 → bet 10% of bankroll
```

**Source:** Kelly JL (1956). *A New Interpretation of Information Rate.* Bell System Technical Journal, 35(4), 917–926. [DOI](https://doi.org/10.1002/j.1538-7305.1956.tb03809.x)

---

### Fractional Kelly

Full Kelly maximises long-run growth but produces extreme variance and deep drawdowns. Most practitioners use fractional Kelly:

```
f_fractional = f* × fraction   (fraction typically 0.25–0.5)
```

Half-Kelly (0.5 × f*) reduces variance to 25% of full Kelly while retaining ~75% of the expected growth rate.

**Variance and growth tradeoff:**

| Kelly Fraction | Expected Growth | Variance |
|---|---|---|
| Full Kelly (1.0) | Maximum | Very high |
| Half Kelly (0.5) | ~75% of max | 25% of full Kelly |
| Quarter Kelly (0.25) | ~43% of max | 6.25% of full Kelly |

**Source:** Thorp EO (2006). *The Kelly Criterion in Blackjack, Sports Betting, and the Stock Market.* Handbook of Asset and Liability Management. [PDF available via SSRN]

---

### Kelly with Correlated Bets

When multiple simultaneous bets are correlated (e.g., same match, same tournament stage), the single-bet Kelly formula must be modified. The multivariate Kelly maximises:

```
E[log(W)] subject to Σ f_i = F_total

For two correlated bets:
F* ≈ f*_1 + f*_2 − covariance_correction
```

In practice: avoid simultaneous bets on correlated outcomes, or sum total exposure and treat as a single bet.

---

### Kelly Limitations

- **Probability estimation error:** Kelly assumes p is known. In practice, p is estimated, and overconfidence inflates f*. A 5% overestimate of p can turn a Kelly bet into a ruin-seeking strategy.
- **Model uncertainty:** Apply an additional shrinkage factor (0.5–0.75 of calculated f*) to account for model error.
- **Discrete bankroll:** Kelly is a continuous model; with a finite bankroll, rounding matters.
- **Bankroll definition:** Total liquid capital, not account balance — relevant for professionals managing multiple accounts.

---

## Bankroll Management Models

### Flat Staking

```
Stake = fixed_unit (e.g., 1–5% of total bankroll)
```

Simplest approach. Does not grow proportionally with bankroll. Suitable for small, recreational betters.

---

### Proportional Staking

```
Stake = f × current_bankroll
```

Where f is determined by Kelly or a fixed fraction. Bets grow and shrink with the bankroll. Optimal for maximising long-term growth.

---

### Ruin Probability Model

The probability of going broke before doubling the bankroll with a fixed edge and flat staking:

```
P(ruin) = ((1-p)/p)^N   [for even-money bets with p > 0.5]
```

For general odds, probability of ruin starting from bankroll B before reaching target T:

```
P(ruin | starting at B, target T) ≈ ((q/p)^B − (q/p)^T) / (1 − (q/p)^T)
   where q = 1 − p
```

**Critical insight:** Even with a genuine edge, ruin is possible with insufficient bankroll relative to unit size. Minimum recommended bankroll = 50–100 units for flat staking at 1% of bankroll.

**Source:** Feller W (1968). *An Introduction to Probability Theory and Its Applications.* Vol. 1, 3rd ed. Wiley. Chapter XIV (Gambler's Ruin).

---

## Probability Estimation Models

### Poisson Match Prediction

See full derivation in [xg-models-and-football-metrics](https://github.com/twjojo/xg-models-and-football-metrics). Summary for betting application:

```
λ_home = attack_home × defence_away × home_advantage
λ_away = attack_away × defence_home

P(home_goals = i) = (λ_home^i × e^(−λ_home)) / i!
P(away_goals = j) = (λ_away^j × e^(−λ_away)) / j!
P(scoreline i:j)  = P(home=i) × P(away=j)   [assuming independence]

P(home win) = Σ_{i>j} P(scoreline i:j)
P(draw)     = Σ_{i=j} P(scoreline i:j)
P(away win) = Σ_{i<j} P(scoreline i:j)
```

Compare model probabilities to bookmaker implied probabilities to identify EV opportunities.

**Source:** Maher MJ (1982). [DOI](https://doi.org/10.1111/j.1467-9574.1982.tb00782.x)

---

### Elo-Based Win Probability

```
P(A beats B) = 1 / (1 + 10^((R_B − R_A + home_advantage) / 400))
```

Elo-derived probabilities can be used to estimate market-fair odds and compare against bookmaker lines.

---

### Score Regression Frameworks

Using team-season statistics to predict expected goals:

```
λ = exp(β₀ + β₁ × team_attack + β₂ × opponent_defence + β₃ × home)
```

Or using xG historical data directly as λ estimates (more predictive than goals).

**Source:** Dixon MJ & Coles SG (1997). [DOI](https://doi.org/10.1111/1467-9876.00065)

---

## Market Efficiency Metrics

### Market Efficiency Tests

#### Weak-Form Efficiency Test

If the market is weakly efficient, historical odds should not predict future returns. Test:

```
H0: β = 0 in regression: return_i = α + β × odds_i + ε_i
```

Rejection of H0 implies exploitable inefficiency.

#### Favourite-Longshot Bias

Systematic empirical pattern: bettors overestimate the probability of longshots (high-odds outcomes) relative to favourites. Documented across horse racing, football, and other sports.

```
Expected overround_on_longshots > Expected overround_on_favourites
```

**Source:** Thaler RH & Ziemba WT (1988). *Parimutuel Betting Markets: Racetracks and Lotteries.* Journal of Economic Perspectives, 2(2), 161–174. [DOI](https://doi.org/10.1257/jep.2.2.161)

**Source:** Forrest D & Simmons R (2001). *Globalisation and efficiency in the fixed-odds soccer betting market.* Journal of Finance, 49(2), 649–674. [DOI](https://doi.org/10.1111/0022-1082.00122)

---

### Pinnacle as Closing Line Reference

Pinnacle Sports is the most widely cited reference for closing-line efficiency. As the highest-volume sharp book, its closing prices reflect the most information-efficient market available:

```
True_probability ≈ 1 / (Pinnacle_closing_odds × (1 + half_vig))
```

Where half_vig accounts for Pinnacle's ~2% margin split symmetrically.

**Source:** Kaunitz L et al. (2017). arXiv:1710.02824.

---

## Regression to the Mean in Sports

Sports records include both skill and luck components. Extreme performances regress toward the mean in subsequent periods.

```
Expected_next_performance = mean + r × (observed − mean)
```

**Variables:**
- `r` — reliability coefficient = true_variance / total_variance = (total_variance − error_variance) / total_variance

For betting application, regression implies that teams/players with extreme recent xG differentials will converge toward their true ability:

```
Adjusted_goal_expectation = w × recent_xG + (1 − w) × league_average_xG
```

Where w is proportional to sample size reliability.

**Source:** James B (1982–1988). *Baseball Abstract.* Ballantine Books. (Original formulation of regression to mean in sports context.)

**Source (formal):** Kahneman D (2011). *Thinking, Fast and Slow.* Farrar, Straus and Giroux. Chapter 17 (Regression to Mean).

---

## Simulating Outcomes

### Monte Carlo Match Simulation

When analytical solutions are complex (e.g., exact tournament outcomes, points accumulation), Monte Carlo simulation provides numerical probability estimates:

```python
def simulate_match(lambda_home, lambda_away, n_simulations=100000):
    home_goals = np.random.poisson(lambda_home, n_simulations)
    away_goals = np.random.poisson(lambda_away, n_simulations)
    home_wins = np.mean(home_goals > away_goals)
    draws = np.mean(home_goals == away_goals)
    away_wins = np.mean(away_goals > home_goals)
    return home_wins, draws, away_wins
```

**Convergence:** Standard error of proportion ≈ `sqrt(p(1-p)/N)`. For p=0.45, N=100,000: SE ≈ 0.0016 (±0.16%).

---

### Bootstrap Confidence Intervals

For estimating uncertainty around empirical win rates or ROI from a finite betting record:

```
CI_95 = [mean_ROI − 1.96 × SE, mean_ROI + 1.96 × SE]
SE = std(returns) / sqrt(N)
```

Bootstrap method (non-parametric):

```
1. Resample N returns with replacement, 10,000 times
2. Compute mean ROI for each resample
3. 95% CI = [2.5th percentile, 97.5th percentile] of bootstrap distribution
```

---

## Evaluating a Betting Record

### ROI and Yield

```
ROI  = (total_profit / total_staked) × 100%
Yield = (total_profit / Σ stakes) × 100%   [equivalent to ROI for flat stakes]
```

Benchmark: Pinnacle's top 2% of customers achieve sustained yields above 5–8%. Yields above 10% are extremely rare over 1,000+ bets.

---

### Statistical Significance of Results

Null hypothesis: the bettor has no edge (EV = 0).

For flat-stakes records:

```
z = (observed_wins − expected_wins) / sqrt(N × p × (1−p))

Where expected_wins = N × (1 / decimal_odds)  [at no-vig market probability]
```

**Required sample sizes for significance:**

| Edge (yield) | N bets for 95% confidence | N bets for 99% confidence |
|---|---|---|
| 5% yield | ~1,500 | ~2,600 |
| 3% yield | ~4,200 | ~7,400 |
| 1% yield | ~38,000 | ~66,000 |

**Practical implication:** A 100-bet record, even at 20% ROI, is statistically noise — the sample is too small to distinguish edge from variance.

**Source:** Direr A (2013). *Are Betting Markets Efficient? Testing for Arbitrage Opportunities in Soccer Bet Exchange Markets.* Applied Economics, 45(9), 1177–1186. [DOI](https://doi.org/10.1080/00036846.2011.627003)

---

## Tools and Calculators

- [Kelly Criterion Calculator](https://winsport.uk/tools/kelly-criterion-calculator) — winsport.uk
- [Odds Converter](https://winsport.uk/tools/odds-converter) — winsport.uk
- [Expected Value Calculator](https://winsport.uk/tools/expected-value-calculator) — winsport.uk
- [Overround Calculator](https://winsport.uk/tools/overround-calculator) — winsport.uk
- [Pinnacle Betting Resources](https://www.pinnacle.com/en/betting-articles/educational) — Odds, EV, and market efficiency articles
- [Value Betting Guide (Joseph Buchdahl)](https://www.football-data.co.uk/blog/) — Independent betting analytics blog
- [Smarkets](https://smarkets.com/) — Betting exchange; lower margins than traditional bookmakers
- [Betfair Exchange](https://www.betfair.com/) — Largest global betting exchange; liquid markets

---

## Software and Libraries

### Python

- [scipy.stats.poisson](https://docs.scipy.org/doc/scipy/reference/generated/scipy.stats.poisson.html) — Poisson probability functions
- [pymc](https://github.com/pymc-devs/pymc) — Probabilistic programming for Bayesian team strength models
- [scikit-learn](https://scikit-learn.org/) — Logistic regression, gradient boosting for prediction models
- [pandas-ta](https://github.com/twopirllc/pandas-ta) — Technical analysis (applicable to odds time-series)
- [football-data-api](https://github.com/jokecamp/FootballData) — Open-source football data API clients

### R

- [TeamRankings/rugbyExplorer](https://cran.r-project.org/) — Sports rating model frameworks
- [pROC](https://cran.r-project.org/package=pROC) — ROC/AUC analysis for model calibration
- [betfaiR](https://github.com/phillc73/abettor) — Betfair API client for R

---

## Key Literature

### Quantitative Foundations

- Kelly JL (1956). Information rate and optimal betting. [DOI](https://doi.org/10.1002/j.1538-7305.1956.tb03809.x)
- Thorp EO (2006). Kelly Criterion applications. SSRN.
- Maher MJ (1982). Poisson football model. [DOI](https://doi.org/10.1111/j.1467-9574.1982.tb00782.x)
- Dixon MJ & Coles SG (1997). Score correction model. [DOI](https://doi.org/10.1111/1467-9876.00065)

### Market Efficiency Research

- Levitt SD (2004). Betting market organisation. [DOI](https://doi.org/10.1111/j.1468-0297.2004.00207.x)
- Thaler RH & Ziemba WT (1988). Parimutuel markets. [DOI](https://doi.org/10.1257/jep.2.2.161)
- Hvattum LM & Arntzen H (2010). Elo forecasting accuracy. [DOI](https://doi.org/10.1016/j.ijforecast.2009.10.002)
- Kaunitz L et al. (2017). Closing line value study. [arXiv](https://arxiv.org/abs/1710.02824)

### Books

- Buchdahl J (2003). *Fixed Odds Sports Betting.* High Stakes Publishing. — Foundational UK reference on mathematical betting analysis.
- Clarke SR & Dyte D (2000). *Using official ratings to simulate major tennis tournaments.* IMA Journal of Management Mathematics. — Tournament simulation methodology.
- Mlodinow L (2008). *The Drunkard's Walk: How Randomness Rules Our Lives.* Pantheon. — Accessible treatment of luck vs. skill in sports and life.

### Sport Science Underpinning Prediction Models (PubMed-Indexed)

Accurate match prediction requires understanding of physical performance, fatigue, and workload — the following PubMed-indexed literature provides the scientific basis for quantifying these variables in prediction models.

- [Gabbett TJ (2016). *The training—injury prevention paradox: should athletes be training smarter and harder?* British Journal of Sports Medicine, 50(5), 273–280.](https://pubmed.ncbi.nlm.nih.gov/26758927/) — ACWR framework for injury risk quantification; informs player availability forecasting models.
- [Foster C et al. (2001). *A new approach to monitoring exercise training.* Journal of Strength and Conditioning Research, 15(1), 109–115.](https://pubmed.ncbi.nlm.nih.gov/11581543/) — Session RPE × duration load metric; basis for fatigue-adjusted team performance ratings.
- [Meeusen R et al. (2013). *Prevention, diagnosis and treatment of the overtraining syndrome: joint consensus statement.* European Journal of Sport Science, 13(1), 1–24.](https://pubmed.ncbi.nlm.nih.gov/23247672/) — Overtraining taxonomy (FOR/NFOR/OTS) and recovery timelines; relevant to mid-season slump prediction.
- [Mujika I & Padilla S (2003). *Scientific bases for precompetition tapering strategies.* Medicine & Science in Sports & Exercise, 35(7), 1182–1187.](https://pubmed.ncbi.nlm.nih.gov/12627482/) — Taper effects on peak performance timing; useful for tournament bracket and playoff modelling.
- [Bosquet L et al. (2007). *Effects of tapering on performance: a meta-analysis.* Medicine & Science in Sports & Exercise, 39(8), 1358–1365.](https://pubmed.ncbi.nlm.nih.gov/17213947/) — Quantitative performance gains from tapering (1.7–3.0%); relevant to form rating adjustments.

---

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md) for submission guidelines.

---

*Last updated: 2026-03-31*
