# Football Data Analysis

Analysis of the 2025–26 football season across Europe's top five leagues using Python, Pandas and statistical data analysis.

## Data

The project uses player statistics and match data covering:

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

Source: Football-Data.co.uk

The original datasets are not included in the repository due to data usage and redistribution restrictions.

## Player-Level Analysis

[player-analysis.ipynb](player-analysis.ipynb)

This section analyzes goalscoring performance and playing time across Europe's top five leagues.

- Overall and league-wise top goalscorers
- Non-penalty goals
- Goals per 90 minutes
- Comparison of goals per 90 at different playing-time thresholds
- Distribution of minutes played among forwards
- Descriptive statistics, skewness and quantile analysis
- Relationship between minutes played and goalscoring performance
- Selection of a minimum playing-time threshold
- Comparison of goalscoring distributions across leagues using KDE and joint plots

## Match-Level Analysis

[match-level-analysis.ipynb](match-level-analysis.ipynb)

This section analyzes patterns within individual matches and factors associated with winning.

- Home advantage
- Shots and match results
- Finishing efficiency
- Half-time leads and comebacks
- Smash-and-grab wins
- Physicality across leagues

## Team-Level Analysis

[team-level-analysis.ipynb](team-level-analysis.ipynb)

This section transforms match data into a team-level format, representing each match from both teams' perspectives.

- Remontada Kings — teams with the most comeback wins
- Comparison of comebacks across leagues
- Most dominant match performances
- Head-to-head dominance based on wins and aggregate goal difference
- Closest head-to-head matchups
- Visualization of team-wise and league-wise comebacks

## League-Level Analysis

[league-level-analysis.ipynb](league-level-analysis.ipynb)

This section compares teams and overall performance across Europe's top five leagues.

- League standings and league toppers
- Goals scored across leagues
- Average goals scored per team per match
- Highest-scoring teams
- Lowest-conceding teams
- Goal difference comparisons
- Per-match comparisons to account for differences in the number of matches played

## League Competitiveness

[league-competitiveness.ipynb](league-competitiveness.ipynb)

This section tracks cumulative points throughout the season to analyze how league races developed over time.

- Cumulative points progression
- La Liga title race analysis
- Points gap from the league leader
- Distribution of cumulative points
- Comparison of title races across Europe's top five leagues
- Points difference between eventual winners and runners-up

## Tools

- Python
- Pandas
- Matplotlib
- Seaborn
- Jupyter Notebook

## Upcoming

- Completion of league competitiveness analysis
- Linear regression
- Logistic regression
- Model evaluation
- Regularization

## Status

Work in progress. Player-level, match-level, team-level and league-level analyses are complete. The remaining work focuses on league competitiveness and the application of regression and statistical modelling techniques.