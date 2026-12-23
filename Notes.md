# Notes and design decisions

Various notes on design descisions for Photosphere.

## Testing

### Deterministic code

- I've made a big effort to make the code deterministic but have hit a wall that I don't think is worth working through. When `NODE_ENV` is set to `testing` UUIDs and dates are allocated deterministically which is a bit part of it. But running the smoke tests and having `psi` generate thumbnails works a little bit differently on each platform and produces different files and thus different databases hashes. It would be possible to mock things like thumbnails and make the smoke tests operate entirely the same (same database hash after every test) on each platform. But I'm not sure it's worth continuing to invest in deterministic code beyound the easiest stuff that I've already done.

## CLI design

- I've decided to not have separate staging and commits. If this turns out to be useful in the future it won't be difficult to add. For now though I'm merging the indended `add`, `scan` and `commit` commands into just one `add` command that can directly add files and folders to Photosphere.
- I've decided not to bother with unit testing for the command functions, it's just too much work for too little return. The smoke tests are working out really well and hopefully will cover my CLI testing needs.

## Database design

### Database identity

Each new database (created by the `init`) commmand has it's own identity represented by randomly allocated uuid. The database uuid is stored in the files merkle tree in `.db/files.dat`.

Creating a new database replica with the `replicate` command the new database inherits the database uuid of the source database. This is how we can know these two databases are related and have the same identity.

Using `replicate` or `sync` between two existing databases requires that they have the same identity. You can't update or sync an existing replica when it is unrelated to the source database.

### Protected files

"Protected files" are those files that are protected from corruption by a merkle tree. These includes all files under the root directory with the exception of files under `.db`. Database files under `.db` have their own merkle trees.

### Use of temporary files

- When writing files using file-storage, the files are first written to temporary files and then renamed to the final file name. This limits the possibility of any kind of crash leaving a half written file in the database. There can be ".tmp" files left in the database if there was a crash, but those can be automatically cleaned up if necessary.
- When writing files using cloud-storage a crash or network disconection should not cause any problem because the half written file will simply disappear. It's only when a file upload is completed that it is written to its final destination in cloud storage.

### Sort indexes

- The sort index embeds entire records making it very fast to retreive the set of media files page by page in sorted order. It's fast to retreive sorted files, but it's a bit more expensive to update a record because it means copying all record data from the database shard and in all sort indexes, using a binary search to find the and update the record in each sort index. An alternative way to do this is just store the record id in the sorted index but this would mean an indirection that makes loading sorted records very expensive.
- The sort index for getting media files in sorted order is initially generated using a k-way merge. This is still pretty expensive to generate but only if its done in one hit for a big database. It is memory efficient though so it can handle huge databases, even if it takes significant time to generate. Normally the sort index should be built incremently though, so in normal circsumstance it should not be required to rebuild the entire sort index.
- Sort indexes do need a metadata file because otherwise we have no way of knowing if an empty sort index has been created.
- I considered simplifying the results of a query from the sort index, but decided against it because the information that comes back (e.g. totalRecords) could actually be really useful in the future.
- After realizing that adding a record to a sort index and splitting a page file breaks the sorted order of the records I've had Claude convert the data structure to a b-tree.
- The b-tree seems to make the k-way merge unecessary.

### Hash cache removal

- A v2 Photosphere database had two files, one for the merkle tree and the other for the hash cache. Both files redundantly included hashes for files in the database. The hash cache also included the size and date of each file in the database. I found an issue where the hash for a file was out of sync between the hash cache and the merkle tree. This made me think that there should be only one source of truth in the database for file hashes and because these hashes have to be in the merkle tree (it being the central data structure of the database). So the hash cache had to be removed to simplify and bullet proof the database design. This only required moving the file date into the merkle tree (for leaf nodes only) so it wasn't a big deal. The `psi upgrade` command takes care of the data rewrite and deletes the old hash cache file. 
- I think earlier the hash cache was the right choice for fast mapping of file name to its precomputed hash, the hash caching being sorted and able to be binary searched. But since then the merkle tree was upgraded to include a sorted index on the merkle tree, so although the tree itself doesn't list files in sorted order (files appended to the tree in an order determined by the user) the sorted file data structure that is after the merkle tree indexes it and provides fast mapping of file name to both its hash and its location in the merkle tree. This makes the fast lookup provided by the hash cache no longer useful.
- I have kept the local hash cache which has nothing to do with the database now. Its only purpose is to record hashes and provide fast lookup for local files that haven't yet been added to the database. This makes it extremely fast to subsquently validate and rehash a file that has been seen before (but not necessarily have been added to the database).

