# EV Charging Infrastructure | DC Fast-Charging Classification

**Talal Nasser Alotaibi** · Electrical Engineering · KFUPM  
ISE-291 Introduction to Data Science | Term 261

A supervised machine learning project that classifies **reported DC fast-charging capability** at U.S. electric vehicle charging stations. The goal is to help infrastructure operators prioritize station records for technical verification—not to predict charging demand, electrical load, or installation decisions.

[View the complete Jupyter notebook](EV_Charging_Classification.ipynb) · [Dataset and attribution](Data/README.md)

## Results at a glance

| Prepared station records | Test accuracy | Test balanced accuracy | Test sensitivity |
|---:|---:|---:|---:|
| 46,916 | 97.94% | 93.60% | 87.92% |

**Selected model:** Decision Tree (entropy, maximum depth 15, minimum 5 samples per leaf). Selected on validation balanced accuracy before evaluating the held-out test set.

![Validation model comparison](figures/validation-comparison.png)

## Dataset and workflow

The project uses the July 29, 2021 snapshot of the [Alternative Fueling Station Locations dataset](https://doi.org/10.25984/1810832), published by the National Renewable Energy Laboratory and distributed through the Open Energy Data Initiative. The raw CSV contains 56,800 records and 65 columns; filtering available U.S. electric stations yields 46,931 records. After removing 15 invalid or uninformative observations, 46,916 remain.

| Stage | Approach |
|---|---|
| Discovery and quality | 10 mixed inputs; missing values, station IDs, IQR outliers and inconsistencies examined |
| Preparation | Zero reported Level 2 ports for blank counts; Unknown for missing categorical data; standardized city labels |
| Encoding | Rare cities grouped using training frequencies; one-hot encoding creates 194 predictors |
| Exploration | Statistical summaries, univariate, bivariate and multivariate plots; Pearson correlation |
| Modeling | Decision Tree, Random Forest and AdaBoost; 8 configurations evaluated |
| Evaluation | 70% training, 15% validation, 15% test; balanced accuracy as primary selection metric |

The binary target `DC_fast` is 1 for a positive reported DC port count and 0 for no positive reported DC count among stations with reported AC capacity. The original DC count is not used as an input.

## Exploratory findings

- **Class imbalance:** only 11.31% of training stations report DC fast charging.
- **Access type:** 11.96% of public stations versus 3.08% of private stations report DC fast charging.
- **Charging network:** reported capability varies substantially between networks, making network membership a potentially useful predictor.
- **Charging capacity:** the median reported Level 2 count is 2 for class 0 and 0 for class 1; this relationship may be affected by missing-count handling.

![Reported DC charging capability across selected networks](figures/charging-network.png)

<details>
<summary>More exploratory figures</summary>

![Training target distribution](figures/target-distribution.png)

![Geographic distribution by reported charging capability](figures/geographical-distribution.png)

</details>

## Model evaluation

**Validation results (%)** — best tested configuration per model, on the same 7,037 observations.

| Model | Accuracy | Sensitivity | Specificity | Precision | Balanced accuracy |
|---|---:|---:|---:|---:|---:|
| Decision Tree | 98.04 | **88.73** | 99.26 | 94.03 | **93.99** |
| Random Forest | **98.18** | 84.80 | **99.94** | **99.43** | 92.37 |
| AdaBoost | 97.94 | 83.58 | 99.82 | 98.41 | 91.70 |

Random Forest had the highest overall accuracy, but Decision Tree was selected for its higher balanced accuracy and sensitivity. This is important because overall accuracy can conceal poor detection of the minority class.

**Held-out test results** — 7,038 observations; precision 94.35%, specificity 99.29%.

![Decision Tree test confusion matrix](figures/test-confusion-matrix.png)

The model correctly classified 735 positive and 6,158 negative observations; it produced 101 false negatives and 44 false positives. Balanced accuracy decreased from 95.87% on training to 93.60% on testing.

## Reproduce the analysis

Python 3 and Jupyter are required. Download or clone this repository, then open a terminal in its root folder:

```bash
python -m pip install -r requirements.txt
python -m jupyter notebook EV_Charging_Classification.ipynb
```

Select a Python kernel and run all cells from the beginning. Keep the `Data` folder and CSV filename unchanged. The notebook includes saved outputs from the original project; package versions may affect reproduced scores slightly. The original project used Python 3.13.9; the exact original library versions were not recorded.

```text
ev-dc-fast-charging-classification/
├── README.md
├── EV_Charging_Classification.ipynb
├── requirements.txt
├── .gitignore
├── Data/
│   ├── README.md
│   └── alt_fuel_stations (Jul 29 2021).csv
└── figures/
    ├── target-distribution.png
    ├── charging-network.png
    ├── geographical-distribution.png
    ├── validation-comparison.png
    └── test-confusion-matrix.png
```

## Limitations and next steps

The target measures reported capability, not verified equipment presence. Missing counts and AC-based eligibility can contribute to the high scores. The dataset is historical, with substantial missing ownership/facility data. One-hot encoding was performed on the combined dataset after training-based category grouping; a future version should fit the complete preprocessing schema exclusively on training data. The held-out results measure performance within the same 2021 snapshot, not external or future performance.

Future work could verify missing equipment fields, use more recent snapshots, compare additional course-based model settings, and validate across regions and periods. Model output should guide inventory checks, not replace engineering assessments.

## Tools and skills

Python · pandas · NumPy · Matplotlib · Seaborn · scikit-learn · Jupyter Notebook

Data cleaning, exploratory data analysis, categorical encoding, supervised classification, model selection, confusion matrices and technical reporting.

## Acknowledgments and data license

- Dataset: Muerdter, N. (2021). *Alternative Fueling Station Locations* [Data set]. National Renewable Energy Laboratory. https://doi.org/10.25984/1810832. The included original CSV is licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). See [dataset attribution](Data/README.md).
- Course methods: ISE-291, Topics 2–9, KFUPM (2026). The notebook contains additional references.
- AI assistance: ChatGPT was used to assist with analysis development, explanations and portfolio preparation. The project is based on the course methods and the author's notebook results.

No separate software license has been selected for the project code. The dataset's license applies to the dataset, not automatically to the project code.
