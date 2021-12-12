Match data, seasonal squad data, and seasonal player data can be scraped from FBRef for the EPL, La Liga, Bundesliga, Serie A, Ligue 1, and MLS.

Valid leagues are
* "EPL"
* "La Liga"
* "Serie A"
* "Bundesliga"
* "Ligue 1"
* "MLS"

To see what columns titles/headers mean, please go to the appropriate table on FBRef and hover over the column of interest or click on "Glossary".

* Helper functions
    * [Get season link](#get_season_linkself-year-league)
    * [Get match links](#get_match_linksself-year-league)
* Match data
    * Note: player match data is automatically scraped in the 2017/18 season and later. "Home Player Stats" and "Away Player Stats" columns are in the returned Pandas DataFrames.
    * [Individual match](#scrape_matchlink-year-league)
    * [Season of matches](#scrape_matchesyear-league-savefalse)
* Scouting reports
    * [Entire league of players](#scrape_complete_scouting_reportyear-league-goalkeepersfalse)
    * [Single player](#complete_report_from_player_linkplayer_link)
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
    * ```league```: The league the match was a part of. The supported leagues are listed at the top of the page.
* Outputs
    * A string of the URL to the chosen season and league on FBRef.

## get_match_links(self, year, league)
* Inputs
    * ```year```: The calendar year the season ended in. E.g. for the 2019/2020 season, enter 2020 (type int, not string).
    * ```league```: The league the match was a part of. The supported leagues are listed at the top of the page.
* Outputs
    * A list of links to the match reports of the chosen season and league on FBRef.

---

# Match Data

## scrape_match(link, year, league)
* Inputs
    * ```link```: URL to the match to be scraped
    * ```year```: The calendar year the season ended in. E.g. for the 2019/2020 season, enter 2020 (type int, not string).
    * ```league```: The league the match was a part of. The supported leagues are listed at the top of the page.
* Outputs
    * A Pandas series containing the data from the scraped match.

## scrape_matches(year, league, save=False)
* Inputs
    * ```year```: The calendar year the season ended in. E.g. for the 2019/2020 season, enter 2020 (type int, not string).
    * ```league```: The league to be scraped. The supported leagues are listed at the top of the page.
    * ```save```: A boolean option to save the output dataframe to a CSV. Default value is false.
* Outputs
    * Pandas DataFrame containing all the matches of the scraped season.

---

## scrape_complete_scouting_report(year, league, goalkeepers=False)
* Inputs
    * ```year```: The calendar year the season ended in. E.g. for the 2019/2020 season, enter 2020 (type int, not string). *YOU MUST ENTER THE CURRENT SEASON FOR ACCURATE DATA*. The FBRef scouting reports accumulate data from the past 365 days, so choosing a season besides the current season leads to a risk of getting data that doesn't correspond to the season.
    * ```league```: The source league of the data. The supported leagues are listed at the top of the page.
    * ```goalkeepers```: whether to scrape goalkeeper scouting reports. Default is false, which will only return goalkeepers. Setting to true will only return outfield players.
* Outputs
    * ```per90```: a Pandas DataFrame with the per 90 stats of each player
    *```percentiles```: a Pandas DataFrame with the percentile of each stat for the players

## complete_report_from_player_link(player_link)
* Inputs
    * ```player_link```: A link to an FBRef player page
* Outputs
    * ```complete report```: A Pandas DataFrame of the unmodified complete scouting report table from FBRef. In case you want to parse it out your own way.
    * ```per90```: a Pandas DataFrame with the per 90 stats of the player
    *```percentiles```: a Pandas DataFrame with the percentile of each stat for the player
---

# Seasonal squad and player stats

## scrape_league_table(year, league, normalize=False)
* Inputs
    * ```year```: The calendar year the season ended in. E.g. for the 2019/2020 season, enter 2020 (type int, not string).
    * ```league```: The source league of the data. The supported leagues are listed at the top of the page.
    * ```normalize```: Boolean option to normalize the table to per 90. Default value is false.
* Outputs
    * Pandas DataFrame containing the league table. If league is "MLS", then two tables are returned. One for the Eastern conference and one for the Western.

## scrape_standard(year, league, normalize=False, player=False)
* Inputs
    * ```year```: The calendar year the season ended in. E.g. for the 2019/2020 season, enter 2020 (type int, not string).
    * ```league```: The source league of the data. The supported leagues are listed at the top of the page.
    * ```normalize```: Boolean option to normalize the table to per 90. Default value is false.
    * ```player```: Boolean option to scrape player data instead of squad data. Default value is false.
* Outputs
    * If scraping squad stats: 2 Pandas DataFrames, one containing stats for the squads (e.g. goals for), the other with stats versus the squads (e.g. goals against)
    * If scraping player stats: 1 Pandas DataFrame

## scrape_gk(year, league, normalize=False, player=False)
* Inputs
    * ```year```: The calendar year the season ended in. E.g. for the 2019/2020 season, enter 2020 (type int, not string).
    * ```league```: The source league of the data. The supported leagues are listed at the top of the page.
    * ```normalize```: Boolean option to normalize the table to per 90. Default value is false.
    * ```player```: Boolean option to scrape player data instead of squad data. Default value is false.
* Outputs
    * If scraping squad stats: 2 Pandas DataFrames, one containing stats for the squads (e.g. goals for), the other with stats versus the squads (e.g. goals against)
    * If scraping player stats: 1 Pandas DataFrame

## scrape_adv_gk(year, league, normalize=False, player=False)
* Inputs
    * ```year```: The calendar year the season ended in. E.g. for the 2019/2020 season, enter 2020 (type int, not string).
    * ```league```: The source league of the data. The supported leagues are listed at the top of the page.
    * ```normalize```: Boolean option to normalize the table to per 90. Default value is false.
    * ```player```: Boolean option to scrape player data instead of squad data. Default value is false.
* Outputs
    * If scraping squad stats: 2 Pandas DataFrames, one containing stats for the squads (e.g. goals for), the other with stats versus the squads (e.g. goals against)
    * If scraping player stats: 1 Pandas DataFrame

## scrape_shooting(year, league, normalize=False, player=False)
* Inputs
    * ```year```: The calendar year the season ended in. E.g. for the 2019/2020 season, enter 2020 (type int, not string).
    * ```league```: The source league of the data. The supported leagues are listed at the top of the page.
    * ```normalize```: Boolean option to normalize the table to per 90. Default value is false.
    * ```player```: Boolean option to scrape player data instead of squad data. Default value is false.
* Outputs
    * If scraping squad stats: 2 Pandas DataFrames, one containing stats for the squads (e.g. goals for), the other with stats versus the squads (e.g. goals against)
    * If scraping player stats: 1 Pandas DataFrame

## scrape_passing(year, league, normalize=False, player=False)
* Inputs
    * ```year```: The calendar year the season ended in. E.g. for the 2019/2020 season, enter 2020 (type int, not string).
    * ```league```: The source league of the data. The supported leagues are listed at the top of the page.
    * ```normalize```: Boolean option to normalize the table to per 90. Default value is false.
    * ```player```: Boolean option to scrape player data instead of squad data. Default value is false.
* Outputs
    * If scraping squad stats: 2 Pandas DataFrames, one containing stats for the squads (e.g. goals for), the other with stats versus the squads (e.g. goals against)
    * If scraping player stats: 1 Pandas DataFrame

## scrape_passing_types(year, league, normalize=False, player=False)
* Inputs
    * ```year```: The calendar year the season ended in. E.g. for the 2019/2020 season, enter 2020 (type int, not string).
    * ```league```: The source league of the data. The supported leagues are listed at the top of the page.
    * ```normalize```: Boolean option to normalize the table to per 90. Default value is false.
    * ```player```: Boolean option to scrape player data instead of squad data. Default value is false.
* Outputs
    * If scraping squad stats: 2 Pandas DataFrames, one containing stats for the squads (e.g. goals for), the other with stats versus the squads (e.g. goals against)
    * If scraping player stats: 1 Pandas DataFrame

## scrape_goal_shot_creation(year, league, normalize=False, player=False)
* Inputs
    * ```year```: The calendar year the season ended in. E.g. for the 2019/2020 season, enter 2020 (type int, not string).
    * ```league```: The source league of the data. The supported leagues are listed at the top of the page.
    * ```normalize```: Boolean option to normalize the table to per 90. Default value is false.
    * ```player```: Boolean option to scrape player data instead of squad data. Default value is false.
* Outputs
    * If scraping squad stats: 2 Pandas DataFrames, one containing stats for the squads (e.g. goals for), the other with stats versus the squads (e.g. goals against)
    * If scraping player stats: 1 Pandas DataFrame

## scrape_defensive(year, league, normalize=False, player=False)
* Inputs
    * ```year```: The calendar year the season ended in. E.g. for the 2019/2020 season, enter 2020 (type int, not string).
    * ```league```: The source league of the data. The supported leagues are listed at the top of the page.
    * ```normalize```: Boolean option to normalize the table to per 90. Default value is false.
    * ```player```: Boolean option to scrape player data instead of squad data. Default value is false.
* Outputs
    * If scraping squad stats: 2 Pandas DataFrames, one containing stats for the squads (e.g. goals for), the other with stats versus the squads (e.g. goals against)
    * If scraping player stats: 1 Pandas DataFrame

## scrape_possession(year, league, normalize=False, player=False)
* Inputs
    * ```year```: The calendar year the season ended in. E.g. for the 2019/2020 season, enter 2020 (type int, not string).
    * ```league```: The source league of the data. The supported leagues are listed at the top of the page.
    * ```normalize```: Boolean option to normalize the table to per 90. Default value is false.
    * ```player```: Boolean option to scrape player data instead of squad data. Default value is false.
* Outputs
    * If scraping squad stats: 2 Pandas DataFrames, one containing stats for the squads (e.g. goals for), the other with stats versus the squads (e.g. goals against)
    * If scraping player stats: 1 Pandas DataFrame

## scrape_playing_time(year, league, normalize=False, player=False)
* Inputs
    * ```year```: The calendar year the season ended in. E.g. for the 2019/2020 season, enter 2020 (type int, not string).
    * ```league```: The source league of the data. The supported leagues are listed at the top of the page.
    * ```normalize```: Boolean option to normalize the table to per 90. Default value is false.
    * ```player```: Boolean option to scrape player data instead of squad data. Default value is false.
* Outputs
    * If scraping squad stats: 2 Pandas DataFrames, one containing stats for the squads (e.g. goals for), the other with stats versus the squads (e.g. goals against)
    * If scraping player stats: 1 Pandas DataFrame

## scrape_misc(year, league, normalize=False, player=False)
* Inputs
    * ```year```: The calendar year the season ended in. E.g. for the 2019/2020 season, enter 2020 (type int, not string).
    * ```league```: The source league of the data. The supported leagues are listed at the top of the page.
    * ```normalize```: Boolean option to normalize the table to per 90. Default value is false.
    * ```player```: Boolean option to scrape player data instead of squad data. Default value is false.
* Outputs
    * If scraping squad stats: 2 Pandas DataFrames, one containing stats for the squads (e.g. goals for), the other with stats versus the squads (e.g. goals against)
    * If scraping player stats: 1 Pandas DataFrame

## scrape_season(year, league, normalize=False, player=False)
* Inputs
    * ```year```: The calendar year the season ended in. E.g. for the 2019/2020 season, enter 2020 (type int, not string).
    * ```league```: The source league of the data. The supported leagues are listed at the top of the page.
    * ```normalize```: Boolean option to normalize the table to per 90. Default value is false.
    * ```player```: Boolean option to scrape player data instead of squad data. Default value is false.
* Outputs
    * A dict, containing the outputs of the above functions for scraping seasonal data.