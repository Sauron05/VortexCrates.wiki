# Feature Pack and Progression

> Suggested header image: `feature-pack.png`

VortexCrates ships with a **20-feature progression and engagement pack** that lifts the plugin far beyond a basic key-and-reward model. Every feature in this page is real, persistent, and Folia-safe — backed by code in `com.vortexcrates.plugin.features.*`.

All features live under the top-level `features:` block in [`config.yml`](Crate-Configuration). Most are **enabled by default off** so you can opt in per server, except where it is safe and obvious to be on (Mastery, Idle Aura, Mythic Broadcast, Gifting).

## At a glance

| # | Feature                       | Owner class                           | Default |
|---|-------------------------------|---------------------------------------|---------|
| 1 | Pity System                   | `RewardManager`                       | on      |
| 2 | Lucky Hour                    | `LuckyHourManager`                    | off     |
| 3 | Mystery Crate                 | `MysteryCrateManager`                 | per-crate |
| 4 | Per-Reward Animation Override | `RewardImpl.animationOverride`        | per-reward |
| 5 | Mythic Jackpot Broadcast      | `MythicBroadcastManager`              | on (when reward is `mythic`) |
| 6 | Crate Mastery                 | `MasteryManager`                      | on      |
| 7 | Crate Pass                    | `CratePassManager`                    | off     |
| 8 | Pending Reward Vault          | `PendingVaultManager`                 | always  |
| 9 | Reroll Token                  | `RerollManager`                       | always  |
|10 | Daily / Weekly Quests         | `DailyQuestManager`                   | off     |
|11 | Crate Gifting                 | `GiftManager`                         | on      |
|12 | Reward Conditions             | `ConditionsManager`                   | per-reward |
|13 | Auto-Sell on Win              | `AutoSellManager`                     | on (Vault required) |
|14 | Discord on Mythic             | existing webhook                      | when webhook configured |
|15 | Player History GUI            | `HistoryGui`                          | always  |
|16 | Server Stats GUI              | `StatsGui`                            | always  |
|17 | Anti-AFK Open Guard           | `AFKManager`                          | off     |
|18 | Idle Crate Aura               | `IdleAuraManager`                     | on      |
|19 | Mythic Showcase Hologram      | `MythicShowcaseManager`               | on      |
|20 | Key Combiner                  | `KeyCombinerManager`                  | off     |
| + | Tier Unlocks                  | `TierUnlockManager`                   | per-reward |
| + | Reward Insurance              | `InsuranceManager`                    | off     |
| + | Mythic Hall of Fame           | `MythicHallOfFame`                    | always  |

---

## 1. Pity System

Already shipped with the base plugin. Tracks per-player consecutive opens without hitting a chosen rarity, then *guarantees* that rarity once the threshold is reached. See `pity:` blocks inside each crate yml.

## 2. Lucky Hour

A server-wide multiplier applied to selected rarities while active. Persisted to `lucky-hour.yml`, so a restart mid-buff resumes correctly.

```text
/vc luckyhour start <minutes> <multiplier>
/vc luckyhour stop
/vc luckyhour status
```

`features.lucky-hour.per-rarity` overrides the global multiplier for specific rarity ids:

```yaml
features:
  lucky-hour:
    per-rarity:
      mythic: 3.0
      legendary: 2.5
```

Permission: `vortexcrates.command.luckyhour`.

## 3. Mystery Crate

Mark any crate with `mystery-pool:` and it becomes a redirector — opening it picks a random crate id from the pool and runs that one instead. Great for "Vortex Mystery Box" cosmetics.

```yaml
id: mystery_box
display-name: "<gradient:#FFD700:#FF00FF>?</gradient>"
mystery-pool:
  - common_crate
  - rare_crate
  - epic_crate
```

Resolution happens once at open-time, *after* the AFK guard but *before* the reward roll, so all of the regular pity / conditions logic still applies on the resolved crate.

## 4. Per-Reward Animation Override

Per-reward `animation-override:` lets a single reward use a different reveal animation regardless of the crate setting. Useful for "make this one drop look mythic":

```yaml
rewards:
  - id: dragon_egg
    animation-override: HALO
```

## 5. Mythic Jackpot Broadcast

