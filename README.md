# Football Poisson Model

**Premier League 2025/26 · Microsoft Excel · Probability modelling and sports trading**

I built a Poisson model in Excel to estimate football match probabilities and convert them into fair odds. I then tested it against Bet365’s favourites over 190 Premier League matches.

**My model predicted 85 results correctly. Bet365 got one more right.** The gap was clearer when I compared the probabilities behind those predictions. My model assigned an average probability of 54.44% to its chosen outcomes, but only 44.74% were correct.

[Download the Excel model](./Football_Poisson_Model.xlsx?raw=true) · [View the six-page project summary (PDF)](./Football_Poisson_Model_Man_City_Liverpool.pdf) · [Backtesting results](#backtesting-results) · [Calibration analysis](#calibration-analysis) · [Future improvements](#future-improvements)

## Dashboard

[![Excel dashboard comparing the Poisson model with Bet365 and two baselines across 190 matches](https://github.com/user-attachments/assets/5a30256a-3c5c-41d9-a9ff-d6a3c985bccf)](https://github.com/user-attachments/assets/5a30256a-3c5c-41d9-a9ff-d6a3c985bccf)

*Select any image to open it at full resolution.*

## Dataset

| Competition | English Premier League 2025/26 |
|---|---|
| Teams | 20 |
| Total matches | 380 |
| Initial sample | First 190 matches, 15 August 2025 – 1 January 2026 |
| Walk-forward test | Remaining 190 matches, 3 January – 24 May 2026 |
| Bookmaker benchmark | Bet365 full-time result odds (B365H, B365D, B365A) |
| Source | [Football-Data.co.uk](https://www.football-data.co.uk/englandm.php) |

## Methodology

### 1. Team strength ratings

I calculated separate home and away ratings using goals scored and conceded per match. Each rating compares a team with the corresponding league average.

| Rating | Team average | Divided by |
|---|---|---|
| Home attack | Goals scored at home | League average home goals |
| Home defence | Goals conceded at home | League average away goals |
| Away attack | Goals scored away | League average away goals |
| Away defence | Goals conceded away | League average home goals |

A rating of 1.00 represents the league average. A home attack rating of 1.20 means a team scores 20% more than the average home side. A home defence rating of 0.80 means it concedes 20% fewer goals than the average home side.

### 2. Expected goals

I combined each team’s attack rating with the opposing defence rating to estimate its mean goal count (λ).

- **Home λ** = Home attack × Away defence × League average home goals
- **Away λ** = Away attack × Home defence × League average away goals

These estimates use historical goals scored and conceded. The model does not use shot-based expected goals (xG) data.

### 3. Poisson distribution

The probability of scoring exactly *k* goals is

**P(X = k) = (e<sup>−λ</sup> × λ<sup>k</sup>) / k!**

Here, λ is the expected goal count, *k* is a non-negative integer, *e* is Euler’s number and *k!* is the factorial of *k*.

Assuming independent goal counts, I multiplied the home and away probabilities to obtain each scoreline probability. For example, the probability of 2–0 is the probability of the home side scoring twice multiplied by the probability of the away side scoring zero.

### 4. Markets and fair odds

I summed the probabilities of the scorelines that settle each outcome.

| Market | Calculation |
|---|---|
| Full-time result (1X2) | Group scorelines by home win, draw or away win |
| Over/under 0.5, 1.5, 2.5 and 3.5 goals | Compare total goals with each line |
| Both teams to score (BTTS) | Sum scorelines where both teams score at least once |

**Fair decimal odds = 1 / model probability.** For example, a 50% probability implies fair odds of 2.00.

The workbook can also simulate 1X2 prices by applying a target overround proportionally. At 5%, the implied probabilities sum to 105%. This setting affects the simulated prices only.

## Model preview

### Manchester City vs Liverpool

This example uses **full-season statistics** to illustrate the Excel calculator. It is separate from the walk-forward test. The model estimated 2.695 goals for Manchester City and 0.919 for Liverpool.

[![Manchester City vs Liverpool in Excel, including the score matrix, fair odds and simulated prices at a 5% overround](https://github.com/user-attachments/assets/5a12920b-758e-4cfa-9420-b0c18a5fe351)](https://github.com/user-attachments/assets/5a12920b-758e-4cfa-9420-b0c18a5fe351)

| Outcome | Model probability | Fair odds | Simulated odds at 5% overround |
|---|---:|---:|---:|
| Manchester City | 74.86% | 1.34 | 1.27 |
| Draw | 14.83% | 6.74 | 6.42 |
| Liverpool | 10.31% | 9.70 | 9.24 |

The estimated fair odds of 1.34 for Manchester City and 9.70 for Liverpool led me to question whether the model was overestimating the probability of a Manchester City win. A single example cannot settle that question. The backtest allowed me to examine a broader one: how often did the model’s most confident predictions prove correct?

## Backtesting methodology

I used an expanding window. The first 190 matches established the initial ratings. Before each subsequent match date, I recalculated team strengths and league averages using only results from earlier dates. Matches played on the same day could not influence one another’s predictions.

The backtest evaluates **full-time 1X2 predictions only**. I selected the outcome with the highest estimated probability for each match.

### Benchmarks

- **Home win:** Select the home team in every match.
- **Uniform:** Assign one-third probability to each outcome. The expected accuracy of a random selection is 33.33%.
- **Bet365:** Select the outcome with the shortest decimal odds. For probability scoring, divide each implied probability by the sum of all three implied probabilities to remove the margin proportionally.

In five matches, the home and away teams shared the shortest Bet365 odds. The workbook selected the home team in those cases.

## Backtesting results

| Forecast | Correct | Accuracy ↑ | Brier score ↓ | Log loss ↓ |
|---|---:|---:|---:|---:|
| **Poisson model** | **85/190** | **44.74%** | **0.681** | **1.121** |
| Bet365 | 86/190 | 45.26% | 0.636 | 1.053 |
| Home win | 75/190 | 39.47% | — | — |
| Uniform | — | 33.33% expected | 0.667 | 1.099 |

- **Accuracy** measures how often the selected outcome was correct.
- **Brier score** sums the squared errors across all three outcomes for each match, then averages those sums over the 190 matches.
- **Log loss** averages the negative natural logarithm of the probability assigned to the actual outcome. It penalises confident errors heavily.

The home-win rule is included only as an accuracy benchmark. Lower Brier scores and lower log loss indicate better probability estimates on this sample.

The model correctly predicted ten more results than the home-win rule, a gain of 5.26 percentage points. Despite its higher accuracy than the expected random baseline, it scored worse than both Bet365 and the uniform forecast on the two probability metrics.

## Calibration analysis

For each match, I took the highest of the three predicted probabilities as the model’s confidence. I grouped predictions into ten-percentage-point bands and compared average confidence with the share of correct predictions in each band.

### Calibration breakdown

[![Seven confidence bands with match counts, average confidence, observed accuracy and signed gaps](https://github.com/user-attachments/assets/97d1adf6-ae8e-4829-bcfd-0c7c81601b0d)](https://github.com/user-attachments/assets/97d1adf6-ae8e-4829-bcfd-0c7c81601b0d)

### Calibration plot

[![Calibration plot showing observed accuracy against mean confidence, with five of seven bands below the diagonal](https://github.com/user-attachments/assets/23c908df-356e-471d-8893-dd8ee91f5e05)](https://github.com/user-attachments/assets/23c908df-356e-471d-8893-dd8ee91f5e05)

The diagonal represents perfect calibration. Points below it indicate overconfidence, while points above it indicate underconfidence.

| Model confidence | Correct | Mean confidence | Accuracy | Signed gap |
|---|---:|---:|---:|---:|
| All predictions | 85/190 | 54.44% | 44.74% | +9.70 pp |
| At least 60% | 27/61 | 70.39% | 44.26% | +26.12 pp |
| 60% to below 70% | 12/32 | 64.56% | 37.50% | +27.06 pp |

The signed gap is mean confidence minus accuracy, in percentage points (pp), calculated before rounding. The last row is a subset of the second.

The clearest example for me was the 60–70% band. The model’s probabilities implied about 21 correct predictions across 32 matches. Only 12 were correct. The two highest bands contained just eight matches and one match respectively, so their observed rates are particularly uncertain.

## Key findings

Bet365 got one more result right. The more useful finding for me was that two forecasts can select the same winner while assigning very different probabilities to that outcome. That difference directly affects the fair odds.

The results suggest overconfidence in this sample. They do not establish which assumptions caused it or whether the same pattern would persist in another season. I did not test a staking strategy or measure betting profitability.

## Model limitations

- **Team ratings.** A goal against a strong defence carries the same weight as a goal against a weak one. A few high-scoring games can also distort ratings when home or away records are short.
- **Changes over time.** All prior matches receive equal weight. The model has no direct inputs for injuries, suspensions, line-ups or tactical changes.
- **Scoring assumptions.** The model uses a fixed scoring rate for each team and assumes independent goal counts. It cannot capture how one team scoring might change the other team’s approach.
- **Evaluation sample.** The test covers 190 matches from one league and one season. The results describe that sample.

## Future improvements

I would test each change separately against the original model before combining them.

1. **Account for opponent strength.** Adjust attack and defence ratings for the quality of the teams faced.
2. **Reduce the effect of small samples.** Blend each team’s scoring and conceding rates with the league averages, giving the team more weight as its sample grows.
3. **Give recent matches more weight.** Compare time-weighted ratings with the current equal-weight approach.
4. **Test across multiple seasons.** Repeat the walk-forward evaluation on fresh seasons. Compare calibration, Brier score and log loss with the original model and margin-adjusted Bet365 probabilities.

Further experiments could include shot-based xG, a Dixon–Coles adjustment for low-scoring results and probability recalibration. Any tuning would use earlier data, leaving a separate season for the final evaluation.

## Tools and skills

| Area | Tools and techniques |
|---|---|
| Data preparation | Microsoft Excel, data cleaning, PivotTables |
| Excel functions | XLOOKUP, AVERAGEIFS, SUMPRODUCT, SEQUENCE, POISSON.DIST |
| Probability modelling | Poisson distribution, expected goals, score matrices |
| Sports trading | Implied probability, fair odds, overround, margin removal |
| Evaluation | Walk-forward backtesting, Brier score, log loss, calibration |
| Visualisation | Dashboard, heatmaps, calibration plot |

## Data source and project files

I used historical match results and Bet365 odds from [Football-Data.co.uk](https://www.football-data.co.uk/englandm.php). The [Excel workbook](./Football_Poisson_Model.xlsx?raw=true) includes the 2025/26 Premier League match data in the **Raw Data** sheet. The model, calculations and dashboard are my own work. The six-page PDF and screenshots summarise the analysis.

For the original files and conditions of use, see [Football-Data’s English league archive](https://www.football-data.co.uk/englandm.php) and [fair data usage policy](https://www.football-data.co.uk/contact.php).

---

**Konstantinos Stergianos** · Sports trading, football analytics and probability modelling
