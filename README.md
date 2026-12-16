# Global Climate Trends Analysis

**Python | Pandas | Matplotlib | Seaborn | Exploratory Data Analysis**

A team analysis of how temperature change, CO₂ emissions, and global sea level moved from 1993 to 2021 across 10 countries. Temperature change averaged from 0.47 °C (India) to 1.32 °C (Germany), and global mean sea level rose about 69 mm between 2000 and 2020.

![Average temperature change by country, 1993–2021](images/avg-temperature-change-by-country.png)

## Overview
- **Context:** CS176: Data Engineering in Python, team of 4, <!-- TODO: confirm month and year -->
- **Question:** How have temperature, CO₂ emissions, and sea level changed over time, and do the countries warming fastest match the countries emitting the most?
- **Countries:** United States, China, France, Italy, Germany, Turkey, India, Brazil, Sweden, Egypt
- **My role:** I wrote all of the Python code (data cleaning, summary statistics, and every chart), using AI coding tools to help write it. I also worked with the team on choosing the datasets and building the presentation.

## Data
Three public datasets, filtered to the 10 countries and the study period. The CSVs are not included in the repo; [`data/README.md`](data/README.md) lists the sources and file names.

| Dataset | Source | Period used |
|---|---|---|
| Temperature change by country (°C) | Kaggle | 1993–2021 |
| CO₂ emissions by country (tons) | Kaggle | 1993–2021 |
| Global mean sea level, GIA-adjusted (mm, satellite) | <!-- TODO: confirm source --> | 2000–2020 |

## Approach
1. Filtered each dataset to the target countries and years, reshaped the temperature data from wide (one column per year) to long format, and dropped missing values.
2. Calculated averages, standard deviations, and year-over-year trends for each measure.
3. Visualized each dataset with scatter plots, bar charts, histograms, line charts, box plots, and an area chart.
4. Compared the three measures side by side and summarized the findings in a slide presentation.

## Key Findings
**Temperature change (1993–2021)**
- **Highest average:** Germany, 1.32 °C. **Lowest:** India, 0.47 °C.
- **Most variable:** Sweden (standard deviation 1.74).
- **Trend:** the average across the 10 countries rose from 0.25 °C in 1993 to 1.54 °C in 2019.

**CO₂ emissions (1993–2021)**
- **Highest average:** United States (about 342 billion tons). **Lowest:** Egypt (about 3.6 billion tons).
- **Most variable:** China, whose emissions grew the most in absolute terms over the period.
- The US and China were more than 10 times higher than most of the other countries.

**Global sea level (2000–2020)**
- Rose from −17.98 mm in 2000 to 50.91 mm in 2020 (GIA-adjusted), peaking at 64.39 mm in 2019.

![Global mean sea level, 2000–2020](images/global-sea-level-2000-2020.png)

## Takeaways
- The countries with the largest temperature increases (Germany, Sweden, France) are not the biggest CO₂ emitters, so the effects of emissions are not felt only where they are produced.
- Emissions, temperature change, and sea level all trend upward over the same period, which supports treating climate change as a global problem that needs a coordinated response.

## Repository Contents
| File | Description |
|---|---|
| [`notebooks/global-climate-trends-analysis.ipynb`](notebooks/global-climate-trends-analysis.ipynb) | Data cleaning, summary statistics, and all charts (outputs saved, so it renders on GitHub) |
| [`presentation/global-climate-trends-presentation.pdf`](presentation/global-climate-trends-presentation.pdf) | 14-slide presentation of the findings |
| [`images/`](images/) | Key charts exported from the notebook |
| [`data/README.md`](data/README.md) | Where to get the three source datasets |
| [`requirements.txt`](requirements.txt) | Python libraries used |

## How to Run
1. `pip install -r requirements.txt`
2. Download the three CSVs listed in [`data/README.md`](data/README.md) into `data/`.
3. Open `notebooks/global-climate-trends-analysis.ipynb` in Jupyter (or Google Colab, uploading the CSVs and setting `DATA_DIR` in the first code cell) and run all cells.

## Limitations
- The link between CO₂, temperature, and sea level is based on comparing charts visually; no correlation or regression was calculated.
- Sea level is a single global measure, so it can't be compared country by country.
- The CO₂ figures are very large for annual values (global annual emissions are roughly 37 billion tons), and the series rises steadily every year, so the source column may be cumulative emissions since 1750 rather than yearly emissions. <!-- TODO: confirm with dataset documentation -->
- Ten countries were chosen for comparison, not as a representative sample.

## Skills Demonstrated
- **Data preparation:** filtering, reshaping wide to long, handling missing values
- **Analysis:** summary statistics, variability, time-series trends, cross-country comparison
- **Visualization:** Matplotlib and Seaborn (line, bar, box, scatter, histogram, area charts)
- **Communication:** turning analysis into a presentation
- **Collaboration:** team project with four members

---
*Team: Gabriela Aparcana Contreras, Jake Altom, Kaden Evans, Luke Nobrega*
