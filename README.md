# Statistics with Python

An educational collection of statistical computing exercises and small data-analysis projects implemented with Python and Jupyter notebooks.

## Contents

### Core notebooks

| Notebook | Topics |
|---|---|
| [01 · Descriptive statistics](notebooks/01_descriptive_statistics.ipynb) | DataFrames, mean, median, mode, NumPy |
| [02 · Dispersion and shape](notebooks/02_measures_of_dispersion.ipynb) | Range, IQR, variance, standard deviation, CV, skewness, kurtosis |
| [03 · Data visualization](notebooks/03_data_visualization.ipynb) | Bar, line, scatter, histogram and box plots |
| [04 · Probability](notebooks/04_probability_distributions.ipynb) | Empirical probability, binomial, Poisson, normal distribution |
| [05 · Correlation and regression](notebooks/05_correlation_and_regression.ipynb) | Pearson, Spearman, least squares, scikit-learn |
| [06 · Hypothesis testing](notebooks/06_hypothesis_testing.ipynb) | Two-sided z-tests, t-tests, normal Q–Q plot |
| [07 · Sampling and CLT](notebooks/07_sampling_and_clt.ipynb) | Random sampling, central limit theorem, standard error |

### Applied projects

| Project | Dataset / objective |
|---|---|
| [Student performance analysis](projects/01_student_performance_analysis.ipynb) | Synthetic student marks, grades and pass/fail |
| [House price prediction](projects/02_house_price_prediction.ipynb) | Synthetic price data; train/test linear regression and metrics |
| [Weather data analysis](projects/03_weather_data_analysis.ipynb) | Illustrative 12-month temperature, rainfall and humidity analysis |

All examples use illustrative or synthetic data. The projects are educational demonstrations, not production models or verified real-world analyses. Each notebook contains explanations, code and saved outputs; the random examples use fixed seeds.

## Technology stack

Python 3, NumPy, Pandas, SciPy, Matplotlib, Seaborn, scikit-learn, Jupyter Notebook.

## Run locally

Python 3.12 recommended (the core Python and library versions were verified on Python 3.12).

1. Clone the repository:

   ```bash
   git clone https://github.com/triyesh200/statistics-with-python.git
   cd statistics-with-python
   ```

2. Create a virtual environment:

   ```bash
   python -m venv .venv
   ```

   Windows PowerShell: ` .venv\Scripts\Activate.ps1 `  
   macOS/Linux: `source .venv/bin/activate`

3. Install the requirements:

   ```bash
   python -m pip install -r requirements.txt
   ```

4. Start Jupyter:

   ```bash
   jupyter notebook
   ```

5. Open a notebook and select **Restart Kernel and Run All Cells**. Run any notebook independently; no external CSV files are required.

## Author

P Triyesh Patro — B.Tech Artificial Intelligence & Data Science, Parul University.

[GitHub profile](https://github.com/triyesh200)
