# Database Format v6 — Implementation by Commit

This document breaks the v6 implementation into **small, testable commits**. Each commit keeps the codebase compiling, unit tests passing, and **smoke tests passing**. The full change list is in [Database-Format-v6-Implementation.md](Database-Format-v6-Implementation.md).

**Simplification:** Only **`psi upgrade`** needs backward compatibility. All other code is v6-only. So the main serialization, Merkle tree, BDB, and encryption code do **not** need to support both v5 and v6; they only read/write v6. The upgrade command uses a small legacy-read path (or dedicated v5 loaders) when converting v5 → v6. No layout options or dual-format readers in the main libraries.

**Verification commands (from repo root unless stated):**

- **`bun run c`** — compile
- **`bun run t`** — unit tests
- **`./smoke-tests.sh --debug all`** — full smoke tests (run from `apps/cli/`)

**Human approval:** When each commit is ready, a **human must view the diff, approve it, and commit** before Cursor (or the AI) may move on to the next commit.

**v6 test database:** For any commit where the **structure of the v6 database changes** (paths, serialization format, layout under `.db/bson/`, etc.), recreate the v6 test database by **copying the v5 database and running `psi upgrade`** on the copy, then save the result as `test/dbs/v6/` (and update non-versioned fixtures to v6 if they are used as v6 DBs). Smoke tests that use the v6 fixture will then run against the updated structure.

---

## Commit 1: Set current database version to v6; v6 test database and smoke tests for conversion

**Commit message:** Set database version to 6 and add v6 fixture plus smoke tests for conversion.

**Scope:** `packages/merkle-tree/src/lib/merkle-tree.ts`, `apps/cli/smoke-tests.sh`, `test/dbs/`

- Set **`CURRENT_DATABASE_VERSION`** from `5` to **`6`** in `packages/merkle-tree/src/lib/merkle-tree.ts`.
- Create a **v6 test database** at `test/dbs/v6/`. At this stage it is **no different from v5** (same layout: `metadata/`, `.db/tree.dat`, `sort_indexes/`); only the version field in the files Merkle tree is 6 (e.g. copy `test/dbs/v5/` and patch the version bytes in `.db/tree.dat` to 6, or create a minimal v6 DB that matches v5 layout). This gives the rest of the conversion a v6 fixture to run smoke tests against.
- Set up **smoke tests for the rest of the conversion**: add **v5-upgrade** (copy v5 fixture, run `psi upgrade`, verify v6 — will pass once upgrade is implemented); add **v6-upgrade-no-effect** (run upgrade on v6 DB, expect no-op); add **v6-add-file** (copy v6 fixture, `psi add`, verify); switch tests that assume "current" fixture from v5 to v6; update path assertions for v6 where applicable (`.db/files.dat`, `.db/bson/`). Do **not** implement the full `psi upgrade` in this commit; just the test structure so later commits can be verified.

**Verify:** `bun run c`, `bun run t`, and `./smoke-tests.sh --debug all` (from `apps/cli/`).

---

## Commit 2: Serialization — move per-file version number into the serialization library

**Commit message:** Move per-file version header into serialization library.

**Scope:** `packages/serialization/src/lib/serialization.ts` and all callers that write or read a versioned header (e.g. `packages/merkle-tree`, `packages/bdb`).

- Ensure the **serialization library** is the single place that writes and reads the **per-file version** (4 bytes at the start of each serialized file). The existing `save(storage, filePath, data, version, serializer, options)` and `load(...)` already take a version and read/write it; confirm that all serialized file formats (files Merkle tree, BSON shards, collection/database Merkle trees, index tree and leaf pages) go through this library for the versioned header.
- Refactor any call site that currently writes or reads its own 4-byte version header so it uses the serialization library’s `save`/`load` instead. After this commit, no caller should write the version field directly; the serialization library owns the layout `[version][payload][optional checksum]`.

**Verify:** `bun run c`, `bun run t`, and `./smoke-tests.sh --debug all` (from `apps/cli/`).

---

## Commit 3: Serialization — add type code and checksum (v6-only in main API)

**Commit message:** Add type code and checksum to serialization (v6-only).

