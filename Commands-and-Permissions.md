# Commands and Permissions

> Suggested header image: `commands-reference.png`

VortexCrates uses `/vortexcrates` as the main command, with these aliases:

```text
/vc
/vcrates
```

## Command Reference

| Command | What it does | Permission |
|---|---|---|
| `/vc help` | Shows command help | none |
| `/vc reload` | Reloads config, messages, crates, holograms, particles, and hooks | `vortexcrates.command.reload` |
| `/vc give <player> <crate> <physical|virtual> <amount>` | Gives crate keys to one player | `vortexcrates.command.give` |
| `/vc giveall <crate> <physical|virtual> <amount>` | Gives keys to all online players | `vortexcrates.command.giveall` |
| `/vc set <crate>` | Links the targeted block to a crate | `vortexcrates.command.set` |
| `/vc remove` | Removes crate mapping from the targeted block | `vortexcrates.command.remove` |
| `/vc list` | Lists all loaded crates | `vortexcrates.command.list` |
| `/vc preview <crate>` | Opens the reward preview GUI | none |
| `/vc keys [player]` | Opens key balance GUI | self: none, others: `vortexcrates.command.keys.others` |
| `/vc history [player]` | Opens crate history GUI | self: none, others: `vortexcrates.command.history.others` |
| `/vc open <player> <crate>` | Force-opens a crate for a target player | `vortexcrates.command.open` |
| `/vc dust` | Opens the dust GUI | none |
| `/vc migrate <plugin>` | Imports supported data from another crate plugin | `vortexcrates.command.migrate` |
| `/vc editor` | Opens the in-game crate editor | `vortexcrates.command.editor` |
| `/vc voucher <key|open> <crate> <amount> [player]` | Gives key or open vouchers | `vortexcrates.command.voucher` |
| `/vc bulkopen <player> <crate> <amount>` | Starts a mass-open session | `vortexcrates.command.bulkopen` |
| `/vc massopen <player> <crate> <amount>` | Alias for bulk open | `vortexcrates.command.bulkopen` |
| `/vc top [opens|lucky|<crate>]` | Opens leaderboard GUI | none |
| `/vc leaderboard [opens|lucky|<crate>]` | Alias for leaderboard | none |
| `/vc lb [opens|lucky|<crate>]` | Alias for leaderboard | none |
| `/vc audit [count]` | Shows recent admin audit entries | `vortexcrates.command.audit` |

## Feature Pack Commands

These commands ship with the [Feature Pack and Progression](Feature-Pack-and-Progression) module.

| Command | What it does | Permission |
|---|---|---|
| `/vc gift <player> <crate> [count]` | Send virtual keys to another player | `vortexcrates.command.gift` (default true) |
| `/vc vault` | Open the player's Pending Reward Vault | none |
| `/vc historygui` (alias `/vc hgui`) | Open the 54-slot personal history GUI | none |
| `/vc stats` | Open the server-wide stats GUI | none |
| `/vc pass` | Show Crate Pass points and tier list | none |
| `/vc mastery` (alias `/vc level`) | Show Crate Mastery level and XP bar | none |
| `/vc quests` | Show daily / weekly quest progress | none |
| `/vc autosell` | List opted-in reward ids for auto-sell | none |
| `/vc autosell toggle <rewardId>` | Toggle a reward id in/out of the auto-sell list | none |
| `/vc rerolltoken <player> [count]` | Grant Reroll Tokens to a player | `vortexcrates.command.rerolltoken` |
| `/vc luckyhour <start\|stop\|status> [minutes] [multiplier]` | Toggle the server-wide Lucky Hour buff | `vortexcrates.command.luckyhour` |
| `/vc hof` (alias `/vc halloffame`) | Show the Mythic Hall of Fame | none |

## Common Examples

```text
/vc give Megri legendary_crate virtual 3
/vc giveall vote_crate physical 1
/vc set legendary_crate
/vc preview legendary_crate
/vc voucher key vote_crate 5 Megri
/vc bulkopen Megri vote_crate 10
/vc audit 50
```

## Permission Strategy

VortexCrates separates destructive and administrative actions from player-facing actions.

Good default policy:

- let players use preview, self keys, self history, dust, and leaderboard pages
- reserve give, set, remove, migrate, voucher, bulk open, reload, and audit for staff

## Notes for Staff Teams

- `set` and `remove` are player-only because they depend on a targeted block.
- `keys` and `history` support viewing another player only when the sender has the `.others` permission.
- `audit` is especially useful on premium servers that want traceability for staff actions.

## Recommended Rank Split

| Role | Suggested access |
|---|---|
| Players | preview, keys, history, dust, leaderboard |
| Helpers | player-facing tools only |
| Moderators | preview and player assistance only |
| Admins | give, set, remove, voucher, bulkopen |
| Owners | reload, migrate, audit, full control |
