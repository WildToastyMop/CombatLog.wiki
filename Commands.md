# Commands

All of them need permission level 4 (op).

| Command | Does |
| --- | --- |
| `/combatlog config list` | Every option with its current value |
| `/combatlog config get combat duration_seconds` | Read one value |
| `/combatlog config set combat duration_seconds 45` | Change one value |
| `/combatlog config add restrictions blocked_commands home` | Add to a list |
| `/combatlog config remove restrictions blocked_commands home` | Remove from a list |
| `/combatlog config reset combat duration_seconds` | Back to the default |
| `/combatlog reload` | Reload the file from disk |
| `/combatlog set <player>` | Tag a player manually |

The command path is the table and key from the file, so `combat.duration_seconds` in the TOML is `combat duration_seconds` on the command line. `set` takes a comma separated list for list options.

Editing the config with these commands writes the file straight away, so `/combatlog reload` is only needed after changing the file by hand.
