# Database Format v6 — Implementation Guide

This document describes **all code changes** required in the Photosphere codebase at **`home/ash/projects/photosphere/photosphere`** to implement database format **version 6**. It is intended for an AI or developer to read and apply.

**Specification:** See [Database-Format.md](Database-Format.md) for the v6 on-disk layout and binary formats. See [Database-Format-Legacy.md](Database-Format-Legacy.md) for the legacy (v5) format.

**Backward compatibility:** Most of the code only needs to work with the **new v6 database**. Only **`psi upgrade`** needs to be able to convert from older versions (v5 and below) to v6. So **only the upgrade command** has code that needs to be backward compatible (reading v5 format and layout, writing v6). The rest of the codebase can assume v6: single storage, `.db/files.dat`, `.db/bson/`, version+type+checksum serialization, and v6 encrypted header. That simplifies things: no “support both v5 and v6” branching in normal code paths; no layout options or dual-format readers in the main serialization, Merkle tree, BDB, or encryption code. Main libraries are v6-only; upgrade uses a small legacy-read path (or dedicated v5 loaders) when converting v5 → v6.

**Summary of v6 changes:**

- BSON database moves from `metadata/` at database root to **`.db/bson/`** (collections under `.db/bson/collections/<name>/`, shards under `<name>/shards/`, indexes under `.db/bson/indexes/`).
- Files Merkle tree path: v5 uses **`.db/tree.dat`**, v6 uses **`.db/files.dat`**.
- All serialized files use **version + type code + payload + SHA-256 checksum** (type code is new).
- **Single storage backend:** when encryption is on, all files (including `.db/`) are encrypted; no separate unencrypted metadata storage.
- **Encrypted file header:** each encrypted file gets a clear header (format version, encryption type, public key hash).
- **Config:** `.db/config.json` (JSON) with optional `origin` field for sync/repair.
- **Version detection:** read version from files Merkle tree at `.db/tree.dat` (v5) or `.db/files.dat` (v6).

---

## 1. Constants and type codes

### 1.1 Database version

- **File:** `packages/merkle-tree/src/lib/merkle-tree.ts`
- **Change:** Set `CURRENT_DATABASE_VERSION` from `5` to **`6`**.
- **Impact:** All code that compares against this constant will treat 6 as current.

### 1.2 Serialized file type codes

Use a **4-character ASCII code** (4 bytes, fits in 32 bits) for each kind of serialized file. Each writer/reader uses the same 4-byte ASCII identifier for that file kind; no centralized constants module is required. Stored as 4 bytes (e.g. little-endian uint32 when read as integer, or as raw ASCII). Use a distinct 4-character ASCII code per file kind, for example:

- **`FTRE`** — files Merkle tree (`.db/files.dat`)
- **`BDBT`** — BSON database tree (`.db/bson/db.dat`)
- **`SHAR`** — collection shard (shard data file)
- **`COLT`** — collection Merkle tree (`collection.dat`)
- **`IDXT`** — index B-tree metadata (index dir `tree.dat`)
- **`IDXP`** — index leaf page

Use the same 4-byte code in writers and readers for each kind. **`.db/config.json`** is plain JSON and does **not** use type codes.

---

## 2. Paths and BSON layout

All main code paths use v6 paths only. Legacy paths (v5) are only used inside **`psi upgrade`** when reading the old layout to convert it. The canonical v6 paths are:

### 2.1 Paths (v6 — used by all code except upgrade)

- **Files Merkle tree:** `.db/files.dat`
- **BSON root:** `.db/bson`
- **Collections dir:** `.db/bson/collections` → collection at `.db/bson/collections/<collectionName>/`
- **Indexes dir:** `.db/bson/indexes` → `.db/bson/indexes/<collectionName>/<fieldName>_<direction>/`
- **Config:** `.db/config.json`
- **Write lock:** `.db/write.lock`
- **Encryption marker:** `.db/encryption.pub`

Collection data layout:

- Collection root: `.db/bson/collections/<collectionName>/`
- Shards: `.db/bson/collections/<collectionName>/shards/<shardId>` and `<shardId>.dat`
- Collection Merkle tree: `.db/bson/collections/<collectionName>/collection.dat`

### 2.2 API: BSON database and collection paths

