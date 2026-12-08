# Football Data Analysis

Analysis of the 2025–26 football season across Europe's top five leagues using Python and Pandas.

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

## Player Analysis

`player-analysis.ipynb`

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

`match-level-analysis.ipynb`

This section analyzes patterns within individual matches and factors associated with winning.

- Home advantage
- Shots and match results
- Finishing efficiency
- Half-time leads and comebacks
- Smash-and-grab wins
- Physicality across leagues

## Team-Level Analysis

`team-level-analysis.ipynb`

This section transforms match data into a team-level format, representing each match from both teams' perspectives.

- Remontada Kings — teams with the most comeback wins
- Comparison of comebacks across leagues
- Most dominant match performances
- Head-to-head dominance based on wins and aggregate goal difference
- Closest head-to-head matchups
- Visualization of team-wise and league-wise comebacks

## League-Level Analysis

`league-level-analysis.ipynb`

This section compares teams and performance across Europe's top five leagues.

- League toppers
- Goals scored across leagues
- Goals conceded across leagues
- Highest-scoring teams
- Lowest-conceding teams
- Goal difference comparisons

## League Competitiveness

`league-competitiveness.ipynb`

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

- Linear regression
- Logistic regression
- Model evaluation
- Interactive data visualization using Plotly
- Deeper analysis of attacking and defensive performance
- European qualification and relegation races across leagues
- FC Barcelona case study

## Status

Work in progress. The project will continue to expand as new data analysis, visualization and statistical modelling concepts are applied.