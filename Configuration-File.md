# The Configuration File

Photosphere keeps its settings in one file, `config.yaml`. Every setting the app remembers between runs lives in it: the theme, the automatic import sources, the syncing toggles, the folders the pickers reopen, and the news items already shown.

The desktop app and the CLI share the one file on a machine, so a setting changed in one is seen by the other. This page describes the file itself. [[Configuration-Desktop]] and [[Configuration-CLI]] cover what each of them does with it.

The list of databases is a separate file. See [[Configuration-Databases]].

# Where it lives

| Platform | Path |
|----------|------|
| Linux | `~/.config/photosphere/config.yaml` |
| macOS | `~/.config/photosphere/config.yaml` |
| Windows | `%USERPROFILE%\.config\photosphere\config.yaml` |
| Android | `config.yaml` at the root of the app's storage sandbox |
| iOS | `config.yaml` at the root of the app's storage sandbox |

`PHOTOSPHERE_CONFIG_DIR` moves the whole config directory, `config.yaml` and `databases.toml` together. That is the supported way to run two installations side by side. See [[Environment-Variables]].

A phone has no `~/.config`, so the mobile apps put the file in their own storage sandbox. That sandbox goes when the app is uninstalled, which is why an uninstall forgets everything.

# What it looks like

Keys use `snake_case` and settings are grouped under the feature they belong to.

```yaml
theme: dark
developer_mode: false

desktop:
  last_folder: /home/alice/photos
  last_download_folder: /home/alice/Downloads
  recent_searches:
    - holiday
    - .date=2023
    - .location=Sydney
  show_fps_indicator: false

auto_import:
  enabled: true
  default_database_path: /home/alice/photos
  pause_between_runs_ms: 30000
  cleanup_enabled: false
  sources:
    - type: folder
      path: /home/alice/Pictures
      recurse: true

sync:
  enabled: true
  only_on_wifi: true
  database_path: /home/alice/photos
  pause_between_runs_ms: 300000

news:
  shown_news_ids:
    - release-0-9-0
  last_shown_update_version: 0.9.1
```

A section appears only once its feature has been set, so a fresh install has a much shorter file than this. That is how Photosphere tells "you have not chosen this yet" from "you switched it off": a new installation is started with syncing on, and a decision to switch it off is left alone.

# The settings

## Top level

| Key | Type | Default | Description |
|-----|------|---------|-------------|
| `theme` | `"light"` \| `"dark"` \| `"system"` | `system` | UI colour theme. `system` follows the OS setting. |
| `developer_mode` | `boolean` | `false` | Whether the developer tools are shown in the UI. |

`PHOTOSPHERE_THEME` overrides `theme` at startup without writing to the file.

## `auto_import`

Automatic photo import: what is watched, and where what it finds is put.

| Key | Type | Default | Description |
|-----|------|---------|-------------|
| `enabled` | `boolean` | `false` | The master switch. Everything else in the section is ignored while this is off. |
| `default_database_path` | `string` | none | The database automatic import writes to. |
| `pause_between_runs_ms` | `number` | `30000` | Gap between import passes, in milliseconds. Zero or less falls back to the default. |
| `cleanup_enabled` | `boolean` | `false` | Whether the source file is deleted once the photo is confirmed in the database. |
| `sources` | list | empty | The places watched for new media. |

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

## `desktop`

Preferences that only apply where there is a window and a file dialog.

| Key | Type | Default | Description |
|-----|------|---------|-------------|
| `last_folder` | `string` | none | Last directory shown in the file-open dialog. |
| `last_download_folder` | `string` | none | Last directory used when downloading assets. |
| `recent_searches` | `string[]` | empty | Recently executed gallery searches, most recent first, capped at 10. |
| `show_fps_indicator` | `boolean` | `false` | Whether the FPS indicator overlay is shown. |
| `dev_tools_open` | `boolean` | `false` | Whether the developer tools were open when the app closed, so they can be reopened on startup. |

## `news`

What the notification system has already shown, so it does not show it twice. Shared between the desktop app and the CLI on the same machine.

| Key | Type | Default | Description |
|-----|------|---------|-------------|
| `shown_news_ids` | `string[]` | empty | News items already shown on this installation. |
| `last_shown_update_version` | `string` | none | The release version you have already been told about. |

This has nothing to do with the published news feed, which is fetched over the network. See `PHOTOSPHERE_NEWS_URL` in [[Environment-Variables]].

# Which app uses which settings

| Section | CLI | Desktop | Android and iOS |
|---------|-----|---------|-----------------|
| `theme`, `developer_mode` | Not used | Read and written | Kept in the app's own store |
| `auto_import` | Not used | Read and written | Read and written |
| `sync` | Not used | Read and written | Read and written |
| `desktop` | Not used | Read and written | Not used |
| `news` | Read and written | Read and written | Not used |

The CLI takes its instructions from the command line, so the only part of this file it uses is the `news` section, shared with the desktop app so an item announced by one is not announced again by the other.

A section an app does not use is left alone rather than removed.

# A missing or unreadable file

The file does not exist until something writes it, and reading it when it is absent gives the defaults above. So does reading one that will not parse. Nothing refuses to start over its settings.

Automatic import and automatic syncing both default to **off** when the file cannot be read, which is not what a new installation gets. The app writes this file as soon as the settings are touched, so a copy nobody can read means something has gone wrong, and the safe answer to "should this phone start pushing photos over its cellular connection?" is no.

A section that will not parse falls back to its own defaults without disturbing the sections that did parse, and a key Photosphere does not recognise is ignored.

# Editing it by hand

Close the app first. It writes the file against the contents it last read, so an edit made while it is running is overwritten by its next write.

A typo in a key name leaves that setting at its default rather than raising an error, so check the key against the tables above if a change appears to do nothing.

# Secrets

No secret is in this file. It holds the *names* of secrets; the values live in the OS keychain on desktop and the device keychain on mobile. See [[Managing-Secrets]].

# Related Configuration

- [[Configuration-Desktop]]: what the desktop app does with these settings.
- [[Configuration-CLI]]: CLI configuration, including S3 credentials and encryption keys.
- [[Configuration-Databases]]: the database list, which is a separate file.
- [[Environment-Variables]]: `PHOTOSPHERE_CONFIG_DIR` and the rest.
