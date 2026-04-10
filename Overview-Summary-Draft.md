# Photosphere Overview — Unorganized Design Summary (Draft for Review)

Raw bullet points for feeding into the official overview/summary document. Not yet organized or formatted for publication.

---

## What Photosphere Is

- Personal media management application — the spiritual successor to Picasa, with a UI inspired by Google Photos
- Local-first: you own your data, you control your storage, no vendor lock-in
- Open source
- Works with photos and videos; other media types to be added in the future
- Three client forms: CLI tool (`psi`), desktop app (Electron, cross-platform — Windows/macOS/Linux), and mobile app (Android/iOS) — desktop and mobile are "coming soon"

## Core Philosophy

- Data sovereignty: the user controls where files live and who can access them
- Local-first: the database lives on your machine; cloud/remote storage is optional, supplementary, and encrypted to maintain your privacy
- **Git-style database for large binary assets** — the foundational design concept: media files are treated as immutable binary objects, content-addressed by hash, with separately editable metadata stored in a shared BSON-format database that has flexible sort indexes baked on disk for very fast loading; this is the same core idea that makes Git reliable applied to photos and videos
- The Merkle tree is the backbone of the database — it is what makes the database corruption-resistant, efficiently comparable, and syncable:
  - Every file in the database is hashed; those hashes are combined up through a tree structure to produce a single root hash that represents the entire database
  - Any corruption or unexpected change to any file changes the root hash — immediately detectable
  - Two databases can be compared by comparing root hashes — if they match, the databases are identical and no further work is needed; if they differ, the tree is traversed to locate exactly what has changed, which is vastly more efficient than scanning the file system
  - Replication and sync use the Merkle tree to transfer only what has changed

## The Database

- A Photosphere database is a directory in a file system — local, network (e.g. NAS), or cloud; automatically encrypted unless you opt out
- Contains original media files (`asset/`), display-sized derivatives (`display/`), thumbnails (`thumb/`), and structured metadata (`.db/`)
- Structured metadata lives under `.db/`: Merkle trees for integrity, a sharded BSON database of asset records, sort indexes baked to disk for very fast loading in the GUI, and config
- Every database has two UUIDs:
  - **Database UUID** — shared across all replicas; used to verify that two databases are "related" before sync or replicate
  - **Database instance UUID** — unique to each individual database directory; used as the key under which the database's unique encryption key is automatically stored in the user's password manager
- Databases can be **full** (all files present) or **partial** (only metadata and Merkle trees; asset/thumb/display files fetched lazily from origin on first access)

## Integrity

- Uses Merkle trees to provide a single root hash that summarises the entire database
- Two databases can be quickly compared by comparing root hashes, and differences can be found by walking the Merkle tree — efficient even for huge databases
- `psi verify` checks every file's hash against the stored expected value
- `psi compare` identifies differences between any two databases (local or cloud)

## Storage Backends

- **Local filesystem** — standard file paths (e.g. an external drive or a NAS mount)
- **S3-compatible cloud storage** — AWS S3, DigitalOcean Spaces, MinIO, or any S3-compatible service; addressed as `s3:bucket-name/path`
- All `psi` commands work transparently with either backend; you can replicate between local and cloud freely
- Entirely BYO storage — Photosphere never operates storage on your behalf; you point it at storage you already own or control
- Multiple devices share a database by pointing at the same shared storage location (cloud bucket or NAS directory); no central broker is needed
- **Additional storage backends** (e.g. Dropbox, Google Drive, Azure) are planned for the future

## Encryption

- Databases are automatically encrypted by default (RSA-wrapped AES-256-CBC per file); you must explicitly opt out if you do not want encryption
- Each database has its own unique encryption key — different databases (e.g. one on cloud, one on NAS) each get their own key
- Public key is stored in `.db/encryption.pub` so tools can detect an encrypted database
- Encryption keys are stored securely in the device's keychain or via integration with the user's password manager
- Data is encrypted client-side before it ever leaves your machine — cloud storage provider never sees the unencrypted version
- Access to a database is controlled by two things: (1) the cloud storage credentials (who can read/write the storage bucket) and (2) possession of the encryption key

## Replication and Backup

- **NOTE for official doc:** include a diagram showing how replication, backup, and sync relate — e.g. a primary database on one device, a replica on cloud storage, and a second device syncing from that replica
- `psi replicate` — one-way copy from source to destination; creates a new replica or updates an existing one
- Destination can be local path or S3; source can be local or S3 — any combination works
- Replicas inherit the source database UUID so they are recognized as the same database
- `psi replicate --partial` — copies only structural metadata (Merkle trees, sort-index skeletons), not actual media files; fast to create; media files are fetched on demand ("lazy pull")
- `psi sync` — bidirectional sync; both databases end up with the same content
- An `origin` field in the database config stores where a replica came from; used as the default for sync/replicate/repair/compare
- The Merkle tree makes replication efficient — only files that have actually changed are transferred, even across very large databases

