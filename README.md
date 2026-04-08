# US Flight Delay Analysis (1997–2006)

A large-scale statistical analysis of US domestic flight delays across a decade of data, exploring delay patterns by day of week, time of day, and aircraft age — plus a logistic regression model to predict flight diversions. Implemented in both **Python** and **R**.

## Problem Statement

Flight delays cost airlines and passengers billions each year. This project analyses 10 years of US Department of Transportation flight records to uncover systematic delay patterns and build a predictive model for flight diversions.

## Dataset

**Source:** [US DOT Airline On-Time Performance Data](https://www.transtats.bts.gov/) (1997–2006)

Supplementary data: `airports.csv` (airport coordinates) and `plane-data.csv` (aircraft manufacturing year).

## Analysis

### Part A — Delay Patterns

**1. Delays by Day of Week**
- Calculated the percentage of delayed flights (arrival delay > 0) for each day of the week across all 10 years
- Fridays consistently show the highest delay rates; Saturdays the lowest
- Patterns are remarkably stable year-over-year

**2. Delays by Time of Day**
- Segmented flights into 2-hour arrival windows (00–02, 02–04, ..., 22–24)
- Late afternoon and evening flights (16:00–22:00) show significantly higher delay percentages
- Early morning flights (04:00–08:00) are the most punctual

### Part B — Aircraft Age & Delays

- Merged flight data with aircraft manufacturing records to compute plane age
- Categorised aircraft into age groups: New (0–9 yrs), Standard (10–19 yrs), Old (≥20 yrs)
- Analysed delay rates by age group across all years
- Results show a modest relationship between aircraft age and delay frequency

### Part C — Predicting Flight Diversions

- Built a **logistic regression model** to predict whether a flight will be diverted
- Features: month, day, scheduled departure/arrival time, distance, origin/destination coordinates, carrier
- Preprocessing: one-hot encoding of carriers, mean imputation, standard scaling
- Tracked how regression coefficients vary across years to identify shifting risk factors

## Dual Implementation

Both analyses are implemented in Python (Jupyter notebooks) and R (R Markdown):

| Component | Python | R |
|---|---|---|
| Data wrangling | pandas | tidyverse, data.table |
| Visualisation | matplotlib | ggplot2 |
| Modelling | scikit-learn (LogisticRegression) | glm (binomial) |
| Imputation | SimpleImputer | RANN (nearest neighbour) |

## Tech Stack

- **Python 3** — pandas, NumPy, scikit-learn, matplotlib
- **R** — tidyverse, caret, RANN, ggplot2

## Project Structure

```
us-flight-delay-analysis/
├── notebooks/
│   ├── flight_delay_analysis_part1.ipynb   # MCMC & convergence diagnostics
│   └── flight_delay_analysis_part2.ipynb   # Delay patterns & logistic regression
├── r_scripts/
│   ├── flight_delay_analysis_part1.Rmd     # MCMC (R implementation)
│   └── flight_delay_analysis_part2.Rmd     # Delay analysis (R implementation)
├── data/                                    # Place datasets here
│   ├── 1997.csv ... 2006.csv
│   ├── airports.csv
│   └── plane-data.csv
└── README.md
```

## How to Run

**Python:**
```bash
pip install pandas numpy scikit-learn matplotlib
jupyter notebook notebooks/
```

**R:**
```r
install.packages(c("tidyverse", "caret", "RANN", "readr"))
# Open .Rmd files in RStudio and knit
```

## Note on Part 1

Part 1 implements the **Metropolis-Hastings algorithm** (a Markov Chain Monte Carlo method) to sample from a target distribution f(x) = 0.5·exp(−|x|). It includes convergence diagnostics using the Gelman-Rubin (R̂) statistic across multiple chains with varying proposal step sizes, demonstrating that intermediate step sizes (s ≈ 0.3–0.7) achieve optimal convergence.
