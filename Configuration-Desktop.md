# Desktop Configuration

The desktop app (and the dev server used during development) stores your settings in `~/.config/photosphere/config.yaml`, the same file the CLI uses. [[Configuration-File]] documents the file: where it lives on each platform, every section and key, the defaults, and how to edit it by hand.

This page covers what the desktop app in particular does with it.

# Settings the desktop app writes

The app writes the file as you change settings, so there is nothing to edit by hand in normal use.

| Where in the app | What it writes |
|------------------|----------------|
| Theme toggle, and the configuration dialog | `theme` |
| Configuration dialog, Automatic import card | the `auto_import` section |
| Configuration dialog, Syncing card | the `sync` section |
| File-open and download dialogs | `desktop.last_folder`, `desktop.last_download_folder` |
| Gallery search box | `desktop.recent_searches` |
| Developer section of the sidebar | `developer_mode`, `desktop.show_fps_indicator`, `desktop.dev_tools_open` |
| News toasts, when you dismiss one | the `news` section |

The `desktop` section is written by the desktop app alone. The CLI leaves it untouched.

# Settings that take effect immediately

Switching automatic import on or off, or changing which folders it watches, takes effect without restarting the app: the main process reads the same file the interface has just written and starts or stops the task.

Switching automatic import on also creates a private photo database under the application data directory, lists it as "My Photos", and marks it as the one automatic import writes to.

# How automatic import runs

It works in passes rather than by watching. A run reads the configured folders to the end, imports whatever is new, and stops; the app starts another after the pause set in `auto_import.pause_between_runs_ms`. Nothing is left watching the filesystem in between, so a photo that arrives is taken in by the next pass rather than the moment it lands.

Two things follow from that, and both are deliberate:

- **Photos land in the database automatic import writes to, not the one on screen.** You can be looking at one database while automatic import adds to another, and the gallery only shows the arrival when the two are the same.
- **A photo already imported costs almost nothing.** Each pass recognises it from the hash cache without reading the file, which is what makes repeating the pass cheap.

To free up space, the automatic import settings card has a button that finds photos your database is confirmed to hold and offers to delete those source files from this device. Nothing is deleted unless you press it, and only files the database really has are touched.

# The database list

The databases you have opened, and the one reopened on launch, are in `databases.toml` beside the settings file. That is a separate file and is not part of your settings. See [[Configuration-Databases]].

# Related Configuration

- [[Configuration-File]]: the settings file itself, shared with the CLI.
- [[Configuration-CLI]]: CLI configuration for S3 credentials, encryption keys and Google API keys.
- [[Configuration-Databases]]: the database list.
- [[Environment-Variables]]: `PHOTOSPHERE_CONFIG_DIR` and the rest.
