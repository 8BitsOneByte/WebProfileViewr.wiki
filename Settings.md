# Settings

Press **F8** in Minecraft to open the WebProfileViewer menu.

## Statistics and query settings

| Setting | Default | Effect |
| --- | --- | --- |
| Show dangerous players | On | Shows a summary after `/weball`. |
| Show overall FKDR | On | Displays the player's overall final-kill/death ratio. |
| Show doubles FKDR | On | Displays the doubles final-kill/death ratio. |
| Show fours FKDR | On | Displays the 4v4v4v4 final-kill/death ratio. |
| Show total wins | On | Displays total Bed Wars wins. |
| Skip own team | On | Excludes recognized teammates from `/weball`. |
| Auto query on start | Off | Runs a full-player query when a Bed Wars game begins. |
| Show copy buttons | On | Adds a clickable `[C]` button to query results and summaries. |
| Copy English text | Off | Copies English labels instead of the current game language. |

Changes are saved to `config/webprofileviewer.json` in your Minecraft directory.

## Suggested setups

### Simple lobby overview

Keep **Show dangerous players**, **Show overall FKDR**, **Skip own team** and **Show copy buttons** enabled. Disable the other statistics for a shorter chat output.

### Automatic match start

Enable **Auto query on start**. The mod waits briefly for the Bed Wars roster and then starts `/weball` automatically.

### Sharing with English-speaking teammates

Enable **Copy English text**. Your own display language does not change; only copied summaries use English labels.
