This is a design document to illustrate how Photosphere will be used in the future. Photosphere doesn't currently work how it is described in this document, so you can't run it as described below. To understand how Photosphere will be used in reality (in the future, once these plans come to fruition) you will need to imagine using the software as you read this document. Please free free  to email to [Ashley Davis](mailto:ashley@codecaper.com.au) with any feedback.

## What is it?

Photosphere is software to manage a database of digital media files. I like to think of it as the spiritual successor to [Picasa](https://en.wikipedia.org/wiki/Picasa) but with a UI more like modern Google Photos and backed by a Git-style database for immutable binary assets like photos and videos that have editable metadata.

A simple and easy to use user interface is important. But for practical purposes it's being done in two phases. The first phase is intended for more technical users, the second will be aimed at less technical users. This document describes what I would like to deliver in the first phase. Skip to the end for more details on what's planned for each phase.

Checkout the Photosphere frontend demo here: https://photosphere-100k.codecapers.com.au/

![Screenshot of the Photosphere demo](./images/photosphere-editor.png)

## Phase 1 Architecture

This diagram gives an idea of the kind of architecture you can build for your digital media library from Photosphere Phase 1 components.

Skip to the end to see what a Phase 2 architecture might look like.

![Potential Photosphere Phase 1 Architecture](./images/phase-1-architecture.png)

## Motivation

Why do I want to use Photosphere?

- You want to ensure you don't lose your media files (photos and videos) and that they remain corruption free.
- You don't want to trust your files to someone else's system - you can store your data on your devices, your NAS box or in cloud storage of your choosing.
- Any files you put in the cloud (or other potentially compromiseable system) should be encrypted with a separately stored private key.
- You want to easily search and edit photos and videos in your database.

## Unique selling point

- You provide the storage.
    - You manage the security of your storage so you can be sure that it's safe and secure.
- I provide the software.
    - The software is open source, so you can check for yourself to make sure it's safe and secure.
- Files added to the database are immutable.
    - Although the metadata for files can be edited, the files themselves are not changeable (even though they can be deleted and removed from the database). 
    - Later on it might be possible to edit the content of a file, but that will work by creating a new immutable file with the changes and deleting (or marking for deletion) the old file.


## What's it for?

- Managing your digital media files (photos and videos).
- Integrating media files from many sources (different devices, computers, drives, etc).
- Viewing and searching your files.
    - Viewing your (huge) database without downloading the entire thing (partial vs full replica).
- Synchronizing uploads and edits between multiple database replicas (peer-to-peer local first).
- Keeping terabytes of files corruption free.
- Maintaining multiple up-to-date and corruption free backups.
- You want to ensure that one copy of your database is in the cloud (e.g. offsite).
    - Any cloud-based (or potentially compromiseable) version must be encrypted with a private key that is stored elsewhere.
        - Files and metadata are both encrypted.

## Phase 1 Usage

Phase 1 is the earliest phase of development for Photosphere: intended for technical users and early adopters. But my hope is that it will be user-friendly, but aimed at a technical audience (you can use the command line and are happy to configure your own storage).

Most of this involves using the CLI tool and using the viewer/editor that is built into the CLI tool.

But you can also host the Photosphere frontend in a Docker container and connect it various storage options.

You can see a demo of the Photosphere frontend here: https://photosphere-100k.codecapers.com.au/

### Creating your first database

NOTES: 
- The cli tool defaults to working with a database in the current directory, but you can point it any database (including those in cloud storage) by using an appropriate path.
- Output from the CLI tool can be in the following formats: human readable (default), JSON, YAML, CSV (where appropriate),

NOTE: The following example commands are for Linux or MacOS, but with a few tweaks all these commands also work on Windows.

*Scene: You want to create a media file database on your local computer in which you can store your media files in a corruption resistant way.*

Create an empty database:

```bash
mkdir ~/my-db
cd ~/my-db
psi init
```

Output:

```bash
Initalized empty database at ~/my-db
```

### Adding local files to the database

*Scene: You have an empty database and you want to add your media files to it.*

Stage a particular file to be added:

```bash
psi add ~/some/file.jpg
```

Scan for local files to stage:

```bash
psi scan ~/my-photos --ext jpg,png
```

Adding files or scanning for them, stages files to be added to the database.

NOTES: 
- Use the `--labels` and `--description` arguments to add labels and descriptions to files as they are added to the database.
- Photosphere automatically labels files with the original file name and file path to make it easy to recover that information again later.
- Photosphere automatically creates metadata for each file such as date, location, upload source, etc.
- Staging creates a list and metadata that can be edited by hand if necessary before committing the files to the database (NOT ENTIRELY SURE ABOUT THIS YET).

Show the files that are currently staged to be added:

```bash
psi status
```

Output:

```bash
Staged for commit: 
    ~/some/file.jpg

Use "psi commit" to commit the changes to the database.
```

Adding staged files to the database:

```bash
psi commit
```

Output:

```bash
Files commited:
    ~/some/file.jpg: 7d8f3e21-9c6a-4b8d-b5f2-1a3e7d9c84f6 
```

Committing media files (images and videos) verifies that they are not already corrupted (as far as possible), hashes them, produces thumbnails and metadata and updates the hash tree (which is used to detect future corruption).

Show a summary of the database:

```bash
psi summary
```

```bash
Files:      1
Total size: 4.3mb
Short hash: 8c2e-8b3d
Full hash:  8c2e88042052f4f41103593ca31c1ef7b5c3ac98daf3461c9e3c06750f948b3d
Verified:   2025/04/16 10:45
Replicated: Never
Encryption: None
```

This shows the latest details of the database, including:
- The number of files.
- The total size of all files.
- The root hash for the hash tree (the hash that summerizes all content).
- When the content was last verified as non-corrupt.
- When the database was last replicated (backed up).

Show the files added to the database:

```bash
psi list
```

Output:

```bash
┌──────────────────────────────────────┬───────────────────┬─────────────┬─────────┬───────────────┬─────────────────┐
│ ID                                   │ Original Name     │ Content Type│ Size    │ Resolution    │ Date            │
├──────────────────────────────────────┼───────────────────┼─────────────┼─────────┼───────────────┼─────────────────┤
│ 7d8f3e21-9c6a-4b8d-b5f2-1a3e7d9c84f6 │ ~/some/file.jpg   │ image/jpeg  │ 4.3 MB  │ 3840 x 2160   │ 2025/04/16 10:45│
└──────────────────────────────────────┴───────────────────┴─────────────┴─────────┴───────────────┴─────────────────┘
```

Get information on a particular file:

```bash
psi info 7d8f3e21
```

Output:

```bash
┌───────────────┬────────────────────────────────────────────────────────────────────┐
│ ID            │ 7d8f3e21-9c6a-4b8d-b5f2-1a3e7d9c84f6                               │
├───────────────┼────────────────────────────────────────────────────────────────────┤
│ Original Name │ ~/some/file.jpg                                                    │
├───────────────┼────────────────────────────────────────────────────────────────────┤
│ Content Type  │ image/jpeg                                                         │
├───────────────┼────────────────────────────────────────────────────────────────────┤
│ Size          │ 4.3 MB                                                             │
├───────────────┼────────────────────────────────────────────────────────────────────┤
│ Resolution    │ 3840 x 2160                                                        │
├───────────────┼────────────────────────────────────────────────────────────────────┤
│ Date          │ 2025/04/16 10:45                                                   │
├───────────────┼────────────────────────────────────────────────────────────────────┤
│ Description   │ Aerial drone shot of Mount Rainier at sunset with alpenglow        │
├───────────────┼────────────────────────────────────────────────────────────────────┤
│ Location      │ Mount Rainier, Washington, USA (47.0250° N, 121.7517° W)           │
├───────────────┼────────────────────────────────────────────────────────────────────┤
│ Labels        │ landscape, mountains                                               │
└───────────────┴────────────────────────────────────────────────────────────────────┘
```

Verify that all files in the database are corruption free:

```bash
psi verify # Takes time for a large database!
```

Output:

```bash
Verified 1 files.
All files match expected hashes.
```

### Search for files in your database

Search for files against description, labels, original file name, etc:

```bash
psi search "Mount Rainier"
```

```bash
┌──────────────────────────────────────┬───────────────────┬─────────────┬─────────┬───────────────┬─────────────────┐
│ ID                                   │ Original Name     │ Content Type│ Size    │ Resolution    │ Date            │
├──────────────────────────────────────┼───────────────────┼─────────────┼─────────┼───────────────┼─────────────────┤
│ 7d8f3e21-9c6a-4b8d-b5f2-1a3e7d9c84f6 │ ~/some/file.jpg   │ image/jpeg  │ 4.3 MB  │ 3840 x 2160   │ 2025/04/16 10:45│
└──────────────────────────────────────┴───────────────────┴─────────────┴─────────┴───────────────┴─────────────────┘
```


### Export files from your database

```bash
psi export 7d8f3e21
```

Output:

```bash
Exported 7d8f3e21-9c6a-4b8d-b5f2-1a3e7d9c84f6.jpg.
```

NOTE: I'm considering ways to search and export multiple files. Please let me know if you have feedback.

### Edit your database with the built-in Photosphere frontend

You can use the Photosphere frontend to view and edit your database.

To start the Photosphere frontend:

```bash
psi editor
```

This starts the local API on a random unused port and serves the frontend in your browser. 

You can use the frontend for the following tasks:
- Viewing, searching and sorting media files
- Editing metadata
- Uploading new files
- More features are planned

![Screenshot of the Photosphere editor](./images/photosphere-editor.png)

NOTE: Having the Photosphere frontend embeded in the CLI tool seems like a great stepping stone before the real desktop and mobile apps are ready for use (desktop and mobile apps to come in a later phase).

### Replicating your database to cloud storage

*Scene: You have created a media file database that contains your media files. Now you want to create a replica of it in Digital Ocean (DO) Spaces so that you can view and edit the database using the Photosphere frontend. AWS S3 is also supported, other clouds and storage solution will be supported via plugins.*

NOTES: 
- AWS S3 is already supported, but I don't recommend it because it's very expensive to retreive files from storage (unless retreived to a VM/container in the same data center). AWS S3 might be ok as a backup database, just don't use it as primary replica - unless you are accessing it from the same data center.
- Other storage vendors to be supported in the future.

You need to sign up for DO and create a Spaces bucket (other cloud vendors will be supported via plugins in the future).

Set environment variables required to access DO Spaces:

```bash
export AWS_ACCESS_KEY_ID=<your-access-key-id>
export AWS_SECRET_ACCESS_KEY=<your-secret-key>
export AWS_DEFAULT_REGION=us-east-1 # Set this regardless of which DO data center you are using.
export AWS_ENDPOINT=https://syd1.digitaloceanspaces.com # Replace with the endpoint for your data center.
```

NOTE: I am looking for better ways to managed this configuration in Phase 2.

Replicate your local database to the cloud:

```bash
psi replicate s3:my-bucket
```

Or if you want to put it a subdirectory of your S3 bucket:

```bash
psi replicate s3:my-bucket/a/sub/directory
```

This can take a lot of time depending on the size of your database!

`replicate` is resumeable, so if it crashes, your network goes down or someone trips over the power cord, you can just start it again and it resume from where it left off.

Verify your replica:

```bash
# Takes time for a large databases! 
# Running it in a VM in the same data-center speeds it up dramatically.
psi verify s3:my-bucket 
```

This will verify that all the files in the destination replica are corruption free and that the hash tree is constructed correctly.

### Backup a database

The `replicate` command is also used to backup your database.

Backup a local database to some other local drive or folder:

```bash
psi replicate /local/database /local/my-local-backup
```

Backup a local database to the cloud:

```bash
psi replicate /local/database s3:my-bucket/my-backup
```

Backup a cloud database to a local drive (and so on):

```bash
psi replicate s3:my-bucket/my-backup /local/database
```

### Update your back up

When you make changes to your primary copy, just run `replicate` again, it will only copy new files and updated metadata:

```bash
psi replicate /local/database s3:my-bucket/my-backup
```

`replicate` is smart enough that you can sync a primary database to a backup database. If the databases are completely different, it will fail out. If the backup database has changed independently it will fail out (so you don't overwrite changes there)

### Encrypting your files that are stored in the cloud

We should encrypt sensitive files that we store in the cloud or on machines/devices we don't control.

Replicate a local database to an encrypted replica in cloud storage:

```bash
psi replicate s3:/my-bucket --dest-key ~/.ssh/my-public-or-private-key
```

If you ever want to access or decrypt that database you'll need your private key. Don't lose your private key or you won't be able to ever decrypt those files!

By default replicating an unencrypted database results in an unencrypted replica. Replicating an encrypted database results in an encrypted replica.

If you already created a replica and want to encrypt it:

```bash
psi encrypt s3:/my-bucket --key ~/.ssh/my-public-or-private-key 
```

If you really want to you can even encrypt your local database:

```bash
psi encrypt --key ~/.ssh/my-public-or-private-key 
```

Whenever you access an encrypted database you must specify your private key. For example to list an encrypted remote replica:

```bash
psi list s3:/my-bucket --key ~/.ssh/my-private-key 
```

You easily encrypt and decrypt any local or remote database. Encrypts the local database (in current working directory):

```bash
psi encrypt ~/.ssh/my-private-key 
```

Decrypts the local database (in current working directory)

```bash
psi decrypt ~/.ssh/my-private-key 
```

Encrypt any local database:

```bash
psi encrypt path/to/database ~/.ssh/my-private-key 
```

Decrypts any local database:

```bash
psi decrypt path/to/database ~/.ssh/my-private-key 
```

Encrypts any remote database:

```bash
psi encrypt s3:/my-bucket ~/.ssh/my-private-key 
```

Decrypts any remote database:

```bash
psi decrypt s3:/my-bucket ~/.ssh/my-private-key 
```

### Starting from an existing database in the cloud

*Scene: You have a database in the cloud and you want to get a local copy to work on before pushing changes back to the cloud version.*

```bash
psi replicate s3:/my-bucket path/to/local/database
```

Now you can make changes to the local database. Read on to learn how to push your local changes back to the cloud database.

### Syncing to a backup

*Scene: You have a local database and you have replicated a backup copy to the cloud. You have edited your local database and need to update your backup copy.*

If you have made a backup replica in the cloud from a local database, you can sync updates from local database to the cloud database by running the `replicate` command again. It will simply pick up where it left off and move only the changes to the remote database:

```bash
psi replicate s3:/my-backup # Any changes in the local database are "pushed" to the remote replica.
```

You have to be careful with this, because it will wipe out any changes there independently made to the cloud replica (it's a backup only in this case, so it shouldn't be changing independently).

### Syncing primary replicas

Scene: You have two database replicas: a local one and a cloud one. Changes may have been made independently to both of these and you need to sync changes between them.

Use the sync command to exchange changes (new files, updated metadata) between two replicas:

```bash
psi sync s3:/my-bucket path/to/local/database
```

This works between local and cloud replicas, between two local replicas and even between two cloud replicas:

```
psi sync s3:/my-bucket-1 s3:/my-bucket-2
```

### Editing metadata for a file

Open the metadata for the file:

```bash
psi edit 7d8f3e21
```

This opens the JSON data for editing in your favorite text editor. Save the file and exit the editor to update the metadata in the database.

You can also use the builtin editor to search for and edit assets:

```
psi editor
```

### Deleting a file

Stage the file for deletion:

```bash
psi delete 7d8f3e21 
```

Commit the deletion:

```bash
psi commit
```

### Verify your database

Verification means checking that the data in every file is equivalent to the hash and that the hash fits properly in the hash tree.

For image and video files, we also check that we can extract the resolution (width * height) and take this as proof that the file is not corrupt.

For the database in the current directory:

```bash
psi verify
```

Or for some other local path:

```bash
psi verify /some/local/path
```

Or for a cloud database:

```bash
psi verify s3:my-bucket/my-database
```

Be prepared to wait along time. Verification analyses each and every file to make sure there is corruption. Peace of mind is worth waiting for.

### Compare your database to a replica or backup

NOTE: A replica might be different because it hasn't yet been synced.

Compare your local database against the cloud backup to see what's changed:

```bash
psi compare s3:/my-bucket/my-database
```

We can also compare two local databases:

```bash
psi compare /local-db-1 /local-db-2
```

And of course we can compare two cloud databases:

```bash
psi compare s3:/bucket-1 s3:/bucket-2
```

### Repairing a corrupted database

If you did a verify on your database to then realize something was not right (corruption does happen), you can use `replicate` to restore it from the backup.

Say your local database has problems. Restore it from the cloud replica like this:

```bash
psi replicate s3:/my-cloud-backup /my-local-database
```

Please note that if there any changes to your local database that were never "pushed" to the backup, these changes will now be lost (you really should have backed it up very soon after you made the changes).

### Running the frontend for your database using Docker

You can self-host the Photosphere API and frontend using Docker. I recommend deploying it cheaply as a Digital Ocean "App" and using Digital Ocean Spaces (AWS S3 compatible) for storage.

Following are some instructions for trying it out locally.

Running it without configuration stores the media database within the container:

```bash
docker run -d codecapers/photosphere:1.0.1
```

In reality you'll want to connect the container to cloud storage so you can keep your files when the container exist:

```bash
docker run -d \
  -e AWS_ACCESS_KEY_ID=<your-access-key-id> \
  -e AWS_SECRET_ACCESS_KEY=<your-secret-key> \
  -e AWS_DEFAULT_REGION=use-east-1 us-east-1 # Set this regardless of which DO data center you are using. \
  -e AWS_ENDPOINT=https://syd1.digitaloceanspaces.com # Replace with the endpoint for your data center. \
  codecapers/photosphere:1.0.1
```

AWS S3 and compatible storage solutions are currently supported (AWS is expensive though, so I choose Digital Ocean Spaces).

Other storage solutions will be supported in the future.

## More details on each of the phases

- **Phase 1: CLI tool and simple viewer/editor**
    - For technical users and early adopters. CLI usage is required.
    - The CLI tool will be very important way to build and manage a database. There will be a simple viewer.
    - Deploy Photosphere to your favorite provider using Docker and attach it to your database in cloud storage to create a cloud-based version that you can access from any web browser.
    - Run Photosphere from your NAS box to create an on-prem version that you can access from anywhere.
- **Phase 2: Desktop app and mobile apps, plus peer-to-peer syncing**
    - For less technical users. No CLI usage required, just GUIs.
    - The GUI will become more important:
        - Desktop app for viewing and editing your local and remote databases from your computer.
        - Mobile apps for viewing and editing  a local partial replica of your database.
        - The mobile app also can automatically upload local files to a remote replica.
        - A public cloud-based version of Photosphere that you can use to access your storage (you have to bring your own storage still) from anywhere.
    - The GUI apps will each link to their local copy of the database and will automatically sync local changes to other clients in a distributed fashion.
        - Syncing can happen in one of the following ways:
            - Via the public Photosphere data broker (data that passes through is encrypted).
            - Automatically when clients are on the same local area network.
            - Potentially peer-to-peer directly from client to client using WebRTC over the public internet (again your data will be encrypted).
            - Host your own instance of Photoshere (using Docker) on a publically available web server or VM.
    - Storage peers (non GUI apps) will become important:
        - They will sync changes from the GUI apps and store their primary data in cloud storage
        - They will be responsible for regular automated and incremental backups to cloud storage.
        - They will automatically check for corruption and can restore from a backup if any corruption is detected.
    - Partial vs full replicas will become important.
        - No one has space to storage a huge database of photos and videos on their mobile phone.
        - A partial replica is one that doesn't need to get a full copy of all files and metadata.
        - Files local to the device can automatically be deleted (to recover space on the device) when after they have been marked as received by a full replica and when they have not been accessed for a while (and not marked to be kept).
        - For this to work some other replica (hosted in the cloud, a personal computer or a NAS box) must be a "full replica". When it receives a new file or metadata update those changes are guaranteed never to be lost, so any clients that are a "partial replicas" are now free to delete those files from their local database to recover space.
    - Authentication is currently implemented with auth0 but I'm looking into "authentication plugins" to allow different auth providers to be used.

## Phase 2 Architecture

This diagram gives an idea of the kind of architecture you can build for your digital media library from Photosphere Phase 2 components.

![Potential Photosphere Phase 2 Architecture](./images/phase-2-architecture.png)
