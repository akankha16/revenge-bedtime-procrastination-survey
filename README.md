# revenge-bedtime-procrastination-survey
Survey biostatistics and sleep-habits exploratory analysis of revenge bedtime procrastination across 52 respondents.
# Revenge Bedtime Procrastination & Sleep Habits Survey Analysis

An exploratory survey and biostatistical analysis examining revenge bedtime procrastination frequency, weekday sleep duration, morning restfulness, daytime "me time," and delay drivers across **52** valid survey respondents.

* **Context:** Health Journalism & Quantitative Survey Research Portfolio (MedBound Times)
* **Tools:** Python (`Pandas`, `NumPy`, `SciPy`, `Matplotlib`, `Seaborn`)

---

## Key Survey Findings (`n = 52`)

1. **Cohort Demographics:** `44.2%` ($n = 23/52$) of respondents are aged `18–24` and `44.2%` ($n = 23/52$) are aged `25–34`, with `73.1%` ($n = 38/52$) identifying as female and `25.0%` ($n = 13/52$) as male.
2. **Procrastination Frequency:** `36.5%` ($n = 19/52$, combining `Almost every day` and `- Almost every day`) report deliberately staying up past their intended bedtime almost every day, and `23.1%` ($n = 12/52$) report doing so `3–5 times a week` (`59.6%` at least three times weekly).
3. **Weekday Sleep Duration:** `34.6%` ($n = 18/52$) average `6–7 hours` of weekday sleep, `30.8%` ($n = 16/52$) average `5–6 hours`, `17.3%` ($n = 9/52$) average `7–8 hours`, `11.5%` ($n = 6/52$) sleep `Less than 5 hours`, and `5.8%` ($n = 3/52$) sleep `More than 8 hours`.
4. **Statistical Association:** A Chi-square contingency test across weekday sleep duration and procrastination frequency shows a statistically significant relationship ($\chi^2 = 37.598, \text{df} = 20, p = 0.0099$).

---

## Repository Contents

```text
├── revenge_bedtime_procrastination_analysis.ipynb   # Data cleaning, Chi-square test & visualizations
├── revenge_bedtime_procrastination_clean.csv      # Privacy-sanitized respondent dataset (n = 52)
└── README.md
