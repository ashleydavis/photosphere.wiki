`databases.toml` is the list of databases Photosphere knows about. Registering a database here lets you open it by name instead of typing its path, and lets Photosphere find the credentials it needs to reach it.

Photosphere writes this file for you. The desktop app writes it when you add or open a database, and `psi dbs add` writes it from the command line. See [[Managing-Databases]].

# Where It Is

Every platform uses the same format. Only the location differs.

| Platform | Location |
| --- | --- |
| Desktop app and CLI | `~/.config/photosphere/databases.toml` (override the directory with `PHOTOSPHERE_CONFIG_DIR`) |
| Android | `/data/data/au.com.codecapers.photosphere/files/databases.toml`, the app's private files directory |
| iOS | `databases.toml` in the app's `Documents` directory, inside the app sandbox |

On desktop the desktop app and the CLI share one file, so a database you add in one is there in the other.

On mobile the file sits at the root of the same storage directory your databases live in, so an entry's `path` is a plain name like `holiday` rather than a full path.

A missing file means no databases are registered, which is how a fresh install starts.

# Example

```toml
recent_database_names = ["Holiday photos", "my-photos"]
last_database = "/home/alice/photos/main"

[[databases]]
name = "my-photos"
description = "Everything since 2010"
path = "/home/alice/photos/main"

[[databases]]
name = "Holiday photos"
description = ""
path = "s3:my-bucket:/holiday"
origin = "s3:my-bucket:/holiday"
s3_key = "default:s3"
encryption_key = "holiday-key"
geocoding_key = "google-geocoding"
```

# Settings

| Setting | Type | Required | Description |
| --- | --- | --- | --- |
| `recent_database_names` | `string[]` | yes | Names of recently opened databases, most recent first, capped at 5. A name that no longer matches an entry is ignored, and dropped the next time the file is written. |
| `last_database` | `string` | no | The database to reopen the next time the app starts. Absent when no database is open, so the app starts on the welcome screen. |

# Database Entries

One `[[databases]]` block per database.

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `name` | `string` | yes | The name you refer to the database by, and what the app shows in its lists. Compared without regard to case, so two entries cannot differ only by capitalisation. |
| `description` | `string` | yes | Free text shown beside the name. Empty when there is none. |
| `path` | `string` | yes | Where the database lives. A full path or an `s3:bucket:/path` URL on desktop, or a plain name on mobile. |
| `origin` | `string` | no | The database this one replicates from. |
| `s3_key` | `string` | no | Name of the stored secret holding the S3 credentials for this database. |
| `encryption_key` | `string` | no | Name of the stored secret holding the encryption key pair. |
| `geocoding_key` | `string` | no | Name of the stored secret holding the geocoding API key. |

# Secrets

No passwords, keys or credentials are kept in this file. `s3_key`, `encryption_key` and `geocoding_key` hold the *names* of secrets, which Photosphere looks up in your operating system's keychain on desktop, or the device keychain on mobile. Copying this file to another machine does not carry your credentials with it.

See [[Managing-Secrets]] for adding and naming secrets, and [[Sharing-Credentials]] for sending a database and its secrets to another device.

# Related Pages

- [[Managing-Databases]], adding, renaming and opening databases
- [[Managing-Secrets]], the secrets the entries above link to
- [[Configuration-Desktop]], the desktop app's other settings
- [[Configuration-CLI]], CLI configuration
- [[Environment-Variables]], including `PHOTOSPHERE_CONFIG_DIR`
