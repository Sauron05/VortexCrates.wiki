# Storage and Networks

> Suggested header image: `storage-decision-chart.png`

VortexCrates supports three main persistence modes and one optional network sync layer.

## Storage Modes

| Mode | Best for | Notes |
|---|---|---|
| Flatfile | small and medium servers | default, zero dependency |
| SQLite | medium servers that want SQL-style persistence without external setup | embedded database |
| MySQL | larger servers and multi-server environments | external database |

## Flatfile

Flatfile is the default and the easiest way to get started.

Use it when:

- you want zero external setup
- your server is standalone
- you want readable YAML-driven persistence

## SQLite

Use SQLite when you want a database-backed setup without maintaining a full MySQL server.

Good fit for:

- mid-sized communities
- staff teams that prefer SQL-style persistence
- servers that do not need shared network databases

## MySQL

Use MySQL or MariaDB when:

- you run multiple game servers
- you need stronger centralized storage
- you want cleaner scaling for heavy usage

## Redis

Redis is optional and exists for network-style synchronization.

Use it only when you actually need cross-server behavior. Do not add it just because you can.

## Config Example

```yaml
storage:
  type: flatfile
  mysql:
    host: localhost
    port: 3306
    database: vortexcrates
    username: root
    password: ""
    pool-size: 10

redis:
  enabled: false
  host: localhost
  port: 6379
  password: ""
```

## How to Choose

### Use flatfile if

- this is your first deployment
- you are running one server
- you want the least operational friction

### Use SQLite if

- you want SQL-backed persistence without full DB administration
- you want to move beyond pure file storage

### Use MySQL if

- you are operating at scale
- the plugin is part of a network economy or store system

## Migration Advice

When moving storage types, do it during a quiet maintenance window and always keep a backup of the entire plugin data folder and database first.

## Premium Operations Note

One of VortexCrates' premium strengths is that it does not force one backend strategy on every server. Small servers can start simple, and large networks can scale up without replacing the plugin.