### Write locking

- Acquiring a write lock on a media file database prevents multiple processes from being able to write to a database at the same time. 
- Not having a write locking mechansim can cause problems if two processes have the database open, with data cached in memory and then try to write to the database. This can cause inconsistencies and at worst corruption. So the idea of a "write lock" stops two or more processes from writing to the database at the same time. 
- I've added write locking so that when shared database files are updated (e.g. the merkle tree, database shard, sort index, etc) that they are only updated once the write lock is obtained. If the write lock can't be obtained it doesn't update those shared files. This will prevent multiple processes (e.g. the desktop app and cli tool) from writing shared data at the same time and corrupting the database.
- There are various files (like the assets themselves that can't conflict because they are named by uuids and are immutable) that don't need a write lock to be able to update the database, but for the moment it was simpler just to open a write lock before adding an asset and then releasing it after. This is because the adding of assets is interspersed with updating shared files in the database so it's simpiler to have a write lock around the whole transaction, but later I'll want to organize it so that the assets are added first then then the shared database files are updated, that will minimize the amount of time it needs to hold the write lock.
- Use the script apps/cli/write-lock-smoke-test.sh to stress test the write locking mechanism.
- It's a good idea to have only one write lock for writing to any files in the local database.
    - If there were multiple write locks (on for each file we might want to write) it's going to be much more complex and much more likely to get race conditions and deadlocks between locks.

### Orphaned assets

- It will be quite natural to have assets in the database that don't have corresponding entries in the database. This is because the addition of assets could be killed or could crash after assets are added but before their metadata is written to the database. 
- It's also possible, after a future refactor, that assets could be added but then the program (e.g. the desktop app or cli tool) fails to get the write lock to update the database metadata (well in this case it should be ok to clean up the orphaned assets).
- The `psi find-orphans` and `psi remove-orphans` commands scan the database for orphaned assets and clean them up.

### Replicate vs sync

- The `replicate` command is for creating or update a replica (backup) database. When updating an existing database, that database must have the same identity as the source database.
- The `sync` command is for exchanging differences between two databases that have the same identity.

### Merkle trees

- Photosphere uses one merkle tree for protected files (`.db/files.dat`) and multiple merkle trees for the BSON database (under the `.db/bson/` directory).
- A leaf of the files merkle tree records the content hash of the unencrypted content and the actual size and last modified time of the stored file in the database that owns the tree. Compare and sync use the content hash; verify checks the stored size and modified time against the storage listing. Sync and replication record the target storage's stored size and modified time in the target tree, and `psi repair --commit` refreshes an existing tree from its own storage on every repair. `psi repair --dry-run` reports what would change without writing.
- A merkle tree allows two databases to be quickly compared for differences (no matter how many files) and is good for:
    - Detecting corrupted or missing files.
    - Knowing which files need to be sync'd.
        - Two databases can be sync'd by exchanging files unilt we get the same root hash for both.
- The merkle tree was originally packed into an array in memory, but it turned out that splitting the array and repacking it to add files in sorted order was very expensive. So I changed it so that the the merkle tree is stored in memory as nodes with left/right children. Inserting into the merkle tree in this format is a lot cheaper.
- The merkle tree is now ordered alphabetically by file name. It used to be ordered by the order of files added to it with later files added to the end. The new ordered merkle tree has the following advantages:
    - It's fast to find a file (using a binary search) without having to have the extra sorted array of node refs (which has since been removed).
    - Every copy of the database will have an equivalent ordered database so we can easily compare node for node to find differences.
- There is a single merkle tree for a whole database. Therefore write locking is important when updating a merkle tree whichever database it is in.
- To be comparible, the merkle tree for a set of files needs to have the same structure regardless of the insertion order of leaf nodes. 
    - This doesn't seem possible by rebalancing and the merkle tree must be rebuilt after inserting one or more files.
    - This means we need two data structures:
        1. An AVL btree that's fast to insert, can remain balanced or almost balanced, but the tree structure doesn't matter only that the files order ordered.
        2. The actual merkle tree (tree of hashes) that is rebuilt from the btree when ever files are inserted. The merkle tree must have the same tree structure for the same set of files, no matter what order the files are added in.
- To be integrable (from databases on different devices that have added different files to the merkle tree), the merkle tree must be ordered by file name in alphabetical order.
- Replication needs to walk the source merkle tree and reproduce a new merkle tree that has the exact same structure. This is only possiole when the merkle tree is rebuilt from the btree.
    - It's possible that we can optimize replication so that it doesn't actually rebuild the dest merkle tree until all files have been copied (or at least it only rebuilds it every 100 files or so).

### Proposed changes to merkle tree

- After rejecting the device-specific pidgeon holes idea which results in many merkle trees per database and lot of extra complexity, I realized that the merkle tree has to be sorted in the order of file names. This is because now we have only a single merkle tree that needs to integrate changes from multiple devices. The old regime of appending files to the end merkle tree doesn't work anymore and I need to keep the merkle tree leave nodes in order of files to get a consistent result when comparing merkle trees from different devices and when replicating a merkle tree (the replica needs to come out in the same structure as the original)! So that's the first thing the merkle tree needs to be order alphabetically by file name.
- Unfortunately you can't build the same merkle tree with different insert orders and have it come out structurally the same. I tried various rebalancing techniques to ensure that every permutation of insert orders comes out with the same structured merkle tree, but this is very difficult, if not impossible to achieve.
- I also realized the current approach of splice arrays to insert new elements is actually very expensive.
- So some kind of tree for fast insertion is required.
- So here is the proposed change that I have landed on:
    - The tree.dat file contains both a balanced btree for sorted files and a merkle tree that is pretty much just hashes.
    - The btree makes it fast to insert new files and it doesn't matter if the btree has the same structure from device to device because it's not used for comparisons.
    - The merkle tree is then built from the btree and stored in tree.dat.
    - The merkle tree must be rebuilt after every batch of insertions (multiple insertions can be batched to make it a bit faster).
    - I've done performance tests and surprisingly it's very fast to rebuild a merkle tree, especially if the internal node hashes are cached and reused during the rebuild.

## Aborted ideas

### Block graph

- Abandoned: Using merkle trees to sync the BSON database turned out to be way simpler than using a block graph.

- BSON database records and the sort indexes are constructed from the block graph, a graph of blocks where each block contains a series of key,value updates to make to the database. 
- Because this is a graph it means that multiple devices can submit databases simultaneously. Traversing the block graph to build or update the database resolves conflicts automatically by ordering the updates chronologically.
- It's a bit like a "block chain", but each block can build on multiple other blocks which is what makes it a graph rather than just a chain.

### Head hashes (head blocks)

- Abandoned: Using merkle trees to sync the BSON database turned out to be way simpler than using a block graph.

- The database records how many blocks from the block graph have been applied to the BSON database by recording the hashes of the latest blocks applied (head hashes) in the metadata/ for the local database.
- The head hashes are only useful to record where the local database has been updated to, it's not necessary to push head hashes to remote databases.

### Device specific pidgeon holes

- Abandoned: To complex. Using a write lock to modify a remote database is much simpler.

- I considered the idea of having device specific merkle trees (device specific "pidgeon holes" or sub databases). This would have made for less write locking as separate devices could contribute to a shared database without conflicting. 
- The problems:
    - It was making things too complicated (e.g. verify has to iterate all device specific merkle trees).
    - It fully broke the idea of being able to do a daatabase upgrade. Because each device could only access it's own merkle tree a database upgrade on a particular device could only upgrade that devices files. So there would have been no way to do a full database upgrade.
    - A database required a root hash for each subdatabase.
- I've abanndoned the device specific merlke trees in a favor of the original merkle tree, having a single tree just makes things so much simpler. 
- Now that multiple devices are accessing the same merkle tree in a shared database, write locking in the file system and in cloud storage is very important.
- Now I have a one single root hash that describes an entire database.
- When I was experimenting with device-specific pidgeon holes there was no need to write lock access to a cloud/shared database. Because devices were submitting files to their own subdatabases there was no chance they could conflict and no need for a write lock. 
    - With process on separate devices not able to conflict I only had to focus on processes on the same device and because they share a file system I was able to get away with implenting write locking in the local file system. It was nice to not have to worry about write locking in cloud storage.
    - However, the device specific merkle trees made things to complicated and completely broke the ability to do a simple whole database upgrade. So I've stopped moving in that direction. So now I'm supporting write locking in both the file system and cloud storage.
