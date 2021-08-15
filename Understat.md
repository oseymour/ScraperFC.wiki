Team match data, league tables, shot data, and various other team data from the EPL, La Liga, Bundesliga, Serie A, and Ligue 1 can be scraped from Understat at this time.

---

# Import
```
import ScraperFC as sfc
scraper = sfc.Understat()
# scrape data
scraper.close() # close Selenium webdriver
```

---

## get_season_link(self, year, league)
* Inputs
    * ```year```: The calendar year the season ended in. E.g. for the 2019/2020 season, enter 2020 (type int, not string).
    * ```league```: The supported leagues are "EPL", "La Liga", "Bundesliga", "Serie A", and "Ligue 1".
* Outputs
    * A string of the URL to the chosen season and league on FBRef.

## get_match_links(self, year, league)
* Inputs
    * ```year```: The calendar year the season ended in. E.g. for the 2019/2020 season, enter 2020 (type int, not string).
    * ```league```: The supported leagues are "EPL", "La Liga", "Bundesliga", "Serie A", and "Ligue 1".
* Outputs
    * A list of links to the match reports of the chosen season and league on FBRef.

## get_team_links(self, year, league)
* Inputs
    * ```year```: The calendar year the season ended in. E.g. for the 2019/2020 season, enter 2020 (type int, not string).
    * ```league```: The supported leagues are "EPL", "La Liga", "Bundesliga", "Serie A", and "Ligue 1".
* Outputs
    * A list of links to the team pages on Understat from the chosen league and season.

## scrape_match(link)
* Inputs
    * ```link```: URL to the match to be scraped
* Ouputs:
    * A Pandas Series containing the data for the scraped match.

## scrape_matches(year, save)
* Inputs
    * ```year```: The calendar year the season ended in. E.g. for the 2019/2020 season, enter 2020 (type int, not string).
    * ```save```: A boolean option to save the output dataframe to a CSV. Default value is false.
* Outputs
    * Pandas DataFrame containing all the matches of the scraped season.

## scrape_league_table(year, league, normalize=False)
* Inputs
    * ```year```: The calendar year the season ended in. E.g. for the 2019/2020 season, enter 2020 (type int, not string).
    * ```league```: The source league of the data. The only supported leagues are the "EPL", "La Liga", "Bundesliga", "Serie A", "Ligue 1".
    * ```normalize```: Boolean option to normalize the table to per 90. Default value is false.
* Outputs
    * Pandas DataFrame containing the league table.

## scrape_home_away_tables(year, league, normalize=False)
* Inputs
    * ```year```: The calendar year the season ended in. E.g. for the 2019/2020 season, enter 2020 (type int, not string).
    * ```league```: The source league of the data. The only supported leagues are the "EPL", "La Liga", "Bundesliga", "Serie A", "Ligue 1".
    * ```normalize```: Boolean option to normalize the table to per 90. Default value is false.
* Outputs
    * home table, away table. Both as Pandas DataFrames

## scrape_situations(year, league)
* Inputs
    * ```year```: The calendar year the season ended in. E.g. for the 2019/2020 season, enter 2020 (type int, not string).
    * ```league```: The source league of the data. The only supported leagues are the "EPL", "La Liga", "Bundesliga", "Serie A", "Ligue 1".
* Outputs
    * Pandas DataFrame with the situations data for each team in the chosen league and year.

## scrape_formations(year, league)
* Inputs
    * ```year```: The calendar year the season ended in. E.g. for the 2019/2020 season, enter 2020 (type int, not string).
    * ```league```: The source league of the data. The only supported leagues are the "EPL", "La Liga", "Bundesliga", "Serie A", "Ligue 1".
* Outputs
    * A dictionary with the teams in the chosen league and year as keys. Each team key has a dictionary with the used formations as keys, with each containing a Pandas DataFrame of the stats with that formation.

## scrape_game_states(year, league)
* Inputs
    * ```year```: The calendar year the season ended in. E.g. for the 2019/2020 season, enter 2020 (type int, not string).
    * ```league```: The source league of the data. The only supported leagues are the "EPL", "La Liga", "Bundesliga", "Serie A", "Ligue 1".
* Outputs
    * Pandas DataFrame with the game state data for each team in the chosen league and year.

## scrape_timing(year, league)
* Inputs
    * ```year```: The calendar year the season ended in. E.g. for the 2019/2020 season, enter 2020 (type int, not string).
    * ```league```: The source league of the data. The only supported leagues are the "EPL", "La Liga", "Bundesliga", "Serie A", "Ligue 1".
* Outputs
    * Pandas DataFrame with the timing data for each team in the chosen league and year.

## scrape_shot_zones(year, league)
* Inputs
    * ```year```: The calendar year the season ended in. E.g. for the 2019/2020 season, enter 2020 (type int, not string).
    * ```league```: The source league of the data. The only supported leagues are the "EPL", "La Liga", "Bundesliga", "Serie A", "Ligue 1".
* Outputs
    * Pandas DataFrame with the shot zones data for each team in the chosen league and year.

## scrape_attack_speed(year, league)
* Inputs
    * ```year```: The calendar year the season ended in. E.g. for the 2019/2020 season, enter 2020 (type int, not string).
    * ```league```: The source league of the data. The only supported leagues are the "EPL", "La Liga", "Bundesliga", "Serie A", "Ligue 1".
* Outputs
    * Pandas DataFrame with the attack speeds data for each team in the chosen league and year.

## scrape_shot_results(year, league)
* Inputs
    * ```year```: The calendar year the season ended in. E.g. for the 2019/2020 season, enter 2020 (type int, not string).
    * ```league```: The source league of the data. The only supported leagues are the "EPL", "La Liga", "Bundesliga", "Serie A", "Ligue 1".
* Outputs
    * Pandas DataFrame with the shot results data for each team in the chosen league and year.

## scrape_shot_xy(year, league, save=False)
* Inputs
    * ```year```: The calendar year the season ended in. E.g. for the 2019/2020 season, enter 2020 (type int, not string).
    * ```league```: The source league of the data. The only supported leagues are the "EPL", "La Liga", "Bundesliga", "Serie A", "Ligue 1".
    * ```save```: Option to save the output to a JSON file. Default option is false.
* Outputs
    * A Dictionary object, with keys for each match ID from the season scraped. Each match ID sub-dictionary has two keys, one for the home team's shots and one for the away team's shots.