- **File:** `packages/api/src/lib/media-file-database.ts`
- **Current:** `createMediaFileDatabase` passes `new StoragePrefixWrapper(assetStorage, "metadata")` to `BsonDatabase`.
- **Change:** Use BSON root **`.db/bson`** (e.g. `new StoragePrefixWrapper(assetStorage, ".db/bson")`). All opened databases are v6; upgrade is the only command that reads the old `metadata/` layout.

### 2.3 BDB: Collection directory and shards subdirectory

- **File:** `packages/bdb/src/lib/database.ts`
- **Change:** Use collection directory **`collections/<collectionName>`** (e.g. `collections/metadata`). BSON root is always `.db/bson`.

- **File:** `packages/bdb/src/lib/collection.ts`
- **Change:** Shard file path **`${this.directory}/shards/${shard.id}`** (e.g. `collections/metadata/shards/0`). Adjust `loadRecords`, `saveShard`, `loadShard` and any other shard path construction.

- **File:** `packages/bdb/src/lib/merkle-tree.ts` (bdb package)
- **Change:** List shards in **`collectionDirectory + "/shards"`**. Update `saveShardMerkleTree`, `loadShardMerkleTree`, `deleteShardMerkleTree`, and `buildCollectionMerkleTree` to use that path for shard files and `<shardId>.dat`. Collection Merkle tree at `collectionDirectory/collection.dat`.

### 2.4 BDB: Sort index directory name

- **File:** `packages/bdb/src/lib/sort-index.ts`
- **Change:** Use **`indexes`** instead of **`sort_indexes`**: `indexDirectory = \`${baseDirectory}/indexes/${collectionName}/${fieldName}_${direction}\``. Base directory is `.db/bson`.

- **File:** `packages/bdb/src/lib/database.ts`
- **Change:** `collections()` filters out **`indexes`** (and **`collections`** if listed at top level). Return only collection names from `.db/bson/collections/`.

### 2.5 API: Tree path (files Merkle tree)

- **File:** `packages/api/src/lib/tree.ts`
- **Change:** Use **`.db/files.dat`** for all files tree load/save and existence checks. `merkleTreeExists`, `loadMerkleTree`, `saveMerkleTree` all use `.db/files.dat`. (Version detection in init-cmd and the upgrade command will still check for `.db/tree.dat` when deciding whether the DB is v5 and needs upgrade.)

---

## 3. Versioned serialized format (version + type + checksum)

### 3.1 Serialization package: add type code to save/load

- **File:** `packages/serialization/src/lib/serialization.ts`
- **Current:** `save()` writes `[4 bytes version][payload][optional 32 bytes checksum]`. `load()` reads version, then payload, optionally verifies checksum. Merkle tree and others use `checksum: false` in some places.
- **Change:**
  - **Save:** Add a **4-character ASCII type code** (4 bytes, 32 bits) immediately after the version: layout **`[4 bytes version][4 bytes type][payload][32 bytes SHA-256(version+type+payload)]`**. Always write the checksum.
  - **Load:** Read version, then type (4 bytes); verify checksum; dispatch to the correct deserializer by type.
  - Add overloads or options: e.g. `save(storage, filePath, data, version, typeCode, serializer, options)` where `typeCode` is the 4-char ASCII string (e.g. `'FTRE'`) or 4-byte buffer, and `load(..., deserializerMap?)` so readers can dispatch by type. No legacy (no-type) path in the main API; **`psi upgrade`** is the only code that needs to read v5-format files (no type, optional checksum), using a separate legacy loader when converting v5 → v6.

### 3.2 Merkle-tree package: files tree serialization

- **File:** `packages/merkle-tree/src/lib/merkle-tree.ts`
- **Current:** `saveTree` calls `save(..., serializeMerkleTree, { checksum: false })`. `loadTree` uses `load(..., deserializers, ..., { checksum: false })`.
- **Change:** Use the new serialization with type code **`FTRE`** and checksum for `saveTree` and `loadTree`. Main code only reads/writes v6 format. **`psi upgrade`** uses a legacy tree loader (v5 format: no type, optional checksum) when reading `.db/tree.dat` to convert it; that logic lives in or behind the upgrade command only. `loadTreeVersion` reads the first 4 bytes (version); for v6 the next 4 are type, but version check only needs the first 4.

### 3.3 BDB: Collection shards, collection Merkle tree, database Merkle tree, index tree

