# Crate Configuration

> Suggested header image: `crate-config-explained.png`

Each crate lives in its own YAML file inside the `crates/` folder. That keeps the system scalable and easy to organize.

## Example Structure

```yaml
id: "legendary_crate"

display:
  name: "<gradient:#FFD700:#FF4500><bold>Legendary Crate</bold></gradient>"
  material: RESPAWN_ANCHOR
  custom-model-data: 0
  lore:
    - "<gold>The most powerful crate!"

animation:
  type: VORTEX
  settings:
    duration: 80
    particle: DRAGON_BREATH

hologram:
  enabled: true
  lines:
    - "<gradient:#FFD700:#FF4500><bold>✦ LEGENDARY CRATE ✦</bold></gradient>"
    - "<gray>Right-click to open"
    - "<gray>Left-click to preview"

keys:
  physical:
    material: NETHER_STAR
    name: "<gradient:#FFD700:#FF4500>Legendary Key</gradient>"
    enchant-glow: true
  virtual:
    enabled: true

selective-rewards:
  enabled: false
  slot-count: 3

crate-item:
  enabled: true
  material: ENDER_CHEST

pushback:
  enabled: true
  strength: 1.5

pity:
  enabled: true
  thresholds:
    epic: 15
    legendary: 40
    mythic: 100
```

## Top-Level Sections

| Section | Purpose |
|---|---|
| `id` | Internal crate id used by commands and storage |
| `display` | Name, material, model data, lore |
| `animation` | The crate opening animation and its settings |
| `hologram` | Floating text and optional item above the crate |
| `particles` | Idle particle presets around the crate block |
| `keys` | Physical and virtual key behavior |
| `sounds` | Open, win, and rare-win sound profile |
| `open-cost` | Optional economy cost |
| `open-cooldown` | Delay between opens |
| `open-permission` | Optional permission gate |
| `required-inventory-slots` | Minimum free inventory space required |
| `selective-rewards` | Lets players choose a reward from a subset |
| `crate-item` | Portable inventory item version of the crate |
| `pushback` | Deny feedback by pushing players away |
| `key-requirements` | Require multiple key types or crate keys |
| `pity` | Guaranteed high-rarity behavior after thresholds |
| `milestones` | Bonus rewards at defined open counts |
| `schedule` | Timed availability |
| `rarities` | Weighting and broadcast policy per rarity |
| `rewards` | The reward pool itself |

## Physical and Virtual Keys

VortexCrates supports both:

- physical keys stored as real items with anti-dupe tagging
- virtual keys stored in backend storage and viewed in GUI balances

Use both when you want monetized keys, event rewards, and staff grants to coexist cleanly.

## Selective Rewards

Selective rewards let you replace pure luck with controlled choice.

```yaml
selective-rewards:
  enabled: true
  slot-count: 3
```

This is one of the features that helps VortexCrates feel premium instead of generic.

## Portable Crate Items

Portable crate items let you distribute crates as inventory items:

```yaml
crate-item:
  enabled: true
  material: ENDER_CHEST
  custom-model-data: 0
```

This works well for stores, battle passes, events, and quest rewards.

## Multi-Key Requirements

Use this when one open should consume multiple keys across multiple crate systems.

```yaml
key-requirements:
  - crate: legendary_crate
    type: virtual
    amount: 1
  - crate: vote_crate
    type: virtual
    amount: 3
```

## Reward Definitions

Each reward can include display data, real items, commands, salvage value, rarity, and optional player limits.

That means a single crate can reward:

- vanilla items
- enchanted items
- economy payouts
- command-based products
- custom permission grants
- one-time collectible rewards

## Practical Design Advice

- use simple crates first and advanced crates later
- do not overload one crate with too many top-tier items
- match the animation style to the crate theme
- use selective rewards only where player agency improves the design
- reserve multi-key requirements for progression or prestige content

## Feature Pack — extra fields

These optional fields are recognized by the [Feature Pack and Progression](Feature-Pack-and-Progression) module.

### Crate-level

| Field | Type | Meaning |
|---|---|---|
| `mystery-pool` | `string[]` | List of crate ids this crate redirects to on open. The pick is uniform random and resolved before the reward roll. |

```yaml
id: mystery_box
mystery-pool: [common_crate, rare_crate, epic_crate]
```

### Per-reward

| Field | Type | Default | Meaning |
|---|---|---|---|
| `mythic` | `boolean` | `false` | Marks the reward as Mythic — triggers Jackpot Broadcast, Showcase Hologram, Discord webhook and Hall of Fame entry. |
| `animation-override` | `string` | (none) | Use this animation type instead of the crate default for this single reward. |
| `world-whitelist` | `string[]` | (any) | Reward is only eligible while the player is in one of these worlds. |
| `min-player-level` | `int` | `-1` | Player must be at least this XP level to win the reward. |
| `auto-sell-price` | `int` | `-1` | Price paid to opted-in players when this reward is auto-sold. Falls back to `salvage-value` if unset. |
| `required-quests` | `string[]` | (none) | The named quests must all be completed before this reward becomes eligible. |
| `tier-unlock-requirements` | `string[]` | (none) | Tokens like `mastery:25`, `pass:50`, `quest:weekly-grinder`. All must pass. |

```yaml
rewards:
  - id: dragon_egg
    rarity: mythic
    mythic: true
    animation-override: HALO
    world-whitelist: ["world", "world_nether"]
    min-player-level: 30
    auto-sell-price: 5000
    required-quests: ["weekly-grinder"]
    tier-unlock-requirements: ["mastery:25"]
```
