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
