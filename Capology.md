This module crapes player salary data from [Capology](www.capology.com).

Example:
```
import ScraperFC as sfc
scraper = sfc.Capology()
salaries = scraper.scrape_salaries(year=2022, league="EPL", currency="usd")
scraper.close()
```

## scrape_matches(year, league, currency)
* Inputs
    - ```year```:
    - ```league```:
    - ```currency```: one of "eur", "gbp", or "usd"
* Returns: A Pandas DataFrame containing the scraped salaries for players in the league and year that were selected.