Within the ScraperFC package there is also a ScraperFC module that can scrape seasonal match data from the other 3 sources in one command.

# Import
```
import ScraperFC as sfc
scraper = sfc.ScraperFC()
# scrape data
scraper.close() # close Selenium webdriver
```

# scrape_matches(year, league, save=False)
* Inputs
* Outputs
    * A pandas 