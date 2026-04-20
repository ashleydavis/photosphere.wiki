Photosphere supports sharing database configurations and secrets between devices over the local network (LAN). This is useful for setting up a new device with the same databases and credentials as an existing one, without manually copying secrets.

One device acts as the **sender** and the other as the **receiver**. The sender chooses what to share and can edit details before sending. The receiver reviews the incoming data and can edit it before saving.

# Security Architecture

Credentials are transferred over HTTPS with a self-signed TLS certificate generated at runtime. This encrypts all traffic so that no other device on the network can read it, even if it intercepts the packets.

## How it works

```mermaid
sequenceDiagram
    participant R as Receiver
    participant Net as LAN (UDP + HTTPS)
    participant S as Sender

    R->>R: Generate 4-digit code, TLS cert
    R->>R: Start HTTPS server on random port
    R->>R: Display pairing code to user

    loop Every 1 second
        R->>Net: UDP broadcast<br/>PSIE_RECV:{port}:{fingerprint}
    end

    S->>Net: Listen on UDP port 54321
    Net-->>S: Discover receiver<br/>(IP, port, cert fingerprint)

    S->>S: User enters pairing code<br/>from receiver's screen

    S->>Net: HTTPS POST /share-payload<br/>{ pinHash, payload }
    Note over S,Net: TLS with certificate<br/>fingerprint pinning

    Net->>R: Deliver request

    alt Pin hash matches
        R-->>S: 200 OK
        R->>R: Display payload for review
        R->>R: User edits and saves
    else Pin hash mismatch (max 3 attempts)
        R-->>S: 403 Forbidden
    end
```

1. **Receiver starts** — generates a random 4-digit pairing code, a self-signed TLS certificate, and starts an HTTPS server on a random port. It broadcasts its availability via UDP so that senders can discover it. The pairing code is displayed to the user.
2. **Sender discovers receiver** — listens on the network for the receiver's broadcast. When one arrives, it knows the receiver's address, port, and expected certificate fingerprint.
3. **Sender sends payload** — the user enters the pairing code shown on the receiver. The sender connects over HTTPS (pinning the certificate fingerprint from the broadcast) and sends the JSON payload along with a hash of the pairing code.
4. **Receiver verifies and accepts** — checks the pairing code hash. On match, the payload is presented to the user for review. On mismatch, the attempt is rejected. After 3 failed attempts the receiver aborts the share entirely.

## Why this is safe

- **Transport encryption** — all HTTP traffic is encrypted by TLS. Even if another device on the LAN captures the packets, it cannot read the contents.
- **Certificate pinning** — the TLS certificate fingerprint is included in the UDP broadcast, so the sender verifies it is talking to the correct receiver. A man-in-the-middle attacker cannot substitute their own certificate without the sender rejecting the connection.
- **Pin verification** — the receiver checks the pin hash before accepting the payload. A rogue sender that doesn't know the code cannot send a payload the receiver would accept.
- **Rate limiting** — 3 failed pin attempts abort the share, making brute-force of the 4-digit code impractical.

> **Important:** Only use LAN sharing on a trusted network. The pairing code and certificate pinning protect against casual eavesdropping and impersonation, but a compromised network with active MITM capabilities could intercept the UDP broadcast before the sender sees it.

# Sharing a Database

Sharing a database sends the database configuration (name, description, path, origin) along with any linked secrets you choose to include (S3 credentials, encryption key, geocoding API key). The receiver gets a complete database entry with all selected secrets ready to use.

## Desktop App

### Sending

1. Open **Manage Databases** from the sidebar
2. Click the **Share** button on the database you want to send
3. Review and edit the database name, description, and path
4. Choose which linked secrets to include using the checkboxes
5. Click **Send** — the app searches for a receiver on the LAN
6. When a receiver is found, enter the 4-digit pairing code shown on the receiver's screen
7. The database is sent and the dialog shows success

### Receiving

1. Open **Manage Databases** from the sidebar
2. Click **Receive Database**
3. A 4-digit pairing code is displayed — tell the sender this code
4. When the sender delivers the payload, review and edit the name, description, path, and choose which secrets to import
5. Click **Save** to import the database and its secrets

## CLI

### Sending

```bash
psi dbs send [name]
```

If the name is omitted, an interactive prompt lists all configured databases to choose from. You can review and edit the database fields and choose which secrets to include before sending.

### Receiving

```bash
psi dbs receive
```

Starts a receiver, displays the 4-digit pairing code, and waits for a sender. When a payload arrives, you can review and edit the fields before saving.

# Sharing a Secret

Sharing a secret sends a single vault entry (S3 credentials, encryption key, or API key) to another device.

## Desktop App

### Sending

1. Open **Manage Secrets** from the sidebar
2. Click the **Share** button on the secret you want to send
3. Review the secret type and name
4. Click **Send** — the app searches for a receiver on the LAN
5. When a receiver is found, enter the 4-digit pairing code shown on the receiver's screen
6. The secret is sent and the dialog shows success

### Receiving

1. Open **Manage Secrets** from the sidebar
2. Click **Receive Secret**
3. A 4-digit pairing code is displayed — tell the sender this code
4. When the sender delivers the payload, review the secret type and edit the name to save it as
5. Click **Save** to import the secret

## CLI

### Sending

```bash
psi secrets send [name]
```

If the name is omitted, an interactive prompt lists all vault secrets to choose from. A security warning is shown before sending.

### Receiving

```bash
psi secrets receive
```

Starts a receiver, displays the 4-digit pairing code, and waits for a sender. When a payload arrives, you can review the type and edit the save name before importing.

# Tips

- Only run one receiver at a time on a device. If two receivers are running, the sender connects to whichever it discovers first.
- The share times out after 60 seconds if no connection is made. You can cancel at any time with Ctrl+C (CLI) or the Cancel button (desktop).
- Shared secrets are saved with the `shared:<id>` naming convention and are automatically linked to the imported database entry.
- The sender and receiver must be on the same local network (same subnet for UDP broadcast to work).

# Related Pages

- [[Managing-Databases]] — managing the database list
- [[Managing-Secrets]] — managing secrets in the vault
- [[Command-Reference]] — full CLI command reference (`dbs send/receive` and `secrets send/receive`)
