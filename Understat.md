Only match data from the EPL can be scraped from Understat at this time.

# Import
```
import ScraperFC as sfc
scraper = sfc.Understat()
# scrape data
scraper.close() # close Selenium webdriver
```
# scrape_match(link)
* Inputs
    * ```link```: URL to the match to be scraped
* Ouputs:
    * A Pandas Series containing the data for the scraped match.

# scrape_matches(year, save)
* Inputs
    * ```year```: The calendar year the season ended in. E.g. for the 2019/2020 season, enter 2020 (type int, not string).
    * ```save```: A boolean option to save the output dataframe to a CSV. Default value is false.
* Outputs
    * Pandas DataFrame containing all the matches of the scraped season.
