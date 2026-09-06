# Quick Start

This guide takes you from download to your first in-game query.

## 1. Choose the correct version

WebProfileViewer builds are tied to an exact Minecraft version. Download the matching file from [Modrinth](https://modrinth.com/mod/webprofileviewer/versions).

| Your Minecraft version | Install this WebProfileViewer version |
| --- | --- |
| 1.21.11 | 1.4.7 |
| 26.1.2 | 1.5.1 |
| 26.2 | 1.6.1 |

Do not use a 26.2 build on 26.1.2, or a 26.1.2 build on 1.21.11.

## 2. Install the mod

1. Install [Fabric Loader](https://fabricmc.net/use/installer/) for your Minecraft version.
2. Download [Fabric API](https://modrinth.com/mod/fabric-api) for the same Minecraft version.
3. Put both the Fabric API `.jar` and WebProfileViewer `.jar` in your Minecraft `mods` folder.
4. Launch the Fabric profile from your launcher.

WebProfileViewer is client-side. No server-side installation is required.

## 3. Run your first query

Join Hypixel and enter Bed Wars, then type:

```
/weball
```

WebProfileViewer queries the players currently listed in the game. Results appear in chat. When team information is available, players are grouped and coloured by team.

To query only one player, type:

```
/web <username>
```

Player-name suggestions are available while typing the command.

## 4. Open settings

Press **F8** to open the WebProfileViewer menu, then open the settings screen. From there you can choose which statistics appear, whether your own team is skipped, whether queries start automatically, and how copy buttons behave.

## 5. Copy a result

When copy buttons are enabled, click the green **[C]** beside a player or beside the dangerous-player summary. The formatted result is copied to your clipboard.

Continue with [[Commands]] or [[Settings]].
