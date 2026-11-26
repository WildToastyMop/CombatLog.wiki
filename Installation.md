# Installation

CombatLog is server-side. Install it on the server; clients do not need it, though it works in singleplayer and LAN worlds when installed there.

## Supported versions

| Minecraft | Loaders | Java |
| --- | --- | --- |
| 26.1.2 | Fabric, NeoForge | 25 |
| 1.21.11 | Fabric, NeoForge | 21 |
| 1.21.10 | Fabric, NeoForge | 21 |
| 1.21.1 | Fabric, NeoForge | 21 |
| 1.20.1 | Fabric, Forge | 17 |

The Java column is what the server has to run. Pick the jar for your loader and Minecraft version from the [releases page](https://github.com/WildToastyMop/CombatLog/releases); the file name ends with both, e.g. `combatlog-2.8.6-fabric+1.21.1.jar`.

On Fabric, Fabric Loader and Fabric API are required. They are declared as dependencies, so the game will not start without them.

## Installing

Drop the jar in the server's `mods` folder and start the server. The first start writes `config/combatlog.toml`; the defaults are playable as they are.

Modpacks are welcome to include the mod.
