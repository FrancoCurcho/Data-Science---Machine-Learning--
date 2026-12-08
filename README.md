# Applied Data Science & Machine Learning

**Franco Curcho · Biomedical Engineer · Graduate studies in Artificial Intelligence, University of Buenos Aires (UBA)**

Four Python case studies on a practical question: **can you trust the data and the reported model performance?** Start with the income study for an end-to-end evaluation or the salary audit for a short example of how to diagnose target leakage.

| Start here | What you'll find |
| --- | --- |
| [Income prediction and model audit](./04-income-prediction-audit/README.md) | Group-aware validation, an **18.45% lower held-out MAE** than a median baseline, and an analysis of where errors remained high. |
| [Salary model leakage audit](./01-model-interpretability/README.md) | SHAP and permutation importance helped uncover target leakage. Held-out R² fell from **0.948 to 0.368** once the leaked inputs were removed. |
| [Data quality and distribution shift](./02-data-quality-monitoring/README.md) | PSI and duplicate-sensitivity checks, plus a comparison of two anomaly detectors that agreed on just **36** flagged records. |
| [Exploratory analysis](./03-communities-crime-eda/README.md) | Data profiling and visualization for a historical dataset, with explicit limits on causal interpretation. |

The case studies are academic. Results are from the documented experiments, not production benchmarks. The notebooks are available in Spanish; the case summaries are in English.

## Featured Projects

### 01 · Salary Prediction — Explainability & Data Leakage Detection

[**Explore project**](./01-model-interpretability/README.md) · [View notebook](./01-model-interpretability/Actividad_1_Interpretabilidad_Modelos.ipynb)

**Challenge:** An apparently accurate salary prediction model can be misleading if its inputs include information unavailable at prediction time.

**Approach:** Data inspection, Random Forest regression, permutation feature importance, SHAP explanations, and retraining after removing salary-related leakage variables.

| Metric | Original model | Leakage-corrected model |
| --- | ---: | ---: |
| R² | **0.948** | **0.368** |
| MAE | $2,146 | $38,577 |
| RMSE | $15,091 | $52,595 |

![Salary prediction: model comparison](./01-model-interpretability/assets/model_comparison.png)

**Takeaway:** Removing leaking features dramatically reduces the reported model performance. Reliable evaluation matters more than an impressive but misleading score.

`Python` · `Pandas` · `Scikit-learn` · `SHAP` · `Model Evaluation`

---

### 02 · Data Quality, Distribution Shift & Anomaly Detection

[**Explore project**](./02-data-quality-monitoring/README.md) · [View notebook](./02-data-quality-monitoring/Actividad_2_Calidad_Drift_Anomalias.ipynb)

**Challenge:** Missing data, shifting distributions, and unusual records can affect the reliability of analytics and machine-learning systems.

**Approach:** Completeness and validity checks, Population Stability Index (PSI), Isolation Forest, Local Outlier Factor (LOF), and interpretation of flagged observations.

![Population Stability Index comparison](./02-data-quality-monitoring/assets/psi_comparison.png)

**Takeaway:** Demonstrates a structured process for monitoring datasets and investigating unusual observations without assuming every outlier is an error.

`Data Validation` · `PSI` · `Isolation Forest` · `LOF` · `Python`

---

### 03 · Communities and Crime — Exploratory Data Analysis

[**Explore project**](./03-communities-crime-eda/README.md) · [View notebook](./03-communities-crime-eda/Actividad_3_Communities_Crime.ipynb)

**Challenge:** Understand the distributions, data limitations, and relationships in socioeconomic and crime-related indicators.

**Approach:** Data preparation, descriptive statistics, distribution analysis, and visual exploration.

**Takeaway:** Illustrates how to transform a complex raw dataset into an interpretable exploratory study. Relationships found in observational data should not be interpreted as causal effects.

`Exploratory Data Analysis` · `Pandas` · `Statistics` · `Visualization`

---

### 04 · Income Prediction — Regression, Validation & Model Auditing

[**Explore project**](./04-income-prediction-audit/README.md) · [View notebook](./04-income-prediction-audit/Actividad_4_Ingresos_Leakage_Sesgos.ipynb)

**Challenge:** Build a regression model with defensible validation while evaluating more than overall predictive accuracy.

**Approach:** Missing-value imputation, Scikit-learn pipelines, target transformations, group-aware data splitting, cross-validation, baseline comparison, and subgroup error analysis.

| Model | Test MAE |
| --- | ---: |
| Median baseline | 35,940 |
| Selected regression model | **29,310** |

![Test MAE comparison](./04-income-prediction-audit/tp4_test_mae.png)

**Takeaway:** The selected model improves test MAE relative to the median baseline. The notebook also examines limitations and differences in prediction errors across demographic groups.

`Regression` · `Cross-Validation` · `Pipelines` · `Leakage Prevention` · `Model Auditing`

## Technical Toolkit

| Area | Tools and methods |
| --- | --- |
| **Programming** | Python, SQL |
| **Data analysis** | Pandas, NumPy, Matplotlib, Seaborn |
| **Machine learning** | Scikit-learn, regression, classification, Random Forest |
| **Interpretability** | SHAP, permutation feature importance |
| **Data quality** | Missing-value analysis, PSI, Isolation Forest, LOF |
| **Development** | Jupyter Notebook, Git, GitHub |

## Repository Structure

```text
Data-Science---Machine-Learning--/
├── README.md
├── 01-model-interpretability/
│   ├── README.md
│   ├── Actividad_1_Interpretabilidad_Modelos.ipynb
│   ├── ds_salaries.csv
│   └── assets/model_comparison.png
├── 02-data-quality-monitoring/
│   ├── README.md
│   ├── Actividad_2_Calidad_Drift_Anomalias.ipynb
│   ├── ds_salaries.csv
│   └── assets/psi_comparison.png
├── 03-communities-crime-eda/
│   ├── README.md
│   ├── Actividad_3_Communities_Crime.ipynb
│   ├── communities.data
│   └── communities.names
└── 04-income-prediction-audit/
    ├── README.md
    ├── Actividad_4_Ingresos_Leakage_Sesgos.ipynb
    ├── census_income.xlsx
    └── tp4_test_mae.png
```

## Getting Started

Clone the repository:

```bash
git clone https://github.com/FrancoCurcho/Data-Science---Machine-Learning--.git
cd Data-Science---Machine-Learning--
```

Create and activate a virtual environment:

```bash
python -m venv .venv
source .venv/bin/activate
```

On Windows PowerShell, activate with `.venv\Scripts\Activate.ps1` instead.

Install the main packages used in the notebooks:

```bash
python -m pip install numpy pandas matplotlib seaborn scikit-learn shap jupyter openpyxl threadpoolctl
```

Launch Jupyter:

```bash
jupyter notebook
```

Open each notebook from its own project folder so its relative data paths can resolve.

**Reproducibility note:** Package versions have not yet been pinned, and a complete clean-environment execution test has not been performed. Individual notebooks may need environment-specific adjustments; inspect their initial cells for data-path and package assumptions.

## More work

For deep learning and NLP, see my [English-to-Spanish translation and recurrent modeling projects](https://github.com/FrancoCurcho/Procesamiento-Natural-de-Lenguaje). I’m open to full-time roles and project-based collaborations in data, machine learning, and applied AI.

[GitHub profile](https://github.com/FrancoCurcho)