**Scope:** `packages/serialization/src/lib/serialization.ts`

- Add **type code** (4-byte ASCII) to `save()`: layout **`[version][type][payload][checksum]`**. Always write checksum; checksum covers `version + type + payload`.
- **Load** path reads version, then type (4 bytes), then payload, then checksum; dispatch by type. **Main API is v6-only** (no "when type omitted" or legacy path). Only `psi upgrade` will need to read v5-format files; that uses a **separate legacy loader** (e.g. `loadLegacy` or a small v5 reader used only by upgrade), not the main `load()`.

**Verify:** `bun run c`, `bun run t`, and `./smoke-tests.sh --debug all` (from `apps/cli/`).

---

## Commit 4: Merkle-tree — write/read files tree with type code and checksum (v6-only)

**Commit message:** Add FTRE type code and checksum to files Merkle tree.

**Scope:** `packages/merkle-tree/src/lib/merkle-tree.ts`

- When saving/loading the **files Merkle tree** only (the tree at `.db/tree.dat` / `.db/files.dat`), use the new serialization with type code **`FTRE`** and checksum. **Main `saveTree`/`loadTree` are v6-only** (no dual-format support). Only `psi upgrade` needs to read v5 tree (`.db/tree.dat`); that uses a **dedicated v5 tree loader** (e.g. `loadTreeV5` or similar) used only by the upgrade command. This commit does **not** add checksums for BDB Merkle trees (collection, database, shard); those are in the BDB package and get type codes and checksums in **Commit 6**.
- Ensure `loadTreeVersion` still works (only first 4 bytes are version; type follows).

**Verify:** `bun run c`, `bun run t`, and `./smoke-tests.sh --debug all` (from `apps/cli/`).

---

## Commit 5: BDB — v6 layout only (collections/, shards/, indexes/)

**Commit message:** Use v6 BDB layout (collections/, shards/, indexes/).

**Scope:** `packages/bdb/` (database.ts, collection.ts, merkle-tree.ts, sort-index.ts)

- **Use v6 layout everywhere** (no layout option). Collection directory = **`collections/<collectionName>`** (e.g. `collections/metadata`). Shard paths = **`directory/shards/<shardId>`** and **`directory/shards/<shardId>.dat`**; listShards lists `directory/shards`. SortIndex uses **`indexes`** instead of **`sort_indexes`**. Database `collections()` filters out `indexes` (and `collections` if listed at top level). Main BDB code is v6-only. Only `psi upgrade` reads the old v5 layout (`metadata/<name>/`, `sort_indexes/`); that logic lives in the upgrade command (or a small legacy BDB reader used only by upgrade).

**Verify:** `bun run c`, `bun run t`, and `./smoke-tests.sh --debug all` (from `apps/cli/`).

---

## Commit 6: BDB — add 4-char ASCII type codes and checksum to all serialized files (v6-only)

**Commit message:** Add type codes and checksum to all BDB serialized files.

**Scope:** `packages/bdb/` (collection.ts, merkle-tree.ts, sort-index.ts) and serialization usage

- For every BDB serialized file (shard data, shard Merkle tree, collection Merkle tree, database Merkle tree, index tree.dat, index leaf pages), use the new serialization with the appropriate 4-char type code (**SHAR**, **COLT**, **BDBT**, **IDXT**, **IDXP**) and checksum. **Main BDB readers/writers are v6-only** (no legacy path). Only `psi upgrade` reads v5 BDB files when re-serializing them; that uses the upgrade command’s legacy loader, not the main BDB load path.

**Verify:** `bun run c`, `bun run t`, and `./smoke-tests.sh --debug all` (from `apps/cli/`).

---

## Commit 7: API tree — files tree path (v6 path for main code)

**Commit message:** Use .db/files.dat for files tree in API tree module.

**Scope:** `packages/api/src/lib/tree.ts`

- Main code uses **`.db/files.dat`** for the files tree (v6 path only; no version branching in tree.ts). Use this path in `merkleTreeExists`, `loadMerkleTree`, `saveMerkleTree`. Only `psi upgrade` reads `.db/tree.dat` (v5); that is done inside the upgrade command, not via tree.ts.

