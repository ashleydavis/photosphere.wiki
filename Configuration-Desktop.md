# Desktop Configuration File

The desktop app (and the dev server used during development) stores user preferences in a TOML file at:

```
~/.config/photosphere/desktop.toml
```

The app creates this file on first use and writes to it as settings change. The keys it holds are documented below.

## Configuration Keys

The on-disk keys use `snake_case`.

| Key | Type | Description |
|-----|------|-------------|
| `theme` | `"light"` \| `"dark"` \| `"system"` | UI colour theme. Defaults to `"system"` (follows the OS setting). |
| `last_database` | `string` | Path of the last database that was opened. Used to auto-reopen on launch. |
| `last_folder` | `string` | Last directory shown in the file-open dialog. Used to restore the dialog to a sensible starting location. |
| `last_download_folder` | `string` | Last directory used when downloading assets. |
| `recent_searches` | `string[]` | Ordered list of recently executed gallery searches, most recent first. Capped at 10 entries. |
| `show_fps_indicator` | `boolean` | Whether the FPS indicator overlay is shown in the UI. Defaults to `false`. |
| `developer_mode` | `boolean` | Whether developer mode is enabled. |
| `dev_tools_open` | `boolean` | Whether the developer tools were open when the app last closed, so they are reopened on startup. |
| `sync_enabled` | `boolean` | Whether the open database syncs with its origin on its own. |
| `sync_only_on_wifi` | `boolean` | Whether that syncing is held back until the machine is on Wi-Fi. |
| `auto_import_enabled` | `boolean` | Whether automatic photo import is switched on. Defaults to `false`. |
| `default_database_path` | `string` | The database automatic import writes to. Set the first time automatic import runs, which creates a `photosphere-default` database under the application data directory when there is nothing here yet. This is never the database on screen: a photo can land in this one while you are looking at another. |
| `auto_import_sources` | array of tables | The places automatic import takes photos from. Each table has `type = "folder"`, a `path`, and `recurse`. Leave the key out and this operating system's own photo folders are used. |

The list of recently opened databases is not stored here. It lives in the database registry (`databases.toml`).

## Example

```toml
theme = "dark"
last_database = "/home/alice/photos/main"
last_folder = "/home/alice/photos"
last_download_folder = "/home/alice/Downloads"
recent_searches = ["holiday", ".date=2023", ".location=Sydney"]
show_fps_indicator = false

auto_import_enabled = true
default_database_path = "/home/alice/.config/photosphere/photosphere-default"

[[auto_import_sources]]
type = "folder"
path = "/home/alice/Pictures"
recurse = true
```

## Automatic Import

With `auto_import_enabled` set, the app imports photos from the folders above into `default_database_path` without being asked.

It works in passes rather than by watching. A run reads the configured folders to the end, imports whatever is new, and stops; the app starts another about thirty seconds later. Nothing is left watching the filesystem in between, so a photo that arrives is taken in by the next pass rather than the moment it lands.

Two things follow from that, and both are deliberate:

- **Photos land in the default database, not the one on screen.** You can be looking at one database while automatic import adds to another, and the gallery only shows the arrival when the two are the same.
- **A photo already imported costs almost nothing.** Each pass recognises it from the hash cache without reading the file, which is what makes repeating the pass cheap.

To free up space, the automatic import settings card has a button that finds photos your database is confirmed to hold and offers to delete those source files from this device. Nothing is deleted unless you press it, and only files the database really has are touched.

## Related Configuration

- [[Configuration-CLI]]: CLI tool configuration for S3 credentials and Google API keys.
