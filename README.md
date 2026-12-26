# Football Data Analysis (2025-26)

A personal data science project exploring football across Europe's top five
leagues using player-level and match-level data.

The project covers the complete workflow from raw data preprocessing and
data transformation to exploratory data analysis, statistical comparisons
and predictive modelling.

## Leagues Covered

- Premier League
- La Liga
- Bundesliga
- Serie A
- Ligue 1

## Data Sources

- Player Data: [Football Players Stats 2025-2026 (Kaggle)](https://www.kaggle.com/datasets/hubertsidorowicz/football-players-stats-2025-2026)
- Match Data: [OpenFootball (2025-26)](https://github.com/openfootball/football.json/tree/master/2025-26) (Public Domain, CC0)

## Project Workflow

### 1. Data Collection and Preprocessing

The raw match datasets were collected in JSON format for all five leagues.

A separate preprocessing notebook was created to prepare the datasets
for further analysis.

The preprocessing involved:

- Exploring the structure of nested JSON datasets.
- Identifying inconsistent score formats.
- Handling missing values and exceptional match records.
- Flattening nested data into structured DataFrames.
- Standardizing column names across all five leagues.
- Deriving half-time and full-time match results.
- Exporting cleaned datasets into separate CSV files.

The original JSON files and processed CSV files are stored separately
to preserve the raw data and maintain reproducibility.

### 2. Data Transformation and Feature Engineering

Each notebook performs its own data transformations based on the
requirements of the analysis.

These include:

- Filtering relevant columns and combining datasets across leagues.
- Calculating per-90-minute player statistics.
- Applying minimum playing-time thresholds for player comparisons.
- Transforming match-level records into team-level records.
- Deriving wins, draws, losses, points and goal differences.
- Reconstructing league tables from individual match results.
- Calculating cumulative points throughout the season.
- Normalizing points to account for different league sizes.
- Creating weighted metrics for league competitiveness.
- Categorizing matches based on local kick-off times.
- Calculating rolling averages to represent recent team performance.
- Creating binary outcome variables for classification.

Rather than using a single transformed dataset for every analysis,
each notebook prepares the data according to its analytical objective.

### 3. Exploratory Data Analysis

#### Player-Level Analysis

- Player performance across Europe's top five leagues.
- Goals, assists and per-90 statistics.
- Relationship between playing time and performance.
- Effect of minimum playing-time thresholds on player comparisons.
- Distribution of player performance metrics.

#### Match-Level Analysis

- Home advantage in football.
- Comparison of home and away goal-scoring averages.
- Importance of half-time leads.
- Comeback frequencies.
- Match entertainment across different kick-off times.
- Comparison of entertainment scores using mean, standard deviation
  and KDE plots.

#### Team-Level Analysis

- Cumulative points progression throughout the season.
- Comeback performances across teams and leagues.
- Most dominant match performances.
- Head-to-head dominance.
- Closest head-to-head matchups.

#### League-Level Analysis

- Construction of league tables from match results.
- Comparison of attacking and defensive performance across leagues.
- Average goals scored per match.
- Identification of the strongest attacking and defensive teams.

#### League Competitiveness

A custom League Competitiveness Index (LCI) was developed to compare
competitiveness across Europe's top five leagues based on three factors:

- Title race competitiveness.
- European qualification competitiveness.
- Relegation battle competitiveness.

Points are adjusted to account for different numbers of matches played.
Weighted points differences and reverse min-max normalization are
then used to construct comparable competitiveness scores.

### 4. Statistical Analysis and Visualization

Statistical techniques and visualizations used throughout the project include:

- Descriptive statistics.
- Mean and standard deviation.
- Distribution analysis.
- Quantiles and playing-time thresholds.
- Histograms and KDE plots.
- Boxplots.
- Scatter plots.
- Cumulative points plots.
- Min-max and reverse min-max normalization.
- Weighted scoring.

### 5. Regression and Predictive Modelling

Following the exploratory analysis, linear and logistic regression
are applied to player-level and match-level football data.

#### Simple Linear Regression

- Relationship between shooting frequency and non-penalty goals per 90
  among forwards.
- Minimum playing-time threshold of 1000 minutes.
- Player-based training and testing split.

#### Multiple Linear Regression

- Predicting goals scored using historical team performance.
- Calculating rolling averages over the previous five matches.
- Considering recent attacking and defensive performance,
  opponent performance and home advantage.
- Chronological training and testing split.

Both simple and multiple linear regression are implemented from scratch
using NumPy and using scikit-learn.

The implementations are compared using regression coefficients, R2,
MSE, RMSE and MAE.

#### Single-Variable Logistic Regression

- Predicting whether a team wins using half-time goal difference.
- Binary classification of wins and non-wins.
- Visualizing winning probabilities using the logistic regression curve.

#### Multiple-Variable Logistic Regression

- Predicting match outcomes before kickoff using recent team performance.
- Considering recent points, goals scored, goals conceded,
  opponent form and home advantage.
- Calculating predicted winning probabilities.

Both logistic regression models are implemented using scikit-learn
and evaluated using accuracy, baseline accuracy and confusion matrices.

Rolling averages are calculated using previous matches only.
Chronological train-test splits are used for match-level models
to prevent data leakage.

## League Competitiveness Index (LCI)

| League | LCI Score |
|---|---:|
| La Liga | 80.80 |
| Ligue 1 | 73.17 |
| Premier League | 66.35 |
| Serie A | 35.59 |
| Bundesliga | 26.05 |

Higher scores indicate greater competitiveness according to the
defined methodology.

## Key Findings

- Home teams win more frequently and score more goals than away teams.
- Teams leading at half-time win approximately 75% of those matches.
- Early kick-offs have the lowest average Entertainment Score (2.32).
- Afternoon, evening and night matches have similar average Entertainment
  Scores of 2.79, 2.79 and 2.77 respectively.
- Evening matches exhibit the greatest variability in entertainment scores.
- La Liga ranks highest in overall league competitiveness according to
  the LCI.
- Shooting frequency explains approximately 41.8% of the variation in
  forwards' scoring rates in the regression test dataset.
- Historical team performance and home advantage explain approximately
  4.65% of the variation in goals scored in the match-level test dataset.
- Manual and scikit-learn linear regression implementations produce nearly
  identical results.
- Logistic regression using half-time goal difference achieves a test
  accuracy of 78.90%, compared to a baseline accuracy of 63.15%.
- Pre-match logistic regression achieves an accuracy of 63.32%,
  only slightly exceeding the baseline accuracy of 62.99%.

## Repository Structure

```text
football-data-analysis/
├── data/
│   ├── match_data/
│   │   ├── processed/
│   │   │   ├── england.csv
│   │   │   ├── france.csv
│   │   │   ├── germany.csv
│   │   │   ├── italy.csv
│   │   │   └── spain.csv
│   │   └── raw/
│   │       ├── england.json
│   │       ├── france.json
│   │       ├── germany.json
│   │       ├── italy.json
│   │       └── spain.json
│   └── player_data/
│       ├── players_data_light-2025_2026.csv
│       └── players_data-2025_2026.csv
├── EDA/
│   ├── league-competitiveness.ipynb
│   ├── league-level-analysis.ipynb
│   ├── match-level-analysis.ipynb
│   ├── player-analysis.ipynb
│   └── team-level-analysis.ipynb
├── Preprocessing/
│   └── match-data-cleaning.ipynb
├── Regression/
│   ├── linear-regression.ipynb
│   └── logistic-regression.ipynb
├── .gitignore
├── requirements.txt
└── README.md
```

## Tools and Libraries

Python, NumPy, Pandas, Matplotlib, Seaborn, SciPy,
Scikit-learn and Jupyter Notebook.

Dependencies are listed in `requirements.txt`.

The notebooks use relative dataset paths and should be executed
with their respective notebook folders as the working directory.

## Upcoming Work

- Additional Feature Engineering
- Model Evaluation
- Regularization
- Other Machine Learning Models