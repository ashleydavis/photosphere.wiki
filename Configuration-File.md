# The Configuration File

Photosphere keeps its settings in `config.toml`: the theme, the automatic import sources and the syncing toggles. What the app remembers between runs, such as the folders the pickers reopen, the news items already shown and the recent databases, is in `state.json`. The desktop app and the CLI share both files on a machine, so a setting changed in one is seen by the other. This page describes the two files. [[Configuration-Desktop]] and [[Configuration-CLI]] cover what each of them does with them.

The list of databases is a separate file. See [[Configuration-Databases]].

# Where they live

| Platform | Settings | Remembered state |
|----------|----------|------------------|
| Linux | `~/.config/photosphere/config.toml` | `~/.local/state/photosphere/state.json` |
| macOS | `~/.config/photosphere/config.toml` | `~/Library/Application Support/Photosphere/state.json` |
| Windows | `%APPDATA%\Photosphere\config.toml` | `%LOCALAPPDATA%\Photosphere\state.json` |
| Android | `config.toml` at the root of the app's storage sandbox | `state.json` there |
| iOS | `config.toml` at the root of the app's storage sandbox | `state.json` there |

`PHOTOSPHERE_CONFIG_DIR` moves the settings directory and `PHOTOSPHERE_STATE_DIR` the state directory. That is the supported way to run two installations side by side. See [[Environment-Variables]].

The mobile apps keep both files in their own storage sandbox. That sandbox goes when the app is uninstalled, which is why an uninstall forgets everything.

# What it looks like

Keys use `snake_case` and settings are grouped under the feature they belong to.

```toml
theme = "dark"
developer_mode = false
show_fps_indicator = false

[auto_import]
enabled = true
default_database_path = "/home/alice/photos"
pause_between_runs_ms = 30000
cleanup_enabled = false

[[auto_import.sources]]
type = "folder"
path = "/home/alice/Pictures"
recurse = true

[sync]
enabled = true
only_on_wifi = true
database_path = "/home/alice/photos"
pause_between_runs_ms = 300000
```

A table appears only once its feature has been set, so a fresh install has a much shorter file than this. That is how Photosphere tells "you have not chosen this yet" from "you switched it off": a new installation is started with syncing on, and a decision to switch it off is left alone.

# The settings

## Top level

| Key | Type | Default | Description |
|-----|------|---------|-------------|
| `theme` | `"light"` \| `"dark"` \| `"system"` | `system` | UI colour theme. `system` follows the OS setting. |
| `developer_mode` | `boolean` | `false` | Whether the developer tools are shown in the UI. |
| `show_fps_indicator` | `boolean` | `false` | Whether the FPS indicator overlay is shown. |
| `saved_searches` | list of strings | empty | The searches saved from the sidebar. |

`PHOTOSPHERE_THEME` overrides `theme` at startup without writing to the file.

## `auto_import`

Automatic photo import: what is watched, and where what it finds is put.

| Key | Type | Default | Description |
|-----|------|---------|-------------|
| `enabled` | `boolean` | `false` | The master switch. Everything else in the table is ignored while this is off. |
| `default_database_path` | `string` | none | The database automatic import writes to. |
| `pause_between_runs_ms` | `number` | `30000` | Gap between import passes, in milliseconds. Zero or less falls back to the default. |
| `cleanup_enabled` | `boolean` | `false` | Whether the source file is deleted once the photo is confirmed in the database. |
| `sources` | array of tables | empty | The places watched for new media. |

Each entry in `sources` is one of two kinds:

| Kind | Keys | Used by |
|------|------|---------|
| `folder` | `path` (string), `recurse` (boolean, default `true`) | Desktop and CLI |
| `device-album` | `album_id` (string) | Android and iOS |

On mobile, an `album_id` of `all` means the whole photo library rather than one album, which is what you get before choosing albums.

## `sync`

| Key | Type | Default | Description |
|-----|------|---------|-------------|
| `enabled` | `boolean` | on for a new installation | The master switch. Off means no automatic sync runs. |
| `only_on_wifi` | `boolean` | `true` | Refuses an automatic sync while the connection is cellular. |
| `database_path` | `string` | none | The database the background sync pushes. Written as a database is opened. |
| `pause_between_runs_ms` | `number` | `300000` | Gap between sync passes, in milliseconds. Zero or less falls back to the default. |

Neither toggle affects a sync you ask for explicitly, and neither affects the CLI, which syncs when the command says to.

# What the app remembers

`state.json` holds what nobody chose: the folders the file dialogs reopen at, the searches that were run, how the gallery was sorted, the news items already shown, the databases opened recently and the interface's own layout state. It is not a settings file, and nothing in it changes how Photosphere behaves on another machine.

# Which app uses which settings

| Table | CLI | Desktop | Android and iOS |
|-------|-----|---------|-----------------|
| `theme`, `developer_mode`, `show_fps_indicator`, `saved_searches` | Not used | Read and written | Kept in the app's own store |
| `auto_import` | Not used | Read and written | Read and written |
| `sync` | Not used | Read and written | Read and written |

The CLI takes its instructions from the command line.

A table an app does not use is left alone rather than removed.

# A missing or unreadable file

The file does not exist until something writes it, and reading it when it is absent gives the defaults above. Nothing refuses to start over its settings.

Automatic import and automatic syncing both default to **off** when the file cannot be read, which is not what a new installation gets. The app writes this file as soon as the settings are touched, so a copy nobody can read means something has gone wrong, and the safe answer to "should this phone start pushing photos over its cellular connection?" is no.

A setting of the wrong type is reported in the app's log and takes its default without disturbing the rest of the file.

# Secrets

No secret is in these files. The settings hold the *names* of secrets; the values live in the OS keychain on desktop and the device keychain on mobile. See [[Managing-Secrets]].

# Related Configuration

- [[Configuration-Desktop]]: what the desktop app does with these settings.
- [[Configuration-CLI]]: CLI configuration, including S3 credentials and encryption keys.
- [[Configuration-Databases]]: the database list, which is a separate file.
- [[Environment-Variables]]: `PHOTOSPHERE_CONFIG_DIR`, `PHOTOSPHERE_STATE_DIR` and the rest.
