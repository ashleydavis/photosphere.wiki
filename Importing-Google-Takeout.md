# Importing Google Takeout

If your photos and videos live in Google Photos, Google Takeout exports them to your computer as zip files, and Photosphere imports those into your database. This page covers getting the files and doing the import with either the desktop app or the CLI tool.

## Get the zip files from Google Takeout

1. Go to [takeout.google.com](https://takeout.google.com) and sign in to your Google account.
2. Click **Deselect all**, then tick **Google Photos** only.
3. Click **Next step**, choose **Export once**, and click **Create export**.
4. Wait for Google's email saying the export is ready. Large libraries can take hours or a few days.
5. Download every zip file in the export. Large libraries arrive as several parts, so a name ending in -001, -002 and so on is normal.
6. Keep the zip files until the import has finished.

## Import with the desktop app

1. Open Photosphere and open a database, or create a new one.
2. Go to the **Import** page.
3. Add the zip files you downloaded. You can also add a whole folder and the zip files inside it are found.
4. Leave it running. The Import page shows what it is doing and how far it has got.
5. When it finishes, open the gallery and check the new photos are there.

## Import with the CLI tool

1. Create a database if you do not have one:

   ```bash
   psi init --db ~/photos
   ```

2. Import the zip files:

   ```bash
   psi add --db ~/photos ~/Downloads/takeout-*.zip
   ```

3. Each zip is unpacked and the photos and videos inside are added. A summary tells you how many files were added, ignored or already in the database.
4. If you want to see what would happen first, add `--dry-run`. Nothing is changed and the files that would be imported are listed.

## Good to know

- An import of a large library takes a while. You can stop it and run it again later; files already in the database are skipped.
- Keep the zip files until you are satisfied the import worked, then keep or delete them as you like.
- A file that cannot be read is reported and skipped, and the rest of the import carries on.
- For more detail, see [[Getting-Started-Desktop]] and [[Getting-Started-CLI]].
