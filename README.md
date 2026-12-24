# NBA Game Outcome Classification Using Four Factors

A supervised machine-learning project comparing **Logistic Regression** and **Random Forest** to classify NBA home-team game outcomes using Dean Oliver's Four Factors and opponent statistics.

> **Important:** This is a *post-game classification* project, not a pre-game prediction system. The input statistics are recorded after each game has finished, so the results must not be interpreted as the ability to predict a winner before tip-off.

## Project at a glance

- **Research question:** Can supervised machine-learning models classify NBA game outcomes using the Four Factors?
- **Models:** Logistic Regression and Random Forest Classifier
- **Features:** Eight team/opponent statistics based on eFG%, TOV%, OREB%, and FTA Rate
- **Target:** Win (`1`) or loss (`0`)
- **Dataset:** NBA Box Score Statistics, Team-Level (Kaggle)

## Results

The table below shows the held-out test-set results:

| Model | Test accuracy | Win precision | Win recall | Win F1-score |
|---|---:|---:|---:|---:|
| **Logistic Regression** | **94.47%** | **94.92%** | **95.61%** | **95.26%** |
| Random Forest | 91.56% | 91.76% | 93.90% | 92.82% |

Logistic Regression outperformed Random Forest on every metric in this experiment.

## Visual results

The following confusion matrices are from the **validation set** (not the final test set).

| Logistic Regression | Random Forest |
|:--:|:--:|
| ![Logistic Regression validation confusion matrix](images/confusion_matrix_1.png) | ![Random Forest validation confusion matrix](images/confusion_matrix_2.png) |

## Dataset

The project uses the Kaggle dataset [NBA Box Score Statistics, Team-Level](https://www.kaggle.com/datasets/chrismunch/nba-game-team-statistics).

1. Download `games_four-factors.csv` from the dataset page.
2. Review the dataset's licence and redistribution terms.
3. Place the CSV in the repository's `data/` directory.
4. Follow the detailed instructions in [`data/README.md`](data/README.md).


## Methodology

1. Load and inspect the team-level NBA dataset.
2. Clean a non-breaking space in one column name.
3. Retain home-team records using the matchup label; five ambiguous records are excluded.
4. Select the eight Four Factors features and encode the win/loss target.
5. Split the data into training, validation, and test sets using stratified sampling (70% / 15% / 15%).
6. Standardize features for Logistic Regression; train Random Forest on the unscaled features.
7. Compare accuracy, precision, recall, F1-score, and confusion matrices.

## Repository contents

```text
NBA-Four-Factors-ML-Classification/
├── README.md
├── data/
│   └── README.md
├── images/
│   ├── confusion_matrix_1.png
│   └── confusion_matrix_2.png
├── notebooks/
│   └── nba_four_factors_analysis.ipynb
└── reports/
    └── project_report.html
```
## Limitations

- The Four Factors inputs are recorded after games have finished; this is not evidence of pre-game predictive performance.
- The analysis uses eight statistical features only.
- Five games with ambiguous home-team labels are excluded.
- Results depend on this dataset and the selected train/validation/test split.
- A future pre-game model should use only information available before each game and should be evaluated with a chronological split.

## References

- Munch, C. (n.d.). *NBA Box Score Statistics, Team-Level* [Dataset]. Kaggle. <https://www.kaggle.com/datasets/chrismunch/nba-game-team-statistics>
- Basketball-Reference.com. (n.d.). *Four Factors*. <https://www.basketball-reference.com/about/factors.html>
