# JSchedule — Releases

This repository hosts **release builds only**. It does not contain the application source code.

## Download

Grab the latest APK from the [Releases page](../../releases/latest).

## Auto-update

The app checks `update.json` in this repository:

```
https://raw.githubusercontent.com/Semelion-debug/jjalarm/main/update.json
```

| Field         | Meaning                                              |
| ------------- | ---------------------------------------------------- |
| `versionCode` | Must be higher than the installed build to trigger    |
| `versionName` | Shown in the update dialog                            |
| `force`       | `true` = dialog cannot be dismissed                   |
| `apkUrl`      | Direct download link for the new APK                  |
| `notes`       | Release notes shown in the dialog                     |
