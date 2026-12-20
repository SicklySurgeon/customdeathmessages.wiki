# CustomDeathMessages

Custom, cinematic death messages for **Spigot, Paper and Purpur** servers running **Minecraft 1.8 – 26.3**.

**[Modrinth](https://modrinth.com/plugin/customdeathmessages)** · **[Source code](https://github.com/SicklySurgeon/customdeathmessages)** · **[Issues](https://github.com/SicklySurgeon/customdeathmessages/issues)**

## Two builds, one plugin

| Build | Minecraft | Java | JAR |
|---|---|---|---|
| **Modern** | 1.21 – 26.3 | 21+ | `customdeathmessages-1.8.0-beta.1-modern.jar` |
| **Legacy** | 1.8 – 1.20.x | 8+ | `customdeathmessages-1.8.0-beta.1-legacy.jar` |

Both builds share the same configuration files, commands, placeholders and features. Pick the one that matches your server; never install both at the same time.

## Features

| Feature | What it does |
|---|---|
| Per-cause messages | Different text for falling, fire, PvP, projectiles, drowning and every Bukkit damage cause |
| Cross-world messages (beta) | Optional `message-to-all-worlds` sends a death message to every player on the server, across all worlds |
| Groups | Built-in `default`, `vip` and `admin` groups selected by permission |
| Per-world overrides | A world can use its own message |
| Hex colors | `&#RRGGBB` and `<#RRGGBB` (approximated with legacy colors below 1.16) |
| Effects | Sounds, particles, titles, action bars and a darken-screen effect |
| Broadcast modes | `GLOBAL`, `WORLD`, `RADIUS` and `VICTIM_ONLY`, configured per effect |
| Epic deaths | Configurable chance with a special message, sound, particles and lightning |
| Conditional messages | Show a message only when a condition matches (distance, biome, potion effects...) |
| Placeholders | Victim, killer, weapon, biome, distance, coordinates, time and more |
| Integrations | PlaceholderAPI, Vault and Essentials, all optional |
| Preview | `/cdm test <cause>` shows the result without dying |

## Quick start

1. Install **Java 21** (modern build) or **Java 8+** (legacy build).
2. Stop the server and put the matching JAR in `plugins/`.
3. Start the server.
4. Edit `plugins/CustomDeathMessages/config.yml` and `messages.yml`.
5. Apply changes with `/cdm reload`.

Full details: **[Installation](Installation)**.

## Compatibility

| Item | Support |
|---|---|
| Minecraft | 1.8 – 26.3 (legacy 1.8 – 1.20.x, modern 1.21 – 26.3) |
| Java | 8+ (legacy), 21+ (modern) |
| Servers | Spigot, Paper, Purpur |
| Optional | PlaceholderAPI, Vault (+ economy plugin), Essentials |

Sounds and particles are resolved at runtime, so the same configuration works on both builds. Renamed sounds and particles (for example `EXPLOSION_LARGE` on 1.16 and `EXPLOSION` on 1.17+) are translated automatically.

## Documentation

- **[Installation](Installation)** — requirements, choosing a build, install, updates, optional plugins
- **[Commands & Permissions](Commands-and-Permissions)** — every command and permission node
- **[Configuration](Configuration)** — `config.yml` reference
- **[Messages & Groups](Messages-and-Groups)** — `messages.yml`, groups, conditions
- **[Placeholders](Placeholders)** — built-in placeholders and PlaceholderAPI
- **[Building from Source](Building-from-Source)** — Maven builds
- **[FAQ & Troubleshooting](FAQ-and-Troubleshooting)** — common problems

## License

[MIT](https://github.com/SicklySurgeon/customdeathmessages/blob/main/LICENSE) © 2026 SicklySurgeon.
