# Fish Without a Coast

**Armonium Simachew** · DSC 210 Data Wrangling

Lake Hawassa and my family's work in a related sector made me curious about where Ethiopia's fish supply comes from. In 2023, the estimated fish available for food was about 0.5 kg per person in Ethiopia and 12.9 kg in Zambia. Both countries are landlocked. That difference made me want to compare fish produced at home with fish available for food. I added Uganda and Rwanda to see how those measures changed in two other landlocked countries.

## The data

The [CSV](output/fish_without_a_coast.csv) covers Ethiopia, Zambia, Uganda, and Rwanda from 2010 to 2023. One row is one country in one year. There are 56 rows and nine columns. The CSV includes wild capture, farmed production, population, fish available for food, and water area. I also calculated how much fish each country produced per person and what percentage came from farms. The [codebook](output/metadata/fish_without_a_coast_codebook.txt) lists the columns and units.

| What I used | Where I got it |
|---|---|
| Wild capture | [World Bank capture fisheries](https://data.worldbank.org/indicator/ER.FSH.CAPT.MT) |
| Farmed production | [World Bank aquaculture](https://data.worldbank.org/indicator/ER.FSH.AQUA.MT) |
| Population | [UN estimates through Our World in Data](https://ourworldindata.org/grapher/population-unwpp) |
| Fish available for food | [FAO food balances through Our World in Data](https://ourworldindata.org/grapher/fish-and-seafood-consumption-per-capita) |
| Water area | [The Factbook](https://www.thefactbook.org/), an archive of the 2025 CIA World Factbook. Pages for [Ethiopia](https://www.thefactbook.org/ethiopia), [Zambia](https://www.thefactbook.org/zambia), [Uganda](https://www.thefactbook.org/uganda), and [Rwanda](https://www.thefactbook.org/rwanda) |

The [CIA stopped publishing the Factbook in February 2026](https://www.cia.gov/stories/story/spotlighting-the-world-factbook-as-we-bid-a-fond-farewell/), so 2025 is the last edition and I used the archive.

## How I ran it

The project runs in R and Quarto with dplyr (1.1.0 or newer), tidyr, readr, stringr, httr2, jsonlite, rvest, knitr, and rmarkdown. Open the project folder and render these in order.

    quarto render scripts/import.qmd
    quarto render scripts/cleaning.qmd

The first script checks the source files and downloads any missing annual files. The Factbook gave me a 403 in R, so I saved the full pages in my browser. The second script reads the saved files, joins the annual tables by country and year, and adds water area by country. It writes the CSV in the output folder. Each country uses the same water area in every year.

## What I found

All four countries had higher domestic production per person and higher fish availability per person in 2023 than in 2010. Most of Zambia's gain in domestic production by weight came from aquaculture, about 80%. Zambia went from producing 7.91 kg per person to 9.65 kg per person. Fish available for food went from 6.56 to 12.89 kg per person. Trade, other uses, and losses can all affect the difference.

## License and credits

- World Bank [capture fisheries](https://data.worldbank.org/indicator/ER.FSH.CAPT.MT) and [aquaculture](https://data.worldbank.org/indicator/ER.FSH.AQUA.MT) indicators, using FAO data, [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).
- UN World Population Prospects 2024 via [Our World in Data](https://ourworldindata.org/grapher/population-unwpp).
- FAOSTAT Food Balances via [Our World in Data](https://ourworldindata.org/grapher/fish-and-seafood-consumption-per-capita). [FAO database terms](https://www.fao.org/contact-us/terms/db-terms-of-use/).
- [The Factbook](https://www.thefactbook.org/) archive of the 2025 CIA World Factbook.

The [source records](data/imported_data/metadata/) have the exact URLs and access dates.
