NOT YET RELEASED.

Scrapes shots and match stats from FotMob. Valid leagues are listed below. Enter the strings exactly as they appear here.

FotMob only contains matches from the current season of any given competition, so no year argument is necessary for any of the functions. If you scrape a league and there are no match links then no matches are completed in that league yet. Wait until matches have been played and then try again.

* A-League
* Austrian Bundesliga
* Jupiler Pro League
* Superligaen
* EPL
* EFL Championship
* Ligue 1
* Bundesliga
* Serie A
* Liga MX
* Eredivisie
* Eliteserien
* Liga Portugal
* Scottish Premiership
* La Liga
* Allsvenskan
* Swiss Super League
* MLS
* Champions League
* Europa League
* EURO
* World Cup

# Import
```
import ScraperFC as sfc
scraper = sfc.FotMob()
# scrape data
scraper.close() # close Selenium webdriver
```

# Helper Functions

## ```get_match_links(league)```
* Inputs:
    * ```league```: string of the league to be scraped. See the list above for available leagues.
* Outputs a set of the the links to the completed matches for the chosen league

# Scraping Functions

## ```scrape_shots(match_link)```
* Inputs
    * ```match_link```: a string, the FotMob URL of the match to be scraped
* Outputs a pandas dataframe with a row for each shot, sorted by the minute of the shot

## ```scrape_matches(league, scrape_shots=False)```
* Inputs
    * ```league```: string of the league to be scraped. See the list above for available leagues.
    * ```scrape_shots```: boolean, if True, a column will be added to the output dataframe containing dataframes of shots
* Outputs a pandas dataframe with a row for each completed match of the chosen league