# Developer API

> Suggested header image: `developer-api.png`

VortexCrates includes a separate API module for addons, integrations, and custom server-side extensions.

## Dependency

```kotlin
dependencies {
    compileOnly("com.vortexcrates:vortexcrates-api:1.0.0")
}
```

## Access the API

```java
VortexCratesAPI api = VortexCratesAPI.getInstance();
```

## Core Methods

### Crate lookup

```java
Optional<Crate> crate = api.getCrate("vote_crate");
Collection<Crate> crates = api.getAllCrates();
```

### Virtual keys

```java
int keys = api.getVirtualKeys(playerUuid, "vote_crate");
api.giveVirtualKeys(playerUuid, "vote_crate", 5);
api.setVirtualKeys(playerUuid, "vote_crate", 20);
api.takeVirtualKeys(playerUuid, "vote_crate", 3);
```

### Physical keys

```java
api.givePhysicalKey(player, "legendary_crate", 1);
```

### Opening crates

```java
api.openCrate(player, crate, KeyType.VIRTUAL);
boolean opening = api.isOpeningCrate(player.getUniqueId());
```

### Stats and dust

```java
api.getPlayerStats(playerUuid);
api.getCrateStats("vote_crate");
api.getDust(playerUuid);
api.giveDust(playerUuid, 100);
api.takeDust(playerUuid, 50);
```

### Pity counters

```java
int pity = api.getPityCounter(playerUuid, "legendary_crate", "mythic");
```

## Events

The API module exposes event hooks for crate-related actions:

- `VortexCratePreOpenEvent`
- `VortexCrateOpenEvent`
- `VortexCrateRewardEvent`
- `VortexKeyGiveEvent`
- `VortexMilestoneReachEvent`

## Model Types

The API also exposes models such as:

- `Crate`
- `Reward`
- `RewardResult`
- `PlayerStats`
- `CrateStats`
- `Rarity`
- `KeyType`
- `KeyConfig`

## API Design Notes

The API is intended for integration, not for bypassing every internal system. Favor public methods and events over reflective or internal-plugin access.

That keeps your addon safer across updates.
