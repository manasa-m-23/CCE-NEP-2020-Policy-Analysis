# CCE-NEP-2020-Policy-Analysis
A quantitative study examining the relationship between administrative burden, teaching quality and student learning outcomes in the context of CCE implementation under India's NEP 2020.
Evaluating Continuous Comprehensive Evaluation (CCE) under NEP 2020

A Quantitative Study of Administrative Burden, Teaching Quality and Student Learning Outcomes

Research Platform: The LokLens
Study Area: Mangaluru, Karnataka, India
Research Design: Quantitative, Cross-sectional and Exploratory
Sample: 56 teacher-submitted responses
Tools: Python, Google Colab, Pandas, NumPy, SciPy, Matplotlib and Statsmodels

1. Project Overview

This research examines the implementation of Continuous Comprehensive Evaluation (CCE) in the context of the assessment reforms envisaged under India's National Education Policy (NEP) 2020.

Although CCE predates NEP 2020, its principles of continuous assessment, formative feedback and holistic evaluation remain relevant to the policy's broader educational objectives.

The study investigates whether the administrative responsibilities associated with CCE implementation are associated with teachers' perceived teaching quality and selected student learning indicators. It also examines differences between government and private school responses.

The research is based on primary survey data collected from teachers working in government and private schools in Mangaluru, Karnataka.

2. Research Objectives

The study aims to:

Examine the administrative burden associated with CCE implementation.

Investigate the relationship between administrative burden and perceived teaching quality.

Compare administrative burden and teaching quality between government and private schools.

Examine associations between teacher-reported measures and selected student learning indicators.

Explore differences in teachers' perceptions of CCE across school types.

3. Dataset

The final dataset consists of 56 teacher-submitted responses:

School Type

Responses

Government

32

Private

24

Total

56

The questionnaire included:

Administrative Burden Scale: 5 Likert-scale items.

Teaching Quality Scale: 7 Likert-scale items.

Reported average student score categories.

Reported student pass-percentage categories.

Continuing learning difficulties.

Teachers' perceptions of CCE.

Data privacy: The original survey responses are not included in this public repository. The analysis is documented using aggregate findings to protect respondent privacy.

4. Methodology and Statistical Techniques

The analysis was conducted in Python using Google Colab.

The following statistical methods were employed:

Technique

Purpose

Descriptive statistics

Examine distributions and summary measures

Cronbach's alpha

Assess internal consistency of questionnaire scales

Mann–Whitney U test

Compare government and private school responses

Spearman's rank correlation

Examine associations between variables

Multiple linear regression

Examine administrative burden and teaching quality while accounting for school type

Chi-square test

Examine the association between school type and CCE perceptions

Monte Carlo simulation

Assess the chi-square association using fixed-margin simulated contingency tables

HC3 heteroscedasticity-consistent standard errors were used in the multiple linear regression model.

5. Key Findings

5.1 Scale Descriptive Statistics

Measure

Mean

Administrative Burden

3.80 / 5

Teaching Quality

3.13 / 5

Cronbach's alpha:

Administrative Burden: 0.927

Teaching Quality: 0.887

5.2 Administrative Burden and Teaching Quality

A negative association was identified between administrative burden and teaching quality:

Spearman's rho: −0.586

p-value: 0.000002

The multiple linear regression model reported:

Administrative Burden coefficient: −0.419

p-value: 0.001

R²: 0.451

5.3 Government and Private School Comparison

Government-school responses reported higher administrative burden and lower perceived teaching quality than private-school responses.

Mann–Whitney U tests indicated statistically significant differences in both measures (p < 0.001).

5.4 Student Learning Indicators

The analysis identified:

A negative association between administrative burden and reported pass-percentage categories (rho = −0.451, p = 0.0005).

A positive association between teaching quality and reported pass-percentage categories (rho = 0.403, p = 0.0021).

A negative association between teaching quality and reported learning difficulties (rho = −0.481, p = 0.0002).

These results represent associations based on teacher-reported data, not independently verified student-level outcomes.

5.5 Perceptions of CCE

A corrected fixed-margin Monte Carlo chi-square test, based on 100,000 simulations, identified a statistically significant association between school type and teachers' perceptions of CCE:

Chi-square statistic: 11.7377

Monte Carlo p-value: 0.0045

One ambiguous response was excluded from this comparison, leaving 55 observations.

6. Research Limitations

The findings should be interpreted in light of the following limitations:

The sample consists of 56 teacher-submitted responses from a limited geographical area.

Unique teacher identifiers were not collected. Multiple responses from the same teacher cannot therefore be ruled out.

The analyses treated responses as independent observations; potential clustering may affect statistical significance.

Student performance indicators were reported in ranges rather than exact student-level scores.

The cross-sectional design does not establish causal relationships.

The findings are exploratory and should not be generalised to all schools in India.

7. Repository Contents

The repository contains the Python-based statistical analysis notebook used for the research.

The notebook documents data preparation, scale construction, descriptive analysis, hypothesis testing, correlation analysis, regression and interpretation of findings.

8. Technologies Used

Python

Google Colab

Pandas

NumPy

SciPy

Matplotlib

Statsmodels

9. Research and Publication

This research is undertaken and published under The LokLens, an independent research and publication platform focusing on original research, technology policy, legal developments and public policy analysis.

Publisher: The LokLens
Publication Year: 2026

10. Copyright

Copyright © 2026 The LokLens. All Rights Reserved.

The research documentation and original analytical work are published under The LokLens. Reproduction or redistribution should acknowledge the original publication and comply with the applicable copyright and licensing terms.

This repository documents an exploratory empirical study. The reported findings should be interpreted within the stated methodological and data limitations.
