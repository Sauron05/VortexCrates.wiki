# Admin Tools and Operations

> Suggested header image: `admin-tools.png`

VortexCrates ships with practical tools for live server administration, not just crate opening.

## Main Admin Systems

### In-game editor

Use `/vc editor` to work with crates from inside the server instead of rewriting everything by hand.

### Reload

Use `/vc reload` to refresh configuration, crate files, holograms, particles, and hook detection.

### Voucher system

Use vouchers when you want a redeemable item that grants keys or opens.

```text
/vc voucher key vote_crate 5 PlayerName
/vc voucher open legendary_crate 1 PlayerName
```

### Bulk open

Bulk opening is useful for store rewards, testing, or event-style mass openings.

```text
/vc bulkopen PlayerName vote_crate 10
```

### Audit log

VortexCrates includes an audit trail for administrative actions.

```text
/vc audit
/vc audit 50
```

This is especially useful on paid servers where staff accountability matters.

## Reward Log Files

Reward logs can be written to dedicated daily log files.

Config:

```yaml
reward-log-file:
  enabled: true
```

Use this when you want:

- cleaner issue investigation
- event verification
- manual reward review
- evidence during support disputes

## Pushback on Deny

When a player cannot open a crate, VortexCrates can physically push them away.

That sounds small, but it produces clearer feedback than silent denial or chat spam.

## Suggested Admin Workflow

1. build or configure a crate
2. preview it yourself
3. test physical keys and virtual keys
4. test a full inventory edge case
5. test cooldown and deny feedback
6. test selective rewards if enabled
7. verify reward logs and audit logs

## Safe Update Checklist

Before updating a live server:

1. back up plugin data
2. back up any SQL database in use
3. keep a copy of the old jar
4. stage new crate YAML changes first
5. test one opening path before announcing the update
