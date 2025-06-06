# Test plan: Smoke tests to run directly from the repo

Run the following commands from the CLI directory and verify expectations for:
- Windows
- Linux
- MacOS

All commands (except the last) should return a non-error exit code 0.

## Setup

```bash
cd photosphere/apps/cli # Change to cli project.

rm -rf ./test/test-db # Clean up previous test run.

bun run build-fe-[linux|win|mac] # Build the frontend for your platform.
```

## Create the database

### Assumes
- The directory is empty or doesn't yet exist.

```bash
bun run start -- init ./test/test-db
```

### Check
- Directory is created with .db folder and tree.dat
- README.txt is created in asset db directory and in .db folder.

```bash
bun run start -- check ./test/test-db ../../test # No files have been added yet.

bun run start -- summary ./test/test-db # No files

bun run start -- ls ./test/test-db # No files
```

## View local media files

```bash
bun run start -- info ../../test/
```

### Check
- Should show the details for multiple image and video files.

## Add one file

```bash
bun run start -- add ./test/test-db ../../test/test.png # Adds 1 file.
```

### Check
- 1 file was added.

```bash
bun run start -- check ./test/test-db ../../test/test.png # 1 file already added.

bun run start -- summary ./test/test-db # 1 file

bun run start -- ls ./test/test-db # 1 file
```

## Add same file

```bash
bun run start -- add ./test/test-db ../../test/test.png # Doesn't re-add the same file.
```

### Check
- Still only 1 file.
- No new copy of the file was added.

```bash
bun run start -- summary ./test/test-db # 1 file

bun run start -- ls ./test/test-db # 1 file
```

## Add multiple files

```bash
bun run start -- add ./test/test-db ../../test/multiple-images/ # Want to test with and without the trailing slash. Adds multiple files.
```

### Check
- Multiple new files were added.

```bash
bun run start -- check ./test/test-db ../../test/multiple-images/ # Multiple files already added.

bun run start -- summary ./test/test-db # Multiple files.

bun run start -- ls ./test/test-db # Multiple files.
```

## Add same files

```bash
bun run start -- add ./test/test-db ../../test/multiple-images/ # Doesn't re-add the same files.
```

### Check
- No new files were added.

```bash
bun run start -- summary ./test/test-db # Multiple files.

bun run start -- ls ./test/test-db # Multiple files.
```

## Can't create new database over existing

```bash
bun run start -- init ./test/test-db # Fails because asset db already exists.
```

### Check
- Command files due to database already existing.

## Run the UI

```bash
bun run start -- ui ./test/test-db
```

## Creating a database in the cloud

Remove existing S3 configuration (if any):

```bash
rm -rf .photosphere.json
```

Remove the existing database in the cloud.

Create a new database:

```bash
bun run start -- init s3:test-bucket-1234/my-test-database-1
```

### Check
- Asks for configuration if there is none locally.
- Database files are created in the S3 bucket.

Create another database:

```bash
bun run start -- init s3:test-bucket-1234/my-test-database-2
```

### Check
- This time it should remember the S3 configuration from before.


## Fails to create existing database

Attempt to create the same database:

```bash
bun run start -- init s3:test-bucket-1234/my-test-database-1
```

### Check
- The command fails and displays an appropriate error message.