**Verify:** `bun run c`, `bun run t`, and `./smoke-tests.sh --debug all` (from `apps/cli/`).

---

## Commit 8: CLI init-cmd — version detection (try .db/tree.dat then .db/files.dat)

**Commit message:** Detect DB version from .db/tree.dat or .db/files.dat.

**Scope:** `apps/cli/src/lib/init-cmd.ts`

- On load, determine which file exists: `.db/tree.dat` (v5) or `.db/files.dat` (v6). If `.db/tree.dat` exists, read version from it; if only `.db/files.dat` exists, read version from it.
- Use that version for the session. Update "no database found" message to mention either `tree.dat` or `files.dat`.
- Keep existing two-storage setup and BSON root `metadata` for now (version is still 5).

**Verify:** `bun run c`, `bun run t`, and `./smoke-tests.sh --debug all` (from `apps/cli/`).

---

## Commit 9: API media-file-database — use v6 BSON root when version is 6

**Commit message:** Use .db/bson as BSON root when database version is 6.

**Scope:** `packages/api/src/lib/media-file-database.ts`

- `createMediaFileDatabase` accepts an optional version (or layout) and passes BSON root **`.db/bson`** when version is 6, else **`metadata`**. Pass the detected version from init-cmd when creating the DB so that when version is 6, BsonDatabase gets `.db/bson` and v6 layout (from commit 4).
- `getDatabaseRootHash`: when resolving BSON root, use `.db/bson` for v6. This may require passing version into the function or the wrapper.
- No behavior change yet because version is still 5.

**Verify:** `bun run c`, `bun run t`, and `./smoke-tests.sh --debug all` (from `apps/cli/`).

---

## Commit 10: Storage — encrypted file header (v6-only in main path)

**Commit message:** Add v6 clear header to encrypted files.

**Scope:** `packages/storage/src/lib/encrypt-buffer.ts`, `encrypted-storage.ts`, and stream equivalents if used

- When writing an encrypted file, prepend the v6 clear header: 4 bytes format version, 1 byte encryption type code, 32 bytes SHA-256 of public key; then the existing payload.
- When reading, main path expects v6 (read header then decrypt the rest). **No legacy (no-header) path in the main encryption reader.** Only `psi upgrade` needs to read legacy encrypted files when re-wrapping; that uses a **separate legacy decrypt path** (e.g. in or behind the upgrade command only).

**Verify:** `bun run c`, `bun run t`, and `./smoke-tests.sh --debug all` (from `apps/cli/`).

---

## Commit 11: CLI init-cmd — single storage for v6 when encrypted

**Commit message:** Use single encrypted storage for v6 when encryption is on.

**Scope:** `apps/cli/src/lib/init-cmd.ts`

- When **version is 6** and the database is encrypted, use a **single storage** for the whole database root (wrap with EncryptedStorage). When version is 5, keep two storages (assetStorage + metadataStorage).
- `loadDatabase` and `createDatabase` return the appropriate storage(s); for v6 encrypted, a single storage is used for BSON, files tree, lock, and config. No behavior change yet (version still 5).

**Verify:** `bun run c`, `bun run t`, and `./smoke-tests.sh --debug all` (from `apps/cli/`).

---

## Commit 12: Config — read/write .db/config.json and use origin in sync/repair/replicate

**Commit message:** Add .db/config.json and use origin in sync/repair/replicate.

**Scope:** New or existing module (e.g. `packages/api/src/lib/config.ts`), `packages/api/src/lib/sync.ts`, `repair.ts`; CLI sync, repair, replicate commands

- Add `loadDatabaseConfig(storage)` and `saveDatabaseConfig(storage, config)` for `.db/config.json` (JSON with optional `origin`).
- In sync, repair, and replicate flows, when the user does not specify a remote/source, use `origin` from config as default when present.

**Verify:** `bun run c`, `bun run t`, and `./smoke-tests.sh --debug all` (from `apps/cli/`).

---

## Commit 13: API tree and callers — use .db/files.dat only (v6)

**Commit message:** Use .db/files.dat only for tree load/save (v6).

