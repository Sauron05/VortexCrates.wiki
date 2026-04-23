# Migration

> Suggested header image: `migration.png`

VortexCrates includes migration tooling so servers can move away from older or less capable crate plugins without rebuilding everything manually.

## Supported Migration Targets

The command manager currently exposes migration flows for:

- CrazyCrates
- ExcellentCrates
- SpecializedCrates
- CrateReloaded

## Command

```text
/vc migrate <crazycrates|excellentcrates|specializedcrates|cratereloaded>
```

## Best Practice Before Migrating

1. back up your existing plugin folder
2. back up your database if the old plugin uses one
3. stop editing crate configs during migration
4. migrate on a staging server first if the server is large

## What to Verify After Migration

- crate ids
- reward pool integrity
- key types and balances
- display names and lore formatting
- crate locations
- animation choices
- rarity settings
- permissions and preview behavior

## Why Migration Matters

Migration is one of the strongest premium adoption features in VortexCrates. It reduces switching cost, which is usually the biggest reason server owners stay on weaker plugin stacks.
