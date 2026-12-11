# GeraciRecorder releases

This repository holds the **desktop installers and the auto-update feed** for GeraciRecorder,
Geraci LLP's voice recorder app for Windows and macOS. It contains release files only, no source
code. The application source is kept in a separate, private repository.

## What is published here

Each desktop version is a GitHub Release tagged `desktop-v<version>` with:

- `GeraciRecorder-Setup-<version>-x64.exe`: Windows installer
- `GeraciRecorder-Portable-<version>-x64.exe`: Windows portable build
- `GeraciRecorder-<version>-mac-arm64.dmg` / `-mac-x64.dmg`: macOS disk images
- `latest.yml`, `latest-mac.yml` and `*.blockmap`: update metadata read by installed apps

Releases are built by an automated workflow and start as drafts; a release becomes available
only after it has been reviewed and published.

## How installed apps update

Installed copies of GeraciRecorder check this repository's latest published release when they
start and every 6 hours. When a newer version is available they download it in the background
and offer **Restart to update**; if you choose Later, the update installs the next time the app
quits. No account or token is needed to receive updates, which is why this repository is public.

## Installing

Download the installer for your platform from the latest release on the
[Releases page](../../releases/latest) and run it.

## Support

For access, questions or problems, contact Geraci LLP IT. Please do not open issues here.
