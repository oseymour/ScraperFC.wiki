The FiveThirtyEight module scrapes match data provided by FiveThirtyEight. Currently, only the EPL is supported.

# Import
```
import ScraperFC as sfc
scraper = sfc.FiveThirtyEight()
# scrape data
scraper.close() # close Selenium webdriver
```

* scrape_matches(year)
* Inputs
    * ```year```: The calendar year the season ended in. E.g. for the 2019/2020 season, enter 2020 (type int, not string).
* Outputs
    * Pandas DataFrame containing the matches from the chosen season and league.