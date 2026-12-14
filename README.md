# NestDroid updates

This repository is the update channel for the NestDroid app. It holds one small
JSON file, `latest.json`, and the signed release APKs. It holds no source code,
no workflows and no keys.

## Latest version

**1.14.2** (versionCode 11402), published 2026-12-14.

- APK: `nestdroid-1.14.2.apk`
- Size: 9,894,813 bytes
- SHA-256: `53f038e3ee023546a77152c712e0f8821dd9e4ce4cd41bef07f5ca57b0f46bfe`

This release fixes the horizontal layout: the side taskbar keeps its
proportions, windows re-flow while you resize them, buttons keep a readable
label on every accent colour, and the portrait dock shows its clock and every
app whole.

The APK is attached to the `v1.14.2` release of
`Tripartitus/nestdroid-releases`, which is where `latest.json` points. The app
never looks at a file path, only at `apk.url` in `latest.json`, so the channel
works the same way.

`latest.json` is the only file the app reads. Its shape:

```json
{"schema":"nestdroid/1","version":"1.14.2","versionCode":11402,"published":"2026-12-14","apk":{"url":"<https URL of the APK>","sha256":"<hash>","size":<bytes>},"notes":["..."],"notesSv":["..."]}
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

## Links

- App information, screenshots and the newest APK: [Tripartitus/nestdroid-releases](https://github.com/Tripartitus/nestdroid-releases)
- Developer: Cabelotus

NestDroid is free. If it is useful to you, you can buy me a coffee: https://buymeacoffee.com/cabelotus
