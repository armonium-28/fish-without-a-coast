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

The import script downloads annual source files when a saved copy is missing. The Factbook gave me a 403 in R, so I saved the four full pages in my browser.

The cleaning script joins the annual tables by country and year. It adds water area from the 2025 Factbook as a country reference, so each country has the same water-area value in all 14 rows. Water area provides context and is outside both calculations below. The finished CSV is in the output folder.

## What I found

From 2010 to 2023, farming accounted for about 80% of Zambia's increase in total fish production by weight. Wild catch accounted for most of the increase in Ethiopia, Uganda, and Rwanda. I calculated each share by dividing the change in wild catch or farmed production by the change in their combined tonnage.

| Country | Wild share of production increase | Farmed share of production increase | Years production per person rose | Years food availability also rose |
|---|---:|---:|---:|---:|
| Ethiopia | 99.6% | 0.4% | 9 of 13 | 6 of 9 |
| Zambia | 20.4% | 79.6% | 9 of 13 | 5 of 9 |
| Uganda | 89.6% | 10.4% | 5 of 13 | 4 of 5 |
| Rwanda | 73.6% | 26.4% | 10 of 13 | 8 of 10 |

Food availability per person rose in 23 of the 33 country-years when production per person rose (70%). It also rose in 9 of the 19 country-years when production stayed flat or fell (47%). The comparison starts with 2011 against 2010 for each country. The dataset does not track trade, nonfood uses, or losses, so it cannot explain why the two measures diverged in a given year.

## License and credits

- World Bank [capture fisheries](https://data.worldbank.org/indicator/ER.FSH.CAPT.MT) and [aquaculture](https://data.worldbank.org/indicator/ER.FSH.AQUA.MT) indicators, using FAO data, [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).
- UN World Population Prospects 2024 via [Our World in Data](https://ourworldindata.org/grapher/population-unwpp).
- FAOSTAT Food Balances via [Our World in Data](https://ourworldindata.org/grapher/fish-and-seafood-consumption-per-capita). [FAO database terms](https://www.fao.org/contact-us/terms/db-terms-of-use/).
- [The Factbook](https://www.thefactbook.org/) archive of the 2025 CIA World Factbook.

The [source records](data/imported_data/metadata/) have the exact URLs and access dates.