Add `mythic: true` to any reward and on a win the server broadcasts a MiniMessage shout (configurable in messages.yml), feeds the [Hall of Fame](#mythic-hall-of-fame), spawns a [Mythic Showcase Hologram](#19-mythic-showcase-hologram), and fires the Discord webhook.

## 6. Crate Mastery

XP per open, per rarity, with a logarithmic level curve. Levels persist via `StorageManager` per-player KV.

```yaml
features:
  mastery:
    enabled: true
    xp:
      common: 5
      uncommon: 10
      rare: 25
      epic: 60
      mythic: 200
    on-level-up:
      - "give <player> diamond 1"
```

Player command: `/vc mastery` (shows level + XP bar).

## 7. Crate Pass

A points-track system — every open earns points (extra for mythic). Pass tiers run commands when reached.

```yaml
features:
  pass:
    enabled: true
    points-per-open: 1
    points-per-mythic: 25
    tiers:
      10:  { commands: ["vc give <player> common_crate virtual 1"] }
      50:  { commands: ["vc give <player> rare_crate virtual 1"] }
      100: { commands: ["give <player> diamond 16"] }
```

Player command: `/vc pass`.

## 8. Pending Reward Vault

When a player's inventory is full, won items are stashed in a per-player vault instead of dropped on the ground (which gets griefed/lost). They reclaim with `/vc vault`.

The vault uses Base64 ItemStack serialization, so NBT, custom-model-data, ItemsAdder/Oraxen items, and PDC tags all survive.

## 9. Reroll Token

A `NETHER_STAR` keyed item (PDC tag `vortex_reroll`). Right-click in air to consume one and re-roll the player's last reward from the same crate (without consuming a key).

```text
/vc rerolltoken <player> [count]   (admin)
```

If the original crate was deleted or the player has no recorded last reward, the token isn't consumed.

## 10. Daily / Weekly Quests

Configured in `features.quests.list`. Three kinds:

- `OPEN_ANY` — open any crate
- `OPEN_CRATE` — opens of a specific crate id
- `WIN_RARITY` — wins of a specific rarity id
- `WIN_MYTHIC` — wins of a `mythic: true` reward

```yaml
features:
  quests:
    enabled: true
    list:
      daily-opener:
        name: "Open 5 crates today"
        kind: OPEN_ANY
        goal: 5
        period: DAILY
        rewards:
          - "vc give <player> common_crate virtual 1"
```

Player command: `/vc quests`. Periods reset on the day/week boundary in server timezone.

## 11. Crate Gifting

Players send virtual keys to each other with a per-player daily cap.

```text
/vc gift <player> <crate> [count]
```

```yaml
features:
  gift:
    enabled: true
    daily-cap: 64
```

Permission: `vortexcrates.command.gift` (default `true`).

## 12. Reward Conditions

Per-reward gates that run *before* the eligibility roll. A reward is silently removed from the pool if any gate fails.

```yaml
rewards:
  - id: jungle_only_blade
    world-whitelist: ["world_jungle"]
    min-player-level: 30
    required-quests: ["weekly-grinder"]
```

## 13. Auto-Sell on Win

Players opt-in reward ids; on win those items are auto-converted to currency via Vault instead of taking inventory space.

```text
/vc autosell                       (list current opt-ins)
/vc autosell toggle <rewardId>     (toggle one)
```

Per-reward `auto-sell-price` overrides the fallback `salvage-value`:

```yaml
rewards:
  - id: dust_pile
    salvage-value: 25
    auto-sell-price: 50
```

## 14. Discord on Mythic

Re-uses the existing `discord.webhook-url` setting. When a `mythic: true` reward is won, a rich embed is pushed to the channel automatically.

## 15. Player History GUI

`/vc historygui` — a 54-slot read-only grid showing the player's last 45 wins with hover tooltip (rarity, crate, timestamp, pity-flag).

## 16. Server Stats GUI

`/vc stats` — paginated browser of server-wide crate analytics (per-crate open count, unique reward distribution, top reward, etc.).

## 17. Anti-AFK Open Guard

Refuses to open a crate if the player hasn't moved within `idle-seconds`.

```yaml
features:
  afk:
    enabled: false
    idle-seconds: 90
```

## 18. Idle Crate Aura

Periodic ambient particle aura that floats over every placed crate location, even when nobody is interacting. Pulse interval is configurable.

```yaml
features:
  aura:
    enabled: true
    period-ticks: 12
```

## 19. Mythic Showcase Hologram

When a mythic is won, an `ItemDisplay` of the rewarded item plus a `TextDisplay` plaque is spawned at the player's location for a few seconds — billboarding to all viewers in render distance.

## 20. Key Combiner

Server-side `ShapelessRecipe` that converts N keys of one crate into 1 key of another. Lets you build crate-tier ladders without commands or guis.

```yaml
features:
  combiner:
    enabled: true
    recipes:
      - input: common_crate
        count: 4
        output: rare_crate
      - input: rare_crate
        count: 4
        output: epic_crate
```

## Tier Unlocks

`tier-unlock-requirements:` per reward gates a reward behind progression checks. Supported tokens (extend in `TierUnlockManager.meetsRequirements`):

- `mastery:<n>` — requires Mastery level ≥ `n`
- `pass:<n>` — requires Crate Pass ≥ `n` points
- `quest:<id>` — requires named quest completed

```yaml
rewards:
  - id: void_blade
    tier-unlock-requirements: ["mastery:25", "quest:weekly-grinder"]
```

## Reward Insurance

Junk-pull refund mechanic. If a reward is *not* `mythic` and the configured roll passes, the player gets a small refund (configurable currency or virtual key).

```yaml
features:
  insurance:
    enabled: true
    refund-chance: 0.25
```

## Mythic Hall of Fame

Server-wide ring buffer of the **last 50** mythic wins. Persisted to `hall-of-fame.yml`, accessible via:

```text
/vc hof                              (alias /vc halloffame)
%vortexcrates_hof_<rank>%            (PlaceholderAPI, 1..50)
```

Each row shows `Player » Reward (crate)` with timestamp.

---

## Hook surface (for plugin authors)

`FeatureManager` is reachable via `plugin.getFeatureManager()`. The deliberate, narrow public surface used by the rest of the plugin is:

- `rarityWeightMultiplier(rarityId)` — Lucky Hour
- `isRewardEligible(player, reward)` — Conditions + Tier Unlocks
- `smartAddItem(player, crate, reward, item)` — Auto-Sell → inventory → Vault
- `afterRewardGrant(player, crate, reward)` — Mastery, Pass, Quests, Reroll history, Mythic Broadcast/Showcase/HoF, Insurance
- `resolveCrate(player, crate)` — Mystery redirect
- `checkOpenGuards(player)` — AFK guard

Sub-managers are exposed via getters (`luckyHour()`, `mastery()`, `pass()`, `vault()`, `reroll()`, `quests()`, `gift()`, `autoSell()`, `combiner()`, `hallOfFame()`, ...) for direct access.
