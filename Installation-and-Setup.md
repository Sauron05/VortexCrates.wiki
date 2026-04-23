# Installation and Setup

> Suggested header image: `getting-started.png`

This page gets a new server from download to first working crate as quickly as possible.

## Requirements

- Paper 1.21+ or Folia
- Java 21+
- A premium VortexCrates build jar

Optional integrations:

- Vault for economy hooks
- PlaceholderAPI for placeholders
- Citizens and WorldGuard when your setup uses them

## Install the Plugin

1. Stop the server.
2. Place the premium VortexCrates jar into your `plugins/` folder.
3. Start the server once so the plugin can generate its files.
4. Confirm the startup log reports a successful enable.

After first boot, you should have at least:

- `plugins/VortexCrates/config.yml`
- `plugins/VortexCrates/messages.yml`
- `plugins/VortexCrates/crates/`

## Default Storage Choice

By default, VortexCrates uses flatfile storage.

That means a clean first install works without setting up MySQL or SQLite manually. For small and medium servers, this is usually the correct first choice.

## Create Your First Crate Location

1. Stand in-game and look at the block you want to use as a crate.
2. Run:

```text
/vc set vote_crate
```

3. Give yourself a key:

```text
/vc give YourName vote_crate virtual 1
```

4. Right-click the crate block to open it.

## Useful First Commands

```text
/vc list
/vc preview vote_crate
/vc keys
/vc history
/vc reload
```

## First Config Checks

Open `config.yml` and confirm these sections match your server:

- `storage.type`
- `redis.enabled`
- `dust.enabled`
- `streaks.enabled`
- `reward-log-file.enabled`
- `pushback.default-enabled`

## Common First-Boot Problems

### The crate command works but nothing opens

Check the following in order:

1. the target block was linked with `/vc set <crate>`
2. the crate id exists in the `crates/` folder
3. the player actually has a valid physical or virtual key
4. the player is not blocked by a cooldown, permission gate, or inventory-space rule

### The plugin loads but economy rewards fail

Make sure Vault is installed and the economy plugin is already loaded.

### The plugin works on Paper but behaves strangely on a network

Move to MySQL and enable Redis only when you actually need shared or synchronized behavior across multiple servers.

## Recommended Setup Order for Production

1. Get one crate fully working on flatfile.
2. Adjust messages and branding.
3. Tune one reward table carefully.
4. Add your premium visual touches: holograms, particles, animation choice.
5. Only then scale into more crates, more integrations, and larger storage modes.
