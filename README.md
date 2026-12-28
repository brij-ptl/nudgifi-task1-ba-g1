# NudgiFi Behaviour AI – Group 1
### How Few Seconds Are Enough? Can a Phone Tell What You're Doing?

**NudgiFi Next Builders Programme | Task 1 | December 2026 – January 2027**

---

## 1. Project Overview

This project explores whether a smartphone can distinguish between different human activities using its built-in motion sensors.

The objective is to develop a machine learning classification system that identifies three basic human activities:

- Walking
- Sitting
- Standing

Using accelerometer readings collected from a smartphone, we will investigate how much movement data is required to make an accurate prediction.

The central research question is:

**What is the shortest time window of smartphone motion data required to reliably classify human activity?**

We will experiment with different window lengths and compare their classification performance to identify a suitable balance between prediction accuracy, response time and battery efficiency.

## 2. Objectives

- Understand smartphone accelerometer data and its three axes (X, Y, Z).
- Load and preprocess the WISDM v1.1 dataset.
- Segment continuous sensor readings into fixed-length windows.
- Extract statistical features from each window.
- Train and compare Random Forest and Decision Tree classifiers.
- Evaluate models using a person-independent testing strategy.
- Compare different window lengths to identify the shortest effective window.
- Test the trained model on our own smartphone recordings.

## 3. Dataset

### WISDM v1.1

The primary dataset used in this project is the **WISDM v1.1 Activity Recognition Dataset**.

| Attribute | Description |
|---|---|
| Dataset | WISDM v1.1 |
| Participants | 36 people |
| Sensor | Smartphone accelerometer |
| Sensor placement | Front trouser pocket |
| Sampling frequency | 20 Hz |
| Total readings | Approximately 1 million |
| Activities | Walking, Sitting, Standing (selected) |

Each sensor reading contains:

- Person identifier
- Activity label
- Timestamp
- X-axis acceleration
- Y-axis acceleration
- Z-axis acceleration

**Data source:** WISDM v1.1 Activity Recognition Dataset.

**Dataset licence:** [Insert verified licence and commercial-use permissions after checking the original dataset terms.]

### Personal Recordings

We will additionally collect our own smartphone accelerometer recordings using the free phyphox application.

Each activity will be recorded for approximately one minute:

- Walking
- Sitting
- Standing

These recordings will be used for additional testing and comparison against the model's predictions.

Personal recordings will remain private, will not be uploaded to GitHub and will be deleted after the review.

## 4. Methodology

The project follows a systematic machine learning pipeline.

### Step 1: Data Loading and Cleaning
- Load the WISDM v1.1 raw dataset.
- Remove trailing semicolons.
- Identify and remove malformed rows.
- Record the number of removed rows.
- Retain the selected activities.

### Step 2: Exploratory Data Analysis
- Count readings per activity.
- Count readings per participant.
- Examine class distribution.
- Visualise acceleration patterns across X, Y and Z axes.
- Identify class imbalance.

### Step 3: Window Segmentation

Continuous sensor readings are divided into smaller, fixed-length windows.

The initial experiment uses:

- Window length: 3 seconds
- Sampling frequency: 20 readings/second
- Readings per window: 60
- Window overlap: 50%
- Step size: 1.5 seconds

Every window must contain readings from only one participant and one activity.

### Step 4: Feature Extraction

Each window is converted into numerical features.

For each acceleration axis (X, Y, Z), we calculate:

- Mean
- Standard deviation
- Minimum
- Maximum
- Range

We also calculate the mean and standard deviation of the overall acceleration magnitude:

Magnitude = √(X² + Y² + Z²)

This produces approximately 17 features per window.

### Step 5: Model Training

Two classification algorithms will be implemented:

1. Random Forest Classifier (100 trees)
2. Decision Tree Classifier

Their performance will be compared using the same evaluation strategy.

### Step 6: Fair Model Evaluation

To evaluate generalisation to unseen people:

- Use GroupShuffleSplit.
- Keep 8 of the 36 participants aside for testing.
- Ensure that no readings from held-out participants appear in training.
- Evaluate predictions on the held-out participants.

