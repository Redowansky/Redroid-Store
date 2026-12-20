### 1.0.3 (2026-12-21)

* Catalog now refreshes on every app open, and the background check
  runs every 15 minutes (was 4 hours)
* Auto-updates default to "Always (even on mobile data)" instead of
  "Only on Wi-Fi", so new apps appear without manual repository toggling

### 1.0.2 (2026-12-20)

* Stable release signing key + signed release build (no more debug
  builds with a fresh key per CI run) — updates install in place
  from now on, and the store can update itself from its own repo
* Note: 1.0.2 is the first build with the production package name
  `bond.redowansky.redroid` (debug builds were `.debug`), so it
  installs alongside — then uninstall the old debug one

### 1.0.1 (2026-12-20)

* Renamed to Redroid Store — "Redroid" already belongs to the
  Remote-Android project, so the store gets a name that's findable
* Fixed the launcher icon: stale F-Droid flavour overrides (old robot
  foreground, red debug background) were hiding the Redroid Store mark
* Glymps updated to 1.4.1 in the repo (targets Android 14, so auto-update
  works again)

### 1.0.0 (2026-11-29)

* First Redroid release, forked from the F-Droid client 2.0.3
* Rebranded: Redroid name and icon, package `bond.redowansky.redroid`
* Default (and only) repository is the Redroid repo — stock F-Droid and
  F-Droid Archive repos removed
* Settings accent picker: Red (default), Blue, Green, Orange, Purple, Teal, Pink
* GitHub Actions build for the Basic flavour
