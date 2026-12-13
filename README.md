# NestDroid updates

This repository is the update channel for the NestDroid app. It holds one small
JSON file, `latest.json`, and the signed release APKs. It holds no source code,
no workflows and no keys.

## Latest version

**1.13.9** (versionCode 11309), published 2026-12-13.

- APK: `nestdroid-1.13.9.apk`
- Size: 9,879,825 bytes
- SHA-256: `31b3c37536e3301973d1f9097693872177389157ae7254b86aefcd6c9e826b89`

This release blocks screenshots and screen recording for the whole app,
including guest app windows. There is no switch to allow them.

The APK is attached to the `v1.13.9` release of
`Tripartitus/nestdroid-releases`, which is where `latest.json` points. The app
never looks at a file path, only at `apk.url` in `latest.json`, so the channel
works the same way.

`latest.json` is the only file the app reads. Its shape:

```json
{"schema":"nestdroid/1","version":"1.13.9","versionCode":11309,"published":"2026-12-13","apk":{"url":"<https URL of the APK>","sha256":"<hash>","size":<bytes>},"notes":["..."]}
```

## Install

1. Open NestDroid and go to **Settings > Updates**.
2. Press **Check for updates**. The app reads `latest.json` and compares
   `versionCode` with the installed app.
3. Press **Download and install**. The APK goes into the app cache; the app
   checks the published size and SHA-256. A wrong hash or a failed download is
   deleted and a short error is shown.
4. If Android blocks unknown sources, press **Allow installs** first.
5. Android shows its own confirmation, then NestDroid restarts on the new build.

Every APK for this channel is signed with the same NestDroid Release key, so an
update installs over the old version and keeps its data. A build signed with
another key is refused.
