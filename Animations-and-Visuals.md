# Animations and Visuals

> Suggested header image: `animations-grid.png`

VortexCrates currently includes 41 built-in animations plus a custom animation builder workflow.

That is a major differentiator. Most crate plugins stop after a small handful of reused GUI effects. VortexCrates gives you enough variation to theme crates by rarity, season, event, economy, or store category.

## Built-in Animation List

### Core and classic animations

- Roulette
- Wheel
- Cascade
- Vortex
- Cosmic
- Meteor
- Helix Rise
- Firework Burst
- Chest Unbox
- War
- Quick
- Ender Rift
- Minecart Rush
- Enchant Table
- Quad Crate
- Supply Drop

### Extended premium animation set

- Firework Spiral
- Lightning Strike
- Dragon Breath
- Soul Flame
- End Portal
- Nether Portal
- Golden Shower
- Diamond Rain
- Beacon Beam
- Heart Explosion
- Note Block
- Snow Globe
- Water Fountain
- Lava Erupt
- Crystal Grow
- Shulker Spiral
- Warden Summon
- Wither Flash
- Guardian Beam
- Bee Swarm
- Frost Nova
- Galaxy
- Tornado
- Star Burst
- Rainbow

## Choosing the Right Animation

| Crate theme | Good fits |
|---|---|
| Basic starter crate | Quick, Roulette, Wheel |
| Vote crate | Cascade, Firework Burst, Note Block |
| Rare fantasy crate | Vortex, Cosmic, Helix Rise, Galaxy |
| Mythic crate | Dragon Breath, Ender Rift, Crystal Grow, Beacon Beam |
| Seasonal winter crate | Snow Globe, Frost Nova |
| Fiery event crate | Lava Erupt, Meteor, Nether Portal |
| Cute or social crate | Heart Explosion, Rainbow, Bee Swarm |

## Idle Visual Systems

Animations are only part of the presentation stack. VortexCrates also supports:

- hologram lines above the crate
- optional floating display items
- idle particle presets
- open and win sound profiles
- MiniMessage-based display styling

## Particle Presets

The plugin includes idle particle support for setups like:

- Spiral
- Helix
- Ring
- Tornado
- Fountain
- Orbit
- DNA
- Flame Circle
- Enchant Swirl
- Star Outline

## Practical Visual Design

For the cleanest result:

1. match one animation identity to one crate identity
2. keep hologram text short and readable
3. use particles as accent, not noise
4. reserve the loudest animations for the highest-value crates
5. keep your store crate visuals consistent across menus, block design, and item icons

## Updating Existing Crates to New Animations

Change the animation in the crate YAML:

```yaml
animation:
  type: GALAXY
```

Then reload:

```text
/vc reload
```
