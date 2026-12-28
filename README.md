# SimpleBackpack

<!-- social:start -->
<p align="center">
  <a href="https://x.com/vwtfafa"><img alt="Follow on X" src="https://img.shields.io/badge/X-@vwtfafa-000000?logo=x&logoColor=white"></a>
  <a href="https://bsky.app/profile/vwtfafa.bsky.social"><img alt="Follow on Bluesky" src="https://img.shields.io/badge/Bluesky-@vwtfafa-0285FF?logo=bluesky&logoColor=white"></a>
  <a href="https://mastodon.gamedev.place/@vwtfafa"><img alt="Follow on Mastodon" src="https://img.shields.io/badge/Mastodon-@vwtfafa-6364FF?logo=mastodon&logoColor=white"></a>
  <a href="https://modrinth.com/user/vwtfafa"><img alt="Modrinth" src="https://img.shields.io/badge/Modrinth-vwtfafa-00AF5C?logo=modrinth&logoColor=white"></a>
  <a href="https://vwtfafa.github.io"><img alt="Website" src="https://img.shields.io/badge/Website-vwtfafa.github.io-2EA44F?logo=googlechrome&logoColor=white"></a>
</p>
<!-- social:end -->

A persistent, configurable backpack plugin for Minecraft Paper.

## Features

- **Personal Persistent Backpacks** - Per-player backpacks with configurable size, name and color
- **Permission Size Tiers** - Grant larger (or smaller) backpacks through configurable permission nodes
- **Team Backpacks** - Create/invite/share backpacks with simple team commands (invites expire after 5 minutes)
- **Classic Mode** - Minimal mode with only `/backpack` and `/bp`
- **Admin Tools** - Admin GUI with pagination, admin edits, audit logging
- **Live Config GUI** - Change backpack configuration in-game with instant apply
- **Multi-language** - English and German included; messages fully editable
- **Brigadier Commands** - Registered via Paper's Brigadier lifecycle API with tab completion
- **Update Checker** - Notifies operators when updates are available on GitHub
- **bStats Metrics** - Anonymous statistics tracking (plugin ID: 32528)
- **Unit Tests** - JUnit tests for core functionality

## Installation

1. Build the plugin using Gradle: `./gradlew build`
2. Copy the generated JAR from `build/libs/` into the server `plugins/` folder
3. Start the server and adjust `config.yml` as needed

## Commands

Commands are registered through Paper's Brigadier API. Visibility flags
(`classic-mode`, `show-team-commands`, `show-admin-commands`) apply at startup —
changing them requires a server restart.

| Command | Description | Permission |
| ------- | ----------- | ---------- |
| `/backpack`, `/bp` | Open your personal backpack | `simplebackpack.use` |
| `/backpackconfig` | Open the backpack configuration GUI | `simplebackpack.config` |
| `/backpackreload` | Reload the plugin configuration | `simplebackpack.reload` |
| `/invite <player>` | Invite a player to your team | `simplebackpack.team.invite` |
| `/team` | Show your team members | `simplebackpack.team` |
| `/team accept` | Accept a team invitation | `simplebackpack.team` |
| `/leave` | Leave your current team | `simplebackpack.team.leave` |
| `/backpackadmin` | Show admin command overview | `simplebackpack.admin` |
| `/backpackadmin gui` | Open admin overview GUI | `simplebackpack.admin` |
| `/backpackadmin clear <player>` | Wipe a player's backpack | `simplebackpack.admin` |
| `/backpackadmin enable` / `disable` | Toggle backpacks globally (persisted) | `simplebackpack.admin` |
| `/backpackshare <player> [minutes]` | Temporarily share your backpack | `simplebackpack.use` |

## Permissions

| Permission | Default | Description |
| ---------- | ------- | ----------- |
| `simplebackpack.use` | true | Allows using `/backpack` and `/bp` |
| `simplebackpack.config` | op | Allows using `/backpackconfig` |
| `simplebackpack.reload` | op | Allows using `/backpackreload` |
| `simplebackpack.team` | true | Allows using `/team` |
| `simplebackpack.team.invite` | true | Allows inviting players to teams |
| `simplebackpack.team.leave` | true | Allows leaving teams |
| `simplebackpack.admin` | op | Allows using admin commands |

