Premier League 2025/26 Table Predictor

A small Python script that predicts the 2025/26 Premier League final table from earlier seasons' results, using a random forest classifier from scikit-learn.

It reads match-by-match results for six seasons (2018/19 to 2023/24), builds a season summary for every club, and learns how one season's numbers relate to where a club finishes the next season. It then applies that to the 2023/24 numbers to produce a ranked 2025/26 table.

The 2025/26 season has now finished, so you can check the output against what actually happened. That's a better use of this project than treating it as a forecast.

How it works
Parse results. Each FT score (e.g. 2-1) is split into home and away goals.
Summarise each season. For every club the script tallies points, wins, draws, losses, goals for, goals against and goal difference, then ranks clubs by points, goal difference and goals scored.
Build training pairs. A club's stats in season n are the features and its finishing position in season n+1 is the label. Clubs that weren't in the league in season n (promoted sides) get the average stats of that season's bottom three.
Train. A StandardScaler plus RandomForestClassifier pipeline (100 trees, max depth 8, random_state=42, balanced class weights) is fit on those pairs.
Predict. The model returns a probability for each finishing position from 1 to 20. The script turns that into an expected position (the probability-weighted average) and sorts clubs by it.
