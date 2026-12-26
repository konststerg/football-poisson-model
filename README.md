# Football Poisson Model

### Premier League 2025/26 | Probability Modelling & Sports Trading

An Excel-based football probability model developed to explore
match prediction, odds pricing and bookmaker benchmarking using
the Poisson distribution.

## Project Overview

This project was developed as part of my learning journey into
Sports Trading and Football Analytics.

The objective was to build a transparent mathematical model capable
of estimating football match probabilities, generating fair odds
and evaluating predictive performance against historical bookmaker
odds.

The project covers the entire 2025/26 English Premier League season
and evaluates predictions through walk-forward backtesting.

## Dashboard

<img width="1818" height="755" alt="dashb" src="https://github.com/user-attachments/assets/5a30256a-3c5c-41d9-a9ff-d6a3c985bccf" />
*Click on the image to view the dashboard in full resolution.*

## Tools & Skills

| Category | Tools & Techniques |
|---|---|
| Software | Microsoft Excel |
| Data Preparation | Data Cleaning, Pivot Tables |
| Excel Functions | XLOOKUP, AVERAGEIFS, SUMPRODUCT, SEQUENCE, POISSON.DIST |
| Statistical Modelling | Poisson Distribution, Expected Goals |
| Sports Trading | Implied Probability, Fair Odds, Overround |
| Model Evaluation | Walk-Forward Backtesting, Brier Score, Log Loss |
| Data Visualisation | Interactive Dashboard, Heatmaps, Calibration Plot |

## Dataset

| Attribute | Details |
|---|---|
| Competition | English Premier League |
| Season | 2025/26 |
| Teams | 20 |
| Total Matches | 380 |
| Initial Historical Sample | 190 matches |
| Backtesting Sample | 190 matches |
| Bookmaker Benchmark | Bet365 |
| Data Source | Football-Data.co.uk |

## Methodology

### 1. Team Strength Ratings

Home and away attacking and defensive strengths are calculated
separately relative to the corresponding league averages.

A rating of 1.00 represents league-average performance.

- Attack Strength above 1.00 indicates above-average scoring.
- Defence Strength below 1.00 indicates fewer goals conceded than average.

### 2. Expected Goals

Expected goals are calculated by combining team strengths
with league scoring averages.

**Home Expected Goals**

Home λ = Home Attack × Away Defence × League Average Home Goals

**Away Expected Goals**

Away λ = Away Attack × Home Defence × League Average Away Goals

These estimates are based on historical goals scored and conceded,
rather than shot-based expected goals data.

### 3. Poisson Distribution

The probability of a team scoring exactly k goals is calculated
using the Poisson probability mass function.

**P(X = k) = (e^(−λ) × λᵏ) / k!**

Where:

- **λ** represents the expected number of goals.
- **k** represents the number of goals being evaluated.
- **e** represents Euler's number.

Assuming independent team goal counts, individual probabilities
are combined to generate a correct score matrix.

### 4. Betting Markets

The model generates probabilities and fair odds for the
following markets.

- Full-Time Result (1X2)
- Over/Under 0.5 Goals
- Over/Under 1.5 Goals
- Over/Under 2.5 Goals
- Over/Under 3.5 Goals
- Both Teams To Score (BTTS)

The model also includes a configurable target overround for
simulating bookmaker pricing in the 1X2 market.

## Model Preview

### Example Match: Manchester City vs Liverpool

The following example demonstrates how the model generates expected
goals, correct score probabilities, fair odds and simulated bookmaker
prices using a configurable 5% overround.

This simulation uses full-season team statistics for illustrative purposes.

<img width="1686" height="753" alt="poisson-model" src="https://github.com/user-attachments/assets/5a12920b-758e-4cfa-9420-b0c18a5fe351" />


*Click on the image to view the model in full resolution.*

## Backtesting Methodology

The model was evaluated using an expanding-window
walk-forward backtesting approach.

The first 190 matches established the initial team ratings.
The remaining 190 matches were used to evaluate predictions.

Before each match date, team strengths and league averages
were recalculated using only previously completed match dates.

This approach prevents future match results from influencing
historical predictions.

### Benchmarks

- **Home Win Baseline** — Predicts a home win for every match.
- **Uniform Baseline** — Assigns equal probabilities to all three outcomes.
- **Bet365** — Uses bookmaker probabilities adjusted for margin
  through proportional normalisation.

## Backtesting Results

| Model | Accuracy ↑ | Brier Score ↓ | Log Loss ↓ |
|---|---:|---:|---:|
| **Poisson Model** | **44.74%** | **0.681** | **1.121** |
| Bet365 | 45.26% | 0.636 | 1.053 |
| Home Win Baseline | 39.47% | — | — |
| Uniform Baseline | 33.33% | 0.667 | 1.099 |

Higher accuracy and lower Brier Score and Log Loss values
indicate better performance.

Uniform baseline accuracy represents expected random performance.

## Calibration Analysis

### Calibration Breakdown

<img width="780" height="307" alt="calibration-analysis-backt" src="https://github.com/user-attachments/assets/97d1adf6-ae8e-4829-bcfd-0c7c81601b0d" />


### Calibration Plot

<img width="882" height="291" alt="calibration-chart" src="https://github.com/user-attachments/assets/23c908df-356e-471d-8893-dd8ee91f5e05" />



The diagonal reference line represents perfect calibration.
Points below the line indicate overconfidence, while points
above the line indicate underconfidence.


| Metric | Result |
|---|---:|
| Average Model Confidence | 54.44% |
| Actual Prediction Accuracy | 44.74% |
| Mean Confidence Gap | +9.70 pp |
| Predictions with Confidence ≥ 60% | 61 |
| Correct Predictions with Confidence ≥ 60% | 27 |
| Accuracy for Predictions with Confidence ≥ 60% | 44.26% |

The calibration analysis revealed signs of overconfidence,
particularly among higher-confidence predictions.

*Note: Higher-confidence probability intervals contain fewer observations, so their results should be interpreted with caution.*

## Key Findings

- The Poisson model correctly predicted 85 out of 190 matches.
- It outperformed the Home Win Baseline by 5.26 percentage points.
- Bet365 recorded only one additional correct prediction.
- Both Bet365 and the uniform baseline achieved better Brier Score
  and Log Loss results than the Poisson model.
- Similar prediction accuracy can conceal substantial differences
  in probability estimation quality.

One of the most valuable lessons from this project was understanding
why probability quality and calibration matter in sports trading,
even when prediction accuracy appears competitive.

## Model Limitations

- Independence assumption between home and away goal counts.
- Constant scoring rate assumption.
- Sensitivity to small historical samples and extreme results.
- No adjustment for the strength of previous opponents.
- No injury, suspension or starting line-up information.
- Evaluation limited to a single competition and season.

## Future Improvements

- Multi-season backtesting.
- Statistical shrinkage towards league averages.
- Time-weighted team performance.
- Integration of shot-based expected goals data.
- Dixon-Coles low-score correction.
- Probability calibration techniques.
- Independent evaluation on previously unseen data.

## Data Source

Historical match results, statistics and bookmaker odds were
obtained from [Football-Data.co.uk](https://www.football-data.co.uk/englandm.php).

The original dataset is not redistributed in this repository.

## About This Project

This is a personal educational and portfolio project focused on
developing practical skills in football analytics, statistical
modelling and sports trading.

The results do not establish betting profitability.

---

**Author:** Konstantinos Stergianos

**Areas of Interest:** Sports Trading | Football Analytics |
Probability Modelling | Data Analysis