## Configuration

See `plugins/SimpleBackpack/config.yml` for all configuration options:

### General Features
- `language` - Language setting (`en` or `de`)
- `classic-mode` - Disable all features except basic backpack
- `backpacks-enabled` - Enable/disable all backpack features globally
- `live-config-reload` - Allow live reload with `/backpackreload`
- `messages-enabled` - Enable/disable player messages

### Backpack Settings
- `backpack.name` - Inventory title (MiniMessage like `<aqua>`, or legacy `§` codes)
- `backpack.size` - Backpack size (9, 18, 27, 36, 45, or 54)
- `backpack.permission-sizes` - Optional permission-to-size tiers; the largest matching tier wins
- `backpack.allow-in-creative` - Allow backpack use in creative mode
- `backpack.auto-save-on-quit` - Auto-save when player disconnects
- `backpack.keep-on-death` - Keep contents on death
- `backpack.gui-configurable` - Allow in-game configuration
- `backpack.open-sound` - Play a sound when opening the backpack
- `backpack.first-join-message` - One-time welcome message for new players
- `backpack.disabled-worlds` - World names or keys where `/backpack` cannot be used, e.g. `[world_nether, minecraft:the_end]`

Example permission tiers:

```yaml
backpack:
  size: 27
  permission-sizes:
    - permission: "simplebackpack.size.36"
      size: 36
    - permission: "simplebackpack.size.54"
      size: 54
```

If a player has several configured permissions, the largest matching size is used when their backpack is opened. For team and temporarily shared backpacks, the backpack owner's permissions determine the size; the saved inventory size is retained while that owner is offline. Items that do not fit after a size reduction are preserved in overflow storage.

### Team Settings
- `team.enabled` - Enable team functionality
- `team.max-size` - Maximum players per team
- Team invites expire automatically after 5 minutes

### Admin Settings
- `admin.enabled` - Enable admin features
- `admin.enable-gui` - Enable admin GUI (`/backpackadmin gui`)
- `admin.auto-snapshot` - Auto-create snapshots before admin edits

### Feature Flags
- `show-team-commands` - Show/hide team commands (requires restart)
- `show-admin-commands` - Show/hide admin commands (requires restart)
- `enable-sharing` - Enable `/backpackshare` command

### Update Checker
- `update-checker.enabled` - Master switch; if `false`, no update check runs at all
- `update-checker.notify-chat` - Send chat notifications about updates
- `update-checker.notify-ops` - Include operators (without the admin permission) among the recipients

### Messaging
Translations live in separate files that are extracted on first start:

```
plugins/SimpleBackpack/lang/messages_en.yml
plugins/SimpleBackpack/lang/messages_de.yml
```

- Values support MiniMessage tags (`<aqua>`, `<bold>`, ...) and legacy `§` color codes
- Missing keys fall back to English automatically
- Custom languages: add e.g. `messages_fr.yml` and set `language: fr`
- `/backpackreload` reloads translations live

## Development

### Building

```bash
./gradlew clean build
```

### Running Tests

```bash
./gradlew test
```

### Release

The plugin uses a GitHub Actions workflow for automated releases. To create a release:

1. Update version in `build.gradle`
2. Update `CHANGELOG.md`
3. Commit and push to `master` (or `main`)
4. The workflow will automatically create a GitHub Release

### Releases Configuration

Edit `.github/release-config.yml` to configure release types per branch:

```yaml
branches:
  master:
    type: stable
    paper: "26.4.1"
    java: "25"
  beta:
    type: beta
    paper: "26.4.1"
    java: "25"
```

## Compatibility

| Platform | Version | Support |
| -------- | ------- | ------- |
| **Paper** | 26.4.1+ | ✅ Supported |
| **Purpur** | 26.4.1+ | ⚠️ Expected to work, not separately tested |

## Requirements

- Java 25
- Paper 26.4.1+
- GitHub access (for update checker)

## Author

vwtfafa

## License

This plugin is provided as-is for Minecraft server use.

## Links

- [GitHub Repository](https://github.com/vwtfafa/SimpleBackpack)
- [bStats](https://bstats.org/plugin/SimpleBackpack/32528)
- [Modrinth](https://modrinth.com/plugin/simplebackpack)