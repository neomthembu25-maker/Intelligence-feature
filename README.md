# Intelligent SMS Triage System

## SWYNEX Technologies — Artificial Intelligence Internship

**Task 3: Intelligent Feature**

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?logo=streamlit&logoColor=white)
![Scikit-learn](https://img.shields.io/badge/Scikit--learn-F7931E)
![Tests](https://img.shields.io/badge/Functional_Tests-13%2F14-green)

## Project Overview

The Intelligent SMS Triage System is an AI-powered application
designed to help users identify potentially unwanted SMS messages.

This project extends Task 2 by introducing Explainable AI,
intelligent risk assessment, uncertainty handling, input
validation and structured functional evaluation.

The application supports human decision-making rather than
automatically deleting or blocking messages.

## Internship Project Progression

| Task | Development Stage |
|---|---|
| Task 1 | AI problem definition and success criteria |
| Task 2 | Machine-learning model integration |
| Task 3 | Explainable AI, risk assessment and evaluation |
| Task 4 | Final AI application |

## Technologies Used

- Python
- Streamlit
- Scikit-learn
- Pandas
- NumPy
- Joblib
- TF-IDF Vectorisation
- Logistic Regression
- Natural Language Processing

## Dataset

The model uses the UCI SMS Spam Collection dataset,
containing 5,574 labelled English SMS messages
before preprocessing.

Dataset source:
https://archive.ics.uci.edu/dataset/228/sms+spam+collection

## Intelligent Features

### 1. Explainable AI

The application identifies influential words and phrases
using TF-IDF feature values and Logistic Regression
coefficients.

Feature contributions are calculated as:

Contribution = TF-IDF Feature Value × Model Coefficient

Positive contributions favour spam classification,
while negative contributions favour ham classification.

The application displays the most influential terms
using a contribution chart and a numerical table.

### 2. Intelligent Risk Assessment

| Spam Probability | Risk Level | Recommended Action |
|---|---|---|
| Below 40% | Low | Likely legitimate; remain cautious |
| 40% to below 80% | Moderate | Manual review |
| 80% or above | High | Prioritise human review |

These thresholds are prototype decision rules and
have not been independently validated.

### 3. Uncertainty Handling

Messages within the moderate-risk range are recommended
for manual review rather than relying exclusively on
the model's binary classification.

### 4. Error Handling

The application handles:

- Empty messages.
- Whitespace-only messages.
- Messages exceeding 2,000 characters.
- Messages containing no recognised model features.
- Model-loading errors.
- Unexpected prediction errors.

## System Architecture

```mermaid
flowchart TD
    A[SMS Input] --> B[Input Validation]
    B --> C{Valid Input?}
    C -->|No| D[Validation Warning]
    C -->|Yes| E[TF-IDF Vectorisation]
    E --> F{Recognised Features?}
    F -->|No| G[Manual Review]
    F -->|Yes| H[Logistic Regression]
    H --> I[Prediction Probabilities]
    I --> J[Risk Assessment]
    I --> K[Feature Contributions]
    J --> L[Human Review Recommendation]
    K --> L
```

## Model Performance

The existing model was evaluated during Task 2
on 1,034 held-out SMS messages.

| Metric | Baseline | Trained Model |
|---|---:|---:|
| Accuracy | 87.33% | 97.49% |
| Spam Precision | 0.00 | 0.91 |
| Spam Recall | 0.00 | 0.89 |
| Spam F1-Score | 0.00 | 0.90 |
| Macro F1-Score | 0.47 | 0.94 |

### Confusion Matrix

| Actual / Predicted | Ham | Spam |
|---|---:|---:|
| Ham | 892 | 11 |
| Spam | 15 | 116 |

The underlying model was retained for Task 3.
The intelligent features extend its decision-support
capabilities without retraining the classifier.

## Task 3 Functional Evaluation

Fourteen manually defined test cases were evaluated
to assess classification, uncertainty handling
and input validation.

| Evaluation Metric | Result |
|---|---:|
| Total Test Cases | 14 |
| Passed | 13 |
| Review Required | 1 |
| Runtime Errors | 0 |
| Functional Pass Rate | 92.86% |
| Spam Examples Passed | 4/4 |
| Invalid Input Tests Passed | 3/3 |

### Detailed Evaluation Results

| Test Message | Expected | Actual | Spam Probability | Status |
|---|---|---|---:|---|
| Hi, are we still meeting tomorrow? | Ham | Ham | 11.13% | PASS |
| Congratulations! Claim your free cash prize now! | Spam | Spam | 94.60% | PASS |
| Your appointment is confirmed for Monday. | Ham | Ham | 19.32% | PASS |
| WIN a FREE holiday! Text WIN now! | Spam | Spam | 97.26% | PASS |
| Your order is ready for collection. | Ham | Review | 50.04% | REVIEW |
| Urgent! Claim your reward before midnight! | Spam | Spam | 83.32% | PASS |
| Please call me when you get home. | Ham | Ham | 5.47% | PASS |
| Free entry! Reply now to win cash! | Spam | Spam | 94.89% | PASS |
| Your account has an important notification. | Review | Review | 46.87% | PASS |
| Your account is suspended. Verify your details. | Review | Review | 40.74% | PASS |
| Empty message | Invalid | Invalid | N/A | PASS |
| Whitespace-only message | Invalid | Invalid | N/A | PASS |
| xyzabc qwerty zzz | Review | Review | N/A | PASS |
| Message exceeding 2,000 characters | Invalid | Invalid | N/A | PASS |

The complete evaluation output is available in:

[evaluation_results.csv](https://github.com/neomthembu25-maker/Intelligence-feature/blob/main/evaluation_results.csv)

## Failure Case Analysis

### Legitimate Commercial Message

Input:

"Your order is ready for collection."

- Expected outcome: Ham
- Actual triage outcome: Manual review
- Estimated spam probability: 50.04%

The message falls within the moderate-risk range,
triggering a manual-review recommendation.

This demonstrates that legitimate commercial messages
can produce uncertain predictions.

Although the review mechanism avoids relying solely on
the binary classification, it may increase the workload
for human reviewers.

### Potential Improvements

- Collect more representative commercial SMS examples.
- Validate risk thresholds using separate validation data.
- Calibrate prediction probabilities.
- Evaluate the trade-off between review workload
  and classification errors.

## Project Structure

    SWYNEX-Intelligent-Feature/
    ├── app.py
    ├── evaluate.py
    ├── evaluation_results.csv
    ├── requirements.txt
    ├── README.md
    ├── .gitignore
    ├── models/
    │   └── sms_classifier.joblib
    ├── src/
    │   └── train.py
    └── screenshots/

## Installation and Usage

### Clone the Repository

    git clone https://github.com/neomthembu25-maker/SWYNEX-Intelligent-Feature.git

### Navigate to the Project

    cd SWYNEX-Intelligent-Feature

### Install Dependencies

    pip install -r requirements.txt

### Run Functional Evaluation

    python evaluate.py

### Launch the Application

    python -m streamlit run app.py

Open http://localhost:8503/ in your browser.

If the saved model is unavailable, download the UCI
dataset, place SMSSpamCollection in the data folder
and run:

    python src/train.py

## Application Demonstration

Application screenshots are available in the
[screenshots folder](screenshots/).

## Responsible AI and Limitations

- The application supports human review.
- Messages are not automatically deleted or blocked.
- The model is trained on English SMS messages.
- Model probabilities do not guarantee correctness.
- Feature contributions explain model behaviour,
  not whether a message is objectively fraudulent.
- Risk thresholds are heuristic and unvalidated.
- The historical dataset may not represent modern
  South African SMS traffic.
- The 14 functional tests are not an independent
  statistical measure of model generalisation.
- No real customer messages should be published.

## Future Improvements

- Batch SMS classification.
- Downloadable classification reports.
- Multilingual message support.
- Probability calibration.
- Risk threshold optimisation.
- Model monitoring.
- Public application deployment.

## Key Learnings

- Explainable AI and feature contribution analysis.
- Logistic Regression interpretability.
- Uncertainty-aware decision support.
- Structured functional evaluation.
- Failure case documentation.
- Input validation and exception handling.
- Responsible AI application development.

## Conclusion

The project successfully extends the existing SMS
classification prototype with explainability,
risk assessment and error-handling capabilities.

Thirteen of fourteen functional test cases passed,
with one uncertain commercial message requiring
manual review.

The application demonstrates how machine-learning
predictions can be combined with interpretable
decision-support features and human oversight.

## Author

**Neo Mthembu**

BCom Statistics | North-West University

- GitHub: https://github.com/neomthembu25-maker
- Portfolio: https://datascienceportfol.io/neomthembu25

## Acknowledgements

- SWYNEX Technologies
- UCI Machine Learning Repository
- Scikit-learn
- Streamlit
