# FaceLock privacy policy

Last updated: 31 December 2026. Applies to FaceLock 2.x for Windows, published by [aaryanbindage](https://github.com/aaryanbindage).

**In short:** FaceLock works entirely on your PC. It has no account, no telemetry and no server, and it sends nothing over the network. It does store sensitive data locally: encrypted face templates and, unless you turn it off, photos of unrecognized people who try to unlock.

## What FaceLock handles, and why

Everything below is stored in `%APPDATA%\FaceLock` unless it says otherwise.

| Data | Why | Where and how it is stored |
|---|---|---|
| **Webcam frames** | To find and recognize your face, check that you are live, and show the camera preview | Processed in memory and discarded. The only frames ever saved are intruder photos (below). Scanning your own face during setup saves no photos. |
| **Face templates** (biometric data): lists of 128 numbers computed from your face | To recognize you | `faces.bin`, encrypted with Windows DPAPI for your Windows account |
| **Intruder photos** | To show you who tried to unlock | `intruders\*.jpg`. **Not encrypted.** Saved when a face that doesn't match yours is seen for about 15 camera frames during an unlock prompt. On by default. |
| **Backup PIN** | To unlock without the camera | `config.json`, only as a salted PBKDF2-SHA256 hash (300,000 rounds). The PIN itself is never stored. |
| **Settings and protected apps**: your choices, the names of locked apps and the paths to their programs | To apply your settings and show app icons | `config.json`, not encrypted |
| **Activity history**: time and description of unlocks, locks, blocked and opened protected apps, wrong PINs on the lock screen, intruder attempts and setting changes | To show the Activity timeline | `history.jsonl`, not encrypted |
| **Diagnostic log**: notifications and errors, which can include app names | To troubleshoot problems | `facelock.log`, not encrypted |
| **Desktop image** | Blurred background of the lock screen | In memory only |

FaceLock also:

- checks the names of running programs, to notice when a protected app starts. It records only protected apps.
- blocks certain key combinations while the PC is locked. It does not record what you type.
- keeps small status files (whether it is locked, and its watchdog's process number), and adds an entry to your Windows startup list if you choose to start it with Windows.

## When the camera is on

The camera is used while you scan your face, during an unlock prompt or lock screen, for a few seconds afterwards, and when you detect cameras in the settings. If you turn on **walk-away lock** (off by default), the camera stays on while FaceLock is protecting your PC and checks every 1.5 seconds or so that you are there. Those frames are not saved.

## What leaves your device

Nothing. FaceLock makes no network connections. It has no telemetry, analytics, crash reporting, advertising or automatic update check, and no data processors or other third parties receive data from it. The publisher cannot see any of your data.

Downloading or updating FaceLock happens outside the app, through GitHub or Windows Package Manager, under their own privacy policies. If you open a GitHub issue, whatever you put in it is public, so check logs and screenshots before you attach them.

## How long data is kept, and how to delete it

- **Face templates, PIN and settings** stay until you delete them.
- **Activity history** is trimmed to its latest 1,500 entries when the file passes about 500 KB.
- **Intruder photos and the diagnostic log** are not deleted automatically.

Your controls:

- **Turn off intruder photos:** Security > *Take a photo of unknown faces*.
- **Delete intruder photos:** use *Open folder* in the same place and delete the files. From version 2.0.2, *Clear history* and *Reset FaceLock* also delete them; in 2.0.1 and earlier they do **not**.
- **Delete your face data:** Face ID > *Delete face data*.
- **Clear the activity history:** Activity > *Clear history*. From version 2.0.2 this also deletes the intruder photos.
- **Reset FaceLock:** deletes face data, PIN, settings and history. From version 2.0.2 it also deletes the intruder photos and empties the diagnostic log; in 2.0.1 and earlier, both remain.
- **Delete everything:** uninstall FaceLock from Windows Settings and answer *Yes* when asked whether to delete your data. A **silent uninstall, which is what Windows Package Manager may run, does not ask and keeps the data**. In that case, delete the `%APPDATA%\FaceLock` folder yourself.

## Security

DPAPI encryption means `faces.bin` can be read only through your Windows account. The other files are protected by the normal Windows permissions of your user folder, so programs running as you, and administrators of the PC, can read them. Use disk encryption such as BitLocker if you need protection against someone with physical access to the drive.

## Other people

Intruder photos can show people who have not agreed to be photographed. You are responsible for following the laws that apply where you use FaceLock; turn the feature off if you are unsure.

## Changes and contact

Changes to this policy are published on this page, and its earlier versions are in the repository's history. For questions, open an issue at <https://github.com/aaryanbindage/FaceLock/issues>. Issues are public, so don't include personal data.
