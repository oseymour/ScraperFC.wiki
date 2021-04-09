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
    * ```year```: The 