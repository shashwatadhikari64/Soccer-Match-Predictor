# Premier League 2025/26 Table Predictor

A small Python script that predicts the 2025/26 Premier League final table from earlier seasons' results, using a random forest classifier from scikit-learn.

It reads match-by-match results for six seasons (2018/19 to 2023/24), builds a season summary for every club, and learns how one season's numbers relate to where a club finishes the next season. It then applies that to the 2023/24 numbers to produce a ranked 2025/26 table.

The 2025/26 season has now finished, so you can check the output against what actually happened. That's a better use of this project than treating it as a forecast.

## How it works

1. **Parse results.** Each `FT` score (e.g. `2-1`) is split into home and away goals.
2. **Summarise each season.** For every club the script tallies points, wins, draws, losses, goals for, goals against and goal difference, then ranks clubs by points, goal difference and goals scored.
3. **Build training pairs.** A club's stats in season *n* are the features and its finishing position in season *n+1* is the label. Clubs that weren't in the league in season *n* (promoted sides) get the average stats of that season's bottom three.
4. **Train.** A `StandardScaler` plus `RandomForestClassifier` pipeline (100 trees, max depth 8, `random_state=42`, balanced class weights) is fit on those pairs.
5. **Predict.** The model returns a probability for each finishing position from 1 to 20. The script turns that into an expected position (the probability-weighted average) and sorts clubs by it.

## Data

Every season file is a CSV with one row per match:

```
Date,Team 1,FT,HT,Team 2
Fri Aug 11 2023,Burnley,0-3,0-2,Man City
Sat Aug 12 2023,Arsenal,2-1,2-0,Nott'm Forest
```

| Column   | Meaning                       |
|----------|-------------------------------|
| `Date`   | Match date                    |
| `Team 1` | Home side                     |
| `FT`     | Full-time score, home-away    |
| `HT`     | Half-time score (not used)    |
| `Team 2` | Away side                     |

A full season has 380 rows. The files come from the open-source football.csv project on GitHub. Rename them to this pattern and put them next to the script:

```
eng1_2018-19.csv
eng1_2019-20.csv
eng1_2020-21.csv
eng1_2021-22.csv
eng1_2022-23.csv
eng1_2023-24.csv
```

All six are required. The script won't run with only some of them.

## Setup

Requires Python 3.9 or later.

```bash
pip install pandas numpy scikit-learn
```

## Usage

```bash
python pl_2025_26_prediction.py
```

The output is one line per club, from predicted champion down to 20th:

```
Predicted Premier League 2025/26 table (1 = champion):
1. <team> (expected pos x.xx)
2. <team> (expected pos x.xx)
...
```

## Configuration

- **Seasons:** edit the `season_files` list in `main()`. Keep it in chronological order.
- **Promoted clubs:** edit the `promoted` list in `prepare_training_data()`.
- **Model settings:** change the `RandomForestClassifier` arguments in `build_and_train_model()`.

## Project structure

```
.
├── pl_2025_26_prediction.py   # the whole pipeline
├── eng1_2018-19.csv           # season data (six files)
├── ...
└── eng1_2023-24.csv
```
