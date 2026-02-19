# 🐘 Analyzing Zoo Animal Lifespan: A Comparative Study Using Chi-Square Analysis

> **MSDA Capstone Project** | Western Governors University  
> **Author:** Fahim A. Akbar | Student ID: 001434895  
> **Program:** Master of Science in Data Analytics  
> **Mentor:** Mandy Rasmuson  
> **Completed:** January 2021

---

## Table of Contents

- [Project Overview](#project-overview)
- [Research Question & Hypotheses](#research-question--hypotheses)
- [Data Source](#data-source)
- [Methods & Tools](#methods--tools)
- [Results & Findings](#results--findings)
- [Limitations](#limitations)
- [How to Run the Code](#how-to-run-the-code)
- [References](#references)

---

## Project Overview

This project investigates whether statistically significant gender-based differences exist in the lifespan expectancies of zoo animals across North American zoos. The study focuses specifically on species with a median lifespan expectancy (MLE) exceeding 30 years, a threshold chosen to explore the complex biological and environmental factors that drive long-term animal longevity.

The practical motivation behind this research is to inform zoo husbandry and conservation strategies. Long-lived species such as elephants and gorillas require substantial resources over extended periods, and understanding gender-specific patterns in longevity can help zoos tailor housing, nutrition, and medical care accordingly.

---

## Research Question & Hypotheses

**Research Question:**  
*Do significant gender-based differences exist among the life expectancies of North American zoo animals with median lifespan expectancies above 30 years?*

**Null Hypothesis (H₀):**  
There are no significant differences in lifespan estimates between male and female zoo animals for species living beyond 30 years.

**Alternate Hypothesis (H₁):**  
There are significant gender-based differences in lifespan estimates among zoo animals for species living beyond 30 years.

---

## Data Source

| Field | Details |
|---|---|
| **Dataset** | AZA_MLE_Jul2018.csv |
| **Source** | Che-Castaldo, J. (2019). figshare. |
| **DOI** | https://doi.org/10.6084/m9.figshare.7539968.v1 |
| **Scope** | 330 species across North American zoos and aquariums |
| **Key Variables** | Species common name, scientific name, taxon class, gender-specific sample sizes, male/female median lifespan expectancies (MLE), and 95% confidence intervals (CI) |
| **Funding** | Institute of Museum and Library Services |

The dataset was saved locally as `animal_lifespan_data.csv` for use in this analysis.

**Advantages:** The studbook data is meticulously maintained and covers a wide range of species, providing a reliable and validated foundation for analysis.  
**Limitations:** The dataset reflects 2018 North American zoo data only and does not include wild population comparisons. See the [Limitations](#limitations) section for more detail.

---

## Methods & Tools

### Language & Environment
- **Python 3** in a **Jupyter Notebook** environment

### Libraries Used

| Library | Purpose |
|---|---|
| `pandas` | Data loading, inspection, filtering, and preprocessing |
| `scipy.stats` (`chi2_contingency`) | Chi-square tests of independence |
| `matplotlib` | Data visualization |
| `seaborn` | Statistical data visualization |
| `scikit-learn` | Supporting statistical utilities |

### Analytical Approach

**Chi-square tests of independence** were selected due to the categorical nature of the data — specifically the need to compare gender-based lifespan estimates across species. The analysis followed these steps:

1. **Data Loading:** The dataset was imported into a Jupyter Notebook using `pandas`.
2. **Data Inspection:** The dataset was checked for missing values and duplicate entries.
3. **Filtering:** Species with an overall MLE ≤ 30 years were excluded. Target variables (Overall MLE, Male MLE, Female MLE) were confirmed to have no missing values in the filtered subset.
4. **Chi-square Testing:** `chi2_contingency` from `scipy.stats` was applied to each species in the filtered dataset to test for significant gender-based differences in lifespan.
5. **Significance Threshold:** A p-value threshold of **α = 0.05** was used to determine statistical significance, chosen over 0.10 to ensure higher precision and reliability in results.

---

## 🐘 Results & Findings

Of all species with a median lifespan expectancy above 30 years, **two species showed statistically significant gender-based differences in lifespan:**

| Species | Finding |
|---|---|
| **African Elephant** (*Loxodonta africana*) | Significant difference detected (p < 0.05); male elephants have substantially lower lifespan expectancies than females |
| **Asian Elephant** (*Elephas maximus*) | Significant difference detected (p < 0.05); same pattern of lower male longevity observed |

In both elephant species, the disparity between male and female lifespan expectancies is notably large, with males consistently showing lower MLEs. No other species in the filtered dataset produced statistically significant results.

### Implications

These findings have direct practical applications for zoo management and conservation:

- **Targeted husbandry:** Zoos can use these results to develop gender-specific care protocols for elephants, including tailored nutrition, healthcare, and social environment design.
- **Conservation value:** As endangered species threatened by poaching and habitat destruction, improving captive elephant welfare and longevity directly supports broader conservation goals.
- **Exhibit redesign:** Results suggest that further research into why wild elephants tend to outlive captive ones could inform exhibit design improvements that better replicate conditions favorable to longevity.

---

## Limitations

- **No wild population benchmark:** The dataset does not include wild MLE data, preventing a direct comparison between zoo and wild lifespans. Research indicates that some long-lived species, including elephants, may actually fare worse in captivity than in the wild (Clubb et al., 2008).
- **Geographic and temporal scope:** The dataset covers only North American zoos and reflects conditions as of 2018. Post-2018 events such as the COVID-19 pandemic introduced new stressors for zoos (supply chain issues, reduced attendance, animal infections), though these are unlikely to significantly alter long-term lifespan data.
- **Independence assumption:** `chi2_contingency` assumes independence between categorical variables. While gender-based MLE values are treated as independent in this analysis, real-world dependencies between variables could theoretically affect results.

---

## How to Run the Code

### Prerequisites

Ensure you have Python 3 and the following packages installed:

```bash
pip install pandas scipy matplotlib seaborn scikit-learn jupyter
```

### Setup

1. **Clone this repository:**
   ```bash
   git clone https://github.com/your-username/your-repo-name.git
   cd your-repo-name
   ```

2. **Add the dataset:**  
   Download `AZA_MLE_Jul2018.csv` from [figshare](https://doi.org/10.6084/m9.figshare.7539968.v1) and save it in the project directory as:
   ```
   animal_lifespan_data.csv
   ```

3. **Launch Jupyter Notebook:**
   ```bash
   jupyter notebook
   ```

4. **Open the analysis notebook** and run all cells in order.

### Key Steps in the Notebook

- Load and inspect the dataset using `pandas`
- Filter for species with MLE > 30 years
- Run `chi2_contingency` tests for each qualifying species
- Review p-values against the α = 0.05 significance threshold

---

## References

Che-Castaldo, J. (2019). *AZA_MLE_Jul2018.csv*. figshare. Dataset. https://doi.org/10.6084/m9.figshare.7539968.v1

Clubb, R., Rowcliffe, M., Lee, P., Mar, K. U., Moss, C., & Mason, G. J. (2008). Compromised survivorship in zoo elephants. *Science, 322*(5908).

Riddle, H., Schulte, B. A., Desai, A., & van der Meer, L. (2010). Elephants — a conservation overview. *Journal of Threatened Taxa, 2*(1).

Williams, E., Carter, A., Rendle, J., Fontani, S., Walsh, N. D., Armstrong, S., ... & Ward, S. J. (2022). The impact of COVID-19 zoo closures on behavioural and physiological parameters of welfare in primates. *Animals, 12*(13), 1622.

### Third-Party Code References

- [pandas categorical data](https://pandas.pydata.org/docs/user_guide/categorical.html)
- [pandas integer NA](https://pandas.pydata.org/pandas-docs/stable/user_guide/integer_na.html)
- [scipy chi2_contingency docs](https://docs.scipy.org/doc/scipy/reference/generated/scipy.stats.chi2_contingency.html)
- [GeeksforGeeks: pandas Series.tolist()](https://www.geeksforgeeks.org/python-pandas-series-tolist/)
- [Kaggle: Chi-square test of independence](https://www.kaggle.com/code/kuldeepnpatel/chi-square-test-of-independence)
- [Kaggle: Python for Data — Chi-squared tests](https://www.kaggle.com/code/hamelg/python-for-data-25-chi-squared-tests)
- [Kaggle: Chi-square test in Python](https://www.kaggle.com/code/omarayman/chi-square-test-in-python)
- [Kaggle: Smoking analysis chi-square](https://www.kaggle.com/code/sasakitetsuya/smoking-analysis-chi-square-test)
- [Kaggle: Heart disease EDA](https://www.kaggle.com/code/georgyzubkov/heart-disease-exploratory-data-analysis)
