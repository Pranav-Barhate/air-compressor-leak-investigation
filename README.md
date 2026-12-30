# Air Compressor Health and Air-Leak Investigation

**Domain:** Preventive maintenance and machine downtime
**Tools:** Python, Pandas, NumPy, Matplotlib, Jupyter Notebook (VS Code)

## Problem

Compressed air systems are critical utilities. Air leaks and overload can stop equipment, and warning signs can sit unnoticed in sensor logs.

## Objective

Understand how sensor behaviour differs before and during reported failures, and which signals could help a maintenance team decide when to inspect.

## Key findings

Air leaks were clearly visible once under way, but **only one of the three failures that could be assessed showed an early warning**.

| Question | Answer |
|---|---|
| How does a leak differ from normal running? | The compressor was loaded 97 to 100% of the time (13% normally) and almost stopped cycling |
| Which signals change before a failure? | Only before the July leak: motor current, duty cycle, load starts and oil temperature rose |
| Does the compressor run under load more often as a leak develops? | Before the July leak, yes (39% duty cycle). Not before the May or June leaks |
| How often does a simple threshold raise a false alarm? | About 1.1 times per month for the rule below |

**Suggested alarm rule:** 6-hour mean motor current above 4.0 A for 2 hours.

- Detected all 4 reported leaks
- Warned 8 hours before 1 of them
- Raised 6 false alarm episodes

This is a prompt to inspect for leaks, **not** a failure prediction system.

### Daily duty cycle

Failure days are shaded red. Some days without a reported failure are also high.

![Daily compressor duty cycle](output/duty_cycle_daily.png)

### The one early warning (15 July)

![Sensor readings around the July air leak](output/F4_closeup.png)

### Alarm rules compared

![Failures caught against false alarms](output/threshold_tests.png)

## Dataset

[UCI MetroPT-3](https://archive.ics.uci.edu/dataset/791): sensor data from the air compressor of a metro train.

- 1,516,948 rows, 1 February to 1 September 2020, about one reading every 10 seconds
- 7 analog signals (pressures, motor current, oil temperature) and 8 on/off signals
- No labels in the data. The four air-leak periods come from the failure table on the dataset page

Citation: Davari, N., Veloso, B., Ribeiro, R., & Gama, J. (2021). *MetroPT-3 Dataset*. UCI Machine Learning Repository. https://doi.org/10.24432/C5VW3R (CC BY 4.0)

## Method

```mermaid
flowchart TD
    A[MetroPT-3 CSV] --> B[Data checks and cleaning]
    B --> C[Failure period labelling]
    C --> D[Time series and rolling statistics]
    D --> E[Duty cycle]
    D --> F[Distributions and correlation]
    D --> G[Z-score outliers]
    E --> H[Alarm threshold tests]
    F --> H
    G --> H
    H --> I[Maintenance recommendations]
```

- **Periods:** `pre_failure` is the 24 hours before a reported start. Recovery time is kept out of `normal`.
- **Data quality:** about 18% of the period has no rows, and about 171 hours repeat identical readings. These are excluded from later calculations, not filled in.

## Limitations

- One compressor on a metro train and only four reported failures. The results are observations, not proof.
- Alarm limits were chosen after seeing the failures and have not been tested on new data.
- Failure times come from reports and may not show when a leak actually started.
- "Normal" means no failure was reported. Some false alarms may be unreported leaks.
- Normal levels differ between February and the summer months.
- The logic of some on/off signals is unclear in this data, so they were not relied on.

## Project structure

```text
├── data/data.csv.gz             compressed dataset (CC BY 4.0)
├── output/                      saved charts
├── compressor_analysis.ipynb    full analysis with observations
├── requirements.txt
├── .gitignore
└── README.md
```

## How to run

Tested with Python 3.14.

1. Clone the repository.
2. The dataset is included as `data/data.csv.gz`; there is no need to unzip it.
3. Run `pip install -r requirements.txt`.
4. Open `compressor_analysis.ipynb` and run all cells.

## Author

Pranav Barhate
