This module uses the clubelo.com API. There is only one function:
```scrape_team_on_date(team, date)```
* Inputs:
    * ```team```: the team you want to get the ELO score of. Look at team's page on clubelo.com for how to format the team's name (look at the URL).
    * ```date```: YYYY-MM-DD format, as a string
* Outputs: the ELO score of the club on the nearest date to the requested date that clubelo.com has an ELO score for that team