We will also perform a random row-based split for comparison and explain why its results can be misleading.

### Step 7: Window-Length Experiment

The experiment will be repeated using five different window lengths:

| Window length | Readings at 20 Hz |
|---|---:|
| 1 second | 20 |
| 2 seconds | 40 |
| 3 seconds | 60 |
| 5 seconds | 100 |
| 10 seconds | 200 |

The resulting accuracies will be compared to determine the shortest useful window.

### Step 8: Personal Recording Evaluation

Our own phyphox recordings will be:

- Resampled to 20 readings per second.
- Checked for axis alignment with WISDM.
- Segmented into windows.
- Processed using the selected feature extraction method.
- Evaluated using the best trained model.

Predictions will be compared with the actual activities, and incorrect predictions will be investigated.

## 5. Repository Structure

```text
nudgifi-task1-ba-g1/
│
├── data/
│
├── notebooks/
│
├── results/
│
├── README.md
├── requirements.txt
├── .gitignore
├── LICENSE
└── summary.pdf
```

**Note:** Personal recordings and downloaded raw datasets are excluded from the repository.

## 6. Evaluation Metrics

The following evaluation methods will be used:

- Overall accuracy
- Precision
- Recall
- F1-score
- Classification report
- Confusion matrix

Special attention will be given to individual activity performance because the dataset contains unequal numbers of readings across activities.

## 7. Expected Deliverables

The repository will contain:

| Deliverable | Description |
|---|---|
| `results/accuracy_vs_seconds.png` | Window length versus held-out accuracy |
| `results/confusion_matrix.png` | Confusion matrix for the selected window length |
| `results/own_recordings.csv` | Actual and predicted activities for personal recording windows |
| `summary.pdf` | One-page project summary |
| `README.md` | Project documentation and execution instructions |

## 8. Team Members and Responsibilities

| Member | Responsibility |
|---|---|
| Brij Patel | Team Lead, Model Ownership, Project Coordination and README |
| Tatapudi Madhu Sarvani | Dataset Loading and Cleaning |
| Anshu Raj | Window-Length Experiment |
| Keerthika Chalavadi | Fair Evaluation and Confusion Matrix |
| Mohamed Magdi | Personal Recordings and Dataset Summary |

## 9. Technologies Used

- **Programming Language:** Python
- **Data Processing:** Pandas, NumPy
- **Data Visualisation:** Matplotlib
- **Machine Learning:** Scikit-learn
- **Development Environment:** Jupyter Notebook
- **Sensor Data Collection:** phyphox
- **Version Control:** Git and GitHub

## 10. How to Run

### Prerequisites

- Python 3.x
- Git
- Jupyter Notebook

### Installation

Clone the repository:

```bash
git clone https://github.com/brij-ptl/nudgifi-task1-ba-g1
```

Navigate into the project:

```bash
cd nudgifi-task1-ba-g1
```

Install dependencies:

```bash
pip install -r requirements.txt
```

### Execution

1. Download the WISDM v1.1 dataset using the provided download instructions.
2. Run the notebooks in numerical order.
3. Complete data cleaning and exploratory analysis.
4. Perform window segmentation and feature extraction.
5. Train the classification models.
6. Evaluate using the person-independent split.
7. Run the window-length experiments.
8. Test the selected model on personal recordings.

## 11. AI Use

AI tools may be used to assist with coding, debugging, understanding concepts and analysing results.

The team will document the tools used and their respective contributions.

All generated code and results will be independently reviewed, executed and verified by the team. No unverified results will be reported.

## 12. Privacy and Data Handling

- Only smartphone motion sensors will be used for personal recordings.
- No location, microphone or camera data will be collected.
- Personal recordings will be shared only within the group.
- Personal recordings will never be uploaded to GitHub or external AI tools.
- Personal recordings will be deleted after the review.

---

**Programme:** NudgiFi Next Builders  
**Project:** Behaviour AI – Group 1  
**Task:** Task 1 – How Few Seconds Are Enough?  
**Submission Deadline:** 10 January 2027, 11:59 PM IST

*This README will be updated as experiments are completed and verified results become available.*