# Fish Without a Coast

**Armonium Simachew** · DSC 210 Data Wrangling

My connection to Lake Hawassa and my family's experience in fisheries led me to ask how domestic fish production and fish available for food have changed in landlocked African countries. This project combines four annual sources for Ethiopia, Zambia, Uganda, and Rwanda from 2010 to 2023 with geographic water area from the 2025 CIA World Factbook.

## Dataset

The [final CSV](output/fish_without_a_coast.csv) contains 56 rows and nine columns. Each row represents a country and calendar year. The [codebook](output/metadata/fish_without_a_coast_codebook.txt) defines every variable and unit. The [output source record](output/metadata/fish_without_a_coast_source.txt) documents the inputs and script that produce the CSV.

## Sources and acquisition

| Input | Acquisition and provider |
|---|---|
| Wild capture | World Bank API request for [ER.FSH.CAPT.MT](https://data.worldbank.org/indicator/ER.FSH.CAPT.MT) |
| Aquaculture | Separate World Bank API request for [ER.FSH.AQUA.MT](https://data.worldbank.org/indicator/ER.FSH.AQUA.MT) |
| Population | UN World Population Prospects 2024 estimates through the [Our World in Data CSV](https://ourworldindata.org/grapher/population-unwpp) |
| Fish available for food | FAOSTAT Food Balances through a separate [Our World in Data CSV](https://ourworldindata.org/grapher/fish-and-seafood-consumption-per-capita) |
| Water area | Four 2025 CIA World Factbook [country pages](data/imported_data/metadata/), preserved as browser-captured HTML area fragments and parsed in R |

The source files and their dated, per-file metadata are under [data/imported_data](data/imported_data/). The Factbook archive returned HTTP 403 to direct R requests. The checked-in snippets preserve each page's labeled water entry for repeatable local extraction. The 2025 water figure repeats across the 14 rows for its country.

## Reproduce the data

Use R 4.6.1 or a compatible R installation, Quarto, and the R packages `dplyr` (1.1.0 or later), `tidyr`, `readr`, `stringr`, `httr2`, `jsonlite`, `rvest`, `knitr`, and `rmarkdown`.

From the repository root, render the following documents in order.

```sh
quarto render scripts/import.qmd
quarto render scripts/cleaning.qmd
```

The import document reads and checks the saved source snapshots. The cleaning document starts its own R session, cleans the inputs, checks duplicate and unmatched keys, and creates the cleaned tables and the final CSV. It reopens the final CSV and checks its columns, keys, and values. Rendered HTML can be kept locally.

To inspect the current annual sources, run `quarto render scripts/import.qmd -P refresh_annual:true` with internet access. This separately requests the two API indicators and reads the two online CSVs. The saved project inputs remain the basis for reproducing the published file. A later dataset release should preserve and date any replacement snapshot before rerunning the cleaning document.

The implementation follows Lecture 5 for CSV imports, Lecture 7 for API requests and nested JSON, Lecture 8 for HTML extraction, Lecture 10 for text cleanup, Lectures 2 and 3 for transformations and grouped checks, Problem Set 8 for keyed joins, and Lecture 9 for the independent Quarto steps and per-file documentation.

## What the panel shows

From 2010 to 2023, estimated domestic fish production per person and fish available for food per person increased in all four countries. In Zambia, aquaculture accounted for about 80% of the increase in domestic production tonnage. Zambia's domestic production rose from 7.91 to 9.65 kg per person, while its food availability rose from 6.56 to 12.89. The endpoint gains in both measures coexist with annual fluctuations.

The measures describe different things. Domestic production counts wild capture and aquaculture produced domestically. Food availability estimates what reaches the food supply. Trade, other uses, losses, or measurement differences can contribute to a gap. The panel cannot isolate those contributions.

## Data attribution

World Bank indicator metadata identifies FAO as the underlying source of the two fisheries production series. Cite UN Population Division and Our World in Data for the population series, FAOSTAT and Our World in Data for the food supply series, and the CIA World Factbook and The Factbook for the 2025 geographic area fields. The source metadata contains the exact links and access dates. Source terms apply to the underlying data. [FAO statistical database terms](https://www.fao.org/contact-us/terms/db-terms-of-use/) · [UN World Population Prospects 2024](https://population.un.org/wpp/)
