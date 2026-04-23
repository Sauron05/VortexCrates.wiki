# Rewards and Progression

> Suggested header image: `rewards-and-progression.png`

VortexCrates is built around more than weighted reward rolls. It includes layered progression systems that keep crates engaging even after the novelty of the first opening is gone.

## Reward Types

VortexCrates can drive multiple reward styles inside the same crate:

- direct items
- command rewards
- economy rewards
- custom or modeled items
- limited rewards with player win caps

## Pity System

The pity system protects players from endless bad luck.

Example:

```yaml
pity:
  enabled: true
  thresholds:
    epic: 15
    legendary: 40
    mythic: 100
```

This means a player who keeps missing a high tier will eventually hit a guaranteed threshold.

That is one of the strongest premium design advantages VortexCrates has over simpler crate plugins.

## Milestones

Milestones reward long-term engagement.

```yaml
milestones:
  5:
    reward: "money_25000"
  25:
    reward: "god_sword"
  100:
    reward: "custom_title"
```

This turns crates into progression content, not just one-off purchases.

## Streaks

The streak system encourages players to keep returning on consecutive days.

Configured globally in `config.yml`:

```yaml
streaks:
  enabled: true
  multiplier-per-day: 0.05
  max-multiplier: 2.0
```

## Selective Rewards

Selective rewards open a GUI and let the player choose from a curated set of options.

Use this where you want premium experience over raw randomness:

- high-ticket store crates
- loyalty crates
- milestone crates
- seasonal featured crates

## Dust and Salvage

Dust gives unwanted rewards secondary value.

Players can salvage lower-value or duplicate rewards into a currency and spend it later. This reduces frustration and raises the practical value of every crate open.

## Player Stats and History

VortexCrates includes player-facing systems that make the experience feel complete:

- key balance GUI
- open history GUI
- personal stats GUI
- leaderboards
- recent reward tracking

These systems matter because premium plugins should make progression visible, not hidden.

## Global Crate Events

Global crate events let you create timed server-wide hype moments, such as doubled reward events or featured crate pushes.

That makes VortexCrates useful not only as a monetization system, but also as a live-ops system.

## Progression Design Tips

- tie pity thresholds to the emotional value of the crate
- use milestones for identity rewards or collectible items
- use dust to protect value across large reward pools
- use selective rewards for premium crates that must feel fair
- keep one or two mythic outcomes aspirational, not common
