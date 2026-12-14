# Applied Statistics Assessment
This repository contains my submission for the Applied Statistics Winter 26/27 assessment. The Jupyter notebook explores the classic Iris dataset using descriptive statistics, data visualisation, correlation analysis, t-tests, and one-way ANOVA.

The assessment is primarily implemented in [`problems.ipynb`](problems.ipynb). The repository uses the local [`Iris dataset`](data/irisdataset.txt) so that the notebook can run without a network connection.

## Repository contents
- `problems.ipynb` - the assessment notebook containing Problems 1-4
- `data/irisdataset.txt` - the Iris dataset used by the notebook
- `img/` - plots saved when the notebook is run
- `requirements.txt` - the Python packages needed to run the notebook
- `AGENTS.md` - guidance for using AI coding tools responsibly with this assessment
- `.gitignore` - files and folders that Git should not track

## Problems covered
1. Petal-length distributions for the full dataset and for each iris species
2. Pearson correlation between petal length and petal width
3. Pairwise independent-samples t-tests for petal length and petal width
4. One-way ANOVA comparing petal length and petal width across the species

## Requirements
- Python 3
- Jupyter Notebook
- NumPy
- Matplotlib
- SciPy

The packages used by the notebook are listed in `requirements.txt`.

## Setup
Clone the repository and enter it:

```bash
git clone https://github.com/cathalred88/Applied-Statistics.git
cd Applied-Statistics
```

Create and activate a virtual environment:

```bash
python -m venv .venv
source .venv/bin/activate
```

On Windows, activate the environment with:

```powershell
.venv\Scripts\Activate.ps1
```

Install the dependencies:

```bash
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
```

## Running the notebook
From the repository root, start Jupyter Notebook:

```bash
jupyter notebook problems.ipynb
```

For a clean run, restart the kernel and execute all cells in order from the top of the notebook. The notebook reads `data/irisdataset.txt` relative to the repository root, so keep the file in the `data/` folder unless the notebook path is updated accordingly.

## Data
The Iris dataset contains 150 observations of three species: `setosa`, `versicolor`, and `virginica`. It includes sepal length, sepal width, petal length, and petal width measurements.

## Output
The notebook produces histograms, normal distribution curves, scatter plots, regression lines, box plots, t-test results, and ANOVA results, with Markdown explanation throughout the workbook to serve as explanation of the code segments. 

*END* 