- **Files:** `packages/bdb/src/lib/collection.ts`, `packages/bdb/src/lib/merkle-tree.ts`, and any code that uses `save`/`load` from serialization for BSON-related files.
- **Change:** For every serialized file (shard, collection tree, database tree, index tree.dat, index leaf pages), use the new format with **4-char ASCII type code** and **checksum**. Main BDB code only reads/writes v6 format. **`psi upgrade`** is the only code that reads v5 BSON files (no type, optional checksum) when re-serializing them to v6—but only for db.dat, collection shards, and collection Merkle trees; upgrade **does not** read or convert v5 sort-index files because it deletes and rebuilds the sort index from the collection data (see §7 step 5).

### 3.4 Checksum

- Main serialization always uses checksum. No “no checksum” code path in normal use. Legacy read (optional checksum, no type) only in the upgrade command when converting v5 files.

---

## 4. Single storage backend and encryption

### 4.1 CLI init and load: single storage when encrypted

- **File:** `apps/cli/src/lib/init-cmd.ts`
- **Change:** Use a **single storage** for the whole database root. When encryption is enabled, wrap it with `EncryptedStorage` so all paths (asset, display, thumb, `.db/files.dat`, `.db/bson/`, `.db/config.json`, `.db/write.lock`, `.db/encryption.pub`) go through the same layer. Only v6 databases are opened by normal commands; if the DB is v5 (e.g. only `.db/tree.dat` exists), reject and tell the user to run **`psi upgrade`**. The upgrade command is the only one that opens v5 DBs and may use a different storage setup while converting.
- **metadataStorage for v6+:** The storage object that serves the `.db/` directory (often exposed as `metadataStorage` to commands) must have **encryption applied** for v6 and above when the database is encrypted. So for v6 encrypted DBs, the same single storage (with `EncryptedStorage` wrapping) is used for `.db/` as for the rest of the root; there is no separate unencrypted metadata storage.

### 4.2 Encrypted file header (v6)

- **File:** `packages/storage/src/lib/encrypt-buffer.ts` (and stream equivalents if used)
- **Change:** **Prepend a clear header** to each encrypted file: 4 bytes format version, 1 byte encryption type code, 32 bytes SHA-256 of public key; then the existing payload. On read, read the header then decrypt the rest. Main code only reads/writes v6 format (with header). **`psi upgrade`** is the only code that needs to read legacy encrypted files (no header) when re-wrapping them with the v6 header; that can be a separate code path in or used by the upgrade command.

### 4.3 Write lock and tree save/load storage

- **File:** `packages/api/src/lib/write-lock.ts`
- **Current:** Uses `metadataStorage` and path `.db/write.lock`.
- **Change:** For v6, the storage passed in must be the single backend that can access `.db/` (same as for files tree). No path change.

- **File:** `apps/cli/src/cmd/upgrade.ts`
- **Current:** `acquireWriteLock(assetStorage, sessionId)` and `releaseWriteLock(assetStorage)`. Write-lock API expects the storage that can access `.db/write.lock`.
- **Change:** Use the storage that represents the database root and can access `.db/`. For v5 upgrade, that may still be `metadataStorage` for the lock (since .db was unencrypted). For consistency with write-lock.ts (which uses metadataStorage), **use `metadataStorage` for acquire/release write lock** in upgrade and all other commands, so the lock file is written to the same storage that holds `.db/` (and for v6, that will be the single encrypted storage when encrypted).

---

## 5. Config and origin

### 5.1 Read/write `.db/config.json`

- **New or existing:** Add support to read and write **`.db/config.json`** at the database root. Format: JSON with at least an optional **`origin`** field (string: path or URI of the database this copy was replicated from).
- **Suggested location:** `packages/api/src/lib/config.ts` or `packages/storage` helper. Functions: e.g. `loadDatabaseConfig(storage): Promise<{ origin?: string }>`, `saveDatabaseConfig(storage, config): Promise<void>`. Storage root is the database root; path is `.db/config.json`.

### 5.2 Use origin in sync, repair, replicate

- **Files:** `packages/api/src/lib/sync.ts`, `packages/api/src/lib/repair.ts`, and CLI commands that call them (e.g. `apps/cli/src/cmd/sync.ts`, `apps/cli/src/cmd/repair.ts`, `apps/cli/src/cmd/replicate.ts`).
- **Change:** When the user does not specify a remote/source, use **`origin`** from `.db/config.json` as the default (e.g. for partial replicas to fetch missing asset/display files from the database they were replicated from). If `origin` is missing, keep current behavior (no default or prompt).

