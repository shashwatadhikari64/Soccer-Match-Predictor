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

## Known limitations

Read these before trusting the output.

- **The 2024/25 season is skipped.** The model predicts 2025/26 straight from 2023/24 data, so it ignores everything that happened in the season in between.
- **The club list is wrong.** The script starts from the 20 clubs in 2023/24 and adds Leeds United and Sunderland, which gives 22. Luton and Sheffield United weren't in the 2025/26 league, but they stay in the list. The script then cuts back to 20 by dropping the two clubs with the worst predicted positions. Those may not be Luton and Sheffield United.
- **Team names must match exactly.** The source data uses short names like `Man City` and `Nott'm Forest`. If a promoted club is spelled differently in the data (for example `Leeds` vs `Leeds United`), it will be treated as a new club.
- **Very little training data.** Five season-to-season transitions give about 100 rows for a 20-class problem. Small changes to the data can move clubs around a lot.
- **Classification fits the problem poorly.** Finishing position is ordered, but the classifier treats 1st and 20th as unrelated labels. Regressing on points or position would probably work better.
- **The scaler does nothing useful.** Random forests aren't affected by feature scaling, so `StandardScaler` can be removed.
- **The promoted-club proxy is rough.** Promoted clubs get the stats of the three clubs that were just relegated, which is a different group of clubs.
- **Leftover code.** `numpy` and `train_test_split` are imported but never used. The module docstring promises a printed comparison with the training seasons and says the hyperparameters are constants at the bottom of the file. Neither is true. It also contains a stray citation token (`【…†screenshot】`) that should be deleted.

## Ideas for improvement

- Add 2024/25 data and predict from the season directly before.
- Read the real 2025/26 club list instead of hardcoding promoted clubs and truncating.
- Add a name-normalisation map so clubs match across seasons and sources.
- Score the prediction against the actual 2025/26 table (e.g. Spearman rank correlation or mean absolute position error).
- Try a regression model and features such as rolling multi-season form.
