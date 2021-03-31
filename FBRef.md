Match data and seasonal squad data can be scraped from FBRef for the EPL, La Liga, Bundesliga, Serie A, and Ligue 1.

* Match data
    * [scrape_match](#scrape_matchlink-league)
    * [scrape_matches](#scrape_matchesyear-league-save)
* Seasonal squad data
    * [scrape_league_table](#scrape_league_tableyear-league-normalize)
    * [scrape_standard](#scrape_standardyear-league-normalize)
    * [scrape_gk](#scrape_gkyear-league-normalize)
    * [scrape_adv_gk](#scrape_adv_gkyear-league-normalize)
    * [scrape_shooting](#scrape_shootingyear-league-normalize)
    * [scrape_passing](#scrape_passingyear-league-normalize)
    * [scrape_passing_types](#scrape_passing_typesyear-league-normalize)
    * [scrape_goal_shot_creation](#scrape_goal_shot_creationyear-league-normalize)
    * [scrape_defensive](#scrape_defensiveyear-league-normalize)
    * [scrape_possession](#scrape_possessionyear-league-normalize)
    * [scrape_playing_time](#scrape_playing_timeyear-league-normalize)
    * [scrape_misc](#scrape_miscyear-league-normalize)
    * [scrape_season](#scrape_seasonyear-league-normalize)

# Import
```
import ScraperFC as sfc
scraper = sfc.FBRef()
# scrape data
scraper.close() # close Selenium webdriver
```

# scrape_match(link, league)
* Inputs
    * ```link```: URL to the match to be scraped
    * ```league```: The league the match was a part of. The supported leagues are "EPL", "La Liga", "Bundesliga", "Serie A", and "Ligue 1".
* Outputs
    * A Pandas series containing the data from the scraped match.

# scrape_matches(year, league, save)
* Inputs
   * ```year```: The calendar year the season ended in. E.g. for the 2019/2020 season, enter 2020 (type int, not string).
   * ```league```: The league to be scraped. The supported leagues are "EPL", "La Liga", "Bundesliga", "Serie A", and "Ligue 1".
   * ```save```: A boolean option to save the output dataframe to a CSV. Default value is false.
* Outputs
    * Pandas DataFrame containing all the matches of the scraped season.

# scrape_league_table(year, league, normalize)
* Inputs
	* ```year```: The calendar year the season ended in. E.g. for the 2019/2020 season, enter 2020 (type int, not string).
	* ```league```: The source league of the data. The only supported leagues are the "EPL", "La Liga", "Bundesliga", "Serie A", "Ligue 1".
	* ```normalize```: Boolean option to normalize the table to per 90. Default value is false.
* Outputs
	* Pandas DataFrame containing the league table.

# scrape_standard(year, league, normalize)
* Inputs
	* ```year```: The calendar year the season ended in. E.g. for the 2019/2020 season, enter 2020 (type int, not string).
	* ```league```: The source league of the data. The only supported leagues are the "EPL", "La Liga", "Bundesliga", "Serie A", "Ligue 1".
	* ```normalize```: Boolean option to normalize the table to per 90. Default value is false.
* Outputs
	* 2 Pandas DataFrames, one containing stats for the squads (e.g. goals for), the other with stats versus the squads (e.g. goals against)

# scrape_gk(year, league, normalize)
* Inputs
	* ```year```: The calendar year the season ended in. E.g. for the 2019/2020 season, enter 2020 (type int, not string).
	* ```league```: The source league of the data. The only supported leagues are the "EPL", "La Liga", "Bundesliga", "Serie A", "Ligue 1".
	* ```normalize```: Boolean option to normalize the table to per 90. Default value is false.
* Outputs
	* 2 Pandas DataFrames, one containing stats for the squads (e.g. goals for), the other with stats versus the squads (e.g. goals against)

# scrape_adv_gk(year, league, normalize)
* Inputs
	* ```year```: The calendar year the season ended in. E.g. for the 2019/2020 season, enter 2020 (type int, not string).
	* ```league```: The source league of the data. The only supported leagues are the "EPL", "La Liga", "Bundesliga", "Serie A", "Ligue 1".
	* ```normalize```: Boolean option to normalize the table to per 90. Default value is false.
* Outputs
	* 2 Pandas DataFrames, one containing stats for the squads (e.g. goals for), the other with stats versus the squads (e.g. goals against)

# scrape_shooting(year, league, normalize)
* Inputs
	* ```year```: The calendar year the season ended in. E.g. for the 2019/2020 season, enter 2020 (type int, not string).
	* ```league```: The source league of the data. The only supported leagues are the "EPL", "La Liga", "Bundesliga", "Serie A", "Ligue 1".
	* ```normalize```: Boolean option to normalize the table to per 90. Default value is false.
* Outputs
	* 2 Pandas DataFrames, one containing stats for the squads (e.g. goals for), the other with stats versus the squads (e.g. goals against)

# scrape_passing(year, league, normalize)
* Inputs
	* ```year```: The calendar year the season ended in. E.g. for the 2019/2020 season, enter 2020 (type int, not string).
	* ```league```: The source league of the data. The only supported leagues are the "EPL", "La Liga", "Bundesliga", "Serie A", "Ligue 1".
	* ```normalize```: Boolean option to normalize the table to per 90. Default value is false.
* Outputs
	* 2 Pandas DataFrames, one containing stats for the squads (e.g. goals for), the other with stats versus the squads (e.g. goals against)

# scrape_passing_types(year, league, normalize)
* Inputs
	* ```year```: The calendar year the season ended in. E.g. for the 2019/2020 season, enter 2020 (type int, not string).
	* ```league```: The source league of the data. The only supported leagues are the "EPL", "La Liga", "Bundesliga", "Serie A", "Ligue 1".
	* ```normalize```: Boolean option to normalize the table to per 90. Default value is false.
* Outputs
	* 2 Pandas DataFrames, one containing stats for the squads (e.g. goals for), the other with stats versus the squads (e.g. goals against)

# scrape_goal_shot_creation(year, league, normalize)
* Inputs
	* ```year```: The calendar year the season ended in. E.g. for the 2019/2020 season, enter 2020 (type int, not string).
	* ```league```: The source league of the data. The only supported leagues are the "EPL", "La Liga", "Bundesliga", "Serie A", "Ligue 1".
	* ```normalize```: Boolean option to normalize the table to per 90. Default value is false.
* Outputs
	* 2 Pandas DataFrames, one containing stats for the squads (e.g. goals for), the other with stats versus the squads (e.g. goals against)

# scrape_defensive(year, league, normalize)
* Inputs
	* ```year```: The calendar year the season ended in. E.g. for the 2019/2020 season, enter 2020 (type int, not string).
	* ```league```: The source league of the data. The only supported leagues are the "EPL", "La Liga", "Bundesliga", "Serie A", "Ligue 1".
	* ```normalize```: Boolean option to normalize the table to per 90. Default value is false.
* Outputs
	* 2 Pandas DataFrames, one containing stats for the squads (e.g. goals for), the other with stats versus the squads (e.g. goals against)

# scrape_possession(year, league, normalize)
* Inputs
	* ```year```: The calendar year the season ended in. E.g. for the 2019/2020 season, enter 2020 (type int, not string).
	* ```league```: The source league of the data. The only supported leagues are the "EPL", "La Liga", "Bundesliga", "Serie A", "Ligue 1".
	* ```normalize```: Boolean option to normalize the table to per 90. Default value is false.
* Outputs
	* 2 Pandas DataFrames, one containing stats for the squads (e.g. goals for), the other with stats versus the squads (e.g. goals against)

# scrape_playing_time(year, league, normalize)
* Inputs
	* ```year```: The calendar year the season ended in. E.g. for the 2019/2020 season, enter 2020 (type int, not string).
	* ```league```: The source league of the data. The only supported leagues are the "EPL", "La Liga", "Bundesliga", "Serie A", "Ligue 1".
	* ```normalize```: Boolean option to normalize the table to per 90. Default value is false.
* Outputs
	* 2 Pandas DataFrames, one containing stats for the squads (e.g. goals for), the other with stats versus the squads (e.g. goals against)

# scrape_misc(year, league, normalize)
* Inputs
	* ```year```: The calendar year the season ended in. E.g. for the 2019/2020 season, enter 2020 (type int, not string).
	* ```league```: The source league of the data. The only supported leagues are the "EPL", "La Liga", "Bundesliga", "Serie A", "Ligue 1".
	* ```normalize```: Boolean option to normalize the table to per 90. Default value is false.
* Outputs
	* 2 Pandas DataFrames, one containing stats for the squads (e.g. goals for), the other with stats versus the squads (e.g. goals against)

# scrape_season(year, league, normalize)
* Inputs
	* ```year```: The calendar year the season ended in. E.g. for the 2019/2020 season, enter 2020 (type int, not string).
	* ```league```: The source league of the data. The only supported leagues are the "EPL", "La Liga", "Bundesliga", "Serie A", "Ligue 1".
	* ```normalize```: Boolean option to normalize the table to per 90. Default value is false.
* Outputs
	* A dict, containing the outputs of the above functions for scraping squad seasonal data.