---

## 6. Version detection and files tree path

### 6.1 Detect version on open

- **File:** `apps/cli/src/lib/init-cmd.ts`
- **Current:** Checks for `.db/tree.dat` and uses `loadTreeVersion(".db/tree.dat", metadataStorage)`.
- **Change:** When opening a database, **determine which file exists:** `.db/files.dat` (v6) or `.db/tree.dat` (v5). If `.db/files.dat` exists, it’s v6 — proceed with normal open. If only `.db/tree.dat` exists (v5), **reject** and tell the user to run **`psi upgrade`**; only the upgrade command opens v5 DBs. For "database not found", require at least `.db/files.dat` for normal commands (or one of the two for upgrade). Update the "no database found" message accordingly.

### 6.2 Load/save files tree path

- **Files:** `packages/api/src/lib/tree.ts`, and all callers of `loadMerkleTree` / `saveMerkleTree`.
- **Change:** Once version is known, use the path for that version: `.db/tree.dat` (v5) or `.db/files.dat` (v6). Prefer passing the path (or version) into `loadMerkleTree`/`saveMerkleTree` so they don’t hardcode one path. Ensure `saveMerkleTree` writes to the v6 path when saving a v6 database (e.g. after upgrade).

---

## 7. Upgrade command (v5 → v6)

- **File:** `apps/cli/src/cmd/upgrade.ts`

Implement the full v5 → v6 upgrade as specified in Database-Format.md §10.6. Summary of steps (order matters):

**Encryption during upgrade:** In v5, the `.db/` directory (`.db/tree.dat`, `.db/write.lock`, etc.) is **unencrypted**; only paths such as `metadata/`, asset, display, thumb may be encrypted. **`psi upgrade` must read this unencrypted data from `.db/`** during the conversion (e.g. `.db/tree.dat`, and any v5 paths under `.db/`). After moving and re-serializing, upgrade is responsible for ensuring v6 encryption: when the database is encrypted, **metadata** (when moved to `.db/bson/`) **must keep its encryption** (read via the existing encrypted metadata storage, write into `.db/bson/` through the new single encrypted storage once it is in place), and **all other files under `.db/`** (`.db/files.dat`, `.db/config.json`, `.db/write.lock`, etc.) **must be encrypted** for v6. Upgrade handles this in the encryption step (e.g. step 7 below).

1. **Version check:** Load files Merkle tree from the path that exists (`.db/tree.dat` for v5, `.db/files.dat` for v6). If version is already 6, exit. If &gt; 6, error. If 5 or less, proceed.

2. **Acquire write lock** on `.db/write.lock` (use `metadataStorage` for lock; see 4.3).

3. **Legacy v5 cleanup (existing):** Fill missing `lastModified`, move `assets/` → `asset/`, create `README.md`, ensure `.db/encryption.pub` if encrypted, rebuild files tree excluding `metadata/` and `assets/`.

4. **Move BSON database to `.db/bson/`:**
   - Create `.db/bson/`, `.db/bson/collections/`, `.db/bson/collections/metadata/`, `.db/bson/collections/metadata/shards/`.
   - Move `metadata/db.dat` → `.db/bson/db.dat`.
   - Move collection: `metadata/metadata/*` (shard files and `<shardId>.dat`) → `.db/bson/collections/metadata/shards/`; move `metadata/metadata/collection.dat` → `.db/bson/collections/metadata/collection.dat`.
   - Do **not** move `metadata/sort_indexes/`; we will delete and rebuild the sort index in the next step so we don't have to convert any sort-index format.
   - Remove empty `metadata/` directory.

5. **Delete and rebuild BSON sort index:** Create `.db/bson/indexes/` and rebuild the sort index(es) from the collection data (e.g. open the metadata collection at `.db/bson/collections/metadata/`, build the index into `.db/bson/indexes/<collectionName>/<fieldName>_<direction>/` using the v6 index writer). This way we do not convert any legacy sort-index format—we only write v6 index files from the collection.

