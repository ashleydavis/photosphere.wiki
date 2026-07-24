# Hash Cache

This page describes the local hash cache: what it stores, how it stays correct when several Photosphere processes share it, and the internal commands for driving it.

## Overview

Hashing a file means reading all of its bytes, which is the expensive part of importing, checking, and verifying a database. The hash cache remembers the SHA-256 of each file that has already been hashed, keyed by file path, so repeated scans do not have to read those files again.

It is stored as a single binary file, `hash-cache-x.dat`, in the `photosphere` subdirectory of the process temp directory. The location is shown by `psi hash-cache show`, and `psi hash-cache clear` deletes it.

The cache is purely an optimization. A missing entry costs one recomputed hash and nothing else, which is why the cache is allowed to drop writes under extreme load rather than slow anything down or fail.

## File Format

| Section | Size | Contents |
|---|---|---|
| Version | 4 bytes | Format version, currently 1 |
| Entry count | 4 bytes | Number of entries that follow |
| Entries | variable | Each entry, sorted by path |
| Checksum | 32 bytes | SHA-256 of everything before it |

Each entry holds a 4-byte path length, the path itself, the 32-byte hash, a 6-byte file size, and a 6-byte last-modified time. Entries are sorted by path so lookups can binary search the file without decoding all of it.

The trailing checksum is how corruption is detected. A file that fails its checksum, is too small, or is of an unsupported version is discarded and the cache starts empty.

## Sharing One Cache Between Processes

Every Photosphere instance on the machine shares that one file, and each hashing worker saves after each file it hashes, so several processes write it at the same time. Two things make that safe.

**Saves merge instead of overwriting.** An instance only knows about the entries it loaded plus the ones it added, so writing its own snapshot over the file would silently drop everything another instance added in the meantime. Instead each instance records a changeset of what it added and removed, and a save applies only that changeset to whatever the file holds at the moment of writing.

**Saves take an exclusive lock.** `updateFileRawOptimistic` in `packages/node-utils/src/lib/fs.ts` creates a `hash-cache-x.dat.lock` file with the `wx` flag, which is a single atomic operation in the filesystem: exactly one process can create it and every other gets `EEXIST`. A check followed by a create would not be safe, because two processes could both pass the check before either created the file. Without the lock two processes can read the same contents and both publish, and whichever renames second silently discards the other's work.

The new contents are written to a temp file named with a fresh UUID and then renamed into place. Rename is atomic, so a reader never sees a half-written file, and the unique name means two writers can never share one temp file.

A lock older than 30 seconds is treated as abandoned by a process that died holding it, and is broken. That threshold is far longer than any read-modify-write takes, so a live holder is never robbed of its lock.

## Behaviour Under Load

A writer that cannot take the lock waits and tries again, backing off by a randomized, growing delay so writers that collided do not collide again in lockstep. After a capped number of attempts it gives up.

Giving up is silent and harmless. The instance keeps its changeset pending and stays dirty, so the next save carries those entries along with whatever has been added by then. Even if the process exits first, the only cost is recomputing those hashes next time. Contention never prints a warning or an error, because nothing is wrong and there is nothing for a user to act on.

Ten processes writing in parallel are expected to lose nothing at all. Beyond that the cache is allowed to start dropping writes.

## Testing

`bun run test:cli:hash-cache` runs `apps/cli/hash-cache-smoke-test.sh`. It spawns parallel `psi` processes that each write entries to one shared cache, one process per write, then checks that every entry survived with the right hash, that nothing was printed under contention, and that reads and removals work.

```bash
# Default: 10 processes, 10 entries each
bun run test:cli:hash-cache

# Push it harder
./hash-cache-smoke-test.sh --processes 30 --entries 25
```

It runs in CI as the `hash-cache-tests` job of the release workflow.

## Internal Commands

Everything to do with the cache lives under `psi hash-cache`. The whole group is hidden from `psi --help` because it exists for development and for the smoke test above, not for day to day use, so this page is the only place it is documented. The commands act on the local cache directory, which honours the `TEST_TMP_DIR` environment variable so a test can work on an isolated cache.

| Command | Purpose |
|---|---|
| `psi hash-cache show` | Display the cache location, entry count, and every entry with its size, modified time, and hash |
| `psi hash-cache clear` | Delete the cache, forcing files to be hashed again |
| `psi hash-cache hash-file <file>` | Print the SHA-256 of a file as hex, without touching the cache |
| `psi hash-cache add <file>` | Hash a real file and record it in the cache under its own path, printing the hash |
| `psi hash-cache set <path> <hash> <length>` | Record a hash against an arbitrary path, with no file needed |
| `psi hash-cache get <path>` | Print the cached hash for a path, exiting 1 when it is not cached |
| `psi hash-cache remove <path>` | Remove one entry, exiting 1 when there was nothing to remove |
| `psi hash-cache list` | Print the path of every entry, one per line |
| `psi hash-cache count` | Print the number of entries |

`get` and `remove` signal a miss through the exit code, so a script can tell a hit from a miss without parsing output.

Running from a source checkout, add `--silent` so the runner does not echo the command it is about to run:

```bash
bun run --silent start -- hash-cache count
```

## Related Pages

- [How It Works](How-It-Works) - where hashing fits into import and verification
