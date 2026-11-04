This guide covers all configuration options available for the Photosphere CLI tool

# The Settings File

The CLI shares `~/.config/photosphere/config.yaml` with the desktop app. [[Configuration-File]] documents the file: where it lives, every section and key, the defaults, and how to edit it by hand.

The settings in the rest of the file belong to the apps: the CLI takes its instructions from the command line.

Everything below is configured outside that file: through environment variables, command-line options, and the vault.

# Environment Variables

## S3/AWS Configuration

| Variable | Description | Example |
|----------|-------------|---------|
| `AWS_ACCESS_KEY_ID` | S3 access key ID | `AKIAIOSFODNN7EXAMPLE` |
| `AWS_SECRET_ACCESS_KEY` | S3 secret access key | `wJalrXUtnFEMI/K7MDENG/bPxRfiCYEXAMPLEKEY` |
| `AWS_REGION` | S3 region | `us-east-1` |
| `AWS_ENDPOINT` | S3 endpoint URL (for non-AWS S3) | `https://nyc3.digitaloceanspaces.com` |

## Other Environment Variables

| Variable | Description | Default |
|----------|-------------|---------|
| `PSI_ENCRYPTION_KEY` | Encryption key for database access, a file path to a PEM key file or a vault secret name. Equivalent to passing `-k` on every command. Overridden by an explicit `-k` flag. | None |
| `GOOGLE_API_KEY` | Google API key for reverse geocoding | None |

See [[Environment-Variables]] for the full list of supported environment variables.

# Storage Connection Strings

The CLI supports multiple storage backends:

| Type | Format | Example |
|------|---------|---------|
| Filesystem | `fs:path/to/directory` | `fs:/var/photosphere/data` |
| Filesystem (implicit) | `path/to/directory` | `./my-photos` |
| S3-compatible | `s3:bucket-name/path` | `s3:my-bucket/photos` |

A simple name, a single folder name such as `my-photos`, opens `my-photos` in the working directory when a database is there, otherwise `dbs/my-photos` in the desktop app's data directory when a database is there. A new database given by a simple name is created in the working directory.

# Encryption Keys

Encryption keys protect Photosphere databases. Pass them via the `--key`, `--dest-key`, or `--source-key` options, or set `PSI_ENCRYPTION_KEY` to avoid repeating `-k` on every command.

## Key sources

Each key entry is resolved in order, whichever matches first wins:

1. **File path**: an absolute or relative path to a PEM key file (e.g. `--key /path/to/my-photos.key`)
2. **Vault secret name**: a named secret stored in the Photosphere vault (e.g. `--key my-photos`)

## Multiple keys (comma-separated list)

All key options accept a comma-separated list:

```
--key key1.key,key2.key,key3.key
```

- The **first** key is the default key, used for writing new encrypted data and for reading legacy-format files.
- All keys are registered by their public-key hash so files encrypted with different keys in the same database can all be read.

See [[Encryption]] for full details on how encryption works and how to use `psi encrypt` / `psi decrypt`.

# Related Configuration

- [[Configuration-File]] - The settings file (`~/.config/photosphere/config.yaml`), shared by the CLI and the desktop app.
- [[Configuration-Desktop]] - What the desktop app does with those settings.
- [[Configuration-Digital-Ocean-Spaces]] - Digital Ocean Spaces setup for S3-compatible storage
