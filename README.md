# Football Match Predictor

Predicts the outcome of a football match (home win, draw or away win) from pre-match statistics, using one full season of the five major European leagues. Includes an interactive Streamlit app.

**Result:** 48.4% accuracy on a held-out test set, **+5.7 points over the "always predict home win" baseline (42.7%)**, with better-calibrated probabilities than the class-frequency baseline (log loss 1.046 vs 1.078).

> Educational project. Predictions are not betting advice.

---

## Data

- **Source:** [football-data.org](https://www.football-data.org/) API
- **Coverage:** 2025-26 season (15 Aug 2025 – 24 May 2026), 1,752 matches
- **Leagues:** La Liga (380), Premier League (380), Serie A (380), Bundesliga (306), Ligue 1 (306)

## Features

Every feature is computed **only from matches played before the one being predicted**, processing the season in chronological order to avoid data leakage.

| Feature | Description |
|---|---|
| `points_per_game_difference` | Home team PPG minus away team PPG so far |
| `form_difference` | Difference in recent form |
| `attack_difference` | Difference in goals scored per game |
| `defense_difference` | Difference in goals conceded per game |
| `rest_difference` | Difference in rest days since the previous match |
| `elo_difference` | Difference in Elo rating |

## Model and evaluation

- **Model:** Logistic Regression on standardized features (`StandardScaler`)
- **Split:** chronological, not random — 64% train, 16% validation, 20% test (351 matches). Football is a time-dependent problem, so a random split would leak future information into training.
- **Draw threshold:** the model rarely predicts draws by default, so a probability threshold for draws was tuned on the validation set only.

### Results on the test set

| Model | Accuracy | Log loss |
|---|---|---|
| Always predict home win | 42.7% | — |
| Class frequencies from training set | — | 1.078 |
| **Logistic Regression** | **48.4%** | **1.046** |

Confusion matrix (rows = actual, columns = predicted):

| | Away win | Draw | Home win |
|---|---|---|---|
| **Away win** | 58 | 0 | 50 |
| **Draw** | 36 | 1 | 56 |
| **Home win** | 37 | 2 | 111 |

### Limitations

- **Draws are almost never predicted** (1 of 93 correct). This is a known difficulty in football prediction: draws are rarely the single most likely outcome, even when they are fairly likely.
- **One season only.** Early-season matches have little history to build features from (cold start).
- **No odds data.** Bookmaker odds are the usual benchmark for this task and are not included yet.

### Next steps

- Train on several seasons and handle the early-season cold start
- Compare against bookmaker implied probabilities
- Add a calibration plot and the Brier score
- Try gradient boosting models (e.g. LightGBM)

## Project structure

```
data/
  matches.csv        Raw match data
  features.csv       Pre-match features
src/
  get_data.py        Downloads matches from the API
  features.py        Builds pre-match features chronologically
  model.py           Trains and evaluates the model
  predict.py         Prediction logic used by the app
  app.py             Streamlit application
```

## How to run

```bash
git clone https://github.com/Diego-Garciads/football-predictor.git
cd football-predictor
python -m venv .venv
source .venv/bin/activate      # Windows: .venv\Scripts\activate
pip install -r requirements.txt
```

To download fresh data, create a `.env` file with your free football-data.org API key:

```
FOOTBALL_DATA_API_KEY=your_key_here
```

Then:

```bash
python src/get_data.py     # optional: the repo already includes the data
python src/features.py
python src/model.py        # prints evaluation metrics
streamlit run src/app.py   # launches the app
```

## Tech stack

Python · pandas · scikit-learn · Streamlit · football-data.org API
