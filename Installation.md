# Installation

## Requirements

| Requirement | Modern build | Legacy build |
|---|---|---|
| Minecraft | 1.21 – 26.3 | 1.8 – 1.20.x |
| Java | 21 or newer | 8 or newer |
| Server software | Spigot, Paper or Purpur | Spigot, Paper or Purpur |
| `api-version` | `1.21` | not declared |

Optional on both builds: PlaceholderAPI, Vault (+ an economy plugin) and Essentials.

## Which JAR do I need?

| Your server | Download |
|---|---|
| 1.21, 1.21.x, 26.x | `customdeathmessages-1.8.0-beta.1-modern.jar` |
| 1.8 – 1.20.x | `customdeathmessages-1.8.0-beta.1-legacy.jar` |

The modern build declares `api-version: '1.21'`, which is a **minimum**: older servers reject it. The legacy build declares no `api-version` and compiles for Java 8, so it loads on every version from 1.8 to 1.20.x.

Do not install both JARs at the same time; the commands would conflict.

## Fresh install

1. **Stop the server.** Do not hot-swap the JAR.
2. Download the JAR that matches your Minecraft version from [Modrinth](https://modrinth.com/plugin/customdeathmessages).
3. Delete any older copy from `plugins/` (for example `customdeathmessages-1.5.jar` or `customdeathmessages-1.6.1.jar`). Two versions installed at the same time cause command conflicts.
4. Copy the new JAR into `plugins/`.
5. Start the server.
6. Check the console. You should see lines like these:

```text
[CustomDeathMessages] Loading server plugin CustomDeathMessages v1.8.0-beta.1
[CustomDeathMessages] Enabling CustomDeathMessages v1.8.0-beta.1
[CustomDeathMessages] Plugin initialized successfully
```

7. On first start the plugin creates:

```text
plugins/CustomDeathMessages/
├── config.yml
└── messages.yml
```

8. Edit the files and run `/cdm reload`, or restart the server.

## Updating

1. Back up `plugins/CustomDeathMessages/config.yml` and `messages.yml`.
2. Stop the server.
3. Replace the old JAR with the new one for your Minecraft version.
4. Start the server.

Existing configuration files are **never overwritten**. New versions may add keys; missing keys fall back to the bundled defaults, so an old file keeps working.

### Updating from 1.6.x to 1.7.0

1.7.0 is a drop-in replacement on Minecraft 1.21+. No configuration keys changed. Replace `customdeathmessages-1.6.1.jar` with `customdeathmessages-1.7.0-modern.jar`.

On Minecraft 1.20.x and older, switch to `customdeathmessages-1.7.0-legacy.jar`; that is the first release that loads there.

### Updating to 1.8.0-beta.1

1.8.0-beta.1 is available as a beta for both builds. Existing configuration files are preserved. To use the new cross-world death messages, add this line under `# Message targeting` in `config.yml` and run `/cdm reload`:

```yaml
message-to-all-worlds: true
```

Leave it as `false` (or omit it) to keep the previous behavior, where other recipients are limited by `message-to-world` and `message-to-radius`.

The embedded default `config.yml` and `messages.yml` in 1.8.0-beta.1 are English only and contain no emojis. Existing generated files keep their old comments and messages until you edit or regenerate them. Delete `plugins/CustomDeathMessages/` before starting the server if you want fresh copies, but back up any customized messages first.

## Optional integrations

All three are optional and detected at runtime.

| Plugin | What it adds | Notes |
|---|---|---|
| **PlaceholderAPI** | `%placeholder%` expansion inside death messages, titles, action bars and feedback | Any installed expansion works |
| **Vault** | Charges `cost-per-death-message` through your economy plugin | Requires Vault **and** an economy plugin |
| **Essentials** | Uses player nicknames for the victim and killer names | Nicknames are read automatically |

## Verifying the install

```text
/cdmhelp
/cdm test FALL
/cdmconfig validate
```

- `/cdmhelp` lists the commands.
- `/cdm test FALL` previews a fall death message.
- `/cdmconfig validate` checks sounds, particles, broadcast modes and condition syntax.

## Uninstalling

1. Stop the server.
2. Delete the CustomDeathMessages JAR from `plugins/`.
3. Optionally delete `plugins/CustomDeathMessages/`. This removes your configuration.

## Effects on old versions

The legacy build maps modern effects to the closest equivalent available in each version:

- **1.8:** particles that have no `Particle` enum are sent with the legacy `Effect` API; renamed sounds fall back to their 1.8 names.
- **1.9 – 1.12:** sounds use the intermediate names (for example `ENTITY_LIGHTNING_THUNDER`).
- **1.13 – 1.16:** the 1.9 – 1.16 particle names are used (for example `EXPLOSION_LARGE`).
- **1.16 and older clients:** hex colors are approximated with the closest legacy color. Set `legacy-color-support: true` to remove hex codes instead.

`/cdmconfig validate` reports any sound or particle that could not be resolved on the running version.
