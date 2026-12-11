# Carpet Fake Players

Carpet Fake Players is a Paper and Purpur plugin for spawning and managing server-side fake players. Players can manage bots they own when granted the relevant permissions; server operators retain administrative controls.

<p align="center">
  <a href="https://modrinth.com/plugin/carpetfakeplayer"><strong>Download on Modrinth</strong></a> ·
  <a href="https://github.com/ZynAyush/carpet-fake-players/issues">Report a bug</a> ·
  <a href="CHANGELOG.md">Changelog</a> ·
  <a href="ROADMAP.md">Roadmap</a>
</p>

| Project detail | Support |
|---|---|
| Server software | Paper and Purpur |
| Java | 25 |
| Minecraft | 26.1.x, 26.2, 26.3 |
| Download | [Modrinth project](https://modrinth.com/plugin/carpetfakeplayer) |
| Source code | [GitHub repository](https://github.com/ZynAyush/carpet-fake-players) |

> **Use the matching build.** These builds use version-specific server internals. Install the JAR for your exact Minecraft version. Spigot, standalone Bukkit and Folia are not listed as supported.

## Features

- Spawn fake players and assign ownership.
- Configure global and per-player bot limits.
- Save bot inventories and restore saved bots according to the configured rejoin rules.
- Control hotbar slots, offhand items, equipment and sneaking.
- Run single, continuous or interval-based attack and item-use actions.
- Apply skins using player names.
- Configure gravity, collision, knockback and item pickup.
- Manage administrator-owned original bots and grant/revoke access.
- Integrate with LuckPerms and AuthMe.

## Installation

1. Check your server's Minecraft version and confirm it is running Paper or Purpur with Java 25.
2. Open the [Modrinth project](https://modrinth.com/plugin/carpetfakeplayer) and download the file for that exact Minecraft version.
3. Stop the server and make a backup.
4. Place the downloaded JAR in the server's `plugins/` directory.
5. Start the server and review the generated `plugins/Carpet Fake Players/config.yml`.
6. Grant permissions deliberately. Test configuration changes on a staging server when possible.

Do not use a build for a different Minecraft version. If startup fails, include the full relevant console error in a [GitHub issue](https://github.com/ZynAyush/carpet-fake-players/issues).

## Commands

The command root is `/bot`.

### Bot management

```text
/bot spawn [name]
/bot kill [name|all]
/bot rejoin [name]
/bot info <name>
/bot hotbar <name> <0-8>
/bot offhand <name> <0-35>
/bot offhand <name> clear
/bot drop <name>
/bot dropstack <name>
/bot dropinv <name>
/bot sneak <name> on|off
/bot skin <name> <player>
/bot reload
```

### Combat

```text
/bot attack <name>
/bot attack <name> single
/bot attack <name> continuously
/bot attack <name> interval <ticks>
/bot attack <name> stop
```

### Item use

```text
/bot use <name>
/bot use <name> single
/bot use <name> continuously
/bot use <name> interval <ticks>
/bot use <name> stop
```

Single-action mode is the default for attack and item use. Repeating actions run on the server tick loop. If a player owns exactly one active bot, supported bot-control commands can target it without a name; specify the name when they own multiple bots.

### Original bots

```text
/bot original spawn <name>
/bot original grant <player>
/bot original revoke <player>
```

Command availability can vary by version. The version-specific source README files are the reference for commands supported by each build:

- [Minecraft 26.1.x source notes](Carpet-Fake-Players-26.1-source/README.md)
- [Minecraft 26.2 source notes](Carpet-Fake-Players-26.2-source/README.md)
- [Minecraft 26.3 source notes](Carpet-Fake-Players-26.3-source/README.md)

## Permissions

| Permission | Purpose | Default in plugin metadata |
|---|---|---|
| `bot.*` | Parent permission for all plugin permissions | false |
| `bot.admin` | Administrative controls | op |
| `bot.player` | Normal controls for bots owned by the player | false |
| `bot.action` | Attack and item-use actions | false |
| `bot.use` | Standard controls for owned bots | false |
| `bot.rejoin` | Rejoin the player's own saved bot | false |
| `bot.kill-other` | Remove another player's bot | op |
| `bot.original` | Create protected original bots | op |
| `bot.original.grant` | Grant or revoke original-bot access through LuckPerms | op |
| `bot.reload` | Reload plugin configuration | op |
| `bot.mine` | Administrator-only mining action | op |

`bot.admin` inherits the administrative child permissions declared in `plugin.yml`. `bot.player` includes the normal owned-bot and rejoin permissions; `bot.action` includes the normal use permission. Ownership checks are separate from permission checks: a general command permission does not automatically grant control over another player's bot. Review the matching version's `plugin.yml` before assigning permissions on a production server.

## Compatibility

| Minecraft version | Server software | Java | Source folder |
|---|---|---:|---|
| 26.1.x | Paper / Purpur | 25 | `Carpet-Fake-Players-26.1-source/` |
| 26.2.x | Paper / Purpur | 25 | `Carpet-Fake-Players-26.2-source/` |
| 26.3.x | Paper / Purpur | 25 | `Carpet-Fake-Players-26.3-source/` |

The version-specific builds use server internals and are not interchangeable. Folia and non-Paper server implementations are not listed as supported. Check the [Modrinth version list](https://modrinth.com/plugin/carpetfakeplayer/versions) for currently published files; a source folder in GitHub does not by itself mean a matching release is published.

## Build from source

Each Minecraft target has a separate Gradle project. Use JDK 25 and run the command from the matching source folder.

Windows:

```powershell
.\gradlew.bat clean build
```

Linux/macOS:

```bash
./gradlew clean build
```

The resulting JAR is written to that project's `build/libs/` directory. Build each version separately and test it on the matching Paper/Purpur version. A successful local build is not a substitute for a server compatibility test.

## Release verification

The Modrinth page is the current download location. The GitHub repository currently has no published GitHub Releases, so there are no GitHub release assets or per-release checksums to verify here yet.

For future downloadable release files, publish a `SHA256SUMS.txt` alongside each JAR and link a VirusTotal report for the exact uploaded file. A checksum confirms file identity; it does not prove that a file is safe. VirusTotal results are automated signals and should not be treated as a guarantee. Never claim a scan was performed unless the exact release file was submitted and the report is linked.

## Source and download links

- [GitHub source repository](https://github.com/ZynAyush/carpet-fake-players)
- [Modrinth downloads and version history](https://modrinth.com/plugin/carpetfakeplayer)
- [GitHub issues](https://github.com/ZynAyush/carpet-fake-players/issues)

Use the GitHub repository for source, documentation and issue tracking. Use Modrinth for published plugin downloads. Each future release announcement should identify its matching source tag or commit so users can trace the binary back to the code.

## Licensing — action required

There is currently a licensing mismatch that needs the maintainer's explicit decision:

- The GitHub repository contains an [MIT LICENSE](LICENSE).
- The [Modrinth project page](https://modrinth.com/plugin/carpetfakeplayer) currently displays **ARR (All Rights Reserved)**.

These labels communicate different permissions. This README does not reinterpret either license or claim that one automatically overrides the other. Until the terms are aligned, users should not assume the Modrinth download is MIT-licensed or that ARR replaces the repository's MIT license. The maintainer should decide whether the source and distributed JAR are intended to share one license or have clearly separated terms, then update both platforms consistently.

## Bug reports and feedback

[Open an issue](https://github.com/ZynAyush/carpet-fake-players/issues/new/choose) and include:

- Minecraft version and Paper/Purpur build
- Plugin version and Java version
- Steps to reproduce and expected vs. actual behaviour
- Relevant configuration (remove secrets and private server details)
- Full relevant console error or stack trace
- Other plugins that may affect the behaviour

Use the feature-request template for suggestions. Please do not post server addresses, access tokens, personal information or private player data.