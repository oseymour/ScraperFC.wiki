Match data, seasonal squad data, and seasonal player data can be scraped from FBRef for the EPL, La Liga, Bundesliga, Serie A, and Ligue 1.

To see what columns titles/headers mean, please go to the appropriate table on FBRef and hover over the column of interest or click on "Glossary".

* Helper functions
    * [Get season link](#get_season_linkself-year-league)
    * [Get match links](#get_match_linksself-year-league)
* Match data
    * Note: player match data is automatically scraped in the 2017/18 season and later. "Home Player Stats" and "Away Player Stats" columns are in the returned Pandas DataFrames.
    * [Individual match](#scrape_matchlink-year-league)
    * [Season of matches](#scrape_matchesyear-league-savefalse)
* Seasonal squad or player data
    * [League table](#scrape_league_tableyear-league-normalizefalse)
    * [Standard](#scrape_standardyear-league-normalizefalse-playerfalse)
    * [GK](#scrape_gkyear-league-normalizefalse-playerfalse)
    * [Advanced GK](#scrape_adv_gkyear-league-normalizefalse-playerfalse)
    * [Shooting](#scrape_shootingyear-league-normalizefalse-playerfalse)
    * [Passing](#scrape_passingyear-league-normalizefalse-playerfalse)
    * [Passing types](#scrape_passing_typesyear-normalizefalse-playerfalse)
    * [Goal and shot creation](#scrape_goal_shot_creationyear-league-normalizefalse-playerfalse)
    * [Defensive](#scrape_defensiveyear-league-normalizefalse-playerfalse)
    * [Possession](#scrape_possessionyear-league-normalizefalse-playerfalse)
    * [Playing time](#scrape_playing_timeyear-league-normalizefalse-playerfalse)
    * [Misc](#scrape_miscyear-league-normalizefalse-playerfalse)
    * [All tables above](#scrape_seasonyear-league-normalizefalse-playerfalse)

---

# Import
```
import ScraperFC as sfc
scraper = sfc.FBRef()
# scrape data
scraper.close() # close Selenium webdriver
```

---

# Helper functions

## get_season_link(self, year, league)
* Inputs
    * ```year```: The calendar year the season ended in. E.g. for the 2019/2020 season, enter 2020 (type int, not string).
    * ```league```: The league the match was a part of. The supported leagues are "EPL", "La Liga", "Bundesliga", "Serie A", and "Ligue 1".
* Outputs
    * A string of the URL to the chosen season and league on FBRef.

## get_match_links(self, year, league)
* Inputs
    * ```year```: The calendar year the season ended in. E.g. for the 2019/2020 season, enter 2020 (type int, not string).
    * ```league```: The league the match was a part of. The supported leagues are "EPL", "La Liga", "Bundesliga", "Serie A", and "Ligue 1".
* Outputs
    * A list of links to the match reports of the chosen season and league on FBRef.

---

# Match Data

## scrape_match(link, year, league)
* Inputs
    * ```link```: URL to the match to be scraped
    * ```year```: The calendar year the season ended in. E.g. for the 2019/2020 season, enter 2020 (type int, not string).
    * ```league```: The league the match was a part of. The supported leagues are "EPL", "La Liga", "Bundesliga", "Serie A", and "Ligue 1".
* Outputs
    * A Pandas series containing the data from the scraped match.

## scrape_matches(year, league, save=False)
* Inputs
    * ```year```: The calendar year the season ended in. E.g. for the 2019/2020 season, enter 2020 (type int, not string).
    * ```league```: The league to be scraped. The supported leagues are "EPL", "La Liga", "Bundesliga", "Serie A", and "Ligue 1".
    * ```save```: A boolean option to save the output dataframe to a CSV. Default value is false.
* Outputs
    * Pandas DataFrame containing all the matches of the scraped season.

---

# Seasonal squad and player stats

## scrape_league_table(year, league, normalize=False)
* Inputs
    * ```year```: The calendar year the season ended in. E.g. for the 2019/2020 season, enter 2020 (type int, not string).
    * ```league```: The source league of the data. The only supported leagues are the "EPL", "La Liga", "Bundesliga", "Serie A", "Ligue 1".
    * ```normalize```: Boolean option to normalize the table to per 90. Default value is false.
* Outputs
    * Pandas DataFrame containing the league table.

## scrape_standard(year, league, normalize=False, player=False)
* Inputs
    * ```year```: The calendar year the season ended in. E.g. for the 2019/2020 season, enter 2020 (type int, not string).
    * ```league```: The source league of the data. The only supported leagues are the "EPL", "La Liga", "Bundesliga", "Serie A", "Ligue 1".
    * ```normalize```: Boolean option to normalize the table to per 90. Default value is false.
    * ```player```: Boolean option to scrape player data instead of squad data. Default value is false.
* Outputs
    * If scraping squad stats: 2 Pandas DataFrames, one containing stats for the squads (e.g. goals for), the other with stats versus the squads (e.g. goals against)
    * If scraping player stats: 1 Pandas DataFrame

## scrape_gk(year, league, normalize=False, player=False)
* Inputs
    * ```year```: The calendar year the season ended in. E.g. for the 2019/2020 season, enter 2020 (type int, not string).
    * ```league```: The source league of the data. The only supported leagues are the "EPL", "La Liga", "Bundesliga", "Serie A", "Ligue 1".
    * ```normalize```: Boolean option to normalize the table to per 90. Default value is false.
    * ```player```: Boolean option to scrape player data instead of squad data. Default value is false.
* Outputs
    * If scraping squad stats: 2 Pandas DataFrames, one containing stats for the squads (e.g. goals for), the other with stats versus the squads (e.g. goals against)
    * If scraping player stats: 1 Pandas DataFrame

## scrape_adv_gk(year, league, normalize=False, player=False)
* Inputs
    * ```year```: The calendar year the season ended in. E.g. for the 2019/2020 season, enter 2020 (type int, not string).
    * ```league```: The source league of the data. The only supported leagues are the "EPL", "La Liga", "Bundesliga", "Serie A", "Ligue 1".
    * ```normalize```: Boolean option to normalize the table to per 90. Default value is false.
    * ```player```: Boolean option to scrape player data instead of squad data. Default value is false.
* Outputs
    * If scraping squad stats: 2 Pandas DataFrames, one containing stats for the squads (e.g. goals for), the other with stats versus the squads (e.g. goals against)
    * If scraping player stats: 1 Pandas DataFrame

## scrape_shooting(year, league, normalize=False, player=False)
* Inputs
    * ```year```: The calendar year the season ended in. E.g. for the 2019/2020 season, enter 2020 (type int, not string).
    * ```league```: The source league of the data. The only supported leagues are the "EPL", "La Liga", "Bundesliga", "Serie A", "Ligue 1".
    * ```normalize```: Boolean option to normalize the table to per 90. Default value is false.
    * ```player```: Boolean option to scrape player data instead of squad data. Default value is false.
* Outputs
    * If scraping squad stats: 2 Pandas DataFrames, one containing stats for the squads (e.g. goals for), the other with stats versus the squads (e.g. goals against)
    * If scraping player stats: 1 Pandas DataFrame

## scrape_passing(year, league, normalize=False, player=False)
* Inputs
    * ```year```: The calendar year the season ended in. E.g. for the 2019/2020 season, enter 2020 (type int, not string).
    * ```league```: The source league of the data. The only supported leagues are the "EPL", "La Liga", "Bundesliga", "Serie A", "Ligue 1".
    * ```normalize```: Boolean option to normalize the table to per 90. Default value is false.
    * ```player```: Boolean option to scrape player data instead of squad data. Default value is false.
* Outputs
    * If scraping squad stats: 2 Pandas DataFrames, one containing stats for the squads (e.g. goals for), the other with stats versus the squads (e.g. goals against)
    * If scraping player stats: 1 Pandas DataFrame

## scrape_passing_types(year, league, normalize=False, player=False)
* Inputs
    * ```year```: The calendar year the season ended in. E.g. for the 2019/2020 season, enter 2020 (type int, not string).
    * ```league```: The source league of the data. The only supported leagues are the "EPL", "La Liga", "Bundesliga", "Serie A", "Ligue 1".
    * ```normalize```: Boolean option to normalize the table to per 90. Default value is false.
    * ```player```: Boolean option to scrape player data instead of squad data. Default value is false.
* Outputs
    * If scraping squad stats: 2 Pandas DataFrames, one containing stats for the squads (e.g. goals for), the other with stats versus the squads (e.g. goals against)
    * If scraping player stats: 1 Pandas DataFrame

## scrape_goal_shot_creation(year, league, normalize=False, player=False)
* Inputs
    * ```year```: The calendar year the season ended in. E.g. for the 2019/2020 season, enter 2020 (type int, not string).
    * ```league```: The source league of the data. The only supported leagues are the "EPL", "La Liga", "Bundesliga", "Serie A", "Ligue 1".
    * ```normalize```: Boolean option to normalize the table to per 90. Default value is false.
    * ```player```: Boolean option to scrape player data instead of squad data. Default value is false.
* Outputs
    * If scraping squad stats: 2 Pandas DataFrames, one containing stats for the squads (e.g. goals for), the other with stats versus the squads (e.g. goals against)
    * If scraping player stats: 1 Pandas DataFrame

## scrape_defensive(year, league, normalize=False, player=False)
* Inputs
    * ```year```: The calendar year the season ended in. E.g. for the 2019/2020 season, enter 2020 (type int, not string).
    * ```league```: The source league of the data. The only supported leagues are the "EPL", "La Liga", "Bundesliga", "Serie A", "Ligue 1".
    * ```normalize```: Boolean option to normalize the table to per 90. Default value is false.
    * ```player```: Boolean option to scrape player data instead of squad data. Default value is false.
* Outputs
    * If scraping squad stats: 2 Pandas DataFrames, one containing stats for the squads (e.g. goals for), the other with stats versus the squads (e.g. goals against)
    * If scraping player stats: 1 Pandas DataFrame

## scrape_possession(year, league, normalize=False, player=False)
* Inputs
    * ```year```: The calendar year the season ended in. E.g. for the 2019/2020 season, enter 2020 (type int, not string).
    * ```league```: The source league of the data. The only supported leagues are the "EPL", "La Liga", "Bundesliga", "Serie A", "Ligue 1".
    * ```normalize```: Boolean option to normalize the table to per 90. Default value is false.
    * ```player```: Boolean option to scrape player data instead of squad data. Default value is false.
* Outputs
    * If scraping squad stats: 2 Pandas DataFrames, one containing stats for the squads (e.g. goals for), the other with stats versus the squads (e.g. goals against)
    * If scraping player stats: 1 Pandas DataFrame

## scrape_playing_time(year, league, normalize=False, player=False)
* Inputs
    * ```year```: The calendar year the season ended in. E.g. for the 2019/2020 season, enter 2020 (type int, not string).
    * ```league```: The source league of the data. The only supported leagues are the "EPL", "La Liga", "Bundesliga", "Serie A", "Ligue 1".
    * ```normalize```: Boolean option to normalize the table to per 90. Default value is false.
    * ```player```: Boolean option to scrape player data instead of squad data. Default value is false.
* Outputs
    * If scraping squad stats: 2 Pandas DataFrames, one containing stats for the squads (e.g. goals for), the other with stats versus the squads (e.g. goals against)
    * If scraping player stats: 1 Pandas DataFrame

## scrape_misc(year, league, normalize=False, player=False)
* Inputs
    * ```year```: The calendar year the season ended in. E.g. for the 2019/2020 season, enter 2020 (type int, not string).
    * ```league```: The source league of the data. The only supported leagues are the "EPL", "La Liga", "Bundesliga", "Serie A", "Ligue 1".
    * ```normalize```: Boolean option to normalize the table to per 90. Default value is false.
    * ```player```: Boolean option to scrape player data instead of squad data. Default value is false.
* Outputs
    * If scraping squad stats: 2 Pandas DataFrames, one containing stats for the squads (e.g. goals for), the other with stats versus the squads (e.g. goals against)
    * If scraping player stats: 1 Pandas DataFrame

## scrape_season(year, league, normalize=False, player=False)
* Inputs
    * ```year```: The calendar year the season ended in. E.g. for the 2019/2020 season, enter 2020 (type int, not string).
    * ```league```: The source league of the data. The only supported leagues are the "EPL", "La Liga", "Bundesliga", "Serie A", "Ligue 1".
    * ```normalize```: Boolean option to normalize the table to per 90. Default value is false.
    * ```player```: Boolean option to scrape player data instead of squad data. Default value is false.
* Outputs
    * A dict, containing the outputs of the above functions for scraping seasonal data.