# KOReader Sync

KOReader sync is built in, so you don't need a separate kosync server. With the plugin, a Kindle or any KOReader e-reader opens on your library: covers of every book (or of the shelves you choose for e-readers), each downloaded when you open it, with reading position, read status and highlights synced automatically. **Setup and daily use: [docs/koreader-kindle.md](https://github.com/new-usemame/Calibre-Web-NextGen/blob/main/docs/koreader-kindle.md).**

1. In CWNG, open **E-readers ▸ Pair a Kobo or KOReader** and either download the **ready-made plugin** (copy one folder over USB, nothing to type on the e-reader) or **pair with a code** shown on the e-reader.
2. To install the plain plugin by hand instead, visit `http://your-host:8083/kosync`, then sign in from **Tools ▸ CWNG library ▸ Connect this device**.
3. Read on any device. Progress syncs back to CWNG, and from there to Kobo if Kobo sync is on.

To keep the plugin updated, use KOReader's [Updates Manager](https://github.com/advokatb/updatesmanager.koplugin) or [appstore.koplugin](https://github.com/omer-faruq/appstore.koplugin) and point it at the plugin's own repository, [`new-usemame/cwngsync.koplugin`](https://github.com/new-usemame/cwngsync.koplugin/releases), not this one. Both update it in place. The plugin is released only when it changes, and its version is the server version it last changed in, so it can trail your server version with nothing wrong. An update manager still pointed at this repository keeps working, but it sees the plugin only on releases that change it, which looks like "no update available". To update by hand, `/kosync` always serves the plugin bundled with your running server.

**Updates Manager.** It has no screen for adding a repository, so you add this one by creating a config file:

1. Connect the e-reader over USB and open the `settings` folder inside KOReader's folder. On a Kobo that is `.adds/koreader/settings/` (`.adds` is hidden, so turn on hidden files); on a Kindle it is `koreader/settings/`. **Repository Settings** (step 3) prints the exact path it reads.
2. Create a plain-text file there named `updatesmanager_config.json`:

   ```json
   {
     "plugins": [
       {
         "owner": "new-usemame",
         "repo": "cwngsync.koplugin",
         "description": "CWNG library sync"
       }
     ]
   }
   ```

   If the file already exists, add the entry to its existing `"plugins"` list instead. Your entries are merged with the built-in list.
3. Eject the e-reader and restart KOReader. **Updates Manager ▸ Settings ▸ Repository Settings** should now show `Plugins: 1` (or one more than before, if the file already had entries). Then run **Check for Updates** (**Force Refresh** the first time, to skip the cache).

If Repository Settings says "No custom configuration file found", the file is misnamed or in the wrong folder: compare it with the path shown there, and make sure the name doesn't end in `.json.txt`. If it says "File exists but could not be parsed", the JSON is invalid, often because an editor turned the quotes into curly quotes. Without a GitHub token, Updates Manager is limited to 60 GitHub requests per hour. Put a token with `public_repo` scope in `settings/updatesmanager_github_token.txt` if checks stall.

**appstore.koplugin.** Use the gear icon (⚙️) ▸ **Install plugin from URL** and enter `new-usemame` and `cwngsync.koplugin`. If the plugin is already installed, use **Match with URL** to link it to that repository so updates are tracked.

A CrossPoint reader (for example an Xteink) can also back up its clippings to CWNG. **First use a firmware build containing crosspoint-reader#4323**, which sends HTTP Basic login on clipping requests. The latest tagged release, CrossPoint 2.0.0, lacks this fix: turning on Sync Clippings with that version gets a 401 and stops Sync Progress.

With compatible firmware, enter `http://your-host:8083/kosync`, your user name and password in its KOSync settings. Set Custom Header 1 to `X-CWNG-Device-ID: <a name for this reader>` and Custom Header 2 to `X-CWNG-Device-Name: <its display name>`, so CWNG can tell your readers apart. Then turn on Sync Clippings. Each clipping shows as a highlight in the web reader with the reader's name, and only that reader gets it back.

For matching OPDS filenames across devices, turn on **Use server filenames** in KOReader's OPDS catalog settings. By default KOReader builds `Author - Title.epub` from the feed, while the server suggests `Title - Author.epub` with only the first author. With the setting on, KOReader uses the server's name. Administrators can change that name with the OPDS download filename template preference; a blank preference keeps the current naming. Fields, examples and device limits: [OPDS download filenames](https://github.com/new-usemame/Calibre-Web-NextGen/blob/main/docs/opds-filename-template.md).

For books emailed to a reader, the **eReader attachment filename template** in the administrator's email settings sets the attachment name, series and series number included. See [Names for emailed book attachments](https://github.com/new-usemame/Calibre-Web-NextGen/blob/main/docs/send-filename-template.md).

---

See also **[[Kobo Sync]]** for reading on a Kobo e-reader.
