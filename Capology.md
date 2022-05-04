This module crapes player salary data from [Capology](www.capology.com).

Valid leagues are:
* "EPL"
* "EFL Championship"
* "La Liga"
* "La Liga 2"
* "Bundesliga"
* "2.Bundesliga"
* "Serie A"
* "Serie B"
* "Ligue 1"
* "Ligue 2"
* "Eredivisie"
* "Primeira Liga"
* "Scottish PL"
* "Super Lig"
* "Belgian 1st Division"

Example:
```
import ScraperFC as sfc
scraper = sfc.Capology()
salaries = scraper.scrape_salaries(year=2022, league="EPL", currency="usd")
scraper.close()
```

## ```scrape_salaries(year, league, currency)```
* Inputs
    - ```year```: an integer, the calendar year the season ends in (e.g. 2021 for the 2020/21 season)
    - ```league```: a string, valid options are listed at the top of this page
    - ```currency```: one of "eur", "gbp", or "usd"
* Returns: A Pandas DataFrame containing the scraped salaries for players in the league and year that were selected.