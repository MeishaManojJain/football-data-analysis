# Football Data Analysis

Analysis of the 2025–26 football season across Europe's top five leagues using Python, Pandas and statistical data analysis.

The project is divided into two parts: Exploratory Data Analysis (EDA) and Regression.

## Data

The project covers five leagues, 96 teams and 1,752 league matches.

- Premier League
- La Liga
- Bundesliga
- Serie A
- Ligue 1

### Player Data

Player-level statistics including:

- Goals and assists
- Shooting statistics
- Playing time
- Defensive statistics
- Goalkeeping statistics

Source: Kaggle

### Match Data

Match-level statistics including:

- Full-time and half-time results
- Goals
- Shots and shots on target
- Fouls
- Corners
- Yellow and red cards

Source: [Football-Data.co.uk](https://www.football-data.co.uk/)

The original datasets are not included in the repository due to data usage and redistribution restrictions.

## Exploratory Data Analysis (EDA)

### Player-Level Analysis

[player-analysis.ipynb](EDA/player-analysis.ipynb)

- Overall and league-wise top goalscorers
- Non-penalty goals
- Goals per 90 minutes
- Comparison of goals per 90 at different playing-time thresholds
- Distribution of minutes played among forwards
- Descriptive statistics, skewness and quantile analysis
- Relationship between playing time and goalscoring performance
- Comparison of goalscoring distributions across leagues using KDE and joint plots

### Match-Level Analysis

[match-level-analysis.ipynb](EDA/match-level-analysis.ipynb)

- Home advantage
- Shots and match results
- Finishing efficiency
- Half-time leads and comebacks
- Smash-and-grab wins
- Physicality across leagues

### Team-Level Analysis

[team-level-analysis.ipynb](EDA/team-level-analysis.ipynb)

Match data is transformed into a team-level format, representing each match from both teams' perspectives.

- Remontada Kings — teams with the most comeback wins
- Comparison of comebacks across leagues
- Most dominant match performances
- Head-to-head dominance based on wins and aggregate goal difference
- Closest head-to-head matchups

### League-Level Analysis

[league-level-analysis.ipynb](EDA/league-level-analysis.ipynb)

- League standings and league toppers
- Goals scored across leagues
- Average goals scored per team per match
- Highest-scoring teams
- Lowest-conceding teams
- Goal difference comparisons
- Per-match comparisons to account for differences in season length

### League Competitiveness

[league-competitiveness.ipynb](EDA/league-competitiveness.ipynb)

- Cumulative points progression throughout the season
- La Liga title race analysis
- Points gap from the league leader
- Distribution of cumulative points
- Comparison of title races across the five leagues
- Development of a custom League Competitiveness Index (LCI)
- Adjustment for differences in season length
- Reverse min-max normalization
- Overall league competitiveness ranking

The LCI was developed using three components:

- Title race
- European qualification battle
- Relegation battle

Different formulas, weights and hypothetical scenarios were tested before selecting the final scoring functions. The three scores were then normalized and averaged.

## Key Findings

- Goals per 90 minutes can be misleading for players with very little playing time. Applying a minimum playing-time threshold reduces the influence of extreme values.
- Bundesliga had the largest final points gap between the winner and runner-up, while Ligue 1 had the smallest.
- La Liga ranked first in the custom League Competitiveness Index.
- Ligue 1 ranked second, contrary to my initial expectations.
- Looking at the title race alone does not necessarily give a complete picture of league competitiveness.

### League Competitiveness Index (2025–26)

| Rank | League | LCI |
|---|---|---:|
| 1 | La Liga | 80.80 |
| 2 | Ligue 1 | 73.17 |
| 3 | Premier League | 66.35 |
| 4 | Serie A | 35.59 |
| 5 | Bundesliga | 26.05 |

The LCI measures relative competitiveness based on final league standings. It does not measure the overall quality of a league or capture every change in competitiveness throughout the season.

## Regression

### Linear Regression

[linear-regression.ipynb](Regression/linear-regression.ipynb)

Work in progress.

## Repository Structure

    football-data-analysis/
    ├── EDA/
    │   ├── player-analysis.ipynb
    │   ├── match-level-analysis.ipynb
    │   ├── team-level-analysis.ipynb
    │   ├── league-level-analysis.ipynb
    │   └── league-competitiveness.ipynb
    ├── Regression/
    │   └── linear-regression.ipynb
    ├── match-data-columns.md
    ├── player-data-columns.md
    ├── .gitignore
    └── README.md

## Tools

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook

## Running the Notebooks

Download the datasets from their respective sources and place them inside a `data/` folder in the root directory.

Install the required libraries:

    pip install pandas numpy matplotlib seaborn jupyter

The column descriptions are available in:

- [Match Data Columns](match-data-columns.md)
- [Player Data Columns](player-data-columns.md)

## Upcoming

- Linear regression
- Logistic regression
- Model evaluation

## Status

All five EDA notebooks are complete. Currently moving towards regression and statistical modelling.
