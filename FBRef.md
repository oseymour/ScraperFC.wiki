# Import
```
import ScraperFC as sfc
scraper = sfc.FBRef()
# scrape data
scraper.close() # closes Selenium webdriver
```

# scrape_match(link, league)
* Inputs
    * ```link```: URL to the match to be scraped
    * ```league```: The league the match was a part of. The only supported leagues are "EPL", "La Liga", "Bundesliga", "Serie A", and "Ligue 1".
* Outputs
    * A Pandas series containing the data from the scraped match.