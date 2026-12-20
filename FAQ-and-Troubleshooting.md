# FAQ & Troubleshooting

## The plugin does not load on 1.21.x: "Unsupported API version 26.3"

Version 1.6 declared `api-version: '26.3'`, which is a minimum, so 1.21.x servers rejected it. Versions 1.6.1, 1.7.0 and 1.8.0-beta.1 declare `api-version: '1.21'`. On 1.7.0 or 1.8.0-beta.1 make sure you installed the **modern** build.

## The plugin does not load on 1.20.x or older

You are using the modern build. It declares `api-version: '1.21'`, and older servers reject it. Download `customdeathmessages-1.8.0-beta.1-legacy.jar` instead; it declares no `api-version` and runs on Java 8+.

If the legacy build still fails, check the Java version: 1.16.5 and older need Java 8 – 17, and 1.20.x needs Java 17 – 21.

## Which JAR should I install?

| Server | JAR |
|---|---|
| 1.21 – 26.3 | `customdeathmessages-1.8.0-beta.1-modern.jar` |
| 1.8 – 1.20.x | `customdeathmessages-1.8.0-beta.1-legacy.jar` |

Install only one of them.

## Hex colors appear as raw text

Check these points:

1. `legacy-color-support: false` in `config.yml`.
2. Correct syntax: `&#FF5555` or `<#FF5555>`.
3. The client supports hex colors (1.16+). On older clients the legacy build approximates the color with the closest legacy color.
4. Run `/cdm reload` after editing.

Inside `messages.yml`, YAML may need quotes around strings starting with special characters:

```yaml
death-title: "<#FF5555>YOU DIED"
```

## My changes do nothing after editing the files

Run `/cdm reload`. If validation finds errors, the reload is **aborted** and the old configuration stays active unless `ignore-validation-errors: true`.

1. Check the console for the validation report.
2. Run `/cdm config validate`.
3. Fix the reported sounds, particles, modes or conditions.

## A custom message for a damage cause is not used

- The cause must match a Bukkit `DamageCause` name: `FALL`, `FIRE`, `ENTITY_ATTACK`, `PROJECTILE`...
- Check the group: `vip` and `admin` messages only apply with `use-permission-based-messages: true` and the matching permission.
- Check `conditional-messages`: a matching condition or a `default` entry can override `cause-messages`.
- Check `per-world-messages`: a world override takes priority over everything.

## VIP or Admin messages never appear

1. Set `use-permission-based-messages: true` in `config.yml`.
2. Give the player `cdm.message.vip` or `cdm.message.admin` (`admin` wins over `vip`).
3. Run `/cdm reload`.

## Console warning: "No message found for world/group/cause. Using default."

No message matched for that world, group and cause, so the plugin used `&c{victim} has died.` Add the cause to `cause-messages`, or add a `default-messages` entry for the group.

## PlaceholderAPI placeholders are not replaced

- Install **PlaceholderAPI**.
- Install the expansion that provides the placeholder (for example Vault or Player).
- PlaceholderAPI is optional and detected at runtime; check the console for a detection message.
- PlaceholderAPI placeholders use `%percentages%`; built-in placeholders use `{braces}`.

## Vault economy is not charging players

1. Install **Vault** and an economy plugin.
2. Set `cost-per-death-message` above `0.0`.
3. Make sure the player's group is not listed in `exempt-groups-from-cost`.
4. The player needs enough balance; otherwise the custom message is skipped.

## "Invalid sound" or "Invalid particle" warnings

The configured name does not exist on the server. Run `/cdm config validate`, use a valid value, and reload. Invalid values fall back to the defaults (`entity.player.death` and `EXPLOSION`).

Sounds accept `entity.player.death` or `ENTITY_PLAYER_DEATH`. Particles use names such as `EXPLOSION`, `EXPLOSION_EMITTER` or `CLOUD`.

Names changed across Minecraft versions. The plugin translates the common renames automatically in both directions:

| Modern name | Older name |
|---|---|
| `ENTITY_LIGHTNING_BOLT_THUNDER` | `ENTITY_LIGHTNING_THUNDER` (1.9 – 1.12), `AMBIENCE_THUNDER` (1.8) |
| `EXPLOSION` | `EXPLOSION_LARGE` (1.9 – 1.16) |
| `EXPLOSION_EMITTER` | `EXPLOSION_HUGE` (1.9 – 1.16) |
| `SMOKE` | `SMOKE_NORMAL` |
| `LARGE_SMOKE` | `SMOKE_LARGE` |

On 1.8, particles that have no `Particle` enum are sent through the legacy `Effect` API. `cdmconfig validate` reports anything that could not be resolved on the running version.

## Where are the configuration files?

```text
plugins/CustomDeathMessages/config.yml
plugins/CustomDeathMessages/messages.yml
```

They are created on first start and are **never overwritten** by updates.

## Can I create additional message groups?

No. Three groups are built in: `default`, `vip` and `admin`. For more variety, use conditional messages, per-world messages or different cause entries.

## How do I stop a player from receiving custom death messages?

Give them the permission `cdm.bypass`.

## How do I preview messages without dying?

```text
/cdm test FALL
/cdm test ENTITY_ATTACK Steve Diamond_Sword
```

The command prints a summary with the final message, broadcast mode, sound, particle and cost.

## How do I disable messages to the whole world?

```yaml
message-to-victim: true
message-to-world: false
message-to-all-worlds: false
message-to-radius: 0
```

The victim still sees the message; nobody else does.

## How do I send death messages across worlds?

Set `message-to-all-worlds: true` in `config.yml` and run `/cdm reload`:

```yaml
message-to-all-worlds: true
```

A death in the Nether (or any other world) is then shown to every online player, including players in the Overworld and the End. `message-to-all-worlds` takes priority over `message-to-world` and `message-to-radius`. Keep `message-to-victim: true` if the player who died should also see their own message. This option is available starting with the 1.8.0-beta.1 beta build.

## Why is `message-to-all-worlds` missing from my config.yml?

Configuration files are never overwritten by updates. Add the line manually under `# Message targeting` and run `/cdm reload`. A fresh install or deleting `plugins/CustomDeathMessages/` regenerates the default file with the new option.

## Update notifications

Players with `cdm.admin` (or OPs) receive a chat notice on join when a newer version is published. The console also logs the notice. The check uses the public Modrinth API.
