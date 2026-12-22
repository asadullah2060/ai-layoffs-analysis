# AI Layoffs Analysis (2023-2026)

A data preparation and exploratory analysis project in Python (pandas, seaborn, Jupyter Lab). I cleaned the AI Layoffs Register, explored it with statistics and graphs, and answered 5 questions about the AI-linked layoff events it records. The notebook also explains what the data **cannot** tell us.

![Layoff events recorded per year](images/layoffs-per-year.png)

## Dataset

**AI Layoffs Register**, snapshot of December 14, 2026 (`ai-layoffs-register.csv`).

- 422 rows and 24 columns: 390 job cuts and 32 workforce statements. The cuts are at 325 different companies.
- Events dated February 2023 to December 9, 2026.
- Source: AI Layoffs Index, AI Layoffs Register, December 14, 2026 snapshot, methodology v1.36, ailayoffs.org. Used under its attribution licence. The source materials behind each row keep their own rights.

Each row is one **event**, so one company can appear more than once. The notebook explains every column it uses (for example `Roles counted`, `Attribution`, `Evidence tier`, `Execution`) where it first appears.

## Questions and findings

### Q1. How many AI-linked layoff events were recorded each year, and how many roles were confirmed or only reported?

- The register records **12** events in 2023, **29** in 2024, **80** in 2025 and **269** in 2026 (up to December 9).
- Confirmed roles (`Roles counted`, the employer's own number put down to AI) are only available for 116 events. Roles that were only reported are larger every year, about 2 to 9 times.
- Between 65% and 83% of each year's events (even 2023's) were added to the file after 2026-09-16, so the yearly counts also depend on how the register was built. The data cannot show if this is a real increase.

![Roles confirmed vs only reported per year](images/roles-confirmed-vs-reported.png)

### Q2. In which countries and sectors were the events recorded?

- The **United States** has 168 events (43%), then Israel (31) and the United Kingdom (26). Events that list several countries are kept as "Multiple countries" (8), instead of picking the first country.
- The sector labels listed most often are Software (32), Banking (28), Telecom (19) and Fintech (18). An event with several labels is counted under each one, and the labels were not grouped further, so the counts show how often a label is listed, not the size of a sector.

![Top 10 countries](images/top-countries.png)

![Top 10 sector labels](images/top-sector-labels.png)

### Q3. Which job families are named most often?

- Software engineering and IT is named 105 times, then corporate functions (82) and sales and marketing (67). For 140 of the 390 events no job family is specified.
- I only count how often a family is named. The register gives one roles number per event, so roles cannot be shared between families without double counting.

![Job families named](images/job-families.png)

### Q4. Who says the layoff is linked to AI, and how well is it backed up?

- Two thirds of events (259 of 390) are `mixed` (the employer named AI among other reasons). Only 29 are `explicit` and 102 are `blamed` (linked to AI by others, with no AI reason from the employer).
- `explicit` events cut a median 22% of the workforce, against 11.8% for `mixed` and 9% for `blamed`, but only 21 `explicit` events have a percent, so this is only a hint.

![Attribution by evidence tier](images/attribution-by-evidence-tier.png)

![Percent of workforce by attribution](images/percent-by-attribution.png)

### Q5. How many cuts were really carried out?

- 190 events (49%) are `executed`, 134 (34%) are only `announced`, 56 are `partial`, 7 `unknown` and 3 `reversed`. So the roles numbers are not all jobs already lost.
- The register does not say if reversed cuts were rehired, or how soon.

![Events by execution status](images/execution-status.png)

## Other graphs

![Distribution of roles cut](images/roles-histogram.png)

![Distribution of percent of workforce cut](images/percent-histogram.png)

![Events by evidence tier](images/evidence-tier.png)

## What I did

- **Cleaning:** checked missing, duplicate and invalid values, converted dates, pulled the percent out of text with a loop, and kept the original `Sector` and `Country` columns while adding new label columns. Every rule is explained and shown in the notebook before it is applied.
- **Exploration:** `describe()`, sums and ranges, histograms and a count plot.
- **Questions:** grouping and counting with pandas, a line graph, bar charts, a boxplot and a cross-tab.

## What this data cannot tell

- **Whether AI changed layoff levels:** there is no baseline. The register starts in 2023 and only has AI-linked events, so I cannot compare with layoffs at the same companies before AI.
- **Rehiring:** only 3 events are marked reversed, with no dates.
- **Causes:** two thirds of the events are `mixed`, and the register says it cannot show how many jobs would have survived without AI.

## Limits

- Many events have no roles number or percent, so each result uses only the rows that have it.
- `Roles cut` mixes confirmed and only-reported numbers. It is used only for the histogram, and `Roles counted` is used when the question is about AI.
- Sector and job family counts are "times listed", so they add up to more than the number of events.
- `Main country` is the country the register lists, not always where each job was lost.

## Tools

Python, pandas, NumPy, Matplotlib, Seaborn, Jupyter Lab.

## How to run it

1. Install the libraries: `pip install -r requirements.txt`
2. Keep `ai-layoffs-register.csv` in the same folder as the notebook.
3. Run `jupyter lab` and open `AI Layoff Analysis-final.ipynb`.
