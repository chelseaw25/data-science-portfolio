 # Chelsea Williams | Data Science Portfolio
 
This repository contains the source code for my data science portfolio website, built with [Quarto](https://quarto.org) and R.

**Website:** (https://github.com/chelseaw25/data-science-portfolio.git)

## What is on the site
 
| Page | Source file | What it does |
|---|---|---|
| About | `index.qmd` | Home page with a short introduction and links to each project |
| Palm Tree Traits | `tidytuesday1.qmd` | Bar chart of the average maximum leaf number for each palm tribe (TidyTuesday, March 18, 2025) |
| Penguin Body Measurements | `tidytuesday2.qmd` | Scatterplot of flipper length and body mass for three penguin species (TidyTuesday, July 28, 2020) |
| Emily Dickinson's Poems | `textanalysis.qmd` | Uses regular expressions to compare themes and dash use across her poems |
| Shuffled Playlist Simulation | `estimate.qmd` | Simulates shuffled Spotify playlists to estimate how often the same artist plays back to back |
| Police Stop Search Rates (SQL) | `sql.qmd` | Uses SQL queries on the Stanford Open Policing Project to compare search rates by race and city |
| Data Ethics: COMPAS | `ethics.qmd` | Essay on the ethics of the COMPAS recidivism risk score |
| Presentation: Penguins | `finalpres.qmd` | Short revealjs slide presentation on the penguin analysis |
 
## Data sources
 
- Palm trees: PalmTraits 1.0 (Kissling et al., 2019), through TidyTuesday and the `palmtrees` R package.
- Penguins: Gorman, Williams & Fraser (2014), through TidyTuesday and the `palmerpenguins` R package.
- Poems: Project Gutenberg's *Poems by Emily Dickinson, Three Series, Complete*, through the `DickinsonPoems` R package.
- Playlists: Spotify song data from TidyTuesday (January 21, 2020), in `spotify_songs.csv`.
- Police stops: Stanford Open Policing Project (Pierson et al., 2020).
- Ethics: sources are listed at the end of `ethics.qmd`.
 
Full citations are at the bottom of each page.
 
## Running the code
 
1. Install R, RStudio, and Quarto.
2. Install the R packages used on the site, including `tidyverse`, `DBI`, `RMariaDB`, `DickinsonPoems`, and `Plotly` (installed with `devtools::install_github("Amherst-Statistics/DickinsonPoems")`).
3. Run `quarto render` to build the website into the `docs/` folder.
 
The SQL page connects to a database. The host, user name, and password are stored in a local `.Renviron` file that is not included in this repository, so that page will not re-run without access to the database.