# Evaluating Continuous Comprehensive Evaluation (CCE) under NEP 2020

[![Research Platform](https://img.shields.io/badge/Platform-The%20LokLens-8c3839)](https://github.com/manasa-m-23/TheLokLens.github.io)
[![Python](https://img.shields.io/badge/Python-3.x-3776AB?logo=python&logoColor=white)](CCE_NE%E2%80%8BP_2020_Statistical_Analysis.ipynb)
[![Report](https://img.shields.io/badge/Report-PDF-2b4743)](CCE%20.pdf)
[![Year](https://img.shields.io/badge/Published-2026-lightgrey)](#9-research-and-publication)

### A Quantitative Study of Administrative Burden, Teaching Quality, and Student Learning Outcomes

> **Quick Links:** [Read the Full Paper (PDF)](CCE%20.pdf) · [Open the Statistical Analysis Notebook](CCE_NE%E2%80%8BP_2020_Statistical_Analysis.ipynb)

| Attribute | Details |
| :--- | :--- |
| **Research Platform** | The LokLens |
| **Study Area** | Mangaluru, Karnataka, India |
| **Research Design** | Quantitative, Cross-sectional, and Exploratory |
| **Sample Size** | 56 teacher-submitted responses (32 Government, 24 Private) |
| **Tools** | Python, Google Colab, Pandas, NumPy, SciPy, Matplotlib, Statsmodels |

---

## 1. Project Overview

This research examines the implementation of **Continuous Comprehensive Evaluation (CCE)** in the context of the assessment reforms envisaged under India's **National Education Policy (NEP) 2020**.

Although CCE predates NEP 2020, its principles of continuous assessment, formative feedback, and holistic evaluation remain central to the policy's broader educational objectives. Using primary survey data collected from teachers in government and private schools in Mangaluru, Karnataka, this study investigates whether the administrative responsibilities associated with CCE implementation are linked to teachers' perceived teaching quality and selected student learning indicators, and examines differences across school types.

---

## 2. Research Objectives

- Examine the **administrative burden** associated with CCE implementation.
- Investigate the relationship between **administrative burden** and **perceived teaching quality**.
- Compare administrative burden and teaching quality between **government and private schools**.
- Examine associations between teacher-reported measures and **selected student learning indicators**.
- Explore differences in **teachers' perceptions of CCE** across school types.

---

## 3. Dataset

The final dataset consists of **56 teacher-submitted responses**:

| School Type | Responses | Share |
| :--- | :---: | :---: |
| Government | 32 | 57.1% |
| Private | 24 | 42.9% |
| **Total** | **56** | **100%** |

**Questionnaire Instruments:**
- **Administrative Burden Scale:** 5 Likert-scale items
- **Teaching Quality Scale:** 7 Likert-scale items
- Reported average student score categories
- Reported student pass-percentage categories
- Continuing learning difficulties
- Teachers' perceptions of CCE

> **Data Privacy:** Raw individual survey responses are not published in this public repository. All analysis is documented using aggregate statistics and reproducible code to protect respondent privacy.

---

## 4. Methodology & Statistical Techniques

All analyses were conducted in Python using Google Colab. HC3 heteroscedasticity-consistent standard errors were applied in the multiple linear regression model.

| Technique | Purpose |
| :--- | :--- |
| **Descriptive statistics** | Examine distributions and summary measures |
| **Cronbach's alpha** | Assess internal consistency of questionnaire scales |
| **Mann–Whitney U test** | Compare government and private school responses |
| **Spearman's rank correlation** | Examine monotonic associations between variables |
| **Multiple linear regression (HC3)** | Model teaching quality against administrative burden while controlling for school type |
| **Chi-square test** | Examine the association between school type and CCE perceptions |
| **Monte Carlo simulation (100,000 runs)** | Validate the chi-square association using fixed-margin simulated contingency tables |

---

## 5. Key Findings

### 5.1 Scale Descriptive Statistics & Reliability

| Measure | Mean (out of 5) | Cronbach's Alpha |
| :--- | :---: | :---: |
| **Administrative Burden** | 3.80 / 5 | 0.927 |
| **Teaching Quality** | 3.13 / 5 | 0.887 |

### 5.2 Administrative Burden and Teaching Quality
A statistically significant **negative association** was identified between administrative burden and perceived teaching quality:
- **Spearman's $\rho$:** `-0.586` (`p = 0.000002`)
- **Multiple Linear Regression (HC3):** Administrative Burden coefficient = `-0.419` (`p = 0.001`, `R² = 0.451`)

### 5.3 Government vs. Private School Comparison
- Government-school respondents reported **higher administrative burden** and **lower perceived teaching quality** than private-school respondents.
- **Mann–Whitney U tests** confirmed statistically significant differences in both measures (`p < 0.001`).

### 5.4 Student Learning Indicators
- **Administrative burden vs. reported pass-percentage categories:** negative association (`rho = -0.451`, `p = 0.0005`)
- **Teaching quality vs. reported pass-percentage categories:** positive association (`rho = 0.403`, `p = 0.0021`)
- **Teaching quality vs. reported learning difficulties:** negative association (`rho = -0.481`, `p = 0.0002`)

*(Note: These results reflect associations based on teacher-reported indicators, not independently verified student-level outcomes.)*

### 5.5 Perceptions of CCE
A corrected fixed-margin Monte Carlo chi-square test (100,000 simulations; `n = 55` after excluding one ambiguous response) found a statistically significant association between school type and teachers' perceptions of CCE:
- **Chi-square statistic:** `11.7377`
- **Monte Carlo p-value:** `0.0045`

---

## 6. Research Limitations

- The sample consists of **56 teacher-submitted responses** from a single geographical area (Mangaluru, Karnataka).
- Unique teacher identifiers were not collected; multiple responses from the same teacher cannot be ruled out.
- Analyses treated responses as independent observations; school-level clustering may affect statistical significance.
- Student performance indicators were collected in categorical ranges rather than exact student-level scores.
- The cross-sectional design cannot establish causality.
- Findings are exploratory and should not be generalized to all schools across India.

---

## 7. Repository Structure

```text
CCE-NEP-2020-Policy-Analysis/
├── CCE .pdf                                  # Full published research paper
├── CCE_NE​P_2020_Statistical_Analysis.ipynb   # Python statistical analysis notebook
└── README.md                                 # Study overview, methodology & findings
```

---

## 8. Technologies Used

`Python` · `Google Colab` · `Pandas` · `NumPy` · `SciPy` · `Matplotlib` · `Statsmodels`

---

## 9. Research and Publication

This study is undertaken and published under **The LokLens**, an independent research and publication platform focusing on original research, technology policy, legal developments, and public policy analysis.

- **Publisher:** The LokLens
- **Publication Year:** 2026

---

## 10. Copyright

Copyright © 2026 **The LokLens**. All Rights Reserved.

The research documentation and original analytical work are published under The LokLens. Reproduction or redistribution should acknowledge the original publication and comply with applicable copyright and licensing terms. This repository documents an exploratory empirical study; reported findings should be interpreted within the stated methodological and data limitations.
