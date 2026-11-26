# Troubleshooting

Most of these are settings rather than bugs.

## No player gets tagged

Only damage from another player tags by default. For mobs and other entities turn on `combat.mob_damage`; for everything, including fall and fire damage, turn on `combat.any_damage`. See [Configuration](Configuration).

## No countdown appears

Check `notice.enabled`. Turning it off also hides the messages shown for blocked commands, items and blocks.

## A player died when they logged out

That is what the mod does. Set `disconnect.kill` to false to leave them alive; `hooks.on_disconnect` can still run a command.

## A blocked item can still be used

Item blocking only affects right-click use. Something without a right-click action, like a sword, cannot be blocked this way.

## A blocked block can still be opened

Only right-click interactions are blocked.

## Elytra still work after tagging

`restrictions.elytra` stops players starting flight. Someone already flying is not brought down.

## Commands are rejected

Every `/combatlog` command needs permission level 4, which means op.

## Changes to the file have no effect

Run `/combatlog reload`. Commands like `/combatlog config set` write the file immediately and do not need it.

## Settings from an old version are gone

`config/combatlog-common.json5` is renamed to `combatlog-common.deprecated.json5` on startup and its values are not imported. Set the options again in `config/combatlog.toml`.
