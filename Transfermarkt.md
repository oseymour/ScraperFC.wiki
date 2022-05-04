Scrapes player data from Transfermarkt.

Valid leagues are:
* EPL
* EFL Championship
* EFL1
* EFL2
* Bundesliga
* 2.Bundesliga
* Serie A
* Serie B
* La Liga
* La Liga 2
* Ligue 1
* Ligue 2
* Eredivisie
* Scottish PL
* Super Lig
* Jupiler Pro League
* Liga Nos
* Russian Premier League
* Brasileirao
* Argentina Liga Profesional
* MLS

# Import
```
import ScraperFC as sfc
scraper = sfc.Transfermarkt()
# scrape data
scraper.close() # close Selenium webdriver
```

# Functions

## ```get_club_links(self, league, year)```
* Inputs
    * ```league```: The league the match was a part of. The supported leagues are listed at the top of the page.
    * ```year```: The calendar year the season ended in. E.g. for the 2019/2020 season, enter 2020 (type int, not string).
* Returns
    * ```club_links```: a set of links to the pages of the clubs who were in the chosen league and year

## ```get_player_links(self, league, year)```
* Inputs
    * ```league```: The league the match was a part of. The supported leagues are listed at the top of the page.
    * ```year```: The calendar year the season ended in. E.g. for the 2019/2020 season, enter 2020 (type int, not string).
* Returns
    * ```player_links```: a set of links to the players in the chosen league and year

## ```get_players(self, league, year)```
* Inputs
    * ```league```: The league the match was a part of. The supported leagues are listed at the top of the page.
    * ```year```: The calendar year the season ended in. E.g. for the 2019/2020 season, enter 2020 (type int, not string).
* Returns
    * A Pandas DataFrame of the players from the chosen league and year. Several columns in the DataFrame contain nested DataFrames (e.g., Transfer history and Market value history)

# TransfermarktPlayer class
Within the Transfermarkt.py file, there is also a TransfermarktPlayer class. This is an object that contains the fields of a player on the Transfermarkt website. To use this class:
```
from ScraperFC.Transfermarkt import TransfermarktPlayer
player = TransfermarktPlayer(<url to player's Transfermarkt page>)
```