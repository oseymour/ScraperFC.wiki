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
    * ```league```: The league the match was a part of. The supported leagues are "EPL", "La Liga", "Bundesliga", "Serie A", and "Ligue 1".
* Outputs
    * A Pandas series containing the data from the scraped match.

# scrape_matches(year, leauge, save)
* Inputs
   * ```year```: The calendar year the season ended in. E.g. for the 2019/2020 season, enter 2020 (type int, not string).
   * ```league```: The league to be scraped. The supported leagues are "EPL", "La Liga", "Bundesliga", "Serie A", and "Ligue 1".
   * ```save```: A boolean option to save the output dataframe to a CSV. Default value is false.
* Outputs
    * Pandas DataFrame containing all the matches of the scraped season.
