# CustomDeathMessages

Custom, cinematic death messages for **Spigot, Paper and Purpur** servers running **Minecraft 1.21 – 26.3** with **Java 21+**.

**[Modrinth](https://modrinth.com/plugin/customdeathmessages)** · **[Source code](https://github.com/SicklySurgeon/customdeathmessages)** · **[Issues](https://github.com/SicklySurgeon/customdeathmessages/issues)**

## Features

| Feature | What it does |
|---|---|
| Per-cause messages | Different text for falling, fire, PvP, projectiles, drowning and every Bukkit damage cause |
| Groups | Built-in `default`, `vip` and `admin` groups selected by permission |
| Per-world overrides | A world can use its own message |
| Hex colors | `&#RRGGBB` and `<#RRGGBB>` |
| Effects | Sounds, particles, titles, action bars and a darken-screen effect |
| Broadcast modes | `GLOBAL`, `WORLD`, `RADIUS` and `VICTIM_ONLY`, configured per effect |
| Epic deaths | Configurable chance with a special message, sound, particles and lightning |
| Conditional messages | Show a message only when a condition matches (distance, biome, potion effects...) |
| Placeholders | Victim, killer, weapon, biome, distance, coordinates, time and more |
| Integrations | PlaceholderAPI, Vault and Essentials, all optional |
| Preview | `/cdm test <cause>` shows the result without dying |

## Quick start

1. Install **Java 21** or newer.
2. Stop the server and put `customdeathmessages-1.6.1.jar` in `plugins/`.
3. Start the server.
4. Edit `plugins/CustomDeathMessages/config.yml` and `messages.yml`.
5. Apply changes with `/cdm reload`.

Full details: **[Installation](Installation)**.

## Compatibility

| Item | Support |
|---|---|
| Minecraft | 1.21 – 26.3 |
| Java | 21+ |
| Servers | Spigot, Paper, Purpur |
| Optional | PlaceholderAPI, Vault (+ economy plugin), Essentials |

> **Minecraft 1.20.x and older are not supported by 1.6.1.** The plugin declares `api-version: 1.21`, so older servers reject it at startup. A separate legacy build for 1.16.5–1.20.x is planned.

## Documentation

- **[Installation](Installation)** — requirements, install, updates, optional plugins
- **[Commands & Permissions](Commands-and-Permissions)** — every command and permission node
- **[Configuration](Configuration)** — `config.yml` reference
- **[Messages & Groups](Messages-and-Groups)** — `messages.yml`, groups, conditions
- **[Placeholders](Placeholders)** — built-in placeholders and PlaceholderAPI
- **[Building from Source](Building-from-Source)** — Maven build
- **[FAQ & Troubleshooting](FAQ-and-Troubleshooting)** — common problems

## License

[MIT](https://github.com/SicklySurgeon/customdeathmessages/blob/main/LICENSE) © 2026 SicklySurgeon.
