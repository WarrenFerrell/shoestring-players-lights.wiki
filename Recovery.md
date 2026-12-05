# Restore a working show

[Wiki home](https://github.com/WarrenFerrell/shoestring-players-lights/wiki) · [Edit, test, and run the show](https://github.com/WarrenFerrell/shoestring-players-lights/wiki/Update-the-Show) · [Troubleshooting](https://github.com/WarrenFerrell/shoestring-players-lights/wiki/Troubleshooting)

Both deploy commands make backups automatically. Restoring a backup also saves the show it's about to replace. Wait until it's safe to interrupt the lights before restoring or deploying.

## Restore the newest backup

Open PowerShell in the project folder and run:

```powershell
./revert-to-backup.ps1
```

Confirm when asked, wait for `Startup workspace restored`, then refresh the Pi's controls and check the version. Your edits on the laptop aren't changed. Running the command again restores the copy just made before the restore; it doesn't go further back.

## Choose an older backup

List the Pi's backups, newest first:

```powershell
./revert-to-backup.ps1 -List
```

Copy the filename from the desired row and replace `FILENAME` below. The dates shown are UTC.

```powershell
./revert-to-backup.ps1 -Backup FILENAME
```

A backup restores the mode it was saved in. For example, after a development deploy followed by a production deploy, the newest backup is the development version. To use an older version for the show, choose a backup from when the Pi was in production or follow the steps below.

## Put an older version back into production

1. If you need to put an old show into production or the Pi copy has expired, look in the laptop's `build/` folder for the `pi-backup.qxw` saved before the unwanted changes. Open it in QLC+ and check that it's the version you want.
2. Use **Save As** in QLC+ to save the older show as `Aladdin.qxw` in the project folder. This replaces the laptop file, so keep any laptop edits you still need.
3. Run the [production deployment](https://github.com/WarrenFerrell/shoestring-players-lights/wiki/Update-the-Show#production-mode-run-the-show-from-the-pi) and check a cue using the Pi's browser controls when it's safe.

If a script says the file was restored but couldn't be loaded, the browser may still be showing a different project. See [Web Access troubleshooting](https://github.com/WarrenFerrell/shoestring-players-lights/wiki/Troubleshooting#qlc-web-access-fails-or-shows-the-old-version) before relying on the controls.
