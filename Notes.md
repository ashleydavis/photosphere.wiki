# Notes and design decisions

Various notes on design descisions for Photosphere.

## Testing

### Deterministic code

- I've made a big effort to make the code deterministic but have hit a wall that I don't think is worth working through. When `NODE_ENV` is set to `testing` UUIDs and dates are allocated deterministically which is a bit part of it. But running the smoke tests and having `psi` generate thumbnails works a little bit differently on each platform and produces different files and thus different databases hashes. It would be possible to mock things like thumbnails and make the smoke tests operate entirely the same (same database hash after every test) on each platform. But I'm not sure it's worth continuing to invest in deterministic code beyound the easiest stuff that I've already done.

## CLI design

- I've decided to not have separate staging and commits. If this turns out to be useful in the future it won't be difficult to add. For now though I'm merging the indended `add`, `scan` and `commit` commands into just one `add` command that can directly add files and folders to Photosphere.
- I've decided not to bother with unit testing for the command functions, it's just too much work for too little return. The smoke tests are working out really well and hopefully will cover my CLI testing needs.

## Database design

### Protected files

"Protected files" are those files that are protected from corruption by the merkle tree. These includes all media files and database blocks. It doesn't include anything under the `metadata/` directory as these files are generated from database blocks. Only protected files are replicated/synchronized, other files are generated on device.

### Block graph

- BSON database records and the sort indexes are constructed from the block graph, a graph of blocks where each block contains a series of key,value updates to make to the database. 
- Because this is a graph it means that multiple devices can submit databases simultaneously. Traversing the block graph to build or update the database resolves conflicts automatically by ordering the updates chronologically.
- It's a bit like a "block chain", but each block can build on multiple other blocks which is what makes it a graph rather than just a chain.

### Head hashes (head blocks)

- The database records how many blocks from the block graph have been applied to the BSON database by recording the hashes of the latest blocks applied (head hashes) in the metadata/ for the local database.
- The head hashes are only useful to record where the local database has been updated to, it's not necessary to push head hashes to remote databases.

### Database write lock

- It might have been useful to create a write lock on a media file database to stop multiple processes (e.g. the Photosphere server and the Photosphere cli tool) from being able to write the database at the same time. I was considering this because the current implementation will cause all sorts of problems if two processes have the database open, with data cached in memory and then try to write to the database. This can cause inconsistencies and at worst corruption. So the idea of a "write lock" would have fixed this to stop two or more processes from taking a lock and writing to the database at the same time. 
- However I've decided not to implement the locking mechanism because I think the future design of the system will make the lock less useful. If each process has its own "snapshot database" and they are synchronizing using a "synchronizing database" there will be much less need for locking.
- Although now that I think about it, database locking might still be useful because it will always be possible to connect two process to a "snapshot database" by accident and allow the database to be corrupted. 
- Not worth thinking about more at this point, but maybe in the future.

### Sort indexes

- The sort index embeds entire records making it very fast to retreive the set of media files page by page in sorted order. It's fast to retreive sorted files, but it's a bit more expensive to update a record because it means copying all record data from the database shard and in all sort indexes, using a binary search to find the and update the record in each sort index. An alternative way to do this is just store the record id in the sorted index but this would mean an indirection that makes loading sorted records very expensive.
- The sort index for getting media files in sorted order is initially generated using a k-way merge. This is still pretty expensive to generate but only if its done in one hit for a big database. It is memory efficient though so it can handle huge databases, even if it takes significant time to generate. Normally the sort index should be built incremently though, so in normal circsumstance it should not be required to rebuild the entire sort index.
- Sort indexes do need a metadata file because otherwise we have no way of knowing if an empty sort index has been created.
- I considered simplifying the results of a query from the sort index, but decided against it because the information that comes back (e.g. totalRecords) could actually be really useful in the future.
- After realizing that adding a record to a sort index and splitting a page file breaks the sorted order of the records I've had Claude convert the data structure to a b-tree.
- The b-tree seems to make the k-way merge unecessary.

### Hash cache removal

