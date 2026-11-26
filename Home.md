# CombatLog

A server-side mod that keeps players in combat for a short time after another player damages them, and punishes logging out during it.

When one player hits another, both are tagged for `combat.duration_seconds` (30 by default), refreshed with every hit. A tagged player who disconnects is killed and drops their items where they logged out, unless `disconnect.kill` is turned off. Restrictions can also block commands, items, blocks, elytra and ender pearls while tagged.

## Pages

| Page | What is there |
| --- | --- |
| [Installation](Installation) | Supported Minecraft versions, loaders and Java, and where the jar goes |
| [Configuration](Configuration) | Every option, its default, and how values are written |
| [Commands](Commands) | Editing the config in game, reloading, tagging players |
| [Troubleshooting](Troubleshooting) | Behaviour that looks like a bug but is a setting |

## Downloads

The latest release is on [Modrinth](https://modrinth.com/mod/combatlog) and [CurseForge](https://www.curseforge.com/minecraft/mc-mods/combatlog). The [releases page](https://github.com/WildToastyMop/CombatLog/releases) has a file for every loader and Minecraft version. Bugs and feature requests go to [issues](https://github.com/WildToastyMop/CombatLog/issues).
