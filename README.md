# Cloudmium Browser — releases

**A lighter way to browse.** Cloudmium is a desktop browser built on [Chromium](https://www.chromium.org/), by Leo.
Website: https://cloudmium.tinhtd.info/

## Download (Windows 10/11, x64)

Get `Cloudmium_<version>_x64-setup.exe` from the [latest release](https://github.com/leotrinh/cloudmium-release/releases/latest).

- Installs for the current Windows user only, into `%LOCALAPPDATA%\Cloudmium\Application` (no administrator rights needed).
- Cloudmium checks this page for new versions and updates itself: every installer is checked with SHA-256 and an
  Ed25519 signature before it is installed. `SHA256SUMS.txt` lists the checksums.
- The installer is not yet code-signed with a Windows certificate, so Windows SmartScreen may show
  "Windows protected your PC" on first download: choose **More info → Run anyway** if you trust this page.
- Uninstall from Windows Settings → Apps. Your profile in `%LOCALAPPDATA%\Cloudmium\User Data` is kept.

UI languages: English and Vietnamese.

Cloudmium is based on the Chromium open source project; Chromium is Copyright The Chromium Authors and is
distributed under a BSD-style license. Third-party components keep their own licenses.
