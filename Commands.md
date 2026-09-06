# Commands

All WebProfileViewer commands are client-side commands. Their output is displayed only in your own chat unless you copy and share it yourself.

## Query one player

```
/web <username>
```

Shows the enabled statistics for one player. The command provides name suggestions from the current player list.

## Query the current player list

```
/weball
```

Queries the players currently shown in the player list. When Bed Wars team information is available, results are ordered and coloured by team. After the queries finish, the mod can display a dangerous-player summary.

The query is intentionally paced and may take some time when many players are present.

## Dangerous-player FKDR threshold

Show the current threshold:

```
/weball config Dangerous_Players_Final_KD get
```

Set a new threshold:

```
/weball config Dangerous_Players_Final_KD set <value>
```

Reset it to the default value of `1.0`:

```
/weball config Dangerous_Players_Final_KD reset
```

The value must be greater than zero. Players whose overall FKDR is higher than the configured threshold are added to the dangerous-player summary. Nicked players detected during the query are also included.
