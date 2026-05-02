# Integrations and Placeholders

> Suggested header image: `integrations-and-placeholders.png`

VortexCrates is built to fit into larger server stacks instead of acting like an isolated crate island.

## Supported Integrations

The current project surfaces support or soft-dependencies for:

- Vault
- PlaceholderAPI
- Citizens
- WorldGuard
- ItemsAdder
- Oraxen
- Redis-based network sync

## What These Integrations Are Good For

| Integration | Why you would use it |
|---|---|
| Vault | economy costs and reward payouts |
| PlaceholderAPI | scoreboard, menu, hologram, and chat placeholders |
| Citizens | NPC-driven crate experiences or presentations |
| WorldGuard | location-aware protection and region design |
| ItemsAdder | premium custom item rewards |
| Oraxen | premium custom item rewards |

## PlaceholderAPI Placeholders

Verified placeholders documented by the project:

| Placeholder | Meaning |
|---|---|
| `%vortexcrates_keys_<crate>%` | virtual key count for a crate |
| `%vortexcrates_keys_total%` | total virtual keys |
| `%vortexcrates_opened_<crate>%` | number of opens for a specific crate |
| `%vortexcrates_opened_total%` | total crates opened |
| `%vortexcrates_dust%` | current dust balance |
| `%vortexcrates_luck_<crate>%` | pity counter value |

### Feature Pack Placeholders

These are exposed by the [Feature Pack and Progression](Feature-Pack-and-Progression) module:

| Placeholder | Meaning |
|---|---|
| `%vortexcrates_mastery_level%` | Crate Mastery level |
| `%vortexcrates_mastery_xp%` | Total XP earned |
| `%vortexcrates_mastery_next%` | XP threshold for next level |
| `%vortexcrates_mastery_needed%` | XP remaining to next level |
| `%vortexcrates_mastery_progress%` | Percent into current level (0–100, 1 decimal) |
| `%vortexcrates_pass_points%` | Crate Pass points earned this season |
| `%vortexcrates_pass_tier%` | Highest pass tier reached |
| `%vortexcrates_pass_next_tier%` | Next pass tier threshold (or `MAX`) |
| `%vortexcrates_luckyhour_active%` | `true` / `false` |
| `%vortexcrates_luckyhour_multiplier%` | Current Lucky Hour multiplier (or `1.00`) |
| `%vortexcrates_luckyhour_remaining%` | Seconds remaining (or `0`) |
| `%vortexcrates_vault_count%` | Items waiting in the Pending Vault |
| `%vortexcrates_reroll_tokens%` | Reroll Tokens currently in inventory |
| `%vortexcrates_autosell_count%` | Reward ids the player has opted-in for auto-sell |
| `%vortexcrates_afk%` | `true` if the player is currently AFK |
| `%vortexcrates_quest_<id>_progress%` | Current progress for a configured quest |
| `%vortexcrates_quest_<id>_goal%` | Goal value for that quest |
| `%vortexcrates_quest_<id>_done%` | `true` if completed |
| `%vortexcrates_hof_<rank>%` | Mythic Hall of Fame entry, 1..50, formatted `Player » Reward (crate)` |

## MiniMessage Support

Player-facing strings are designed around MiniMessage. That means you can use:

- gradients
- RGB and hex colors
- bold, italic, and decoration
- cleaner modern formatting than legacy section-sign text

## Discord Webhook

The main config includes a Discord webhook slot:

```yaml
discord:
  webhook-url: ""
```

Use this for announcement or reward-related integrations where relevant.

## Practical Integration Advice

- install only the integrations you actually use
- keep economy logic consistent across your server stack
- test custom-item rewards before listing a crate for sale
- verify placeholder outputs on a live server before wiring them into scoreboards
