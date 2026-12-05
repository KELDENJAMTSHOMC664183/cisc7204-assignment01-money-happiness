# Money and Happiness in America: Income, Subjective Well-Being, and Economic Growth (1972–2024)

**Authors:** UN CHI KIT and Kelden Jamtsho, pair work  
**Course:** CISC7204 Data Science and Data Visualization, University of Macau, 2026/2027 Semester 1  
**Coursework:** Assignment 01 - Preliminary Project Proposal  
**Status:** Completed (October 2026)  
**Portfolio:** https://keldenjamtshomc664183.github.io/data-science-portfolio/

---

## 1. Problem & Research Question

Does money buy happiness, and does national economic growth make a society happier over time? 

This project investigates the relationship between economic resources and subjective well-being in the United States over a 52-year period (1972–2024). Specifically, it examines the **Easterlin Paradox**, the divergence between cross-sectional income-happiness gradients and long-run national trends.

### Research Question
> *In the United States of America, how is family income associated with self-reported happiness, and how has this relationship, and the national level of reported happiness, changed between 1972 and 2024 as the country became substantially richer?*

---

## 2. Dataset Source & Usage Permissions

This study combines individual-level survey data with macro-level national economic indicators:

### 1. General Social Survey (GSS)
* **Provider:** NORC at the University of Chicago
* **Coverage:** 35 survey waves (1972–2024), $N = 64,848$ usable respondents after validity filtering.
* **Key Variables:** `HAPPY` (self-reported happiness), `REALINC` (inflation-adjusted family income), `AGE`, `SEX`, `EDUC`.
* **Access & Permissions:** Publicly available for academic and research use. 
  * [GSS Data Download Page](https://gss.norc.org/Get-The-Data)
  * [GSS Cumulative Stata File](https://gss.norc.org/content/dam/gss/get-the-data/documents/stata/GSS_stata.zip)

### 2. World Bank GDP Per Capita
* **Provider:** World Bank Open Data
* **Indicator:** `NY.GDP.PCAP.KD` (GDP per capita in constant 2015 USD).
* **Coverage:** Annual series for the United States (1972–2024).
* **Access & Permissions:** Open data under the [Creative Commons Attribution 4.0 International License (CC-BY 4.0)](https://datacatalog.worldbank.org/public-licenses).
  * [World Bank Indicator Page](https://data.worldbank.org/indicator/NY.GDP.PCAP.KD?locations=US)
  * Direct API Endpoint: `https://api.worldbank.org/v2/country/USA/indicator/NY.GDP.PCAP.KD?format=json&per_page=1000&date=1972:2024`

---

## 3. Methods & Tools Used

### Tools & Libraries
* **Language:** Python 3.x
* **Data Processing:** `pandas`, `numpy`
* **Statistical Analysis:** `scipy.stats`, `statsmodels`, `scikit-learn` (OLS regression, Chi-Square tests, correlation analysis, hold-out check)
* **Visualization:** `matplotlib`, `seaborn`
* **Environment:** Jupyter Notebook

### Analytical Workflow
1. **Data Cleaning & Filtering:** Filtered raw GSS data for valid responses in `HAPPY` and `REALINC`. Recoded happiness into a 3-point ordinal scale ($1 = \text{not too happy}$, $2 = \text{pretty happy}$, $3 = \text{very happy}$).
2. **Income Normalization:** Because income deflators and survey bands vary across survey waves, family income (`REALINC`) was converted into **within-year income quintiles** (poorest, 2nd, middle, 4th, richest).
3. **Cross-Sectional Analysis:** Computed contingency tables, Chi-Square tests ($\chi^2$), Cramér's $V$, and Odds Ratios (OR) with $95\%$ Confidence Intervals ($95\%$ CI) to evaluate relative income differences. OLS regression was used to control for demographic factors (age, sex, education).
4. **Time-Series Analysis:** Tracked longitudinal changes in the share of "very happy" Americans against constant-dollar GDP per capita growth using Spearman rank correlation ($\rho$) and Kendall rank correlation ($\tau$).

---

## 4. Key Findings & Primary Limitation

### Key Findings
1. **Within-Year Income Gradient:** Within any given year, relative family income is strongly and positively associated with subjective happiness ($\chi^2(8) = 2861.3, p < 1 \times 10^{-300}$, Cramér's $V = 0.149$).
   * $39.7\%$ of respondents in the richest quintile report being "very happy," compared to only $20.7\%$ in the poorest quintile (Odds Ratio $= 2.52, 95\%$ CI $[2.39, 2.66]$).
2. **The Long-Run Paradox:** While real US GDP per capita grew **2.49×** (from $\approx \$26,799$ in 1972 to $\$66,857$ in 2024), the proportion of "very happy" Americans declined overall from $30.3\%$ to $19.8\%$.
   * A strong negative association exists between national GDP per capita growth and the percentage of "very happy" citizens (Spearman $\rho = -0.663, p < 0.0001$).
3. **Growing Income Divide:** The happiness gap between the top and bottom income quintiles has widened noticeably since the 2000s.

### Primary Limitation
* **Survey Mode Changes & Period Effects:** A major limitation is the GSS methodological shift in recent waves (2020–2024), transitioning from traditional face-to-face interviews to web and hybrid administration, alongside COVID-19 pandemic dislocations. These mode effects introduce potential measurement bias that may artificially accentuate the post-2020 decline in reported happiness independent of economic trends.

---

## 5. Visualizations

| Figure | What it shows |
|---|---|
| ![Income gradient](figures/f1_gradient.png) | **F1** - share "very happy" by within-year income quintile (the cross-sectional gradient) |
| ![Easterlin paradox](figures/f2_easterlin.png) | **F2** - real GDP per capita vs share "very happy", 1972-2024 (the long-run paradox) |
| ![Rich-poor gap](figures/f3_gap.png) | **F3** - the happiness gap between the richest and poorest quintiles, widening since the 2000s |
| ![Happiness composition](figures/f4_stack.png) | **F4** - composition of happiness answers by income quintile, 2024 |

---

## 6. Instructions for Running the Analysis

### Prerequisites
Python 3.10 or later. Install the dependencies from `requirements.txt`:

```bash
git clone https://github.com/KELDENJAMTSHOMC664183/cisc7204-assignment01-money-happiness.git
cd cisc7204-assignment01-money-happiness
python3 -m venv .venv
source .venv/bin/activate          # Windows: .venv\Scripts\activate
pip install -r requirements.txt
```

### Data
* The GSS single-year Stata files are cached in `data/gss_year/` (`GSS1972.dta` ... `GSS2024.dta`). If a file is missing, the notebook downloads that year's zip from NORC automatically and extracts it there.
* World Bank GDP per capita is cached in `data/worldbank_gdp_pc_usa.json`; if the file is absent the notebook fetches it from the World Bank API.

### Run
```bash
jupyter notebook analysis_notebook.ipynb
```
Choose **Kernel -> Restart & Run All**. The notebook reproduces the cleaning, statistical tests and the four figures in `figures/`.

---

## Repository Structure

```text
.
├── data/
│   ├── gss_year/               # cached GSS single-year Stata files (1972-2024)
│   └── worldbank_gdp_pc_usa.json
├── figures/                    # F1-F4 static figures (PNG)
├── analysis_notebook.ipynb     # main analysis notebook
├── requirements.txt            # Python dependencies
└── README.md
```
