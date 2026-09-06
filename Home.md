# WebProfileViewer Wiki

WebProfileViewer is a client-side Fabric mod that shows Hypixel Bed Wars player statistics directly in Minecraft. It can query one player or the current player list, organize results by team, highlight dangerous players, and provide one-click copy buttons.

**New here? Start with the [[Quick Start|Quick-Start]] guide.**

中文用户可以阅读：[[简体中文快速开始]]

## Download

Download WebProfileViewer from its official [Modrinth page](https://modrinth.com/mod/webprofileviewer). Choose the file that exactly matches your Minecraft version.

| Minecraft | WebProfileViewer | Minimum Fabric Loader | Tested Fabric API |
| --- | --- | --- | --- |
| 1.21.11 | 1.4.7 | 0.18.4 | 0.141.2+1.21.11 |
| 26.1.2 | 1.5.1 | 0.19.2 | 0.147.0+26.1.2 |
| 26.2 | 1.6.1 | 0.19.3 | 0.152.2+26.2 |

The mod must be installed together with Fabric API. It is client-side, so it does not need to be installed on a server.

## First query

After joining Minecraft:

1. Join Hypixel and enter a Bed Wars game.
2. Run `/weball` to query the players currently listed in your game.
3. Run `/web <username>` when you only want to query one player.
4. Press **F8** to open the WebProfileViewer settings.

The default configuration shows overall FKDR, doubles FKDR, fours FKDR and total wins. It also creates a dangerous-player summary after `/weball`.

## What it can do

- Query one player with `/web <username>`.
- Query the current player list with `/weball`.
- Group and colour results using Bed Wars teams when team information is available.
- Highlight players above a configurable FKDR threshold.
- Recognize nicked players during a detected Bed Wars game.
- Skip your own team during full-game queries.
- Start a query automatically when a Bed Wars game begins.
- Copy individual results or the dangerous-player summary with one click.
- Display copied text in either the game language or English.

## Documentation

- [[Quick Start|Quick-Start]]
- [[Commands]]
- [[Settings]]
- [[Understanding the Results|Understanding-Results]]
- [[Troubleshooting]]

## Project links

- [Download on Modrinth](https://modrinth.com/mod/webprofileviewer)
- [Source code](https://github.com/8BitsOneByte/WebProfileViewr)
- [Report a bug](https://github.com/8BitsOneByte/WebProfileViewr/issues)
