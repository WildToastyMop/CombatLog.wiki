# Installation

CombatLog is server-side. Install it on the server; clients do not need it, though it works in singleplayer and LAN worlds when installed there.

## Supported versions

| Minecraft versions | Loaders | Java |
| --- | --- | --- |
| 26.1, 26.1.1, 26.1.2, 26.2, 26.3 | Fabric, NeoForge | 25 |
| 1.21.11 | Fabric, NeoForge | 21 |
| 1.21.6, 1.21.7, 1.21.8, 1.21.9, 1.21.10 | Fabric, NeoForge | 21 |
| 1.21, 1.21.1 | Fabric, NeoForge | 21 |
| 1.20.1 | Fabric, Forge | 17 |

Each row is one jar. A jar is built against one Minecraft version but loads on every version in its row, so the file name only shows the version it was built against: `combatlog-2.8.6-fabric+1.21.10.jar` is the jar for 1.21.6 to 1.21.10, and `combatlog-2.8.6-fabric+26.1.2.jar` is the jar for 26.1 to 26.3. Pick the row that lists your server's version on the [releases page](https://github.com/WildToastyMop/CombatLog/releases).

The Java column is what the server has to run.

On Fabric, Fabric Loader and Fabric API are required. They are declared as dependencies, so the game will not start without them.

## Installing

Drop the jar in the server's `mods` folder and start the server. The first start writes `config/combatlog.toml`; the defaults are playable as they are.

Modpacks are welcome to include the mod.