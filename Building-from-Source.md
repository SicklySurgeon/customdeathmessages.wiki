# Building from Source

## Requirements

| Tool | Version |
|---|---|
| JDK | 21 or newer |
| Maven | 3.9 or newer |
| Git | Any recent version |

## Build

```bash
git clone https://github.com/SicklySurgeon/customdeathmessages.git
cd customdeathmessages
mvn clean package
```

The ready-to-install JAR is written to:

```text
target/customdeathmessages-1.6.1.jar
```

The first build downloads the Spigot API and its dependencies from the Spigot snapshot repository, so an internet connection is required.

## Build settings

| Setting | Value |
|---|---|
| Spigot API | `26.3-R0.1-SNAPSHOT` |
| Java release | 21 |
| `api-version` in `plugin.yml` | `1.21` |
| Output | `target/customdeathmessages-<version>.jar` |

`api-version` is the **minimum** API version, not the maximum. Declaring `1.21` lets the same JAR load on 1.21.x and on 26.x. The code is compiled and tested against Spigot 26.3.

## Project layout

| Path | Contents |
|---|---|
| `src/main/java/com/sicklysurgeon/customdeathmessages/` | Plugin entry point, initialization and lifecycle |
| `.../command/` | `/cdm`, `/cdmhelp`, `/cdmreload`, `/cdmconfig`, `/cdmbroadcast` |
| `.../listener/` | Death, damage, respawn and join listeners |
| `.../util/` | Config, messages, placeholders, effects, formatting, hooks |
| `src/main/resources/config.yml` | Default main configuration |
| `src/main/resources/messages.yml` | Default messages and effects |
| `src/main/resources/plugin.yml` | Plugin metadata, commands and permissions |
| `pom.xml` | Maven build |

## Testing a build

1. Copy the JAR into a test server's `plugins/` folder.
2. Start the server (Java 21+).
3. Run `/cdm config validate` and `/cdm test FALL`.

The project has no automated CI workflow, so builds are produced locally.

## Releasing a new version

1. Update `<version>` in `pom.xml`.
2. Update `version` in `src/main/resources/plugin.yml`.
3. Optionally update the version headers in `config.yml` and `messages.yml`.
4. Run `mvn clean package`.
5. Test the JAR on the supported Minecraft versions.
6. Tag the release and publish the JAR with its changelog.