## Syncing (CLI and GUI)

- **NOTE for official doc:** include a diagram showing the sync flow between devices via shared storage
- Syncing is how multiple devices keep their databases up to date with each other — changes made on one device eventually appear on all others
- Devices never communicate directly; they sync by reading and writing to a shared storage location (cloud bucket or NAS directory)
- **CLI sync** (`psi sync`): run manually to push and pull changes between a local database and a remote one; bidirectional — both sides are brought up to date in one operation
- **CLI replicate** (`psi replicate`): one-way; used to push a full or partial copy to another location, e.g. creating or refreshing a cloud backup
- **GUI sync**: the desktop and mobile apps sync automatically in the background when the shared storage is reachable — new photos added on one device appear in the gallery on other devices without any manual action
- The Merkle tree makes sync efficient — only files that have actually changed are transferred, even across very large databases

## Partial (Lazy) Databases

- **NOTE for official doc:** include a diagram showing how a full database (e.g. on a NAS or in the cloud) and a partial database (on a device) work together — illustrating the lazy-pull of thumbnails, display images, and originals as the user browses
- Created with `psi replicate --partial`
- Only Merkle trees and index metadata are copied — no asset, display, thumb, or BSON shard files
- When the desktop app opens a partial database, missing files are fetched transparently from the origin on first access and cached locally
- Thumbnails load as the gallery scrolls; display images load when a photo is opened; originals load on export
- `psi verify` is aware of partial databases — missing files are not reported as errors
- Converting a partial database to full: run a normal `psi replicate` from origin to the partial database

## Repair

- **NOTE for official doc:** include a diagram showing the repair flow — a corrupted or incomplete database being compared against a healthy source and bad/missing files being restored
- `psi repair` — restores missing or corrupted files from a source database (typically a backup or the origin)
- Compares target and source, replaces bad/missing files, re-verifies after repair

## Database Migration

- The database format evolves over time as Photosphere is developed; older databases must be migrated to the current format before use
- Migration is performed with `psi upgrade`, which rewrites the database in place to the current format
- Before migrating, it is strongly recommended to create a backup with `psi replicate` in case anything goes wrong
- Migration is a one-way operation — there is no downgrade path
- After migration, the database UUID and all media files are preserved; only the internal structure changes
- Replicas do not need to be migrated separately — once the source is migrated, a fresh `psi replicate` will bring replicas up to date
- **NOTE for official doc:** include a diagram showing the recommended migration workflow — back up first, then upgrade, then verify, then update replicas

## Desktop App

- Electron-based; cross-platform (Windows, macOS, Linux)
- Opens a local (or partial) database and provides a gallery UI
- Config stored at `~/.config/photosphere/desktop.json`
- Remembers recently opened databases, last open database (auto-reopens on launch), recent searches
- Supports light/dark/system themes

## Deployment Configurations

### Cloud-based setup
- Full database lives in cloud storage (S3-compatible or other storage provider), encrypted
- Desktop and/or mobile each hold a partial local database
- Missing files are fetched lazily from the cloud origin as they are viewed
- `psi sync` or `psi replicate` keeps cloud and local copies in sync

### NAS-based setup
- Full database lives on a NAS box on the local network (accessible as a local path or via SMB/NFS mount)
- Desktop and/or mobile each replicate from the NAS (`psi replicate --partial` for a lightweight local copy)
- Sync back to NAS with `psi sync`
- Stays entirely on-premises; no cloud dependency

### Hybrid cloud + NAS setup
- Full database on a NAS; a replicated copy also pushed to cloud storage (encrypted) for off-site backup
- Desktop/mobile can work from either the NAS (fast local) or the cloud copy (remote access)
- NAS-to-cloud replication done with `psi replicate --db <nas-path> --dest s3:bucket/photos`

---

## Diagram Plans

### Diagram 1 — Cloud storage with desktop and mobile

**Actors/nodes:**
- **Desktop** subgraph containing:
  - Psi App (desktop)
  - Local partial database (encrypted, stored on device)
  - Encryption key (stored on device or in password manager)
- **Mobile** subgraph containing:
  - Psi App (mobile)
  - Local partial database (encrypted, stored on device)
  - Encryption key (stored on device or in password manager)
- **Cloud Storage** subgraph containing:
  - Full database (encrypted)
  - Accessed via S3-compatible API (AWS S3, DigitalOcean Spaces, etc.)

**Connections:**
- Desktop app ↔ local partial DB (read/write)
- Mobile app ↔ local partial DB (read/write)
- Desktop app ↔ Cloud full DB (sync — bidirectional)
- Mobile app ↔ Cloud full DB (sync — bidirectional)
- Missing files on desktop/mobile are fetched lazily from cloud on first access