**Scope:** `packages/api/src/lib/tree.ts` and all callers of `loadMerkleTree` / `saveMerkleTree`

- Main code uses **`.db/files.dat`** only for load/save (v6 path). No version branching: normal commands only run on v6 DBs, so tree path is always `.db/files.dat`. Ensure `saveMerkleTree` writes to `.db/files.dat`.

**Verify:** `bun run c`, `bun run t`, and `./smoke-tests.sh --debug all` (from `apps/cli/`).

---

## Commit 14: Verify and API — v6 paths only

**Commit message:** Use v6 paths only in verify and API call sites.

**Scope:** `packages/api/src/lib/verify.ts`, `media-file-database.ts`, `import.ts`, `repair.ts`; `apps/cli/src/cmd/debug.ts`, `replicate.ts`, `sync.ts`; tests under `test/`

- **verify.ts:** Use **v6 paths only**: files tree at **`.db/files.dat`**, BSON at **`.db/bson/`** (no version branching; verify only runs on v6 DBs).
- **media-file-database.ts:** `getDatabaseRootHash` and BSON root use **`.db/bson`**.
- **import, repair, replicate, sync, debug:** Use v6 paths and single storage when encrypted. Replicate: "db exists" = `.db/files.dat`.
- Update any test or script under `test/` that creates or opens databases to use v6 paths/layout.

**Verify:** `bun run c`, `bun run t`, and `./smoke-tests.sh --debug all` (from `apps/cli/`).

---

## Commit 15: Implement psi upgrade (v5 → v6)

**Commit message:** Implement psi upgrade for v5 to v6 migration.

**Scope:** `apps/cli/src/cmd/upgrade.ts`, `test/dbs/`

- Implement the full v5→v6 upgrade (see [Database-Format-v6-Implementation.md](Database-Format-v6-Implementation.md) §7): version check (from .db/tree.dat or .db/files.dat), acquire lock, v5 cleanup, move BSON to `.db/bson/` (do **not** move `metadata/sort_indexes/`), **delete and rebuild** the BSON sort index from the collection data, re-serialize with type codes and checksum, write files tree to `.db/files.dat`, encryption re-wrap with v6 header if enabled, config optional, rebuild BSON tree, save files tree, release lock. Remove `.db/tree.dat` after upgrade.
- **Encryption:** Upgrade must **read unencrypted data from `.db/`** during conversion (v5 has unencrypted `.db/tree.dat`, etc.). When the DB is encrypted: **metadata** (moved to `.db/bson/`) must **keep its encryption**; **all other files under `.db/`** (`.db/files.dat`, `.db/config.json`, `.db/write.lock`) must be **encrypted** for v6. The storage used for `.db/` (e.g. `metadataStorage`) must have encryption applied for v6+ when the DB is encrypted (see implementation doc §4.1).
- Replace the minimal v6 fixture (v5 layout with version 6) with a **real v6 fixture**: copy `test/dbs/v5/`, run `psi upgrade` on the copy, save as `test/dbs/v6/`. Upgrade non-versioned fixtures (e.g. `1-asset/`, `50-assets/`, `multi-set/`, `no-assets/`) to v6. Update `test/verify-test-dbs.ts` and `test/generate-test-dbs.ts` to support v6 layout and paths.

**Verify:** `bun run c`, `bun run t`, and `./smoke-tests.sh --debug all` (from `apps/cli/`).

---

## Commit 16: mk-cli — mention .db/files.dat in help text

**Commit message:** Mention .db/files.dat in mk-cli help text.

**Scope:** `apps/mk-cli` (e.g. help strings)

- Update help text that references `.db/tree.dat` to mention `.db/files.dat` for v6 (and both paths if supported).

**Verify:** `bun run c`, `bun run t`, and `./smoke-tests.sh --debug all` (from `apps/cli/`).

---

## Final verification

After all commits:

- **`bun run c`** — all code compiles
- **`bun run t`** — all unit tests pass
- **`./smoke-tests.sh --debug all`** (from `apps/cli/`) — all smoke tests pass

The implementation is not complete until these three pass.
