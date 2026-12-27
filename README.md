<div align="center">

![CleanSight animated banner](assets/cleansight-banner.svg)

### A lightweight workspace for cleaner data and clearer insights

Import CSV files, diagnose data quality, apply cleaning operations, explore patterns, and export a cleaned dataset — directly in your browser.

> 🧹 **[🚀 LAUNCH CLEANSIGHT → https://ruhioki.github.io/Data-Cleaning-Visualization/](https://ruhioki.github.io/Data-Cleaning-Visualization/)**
>
> 🔗 **[View repository source code](https://github.com/ruhioki/Data-Cleaning-Visualization)**

[**Open the repository**](https://github.com/ruhioki/Data-Cleaning-Visualization) · [**View the application source**](index.html) · [**Deployment workflow**](.github/workflows/deploy-pages.yml)

</div>

---

## What you can do

| Inspect | Clean | Explore | Export |
| --- | --- | --- | --- |
| Preview, search, and sort rows | Handle missing values | Build charts from columns | Download cleaned CSV |
| Find duplicates and empty columns | Remove duplicate rows | Review descriptive statistics | Keep the original dataset intact |
| Check column types and completeness | Trim whitespace and normalize text | Flag potential numeric outliers | Undo recent transformations |

## Features

- **Bring your own data:** import a CSV with the file picker or drag and drop.
- **Try it immediately:** load the built-in sample dataset.
- **Review data quality:** identify missing cells, duplicate rows, empty columns, whitespace issues, and values that may not be numeric.
- **Clean with control:** replace missing values using mean, median, zero, most-common value, or a custom value; remove rows when appropriate; trim text; normalize case; and convert columns to numbers.
- **Stay reversible:** undo recent transformations or restore the original imported dataset.
- **Understand columns:** inspect detected type, completeness, and distinct-value count.
- **Visualize patterns:** create bar, line, pie, scatter, and histogram charts.
- **Summarize numeric data:** review count, mean, median, minimum, maximum, and standard deviation.
- **Investigate outliers:** flag potential numeric outliers with the 1.5 × IQR rule.
- **Export results:** download the cleaned dataset as CSV.
- **Use it on different screens:** responsive layout for desktop and mobile.

## Run locally

1. Download or clone this repository.
2. Open `index.html` in a modern browser.
3. Import a CSV or load the sample dataset.

No package installation, build step, API key, or external JavaScript library is required.

## GitHub Pages deployment

The repository includes a [GitHub Actions deployment workflow](.github/workflows/deploy-pages.yml). The hosted application link at the top of this README is the intended entry point. To inspect the latest deployment result, open the repository's **Actions** tab and review the most recent deployment run. If the app does not load, check that GitHub Pages is enabled and configured to use **GitHub Actions** under **Settings → Pages**.

## How the workflow works

1. **Inspect** the dataset dimensions, column types, missing data, duplicates, and formatting issues.
2. **Clean** only with the transformations you choose.
3. **Explore** the updated data with charts and descriptive statistics.
4. **Export** a separate CSV containing the cleaned result.

## Privacy and limitations

CSV data is processed locally in the browser; the application does not send dataset contents to an application backend. Type detection is heuristic, and outliers are flagged for review rather than automatically removed. Check each cleaning decision against the context and meaning of your dataset.

## Built with

- HTML
- CSS
- Vanilla JavaScript
- Native Canvas API for charts
- Browser File, Blob, and URL APIs for CSV import and export

## Repository structure

```text
.
├── index.html
├── README.md
├── assets/
│   └── cleansight-banner.svg
└── .github/
    └── workflows/
        └── deploy-pages.yml
```

---

<div align="center">

**CleanSight** · Inspect data carefully. Clean it confidently. Find the signal.

</div>