6. **Re-serialize all serialized files** under `.db/bson/` that were moved (db.dat, collection shards, collection Merkle trees) to v6 format (version + 4-char ASCII type code + payload + checksum). Use the same 4-character ASCII type codes as in §1.2 (FTRE, BDBT, SHAR, COLT, IDXT, IDXP). Index files under `.db/bson/indexes/` were just built in v6 format in step 5 and need no conversion. Re-serialize the files tree; set database version to 6; write the files tree to **`.db/files.dat`** (v6 path). If the tree was previously read from `.db/tree.dat`, after saving to `.db/files.dat` you can delete `.db/tree.dat` to avoid ambiguity.

7. **Encryption (if enabled):** Switch to a single storage for the whole database root and apply encryption to everything under it. The **metadata** that was moved to `.db/bson/` must **maintain encryption** (it was encrypted in v5 via metadataStorage; when writing v6, write it through the single encrypted storage so `.db/bson/` is encrypted). **All other files under `.db/`** (`.db/files.dat`, `.db/config.json`, `.db/write.lock`, etc.) must be **encrypted** for v6 (in v5 they were unencrypted). Re-wrap every file under the database root in the v6 encrypted format (clear header + existing encrypted payload). Files that were unencrypted (e.g. under `.db/`) must be encrypted and given the header; files already encrypted (e.g. content that came from v5 `metadata/`) get the header prepended.

8. **Config (optional):** If the database has a known replication source, create or update `.db/config.json` with an `origin` field.

9. **Rebuild BSON database Merkle tree** using the new BSON root `.db/bson/` (collections under `.db/bson/collections/`, indexes under `.db/bson/indexes/`). Save to `.db/bson/db.dat` in v6 serialized format.

10. **Update files Merkle tree metadata** (e.g. `filesImported`), set tree version to 6, then **save files Merkle tree** to `.db/files.dat` in v6 format (via the single storage if encrypted).

11. **Release write lock.**

Ensure upgrade uses **metadataStorage** (or the single storage for v6) for the lock and for writing `.db/files.dat`, and that after upgrade no code still expects `.db/tree.dat` for the main tree.

---

## 8. Verify and API paths

### 8.1 Verify: BSON and files tree paths

- **File:** `packages/api/src/lib/verify.ts`
- **Change:** Use v6 paths only: files Merkle tree at **`.db/files.dat`**, BSON at **`.db/bson/`** (db.dat, `collections/<name>/` with shards under `shards/`, `collection.dat` at collection root, indexes under `indexes/<collectionName>/<fieldName>_<direction>/` with `tree.dat` and leaf pages). Verify only runs on v6 databases.

### 8.2 Other API and CLI call sites

- **Files:** Any code that references `metadata/`, `sort_indexes`, `.db/tree.dat`, or two separate storages.
- **Change:** Use v6 paths and single storage everywhere. Grep for `metadata/`, `tree.dat`, `sort_indexes`, `metadataStorage`, `assetStorage` and update:
  - `packages/api/src/lib/import.ts` — single storage, tree at `.db/files.dat`, BSON at `.db/bson`
  - `packages/api/src/lib/media-file-database.ts` — `getDatabaseRootHash` and BSON root use `.db/bson`
  - `packages/api/src/lib/repair.ts` — v6 paths and single storage
  - `apps/cli/src/cmd/debug.ts` — `.db/files.dat`, `.db/bson/`
  - `apps/cli/src/cmd/replicate.ts` — check for `.db/files.dat` for "db exists"
  - `apps/cli/src/cmd/sync.ts` — v6 paths
  - Tests and scripts under `test/` — v6 layout and paths

---

## 9. Test databases, smoke tests, and mk-cli

### 9.1 v6 test database and fixtures

