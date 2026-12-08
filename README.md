# Data Cleaning & Visualization: Titanic Passengers

Exploratory data cleaning and survival visualization project built with Python, pandas, matplotlib, and seaborn on the 891-row Titanic dataset (`data/titanic_raw.csv`, sourced from the `seaborn-data` repository on GitHub).

## Features & Analysis Workflow

All cleaning, auditing, export, and plotting steps are implemented in [titanic_analysis.ipynb](titanic_analysis.ipynb):

1. **Dataset Inspection**: Loads `data/titanic_raw.csv` (891 rows, 15 columns) and inspects data types and non-null counts.
2. **Missing Value Handling**:
   - Drops `deck` (688 of 891 values missing).
   - Imputes 177 missing `age` values using the median within each `(pclass, sex)` group and preserves an `age_was_missing` boolean indicator column.
   - Fills the 2 missing values in `embarked` and `embark_town` with their respective modes (`S` and `Southampton`).
   - Verifies zero remaining missing values (`clean.isna().sum().sum() == 0`).
3. **Duplicate Assessment**: Identifies 107 repeated rows (overall survival rate `0.384` with repeats vs. `0.412` without) and retains all rows because the dataset has no passenger names or ticket IDs to confirm whether identical rows represent the same individual.
4. **Fare Outlier Detection & Capping**: Uses the `1.5 × IQR` rule on `fare` (upper limit `65.63`, identifying 116 outliers), adds `fare_outlier` and `fare_capped` columns without deleting rows, and saves a before/after boxplot comparison to `images/fare_outliers.png`.
5. **Cleaned Dataset Export**: Writes the cleaned 891-row, 17-column dataset to `data/titanic_clean.csv`.
6. **Survival Dashboard**: Generates a 2×2 summary figure (`images/dashboard.png`) covering survival rate by `sex`, survival rate by `pclass`, age distribution by survival (`alive`) for known ages (`~clean.age_was_missing`), and a `sex` × `pclass` survival rate heatmap.

## Key Findings

- **Overall survival**: 38% (0.3838 across all 891 passengers).
- **By sex**: 74% of female passengers survived (`n = 314`) vs. 19% of male passengers (`n = 577`).
- **By passenger class**: 63% in 1st class (`n = 216`), 47% in 2nd class (`n = 184`), and 24% in 3rd class (`n = 491`).
- **Combined sex and class**: 97% survival for 1st-class female passengers and 92% for 2nd-class female passengers, compared with 16% for 2nd-class male passengers and 14% for 3rd-class male passengers.

## Visualizations

### Survival Dashboard

![Titanic Survival Dashboard](images/dashboard.png)

### Fare Outliers Before and After Capping

![Fare before and after capping](images/fare_outliers.png)

## Tech Stack

- **Language**: Python 3
- **Libraries**: `pandas`, `matplotlib`, `seaborn`, `notebook` (listed in [requirements.txt](requirements.txt))

## Prerequisites

- Python 3.x and `pip`

## Installation

Create and activate a virtual environment (recommended), then install dependencies:

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

## Configuration

No environment variables or external configuration files are required. The notebook reads from `data/titanic_raw.csv` and writes outputs to `data/titanic_clean.csv` and `images/` using paths relative to the repository root.

## Usage

Launch Jupyter Notebook from the repository root and run all cells in order:

```bash
jupyter notebook titanic_analysis.ipynb
```

## Project Structure

```text
.
├── .gitignore
├── LICENSE
├── README.md
├── requirements.txt
├── titanic_analysis.ipynb
├── data/
│   ├── titanic_raw.csv      # Raw 891-row, 15-column Titanic dataset
│   └── titanic_clean.csv    # Cleaned 891-row, 17-column output dataset
└── images/
    ├── dashboard.png        # 2x2 survival analysis dashboard
    └── fare_outliers.png    # Fare boxplots before and after IQR capping
```

## Testing & Validation

There is no automated unit test suite in this repository. Notebook integrity and outputs are verified by executing [titanic_analysis.ipynb](titanic_analysis.ipynb) top-to-bottom and confirming `clean.isna().sum().sum() == 0`, the 891×17 schema of `data/titanic_clean.csv`, and updated PNG plots in `images/`.

## Limitations

- Reported survival rates reflect descriptive patterns in this 891-row sample and do not establish causal relationships.
- Without unique passenger identifiers (names or ticket numbers), the 107 duplicate rows cannot be definitively deduplicated.
- `deck` is dropped entirely due to high missingness (688 of 891 rows).

## Contributing

Issues and pull requests are welcome for improvements to the cleaning pipeline, documentation, or visualizations.

## License

This project is licensed under the MIT License. See [LICENSE](LICENSE) for details.
