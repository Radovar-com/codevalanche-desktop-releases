# Codevalanche: releases

Codevalanche is an open-source desktop app for Windows and Linux that runs Claude Code, Codex and local models in one place.

This repository is where the app's installers and its update feed are published. The source code of the app is public, under the Apache 2.0 license, at [Radovar-com/Codevalanche](https://github.com/Radovar-com/Codevalanche).

**Download and release notes:** [codevalanche.com/download](https://codevalanche.com/download/) · [Changelog](https://codevalanche.com/changelog.html)

## What you will find here

- **Releases.** Each stable version of Codevalanche has a release on this page, with its Windows installer, its Linux package (`.deb`, for Debian and Ubuntu) and their checksums in `SHA256SUMS.txt`.
- **The update feed.** On Windows, the app checks this repository for new versions and downloads its updates from here. On Linux, you install each new package yourself.

## How updates are verified

Every Windows update is signed with the publisher's Ed25519 key. Before installing an update, Codevalanche checks that signature and refuses any update that does not match.

## First install on Windows

The installer is not yet signed with a Windows code-signing certificate. Because of that, Windows SmartScreen may show **"Windows protected your PC"** the first time you run it.

If you downloaded the installer from codevalanche.com or from this page, choose **More info**, check that the file name is the one you downloaded, then choose **Run anyway**. Updates installed from inside the app are checked with the Ed25519 signature described above.

## First install on Linux

Download the `.deb`, compare its SHA-256 with the one in `SHA256SUMS.txt`, then install it with `sudo apt install ./codevalanche_*_amd64.deb`.

## How the AI tools run

Codevalanche runs the official, unmodified command-line tools from each provider, signed in with your own account. Local models run on your own computer.

## Contact

- Security reports: [security@radovar.com](mailto:security@radovar.com). See [SECURITY.md](SECURITY.md).
- Everything else: [info@radovar.com](mailto:info@radovar.com)
- Updates on X: [@Codevalanche](https://x.com/Codevalanche)

Codevalanche is made by [Radovar](https://radovar.com).
