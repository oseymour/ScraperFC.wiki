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
scraper = sfc.FBRef()
# scrape data
scraper.close() # close Selenium webdriver
```

# Helper Functions

# Scraping Functions