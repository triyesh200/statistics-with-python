# Refactoring notes

The original combined notebook was reorganized into seven concept notebooks and three applied project notebooks. The source notebook is unchanged.

## Fixes and changes

- Replaced blocking input prompts with editable deterministic examples and corrected string-to-integer conversion.
- Preserved both independent unequal-length descriptive samples and reset mode frequency logic for each data set.
- Used a consistent no-repeated-mode convention and preserved tied repeated values.
- Corrected manual least-squares cross-product from addition to multiplication, and matched its result against scikit-learn.
- Fixed feature matrix naming, corrected the student project's stale DataFrame reference, and sorted held-out house-size values before plotting predicted lines.
- Reported the house-price evaluation metrics, correctly labeled the data as synthetic, and documented model limitations.
- Consolidated redundant chart and skewness exercises. Preserved the original weather data and clarified that correlation is not causation.
- Added seeds, explanations, test decisions, graph labels, and saved actual outputs.

## Verification

Executed every code cell in notebook order in a fresh Python namespace per notebook using the pinned core libraries. Captured actual stdout, displayed data and rendered PNG plots in the notebook format. This environment has no Jupyter kernel/server installed, so execution was verified with a Python cell runner rather than the Jupyter UI.

| Notebook | Code cells executed | Figures |
|---|---:|---:|
| notebooks/01_descriptive_statistics.ipynb | 10 | 0 |
| notebooks/02_measures_of_dispersion.ipynb | 6 | 3 |
| notebooks/03_data_visualization.ipynb | 6 | 5 |
| notebooks/04_probability_distributions.ipynb | 6 | 4 |
| notebooks/05_correlation_and_regression.ipynb | 6 | 4 |
| notebooks/06_hypothesis_testing.ipynb | 5 | 1 |
| notebooks/07_sampling_and_clt.ipynb | 5 | 1 |
| projects/01_student_performance_analysis.ipynb | 4 | 1 |
| projects/02_house_price_prediction.ipynb | 4 | 1 |
| projects/03_weather_data_analysis.ipynb | 5 | 3 |

**Total:** 57 code cells, 23 figures, 0 runtime warnings.
