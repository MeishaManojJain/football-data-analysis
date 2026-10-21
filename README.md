# Football Data Analysis

Analysis of the 2025-26 football season across Europe's top five leagues using Python and Pandas.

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

## Player Analysis

`player-analysis.ipynb`

This section analyzes goalscoring performance from different perspectives.

- Top goalscorers
- Non-penalty goals
- Goals per 90
- Goals per 90 at different minimum playing-time thresholds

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

This section transforms match data into a team-level format for further analysis.

Planned analyses include:

- Comeback kings
- Protecting leads
- Home and away performance
- Head-to-head and opponent-based analysis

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

The current analysis focuses on the La Liga title race. It plots cumulative points and each contender's points gap to the league leader for Barcelona, Real Madrid, and Atletico Madrid, and compares the teams' point progression across the season with a box plot.

## Tools

Python, Pandas, Matplotlib, Seaborn, Jupyter Notebook

## Upcoming

- Interactive data visualization using Plotly
- Descriptive statistical analysis
- Deeper analysis of attacking and defensive performance
- European qualification and relegation races across the leagues
- Team-level analysis including comebacks and opponent matchups
- FC Barcelona case study

## Status

Work in progress. The project will continue to expand as new data analysis and visualization concepts are learned.
