# Finding Donors for CharityML

## 📌 Project Overview
This project predicts whether an individual's income exceeds $50,000 per year using 1994 US Census data. This allows CharityML to better target their fundraising efforts.

* **Dataset Size**: 45k+ rows | 14 columns
* **Goal**: Selection of Machine Learning Model

## 🛠 Tech Stack
*   **🐍 Language**: Python 3.9
*   **📊 Data Manipulation**: `Pandas 1.5.3`, `NumPy 1.26.4`
*   **📈 Visualization**: `Matplotlib 3.9.2`
*   **📓 Environment**: Anaconda / Jupyter Notebook
*   **🤖 ML Library**: `Scikit-Learn 1.5.1`


## 📁 Project Structure
*   **`data/raw/`**: Original dataset (`census.csv`).
*   **`source/`**: Auxiliary Python scripts (`visuals.py`).
*   **`notebooks/`**: Main analysis and model development (`finding_donors.ipynb`).
*   **`environment.yml` / `requirements.txt`**: Dependency files for environment setup.

## 📝 Summary of Findings

| Model | Accuracy | F-score |
| :--- | :---: | :---: |
| **Naive Predictor** | 0.25 | 0.29 |
| **AdaBoost (Unoptimized)** | 0.86 | 0.72 |
| **AdaBoost (Optimized)** | **0.87** | **0.74** |
| **AdaBoost (Feature Selection)** | 0.86 | 0.73 |

*   **Preprocessing**: Log transformation for `capital-gain`/`loss`, MinMax scaling for numericals, and One-hot encoding for categorical data.


## 🚀 Setup & Installation

### Option 1: Using Conda (Recommended)
```bash
conda env create -f environment.yml
conda activate udacity_ml-tf_supervized
````

### Option 2: Using Pip
````bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
````
