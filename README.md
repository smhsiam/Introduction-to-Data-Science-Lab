# Introduction to Data Science Lab

Lab exercises, practice code, and notes for **Introduction to Data Science**.

## About This Repository

This repository contains the lab work from each lecture of the course. Every lecture has its own Jupyter notebook with step by step code that follows the lecture slides. The work covers data collection, cleaning, exploration, visualization, and basic analysis using Python.

## Lecture Topics

| Lecture | Topic | Notebook |
|---|---|---|
| 01 | Foundations of Data Science | Environment setup |
| 02 | Python for Data Science | Lecture2.ipynb |
| 03 | Data Acquisition and Wrangling | Lecture3.ipynb |
| 04 | Data Cleaning and Preprocessing | Lecture4.ipynb |
| 05 | Exploratory Data Analysis | Lecture5.ipynb |
| 08 | Hypothesis Testing and Inference | Lecture8.ipynb |

More lectures will be added as the course goes on.

## What Each Lab Covers

**Lecture 02:** Python basics, NumPy arrays, slicing, broadcasting, Pandas loading, filtering, and groupby.

**Lecture 03:** Reading CSV, Excel, JSON, and SQL data. Merging tables with inner and left joins. Combining files with concat. Reshaping with melt.

**Lecture 04:** Finding missing values and duplicates, standardizing text, detecting outliers with the IQR rule, one hot encoding, and scaling.

**Lecture 05:** Summary statistics, distributions, correlation matrix, and comparing groups.

**Lecture 08:** t-test, chi-square test, ANOVA, and A/B testing.

## Tools Used

* Python 3
* Jupyter Notebook and Google Colab
* NumPy
* Pandas
* Matplotlib
* Seaborn
* SciPy
* Statsmodels
* scikit-learn
* Git and GitHub

## Project Structure

```
Introduction-to-Data-Science-Lab
├── .gitignore
├── README.md
├── Lecture2.ipynb
├── Lecture3.ipynb
├── Lecture4.ipynb
├── Lecture5.ipynb
└── Lecture8.ipynb
```

## How to Run

### Option 1: Google Colab (recommended)

1. Open the notebook file in this repository on GitHub.
2. Click the Open in Colab badge at the top of the notebook, or go to colab.research.google.com, choose File, then Open notebook, then the GitHub tab.
3. Run the cells one by one with Shift + Enter.

All required libraries are already installed in Colab.

### Option 2: Run on your own computer

Clone the repository:

```
git clone https://github.com/smhsiam/Introduction-to-Data-Science-Lab.git
cd Introduction-to-Data-Science-Lab
```

Create and activate a virtual environment:

```
python -m venv .venv
source .venv/Scripts/activate
```

On Linux or macOS, use this activation command instead:

```
source .venv/bin/activate
```

Install the packages:

```
python -m pip install pandas numpy matplotlib seaborn scipy scikit-learn statsmodels ipykernel
```

Open the notebook in VS Code or Jupyter and select the `.venv` kernel.

## Notes

* Each notebook creates its own sample data, so no extra files need to be downloaded.
* Raw data is never edited by hand. Cleaned data is saved under a new name.
* Sample data in the labs is illustrative and taken from the lecture slides.

## Author

**MD. Huzaifa Orfa Siam Uddin**
GitHub: [smhsiam](https://github.com/smhsiam)
