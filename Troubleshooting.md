# Troubleshooting

## Minecraft reports incompatible mods

Check that Minecraft, WebProfileViewer, Fabric Loader and Fabric API all target the same Minecraft version. WebProfileViewer builds are not interchangeable between 1.21.11, 26.1.2 and 26.2.

Return to [[Quick Start|Quick-Start]] for the version table.

## `/weball` appears to take a long time

The command queries multiple public profile pages and deliberately spaces requests to reduce rate limiting. A full player list therefore takes longer than `/web <username>`.

## Too many requests

The profile website returned HTTP 429. WebProfileViewer retries once, but continued querying may still be limited. Wait before trying again.

## The query shows a network error

Check your internet connection and confirm that `hypixel.net` can be reached. A network error is not treated as a nicked player.

## Players are not grouped by team

Team grouping depends on the current Bed Wars roster and sidebar being recognized. If that information is unavailable, WebProfileViewer falls back to ungrouped output and continues querying.

## Auto query did not start

Check that **Auto query on start** is enabled. It activates only after the mod detects a Bed Wars game and waits briefly for roster information.

You can always run `/weball` manually.

## Nothing is displayed

Open the settings with **F8** and enable at least one statistic or the dangerous-player summary. If every visible output is disabled, the mod refuses to start a query and shows an explanation in chat.

## Where is the configuration file?

The configuration is stored at:

```
.minecraft/config/webprofileviewer.json
```

Normal settings should be changed through the F8 menu.

If the problem continues, [open a GitHub issue](https://github.com/8BitsOneByte/WebProfileViewr/issues) and include your Minecraft version, WebProfileViewer version and the exact message shown in chat.
