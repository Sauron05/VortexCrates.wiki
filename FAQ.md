# FAQ

> Suggested header image: `faq.png`

## Is VortexCrates free?

No. VortexCrates is a premium plugin. This wiki documents the product, but the premium jar itself is sold separately.

## Does it support Folia?

Yes. Folia support is built into the project and is part of the core design, not an afterthought.

## Can I use it on a normal Paper server?

Yes. Paper 1.21+ is supported.

## What storage should I start with?

Start with flatfile unless you already know you need SQL or network sync.

## Can I move from flatfile to MySQL later?

Yes. That is one of the design strengths of the plugin. Back up first and migrate during a maintenance window.

## Can players choose rewards instead of always rolling randomly?

Yes. Use `selective-rewards` in crate config.

## Can crates exist as inventory items?

Yes. Use the `crate-item` section to create portable crate items.

## Can one crate require multiple keys?

Yes. Use `key-requirements` in the crate YAML.

## Does the plugin keep logs?

Yes. It supports dedicated reward log files and admin audit logs.

## Is it only visual, or is it useful operationally too?

It is both. The plugin has premium visual systems and practical operational systems like storage tiers, audit logs, vouchers, migration, bulk opening, and admin tools.

## What makes it beat basic crate plugins?

The short answer is depth. Most crate plugins offer simple roll logic and a few animations. VortexCrates combines visual quality, progression systems, multiple storage backends, player-facing stats, migration tools, and premium control surfaces in one platform.
