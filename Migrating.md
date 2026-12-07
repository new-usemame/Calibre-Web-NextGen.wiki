# Migrating

## From upstream CWA

Follow [Switch from upstream CWA](https://github.com/new-usemame/Calibre-Web-NextGen/wiki/Home) to back up your volumes and change the image. See [Returning to CWA](#returning-to-cwa) if you need to restore the previous installation.

## Returning to CWA

Stop NextGen. Restore the pre-switch backups to separate folders, then point your original CWA configuration at those folders and start CWA with the saved image or digest. Keep the NextGen volumes as a copy of your newer data. Books and changes made after the backup will be absent from the restored CWA instance.

NextGen renames the Kobo annotation table and moves Hardcover sync state to a separate table. A rollback needs the original database and library backup as well as the original image.

## From stock Calibre-Web

1. Stop your Calibre-Web container.
2. In the new compose file, point `/config` at the same folder Calibre-Web used for `/config`.
3. Bind whatever was `/books` in Calibre-Web as `/calibre-library`.
4. Give `/cwa-book-ingest` an empty folder. Stock Calibre-Web has no equivalent.
5. Start the container.

Users, settings and shelves carry over. The first start takes a few extra seconds while CWNG registers itself with the existing app database.
