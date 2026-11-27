# Data Visualization Project

An educational collection of Python notebooks demonstrating data visualization techniques, with an exploratory analysis of IPL 2022 match results.

The project combines foundational plotting examples with a compact, data-backed case study. The charts below are generated from the included match dataset and are stored in [`images/`](images/).

## IPL 2022 at a glance

![IPL 2022 match wins by team](images/ipl-team-wins.svg)

The dataset contains **74 matches**, **20 columns**, and no missing values. The recorded match dates run from **March 26 to May 29, 2022**.

### Project charts

| Match outcomes and tosses | Matches by venue |
| --- | --- |
| ![Toss choices and toss-winner alignment](images/ipl-toss-patterns.svg) | ![Matches by venue](images/ipl-venues.svg) |

![Standout individual batting and bowling records](images/ipl-player-highlights.svg)

## Key findings

- **Gujarat recorded the most wins:** 12, followed by Rajasthan with 10.
- **Wins were evenly split by result type:** 37 matches were won by runs and 37 by wickets.
- **Fielding was the more common toss decision:** teams chose to field 59 times (79.7%), compared with 15 decisions to bat.
- **Winning the toss did not guarantee winning the match:** the toss-winning team also won 36 of 74 matches (48.6%). This is descriptive data, not evidence that the toss has no effect.
- **Matches were concentrated at four venues:** Wankhede Stadium hosted 21, Dr DY Patil Sports Academy 20, Brabourne Stadium 16, and Maharashtra Cricket Association Stadium 13. Together these account for 70 of 74 matches.
- **Individual match records:** Quinton de Kock had the highest recorded score (140); Jasprit Bumrah had the best bowling figures (5 wickets for 10 runs). Kuldeep Yadav received the most Player of the Match awards (4).

### Conclusion

In this dataset, Gujarat led the win count, but wins were equally divided between run and wicket margins. Teams overwhelmingly chose to field after winning the toss, while toss winners and match winners were the same in just under half of matches. The venue distribution is highly concentrated in Mumbai and Pune. These patterns describe the included 2022 match records; they should not be treated as causal explanations or generalized to other seasons without additional data.

## What you'll find in this repository

| Notebook or file | Contents |
| --- | --- |
| [`Matplotlib.ipynb`](Matplotlib.ipynb) | Basic plots, subplots, the object-oriented API, styling, and working with images. |
| [`Categoricalplots.ipynb`](Categoricalplots.ipynb) | Seaborn count, bar, box, violin, strip, and swarm plots. |
| [`DistributionPlot.ipynb`](DistributionPlot.ipynb) | Histograms, joint plots, pair plots, and rug plots. |
| [`matrixplot.ipynb`](matrixplot.ipynb) | Correlation heatmaps, clustered heatmaps, and a flights pivot table. |
| [`regression.ipynb`](regression.ipynb) | Seaborn regression plots and hue-based comparisons. |
| [`plotly.ipynb`](plotly.ipynb) | Interactive Plotly Express bar and scatter charts. |
| [`PROJECT1/Project1.ipynb`](PROJECT1/Project1.ipynb) | IPL match exploration: team wins, toss decisions, match results, player highlights, and venues. |
| [`PROJECT1/IPL.csv`](PROJECT1/IPL.csv) | Match-level data used by the IPL analysis. |
| [`images/`](images/) | SVG charts embedded in this README. |

The smaller notebooks are visualization demonstrations using Seaborn's sample `tips` and `flights` datasets; they are separate from the IPL case study.

## Repository layout

```text
DataVisualization-Project/
├── images/
│   ├── ipl-player-highlights.svg
│   ├── ipl-team-wins.svg
│   ├── ipl-toss-patterns.svg
│   └── ipl-venues.svg
├── PROJECT1/
│   ├── IPL.csv
│   └── Project1.ipynb
├── Categoricalplots.ipynb
├── DistributionPlot.ipynb
├── Matplotlib.ipynb
├── matrixplot.ipynb
├── plotly.ipynb
├── regression.ipynb
├── basicplot.png
├── flag.jpg
└── README.md
```

## Getting started

### Requirements

- Python 3 (use a release supported by the installed packages)
- Jupyter Notebook or JupyterLab
- pandas, NumPy, Matplotlib, Seaborn, and Plotly

There is no dependency manifest in this repository. Install the packages in a virtual environment:

```bash
python -m venv .venv
```

Activate it on Windows:

```powershell
.\.venv\Scripts\Activate.ps1
```

Or on macOS/Linux:

```bash
source .venv/bin/activate
```

Then install the notebook dependencies and launch Jupyter:

```bash
python -m pip install pandas numpy matplotlib seaborn plotly jupyter
jupyter notebook
```

Open a notebook and run its cells from top to bottom. Some demonstration notebooks call `seaborn.load_dataset(...)`, which may need an internet connection the first time the sample data is fetched.

### Running the IPL notebook

The IPL notebook reads `IPL.csv` using a path relative to its working directory. To run it without changing the notebook, start Jupyter from the `PROJECT1` folder:

```bash
cd PROJECT1
jupyter notebook
```

If Jupyter is already running from the repository root, update the notebook's CSV path to `PROJECT1/IPL.csv`.

## Data notes and interpretation

- The included CSV is a match-level dataset with team, toss, venue, result, and featured player fields. The repository does not include separate source or licensing metadata for the dataset.
- Team and player names are shown as supplied in the CSV; for example, the team label `Banglore` is not normalized here.
- `top_scorer` and `highscore` describe the featured top scorer and score for a match. They are not a complete player-by-player season batting total.
- `best_bowling` and `best_bowling_figure` record a match's featured bowling figures, not season-long bowling totals.
- The findings are limited to these 74 records. They do not establish causes or predict outcomes.

## Visualization topics

Across the notebooks, the examples cover:

- Comparing categories with count and bar charts
- Exploring distributions with histograms, box plots, and violin plots
- Examining relationships with scatter, joint, and regression plots
- Summarizing numeric relationships with correlation heatmaps
- Building interactive bar and scatter charts with Plotly
- Applying labels, palettes, layouts, and Matplotlib's object-oriented interface
