This page documents all environment variables recognised by Photosphere.

# AWS / S3 Variables

`AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY`, and `AWS_REGION` are not read by Photosphere directly — they are picked up automatically by the AWS SDK v3 via its standard credential provider chain when no explicit credentials are passed. `AWS_ENDPOINT` is the only one Photosphere reads from `process.env` itself.

| Variable | Description | Example |
|----------|-------------|---------|
| `AWS_ACCESS_KEY_ID` | S3 access key ID | `AKIAIOSFODNN7EXAMPLE` |
| `AWS_SECRET_ACCESS_KEY` | S3 secret access key | `wJalrXUtnFEMI/K7MDENG/bPxRfiCYEXAMPLEKEY` |
| `AWS_REGION` | S3 region | `us-east-1` |
| `AWS_ENDPOINT` | S3 endpoint URL (for non-AWS S3-compatible services) | `https://nyc3.digitaloceanspaces.com` |

# Other Variables

| Variable | Description | Default |
|----------|-------------|---------|
| `GOOGLE_API_KEY` | Google API key for reverse geocoding | None |
| `PHOTOSPHERE_VAULT_TYPE` | Selects the vault backend: `keychain` (OS keychain) or `plaintext` (JSON files on disk) | `keychain` |
| `PHOTOSPHERE_VAULT_DIR` | Overrides the vault directory path (only used with the `plaintext` backend) | `~/.config/photosphere/vault/` |
| `PHOTOSPHERE_CONFIG_DIR` | Overrides the Photosphere config directory | `~/.config/photosphere/` |

## Example: plaintext vault for scripting or CI

```bash
export PHOTOSPHERE_VAULT_TYPE=plaintext
export PHOTOSPHERE_VAULT_DIR=/path/to/vault
```

# Related Configuration

- [[Configuration-CLI]] — CLI tool configuration
- [[Managing-Secrets]] — how secrets are stored and managed
- [[Configuration-Digital-Ocean-Spaces]] — setting up DigitalOcean Spaces as S3-compatible storage
