# First Run

1. Open `http://your-host:8083`.
2. Sign in as `admin` / `admin123`.
3. Change the admin password under Profile → Account.
4. Under Admin → Edit Basic Configuration → Feature Configuration, turn on **Allow Uploads**. Metadata fetch and cover-from-URL need it to write to your library.
5. Drop a book into your ingest folder. It appears in the library within a few seconds.

Admin → Settings holds many optional switches: auto-convert formats, automatic backups, the EPUB fixer, KOReader sync, OAuth and more. The [upstream CWA wiki](https://github.com/crocodilestick/Calibre-Web-Automated/wiki) documents them. For Generic OIDC credentials and endpoints managed by your deployment, see the [environment configuration guide](https://github.com/new-usemame/Calibre-Web-NextGen/blob/main/docs/OAUTH-ENVIRONMENT-CONFIGURATION.md).

**Next:** set up **[[Updating]]**, or jump to **[[Configuration]]**, **[[KOReader Sync]]**, or **[[Kobo Sync]]**.
