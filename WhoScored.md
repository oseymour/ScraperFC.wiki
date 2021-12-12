This module scrapes Opta match data from WhoScored. Valid leagues are "EPL", "La Liga", "Serie A", "Bundesliga", "Ligue 1", "EFL Champpionship", "EFL1", and "EFL2".

* Helper functions
    - get_season_link()
    - get_match_links()
* Scraping functions
    - scrape_matches()
    - scrape_match()

---

# Helper functions

## get_season_link(year, league)
* Inputs
    - ```year```: The year the desired season ended in. For example, enter 2021 for the 2020-2021 season.
    - ```league```: The league to be scraped. Valid leagues are "EPL", "La Liga", "Bundesliga", "Serie A",  and "Ligue 1"
* Outputs
    - URL to the chosen league and season on WhoScored

## get_match_links(year, league)
* Inputs
    - ```year```: The year the desired season ended in. For example, enter 2021 for the 2020-2021 season.
    - ```league```: The league to be scraped. Valid leagues are "EPL", "La Liga", "Bundesliga", "Serie A",  and "Ligue 1"
* Outputs
    - list of all the WhoScored match links from the chosen league and season

---

# Scraping functions

## scrape_matches(year, league)
* Inputs
    - ```year```: The year the desired season ended in. For example, enter 2021 for the 2020-2021 season.
    - ```league```: The league to be scraped. Valid leagues are "EPL", "La Liga", "Bundesliga", "Serie A",  and "Ligue 1"
* Outputs
    - returns a Python dictionary of all the matches in the chosen season. Keys are match links, values are the Python dictionaries of data from each match. 
    - *NOTE*: this function also saves the output dictionary to a .json file of the name {league}_{year}_match_data.json. This file will be saved to wherever the file is that is calling the scrape_matches function.

## scrape_match(link)
* Inputs
    - ```link```: link to a valid match on WhoScored
* Outputs
    - a Python dictionary of the Opta data for that match