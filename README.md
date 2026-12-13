# NestDroid updates

This repository is the update channel for the NestDroid app. It holds one small
JSON file and the signed release APKs. It holds no source code, no workflows and
no keys.

## Latest version

**1.13.8** (versionCode 11308), published 2026-12-13.

- APK: `apk/nestdroid-1.13.8.apk`
- Size: 9,880,481 bytes
- SHA-256: `c5b42d8e5f485faa3c7d0539909f708dc49ab618194e9bfcd1feb9c3d88bcc82`

`latest.json` is the only file the app reads. Its shape:

```json
{"schema":"nestdroid/1","version":"1.13.8","versionCode":11308,"published":"2026-12-13","apk":{"url":"https://raw.githubusercontent.com/Tripartitus/nestdroid-updates/main/apk/nestdroid-1.13.8.apk","sha256":"<hash>","size":<bytes>},"notes":["..."]}
```

## Install

1. Open NestDroid and go to **Settings > Updates**.
2. Press **Check for updates**. The app reads `latest.json` and compares `versionCode` with the installed app.
3. Press **Download and install**. The APK goes into the app cache; the app checks the published size and SHA-256. A wrong hash or a failed download is deleted and a short error is shown.
4. If Android blocks unknown sources, press **Allow installs** first.
5. Android shows its own confirmation, then NestDroid restarts on the new build.

Every APK here is signed with the same NestDroid Release key, so an update installs over the old version and keeps its data. A build signed with another key is refused.
