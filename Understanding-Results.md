# Understanding the Results

## Statistics

Depending on your settings, a successful query can show:

- **Final K/D**: overall Bed Wars final-kill/death ratio.
- **Doubles Final K/D**: final-kill/death ratio in doubles.
- **4v4v4v4 Final K/D**: final-kill/death ratio in fours.
- **Total Wins**: total Bed Wars wins.

If a statistic is absent from the public profile page, the mod displays **Stats Not Found** instead of inventing a value.

## Team grouping and colours

During a detected Bed Wars game, WebProfileViewer reads the current roster and sidebar to associate players with teams. `/weball` then keeps players from the same team together and uses the corresponding team colour.

If the team layout cannot be read, the player query still continues. The mod falls back to its normal ungrouped formatting instead of cancelling the entire query.

## Dangerous-player summary

When enabled, the summary is displayed after `/weball`. It contains:

- players whose overall FKDR is higher than your configured threshold;
- nicked players detected during the full-game query;
- players whose data could not be fetched, marked separately from successful results.

When team information is available, the summary is grouped by team.

## Nicked players and query failures

WebProfileViewer handles common failures separately:

- **This player is nicked!**: the requested profile returned not found while the player was recognized as part of the current game query.
- **This player does not exist!**: a single-player lookup outside that current-game context returned not found.
- **Too many requests**: the website rate-limited the request.
- **Network error**: the profile page could not be reached because of a connection problem.
- **Could not fetch player data**: another request or parsing error occurred.

Nicked names are styled differently from ordinary failed queries so they remain visible in the result list.
