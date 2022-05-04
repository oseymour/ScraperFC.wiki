The FiveThirtyEight module scrapes match data provided by FiveThirtyEight. 

Valid leagues are
* "EPL"
* "La Liga"
* "Bundesliga"
* "Serie A"
* "Ligue 1"

---

# Import
```
import ScraperFC as sfc
scraper = sfc.FiveThirtyEight()
# scrape data
scraper.close() # close Selenium webdriver
```

---

## ```scrape_matches(year, league, save=False)```
* Inputs
    * ```year```: The calendar year the season ended in. E.g. for the 2019/2020 season, enter 2020 (type int, not string).
    * ```league```: The league the match was a part of. The supported leagues are "EPL", "La Liga", "Bundesliga", "Serie A", and "Ligue 1".
    * ```save```: Boolean variable for whether to save the output table to a CSV or not. Default value is False.
* Outputs
    * Pandas DataFrame containing the matches from the chosen season and league.