- **Directory:** `test/dbs/` contains sample DBs with v5 layout (`metadata/`, `.db/tree.dat`, `sort_indexes`). Versioned fixtures `v2/`, `v3/`, `v4/`, `v5/` are kept for upgrade-path tests; other fixtures (e.g. `1-asset/`, `1-asset-2/`, `50-assets/`, `multi-set/`, `no-assets/`) are general-purpose.
- **Change:**
  - **Create the v6 fixture:** Create a new v6 test database (e.g. under `test/dbs/v6/`) by **copying the official v5 test database** (`test/dbs/v5/`) and running **`psi upgrade`** on the copy; save the result as the v6 fixture. Use `test/dbs/v5/` so the v6 fixture is the upgraded counterpart of the official v5 fixture (used by smoke tests such as `v5-upgrade-no-effect`, `v5-add-file`, sync, replicate, compare).
  - **Upgrade all non-versioned fixtures to v6:** All fixtures that are **not** a specific test version (i.e. not `v2/`, `v3/`, `v4/`, `v5/`) should be upgraded to v6 using **`psi upgrade`**. Copy each such fixture, run `psi upgrade` on the copy, then replace the original with the upgraded copy (or document the upgrade procedure in a script). This applies to e.g. `1-asset/`, `1-asset-2/`, `50-assets/`, `multi-set/`, `no-assets/`. Keep `v2/`, `v3/`, `v4/`, `v5/` unchanged so upgrade tests (v2→v5, v3→v5, v4→v5, v5→v6) continue to have the correct source fixtures.
  - Update `test/verify-test-dbs.ts` and `test/generate-test-dbs.ts` to support v6 layout and paths (e.g. `.db/bson/`, `.db/files.dat`, `collections/`, `shards/`, `indexes/`).

### 9.2 Smoke tests

- **CLI smoke tests:** `apps/cli/smoke-tests.sh` creates databases, runs verify/replicate/upgrade, and uses v2–v5 fixtures. Update it so that:
  - New databases created by the script (e.g. in `test_create_database`) are v6 once init produces v6.
  - **Add a smoke test like `v4-upgrade` but for the v5 test database:** e.g. `v5-upgrade` (or `v5-upgrade-to-v6`) that copies the v5 fixture, runs `psi upgrade`, and verifies the result is v6 (e.g. summary, verify, add a file). This mirrors the existing v2/v3/v4 upgrade tests.
  - **Convert `v5-upgrade-no-effect` to `v6-upgrade-no-effect`:** The existing test that verifies upgrade has no effect on an already-current database should be renamed and updated to run on a v6 fixture (so it asserts that running `psi upgrade` on a v6 database exits successfully without changing it).
  - **Add `v6-add-file` (from `v5-add-file`):** Add a smoke test that adds a file to a v6 database, analogous to the existing `v5-add-file` test (e.g. copy the v6 fixture, run `psi add` to add a file, verify the database remains valid).
  - **Convert other v5-using tests to v6:** Any smoke tests that currently use the v5 test database (e.g. readonly commands, sync, replicate, compare, or other tests that assume the "current" version fixture is v5) should be updated to use the v6 test database instead, so that the default/current fixture is v6.
  - Any assertions on paths (e.g. `.db/tree.dat`, `metadata/`) are updated for v6 (`.db/files.dat`, `.db/bson/`) or made version-aware.
- **Other smoke/e2e:** If `apps/desktop` Playwright smoke tests or `apps/dev-frontend` e2e tests open or create databases, ensure they work with v6 paths and layout (or run upgrade as part of setup).

### 9.3 mk-cli

- **Apps:** `apps/mk-cli` references `.db/tree.dat` in help text; update to mention `.db/files.dat` for v6 and, if supported, both paths.

---

## 10. Order of implementation (suggested)

1. **Version and paths:** Set `CURRENT_DATABASE_VERSION = 6`. Use the paths and 4-char ASCII type codes from the spec at each call site (no centralized constants required).
2. **Serialization:** Add type code and mandatory checksum to save/load; keep legacy read path for v5.
3. **Merkle-tree (files tree):** Use new format and `.db/files.dat` for v6; version-based path and legacy load for v5.
4. **BDB:** Collection directory and shards subdirectory for v6; indexes directory name; serialization with type codes for all BSON-related files.
5. **API:** BSON root and tree paths based on version; single storage for v6 when encrypted; config.json read/write and origin usage.
6. **Storage:** Encrypted file header (v6) in encrypt-buffer and encrypted-storage.
7. **CLI:** init-cmd version detection (try .db/tree.dat then .db/files.dat), single storage for v6, loadDatabase/createDatabase returning appropriate storage(s).
8. **Upgrade command:** Full v5 → v6 steps in upgrade.ts.
9. **Verify and remaining call sites:** verify.ts, import, repair, replicate, sync, debug, tests.

After all changes, run the test suite and manually test init, add, upgrade, verify, sync, and replicate on both v5 and v6 databases.

**The change is not complete until:**

- All code compiles: **`bun run c`**
- All unit tests pass: **`bun run t`**
- All smoke tests pass: **`./smoke-tests.sh --debug all`** (from `apps/cli/`)
