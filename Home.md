# VortexCrates Wiki

Welcome to the official documentation for VortexCrates, a premium crate platform built for Paper 1.21+ and Folia.

This wiki is written for server owners, administrators, builders, and developers who need more than a basic crate plugin. VortexCrates focuses on three things that most crate plugins split apart: premium visuals, deep progression systems, and modern backend architecture.

> Suggested header image: `home-banner.png`

## Why VortexCrates stands above typical crate plugins

- 41 built-in crate animations, ranging from classic GUI rolls to world-space particle showcases.
- A 20-feature progression and engagement pack: Lucky Hour, Crate Mastery, Crate Pass, Daily Quests, Mystery Crates, Reroll Tokens, Pending Vault, Auto-Sell, Crate Gifting, Mythic Hall of Fame, Anti-AFK Guard, Idle Aura, Key Combiner, Tier Unlocks, Reward Insurance, and more. See [Feature Pack and Progression](Feature-Pack-and-Progression).
- Selective rewards so players can choose from curated options instead of always gambling blindly.
- Portable crate items that let crates exist as inventory items, not only as placed blocks.
- Multi-key requirements for advanced progression design and layered crate economies.
- Flatfile, SQLite, and MySQL support, with flatfile as the default zero-dependency option.
- Optional Redis for networks that need cross-server sync.
- Folia-aware scheduling, MiniMessage formatting, audit logging, bulk open, vouchers, stats, leaderboards, and migration tools.

## Start Here

- [Installation and Setup](Installation-and-Setup)
- [Commands and Permissions](Commands-and-Permissions)
- [Crate Configuration](Crate-Configuration)
- [Rewards and Progression](Rewards-and-Progression)
- [Feature Pack and Progression](Feature-Pack-and-Progression)
- [Animations and Visuals](Animations-and-Visuals)
- [Storage and Networks](Storage-and-Networks)
- [Admin Tools and Operations](Admin-Tools-and-Operations)
- [Integrations and Placeholders](Integrations-and-Placeholders)
- [Developer API](Developer-API)
- [Migration](Migration)
- [FAQ](FAQ)

## Core Pillars

### Premium Presentation

VortexCrates is not limited to one old rolling inventory animation. It includes classic GUI styles, cinematic world reveals, elemental particle shows, and showcase-tier animation presets designed to make each crate feel distinct.

### Real Progression Systems

The plugin goes beyond weighted rewards. Pity thresholds, milestones, streaks, dust, selective rewards, and global crate events give you real progression knobs instead of simple chance tables.

### Modern Operations

The plugin is built around Java 21, async-safe operations, Folia support, and multiple storage tiers. That matters when a server grows from a single world setup to a full network.

## What This Wiki Covers

This wiki documents the premium plugin's install flow, daily administration, crate schema, commands, permissions, integrations, storage options, and developer API.

If you are looking for the premium jar itself, this wiki is the documentation home, not the product delivery channel.

## Recommended Visual Structure

If you want this wiki to feel more premium on GitHub, add one header image to the top of each page and keep the style consistent:

- dark Minecraft-themed backgrounds
- purple and cyan accent palette
- UI screenshots mixed with rendered crate scenes
- one explanatory visual per major page

## Support Flow

When a page in this wiki still does not answer a server-side question, the next place to check should be:

1. the relevant config page
2. the command syntax page
3. your startup log
4. your premium support channel