- A v2 Photosphere database had two files, one for the merkle tree and the other for the hash cache. Both files redundantly included hashes for files in the database. The hash cache also included the size and date of each file in the database. I found an issue where the hash for a file was out of sync between the hash cache and the merkle tree. This made me think that there should be only one source of truth in the database for file hashes and because these hashes have to be in the merkle tree (it being the central data structure of the database). So the hash cache had to be removed to simplify and bullet proof the database design. This only required moving the file date into the merkle tree (for leaf nodes only) so it wasn't a big deal. The `psi upgrade` command takes care of the data rewrite and deletes the old hash cache file. 
- I think earlier the hash cache was the write choice for fast mapping of file name to its precomputed hash, the hash caching being sorted and able to be binary searched. But since then the merkle tree was upgraded to include a sorted index on the merkle tree, so although the tree itself doesn't list files in sorted order (files appended to the tree in an order determined by the user) the sorted file data structure that is after the tree makes the tree indexed and provides fast mapping of file name to both its hash and its location in the merkle tree. This makes the fast lookup provided by the hash cache no longer useful.
- I have kept the local hash cache which has nothing to do with the database now. Its only purpose is to record hashes and provide fast lookup for local files that haven't yet been added to the database. This makes it extremely fast to subsquently validate and rehash a file that has been seen before (but not necessarily have been added to the database).

### Write locking

- I've added write locking so that when shared database files are updated (e.g. the merkle tree, database shard, sort index, etc) that they are only updated once the write lock is obtained. If the write lock can't be obtained it doesn't update those shared files. This will prevent multiple processes (e.g. server/ui and cli tool) from writing shared data at the same time and corrupting the database.
- There are various files (like the assets themselves that can't conflict because they are named by uuids and are immutable) that don't need a write lock to be able to update the database, but for the moment it was simpler just to open a write lock before adding an asset and then releasing it after. This is because the adding of assets is interspersed with updating shared files in the database so it's simpiler to have a write lock around the whole transaction, but later I'll want to organize it so that the assets are added first then then the shared database files are updated, that will minimize the amount of time it needs to hold the write lock.
- Use the script apps/cli/write-lock-smoke-test.sh to stress test the write locking mechanism.
- I realized that only processes on the same machine need to use the write lock. For processes on differnent machines contributing to a shared database, they will have their own "pidgeon holes" for submitting database changes without conflict. Process on the same machine will however contribute changes to shared files and therefore need write locking. Because these processes are on the same machine they have access to the same filesystem, therefore write locking can always be done in the local file system (removing it from the database) and can be done in the Photosphere temporary directory. This means we don't have to polute the database with lock files and that even remote databases can have local files. This simplifies the code for the write locks and means that I don't have to get write locks working with cloud storage (AWS S3 supports conditional writes, Digital Ocean Spaces doesn't) and network storage (it could be difficult to enable write locking with network storage).
- Each database has a "local identifier" that is used to create lock files for it in the Photosphere temporary directory. 
- Some examples of local identifiers:
    - /home/ash/my-db => fs/home/ash/my-db
    - D:\something\my-db => fs/d/something/my-db
    - s3:/bucket-name/path/my-db => s3/bucket-name/path/my-db
- A temporary directory is created for each database, for example the database /home/ash/my-db has a temporary directory /tmp/photosphere/locks/fs/home/ash/my-db. Lock files for that database are written to this directory.
- It's a good idea to have only one write lock for writing to any files in the local database.
    - If there were multiple write locks (on for each file we might want to write) it's going to be much more complex and much more likely to get race conditions and deadlocks between locks.

### Orphaned assets

- It will be quite natural to have assets in the database that don't have corresponding entries in the database. This is because the addition of assets could be killed or could crash after assets are added but before their metadata is written to the database. 
- It's also possible, after a future refactor, that assets could be added but then the program (e.g. server or cli tool) fails to get the write lock to update the database metadata (well in this case it should be ok to clean up the orphaned assets).
- In the future I'll need a way to scan the database and clean up orphaned assets. Maybe some kind of `clean` or "local repair" function will be useful. Maybe the `upgrade` command simple do this.

### Replicate vs sync

- The `replicate` command is only for creating a new database backup. It can't update an existing backup because it will overwrite any changes that have been made in the backup (not that you should be editing a backup database, but you know mistakes happen and we don't want to every lose data by accident),.
- The `sync` command will be for swapping differences between two databases. It's possible that it should support both "one way" and "bidirectional" sync to support various use cases..