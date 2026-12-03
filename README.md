# Hotel Booking Cancellation Prediction

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Scikit-learn](https://img.shields.io/badge/Scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white)
![Reported accuracy](https://img.shields.io/badge/Reported_Accuracy-92.14%25-blue?style=flat-square)

**Hospitality Analytics | Predictive Modelling | Machine Learning**

Undergraduate collaborative academic project — Xiamen University Malaysia, 2024.

## Project overview

This project analyses historical hotel bookings to understand cancellation patterns and compare Random Forest and Gradient Boosting classifiers. The business motivation is to support occupancy planning, revenue management and resource allocation.

## Dataset and highlights

| Metric | Value |
|---|---:|
| Original booking records | 119,390 |
| Dataset columns | 32 |
| Hotel types | 2 |
| Cancelled bookings | 44,224 |
| Cancellation rate | 37.04% |
| Best reported model | Random Forest |
| Reported test accuracy | 92.14% |

The dataset includes city and resort hotels, booking lead time, deposit type, market segment, average daily rate, customer type, booking changes, special requests and reservation outcomes.

## Workflow

```mermaid
flowchart TD
 A[Hotel booking data] --> B[Cleaning and exploratory analysis]
 B --> C[Feature engineering and transformation]
 C --> D[Feature selection and train-test split]
 D --> E[Random Forest]
 D --> F[Gradient Boosting]
 E --> G[Hyperparameter tuning and evaluation]
 F --> G
 G --> H[Feature importance and business insights]
```

## Exploratory analysis

The original analysis explores cancellation distribution, hotel type, annual and monthly booking patterns, guest geography, length of stay and accommodation preferences.

| Hotel type | Cancelled bookings |
|---|---:|
| City Hotel | 33,102 |
| Resort Hotel | 11,122 |
| Total | 44,224 |

City hotels accounted for approximately 75% of recorded cancellations; this is a share of cancellations, not a hotel-specific cancellation rate.

## Data preparation and modelling

The project includes missing value treatment, data type conversion, categorical encoding, numerical transformation, feature engineering, feature selection and train-test preparation. Random Forest and Gradient Boosting were tuned using GridSearchCV and cross-validation.

## Reported model performance

| Metric | Random Forest | Gradient Boosting |
|---|---:|---:|
| Accuracy | **92.14%** | 90.51% |
| Macro precision | **0.92** | 0.91 |
| Macro recall | **0.91** | 0.89 |
| Macro F1 | **0.91** | 0.90 |
| Weighted F1 | **0.92** | 0.90 |

Random Forest achieved approximately 1.63 percentage points higher reported accuracy. These historical results are transcribed from the original report and have not been independently rerun.

## Feature importance and business implications

Both models identified reservation status date, lead time and deposit type among the most influential variables. These associations suggest avenues for investigating booking timing and deposit policies, but do not establish causality.

Potential applications include occupancy forecasting, customer retention, seasonal demand analysis and revenue planning. No realised business impact was measured.

## Technical skills

Python, pandas, NumPy, Matplotlib, Seaborn, scikit-learn, Jupyter Notebook, exploratory data analysis, feature engineering, ensemble classification, hyperparameter tuning and model evaluation.

## Portfolio materials

- [Read the project report (PDF)](hotel-booking-cancellation-project-report.pdf)
- [Download the HTML analysis](https://raw.githubusercontent.com/powerfoofoo/hotel-booking-cancellation/main/hotel-booking-cancellation-code.html) to view the original code, charts and model outputs in a browser.

## Limitations

- Reservation status date records the last status update and may leak outcome information when used for advance prediction. The reported accuracy should not be treated as validated prospective performance.
- Future evaluations should restrict features to information available at prediction time and use temporal or independent validation.
- The original models have not been retrained for this portfolio.

## Acknowledgements

This repository showcases a collaborative undergraduate academic project. Personal identifiers have been removed from the prepared public-facing materials. It is intended for educational and professional portfolio review, not production deployment.