**Key points to convey:**
- Cloud holds the canonical full copy; devices hold lightweight partial copies
- Both devices independently sync to/from the same cloud database
- No direct device-to-device communication — cloud storage is the shared intermediary
- Each device holds its own copy of the encryption key

---

### Diagram 2 — NAS with desktop and mobile

**Actors/nodes:**
- **Desktop** subgraph containing:
  - Psi App (desktop)
  - Local partial database (encrypted, stored on device)
  - Encryption key (stored on device or in password manager)
- **Mobile** subgraph containing:
  - Psi App (mobile)
  - Local partial database (encrypted, stored on device)
  - Encryption key (stored on device or in password manager)
- **NAS** subgraph containing:
  - Full database (encrypted)
  - Accessed over local network (e.g. SMB/NFS mount or direct path)

**Connections:**
- Desktop app ↔ local partial DB (read/write)
- Mobile app ↔ local partial DB (read/write)
- Desktop app ↔ NAS full DB (sync — bidirectional, over local network)
- Mobile app ↔ NAS full DB (sync — bidirectional, over local network)

**Key points to convey:**
- Entirely on-premises — no cloud involved, no internet required
- NAS is the shared storage intermediary, just like cloud is in diagram 1
- Same sync model as cloud setup, just a different storage backend
- Encryption still applies — NAS stores only ciphertext

---

### Diagram 3 — Cloud storage + NAS (hybrid)

**Actors/nodes:**
- **Desktop** subgraph containing:
  - Psi App (desktop)
  - Local partial database (encrypted)
  - Encryption key for NAS database AND encryption key for cloud database
- **Mobile** subgraph (optional / same pattern as desktop)
- **NAS** subgraph containing:
  - Full database (encrypted with NAS key)
  - On local network
- **Cloud Storage** subgraph containing:
  - Full database (encrypted with cloud key — a *different* key from the NAS key)
  - S3-compatible

**Connections:**
- Desktop app ↔ NAS full DB (sync — primary, local network)
- Desktop app ↔ Cloud full DB (sync — remote access / off-site)
- NAS full DB → Cloud full DB (replication for off-site backup, e.g. via `psi replicate`)
- Desktop partial DB is a local cache of whichever database was last opened

**Key points to convey:**
- NAS is the primary day-to-day storage; cloud is the off-site backup
- Each database (NAS copy, cloud copy) has its **own unique encryption key**
- The desktop holds both keys — one for NAS, one for cloud
- Devices can use NAS when at home (fast) and cloud when away (remote access)
- The NAS→cloud replication is a one-way backup push; sync between devices still flows through one storage location at a time

## Reverse Geocoding

- When a photo or video has GPS coordinates in its metadata, it is tagged internally as pending reverse geocoding
- Reverse geocoding converts raw GPS coordinates into a human-readable location (e.g. "Sydney, Australia"), which is stored in the asset record and is searchable in the gallery (e.g. `.location=sydney`)
- Reverse geocoding is not done automatically on import — it is deferred and processed separately:
  - **CLI**: `psi geocode` (or similar) processes a batch of all assets tagged as pending; only assets not yet geocoded are processed
  - **GUI**: the desktop and mobile apps perform reverse geocoding automatically in the background, working through pending assets without user intervention
- Reverse geocoding requires configuration — the user must set up a Google Maps API key before it will work
- The Google API key is stored in the user's password manager and retrieved automatically when needed; it is never stored in plain text on disk

## User Identity (Planned)

- Each user's identity is represented by a private key stored in the device's keychain
- On first use, Photosphere generates the identity key automatically, or the user can import an existing one from their password manager
- The same identity key can be retrieved from the password manager on any new device, or transferred directly from device to device via an encrypted URL payload or QR code
- No Photosphere account, no sign-up — identity is purely key-based and local

## Notes / Things to Highlight

- No backend, no Photosphere-operated server, no account required — your data is entirely under your control; you choose where it goes and it is encrypted automatically for your privacy
- Devices sync by reading/writing to the same shared storage — cloud bucket or NAS directory
- Encryption happens client-side before data ever reaches cloud storage; the storage provider sees only ciphertext
- Access control = storage credentials + encryption key; lose either and you lose access
- A partial database is indistinguishable from a full one from the user's perspective — lazy-pull is automatic and transparent
- Databases can be copied by copying the directory, though `psi replicate` is the recommended way to create a replica
- On local/network storage, all file writes go via temp file → rename to prevent half-written files; on cloud storage, incomplete uploads simply disappear, achieving the same safety guarantee
- Write locking prevents multiple processes from corrupting shared database files
