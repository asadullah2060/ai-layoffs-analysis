# AI Layoffs Analysis (2023-2026)

A data preparation and exploratory analysis project in Python. I cleaned the AI Layoffs Register, explored it with statistics and graphs, and answered 4 questions about how AI-related layoffs changed over time.

![Layoffs per year](images/layoffs-per-year.png)

## Dataset

**AI Layoffs Register**, snapshot of December 14, 2026 (`ai-layoffs-register.csv`).
- 422 rows and 24 columns: 390 job cuts and 32 workforce statements at 341 employers.
- Events from February 2023 to December 2026.
- Source: AI Layoffs Index, AI Layoffs Register, December 14, 2026 snapshot, methodology v1.36, ailayoffs.org. Used under its attribution licence. The source materials behind each row keep their own rights.

## Questions I answered

1. How did the number of layoffs change over time?
2. Which countries and sectors have the most layoffs?
3. Which types of jobs are cut most often?
4. Do companies that clearly link layoffs to AI cut a bigger percent of their workforce?

## Key findings

- Layoffs grew from 12 in 2023 to 269 in 2026.
- The United States has about 44% of the layoffs. Banking, telecom and software are the top sectors.
- Software and IT jobs are named most often, so mostly office work is affected.
- Employers that explicitly say a cut is AI-related cut a median 22% of their workforce, compared with 9% to 12% for other groups. Only 21 cases have a percent, so this is a hint, not proof.

## What I did

- **Cleaning:** checked missing, duplicate and invalid values, converted dates, pulled the percent out of text with a loop, combined two roles columns, and simplified the sector and country columns.
- **Exploration:** mean, median, sum and range, histograms, a count plot and a scatter plot with a Spearman correlation.
- **Questions:** grouping and counting with pandas, with a line graph, bar charts and a boxplot.

## Limits

- Many layoffs have no roles number or no percent, so I only used the rows that have them.
- My `Roles cut` column mixes roles the register counts as AI cuts with roles it reports but does not count, so it shows roles reported, not roles lost because of AI.
- The register only tracks public information and cannot show how many jobs would have survived without AI.

## Tools

Python, pandas, NumPy, Matplotlib, Seaborn, Jupyter Lab.

## How to run it

1. Install the libraries: `pip install -r requirements.txt`
2. Keep `ai-layoffs-register.csv` in the same folder as the notebook.
3. Run `jupyter lab` and open `AI Layoff Analysis-final.ipynb`.
