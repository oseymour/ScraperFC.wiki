This module scrapes Opta match data from WhoScored. 

Valid leagues are:
* Champions League
* Europa League
* EPL
* EFL Championship
* EFL1
* EFL2
* FA Cup
* League Cup
* La Liga
* Bundesliga
* Bundesliga II
* Serie A
* Ligue 1
* Liga Nos
* Eredivisie
* Russian Premier League
* Super Lig
* Jupiler Pro League
* Argentina Liga Profesional
* Brasileirao
* MLS
* World Cup
* European Championship
* AFCON

---

# Import
```
import ScraperFC as sfc
scraper = sfc.WhoScored()
# scrape data
scraper.close() # close selenium webdriver
```

---

# Helper functions

## get_season_link(year, league)
* Inputs
    - ```year```: The year the desired season ended in. For example, enter 2021 for the 2020-2021 season.
    - ```league```: The league to be scraped. Valid leagues are listed at the top of this page.
* Outputs
    - URL to the chosen league and season on WhoScored

## get_match_links(year, league)
* Inputs
    - ```year```: The year the desired season ended in. For example, enter 2021 for the 2020-2021 season.
    - ```league```: The league to be scraped. Valid leagues are listed at the top of this page.
* Outputs
    - list of all the WhoScored match links from the chosen league and season

## tabularize_match_data_events(match_data)
* Inputs
    - ```match-data```: A single dictionary of match data, the output from ```scrape_match```
* Outputs
    - returns a pandas dataframe where each row is a single event from the given match data dictionary
* _**NOTE**_: this function does not contain "self" as an argument. This means that a WhoScored object is not required to call this function. To call this function it is recommended to:
```
import ScraperFC as sfc
df = sfc.WhoScored.tabularize_match_data_events(match_data)
```

---

# Scraping functions

## scrape_matches(year, league)
* Inputs
    - ```year```: The year the desired season ended in. For example, enter 2021 for the 2020-2021 season.
    - ```league```: The league to be scraped. Valid leagues are listed at the top of this page.
* Outputs
    - returns a Python dictionary of all the matches in the chosen season. Keys are match links, values are the Python dictionaries of data from each match. 
    - *NOTE*: this function also saves the output dictionary to a .json file of the name {league}_{year}_match_data.json. This file will be saved to wherever the file is that is calling the scrape_matches function.

## scrape_match(link)
* Inputs
    - ```link```: link to a valid match on WhoScored
* Outputs
    - a Python dictionary of the Opta data for that match