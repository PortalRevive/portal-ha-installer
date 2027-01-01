# PortalRevive — Portal HA Installer

Give retired Meta Portal displays a second life as dedicated Home Assistant dashboards. A free USB installer for Intel and Apple Silicon Macs (macOS 12+). Independent project, not affiliated with Meta, Google, or Home Assistant.

## Download
[Get PortalRevive for macOS from Releases](https://github.com/PortalRevive/portal-ha-installer/releases). Download the Mac ZIP from the latest v1.4 preview assets, not GitHub’s generated source archives.

## Getting started
1. Verify the ZIP checksum and follow the first-launch guidance below before opening PortalRevive.app on a Mac you trust.
2. Click **Download official files…**. Review Google’s SDK terms and download the verified official ADB and Home Assistant APK files. This one-time step needs Internet access.
3. Enable USB debugging on a Portal you own, connect it using a USB data cable, and approve the prompt on the Portal screen.
4. Click **Check connection**, then **Install & open Home Assistant**.
5. Connect to your own Home Assistant server and select your dashboard.

After the first setup the installer works offline. The Companion app needs access to your Home Assistant server. If you already have the pinned files, use **Use existing files…**; see the included README for versions and hashes.

## First launch on macOS

The preview is ad-hoc signed, not Apple-notarized. If macOS reports that it cannot verify PortalRevive is free of malware, refer to the [first-launch instructions and ZIP checksum on the release page](https://github.com/PortalRevive/portal-ha-installer/releases/tag/v1.4). Verify the ZIP and review the source before deciding whether to use Apple's per-app **Open Anyway** option in **System Settings → Privacy & Security**. Keep Gatekeeper enabled, and do not open the app if macOS reports it will damage your computer or the checksum differs. [Apple's official guidance](https://support.apple.com/en-us/102445).

## Features and compatibility
- Underlying USB workflow tested on Intel and Apple Silicon Macs, Portal Plus and 10-inch Portal displays. The v1.4 download/setup flow was also tested successfully by the project maintainer.
- Verifies a single USB-authorized Portal and installs the official minimal Home Assistant Companion app.
- Opens Portal settings for a user-confirmed factory reset. Factory reset erases local settings, accounts and apps; the installer never issues an erase command.
- No installer account requirement, subscription, or built-in tracking.
- Other Portal models are not yet verified. USB debugging must already be available; this does not unlock unsupported devices.

## Privacy and dependencies
PortalRevive has no access to the developer’s network or credentials. The only setup downloads are the pinned, hash-verified Google Platform-Tools 37.0.1 and Home Assistant Companion 2026.10.1 minimal from the official vendors. The ZIP itself does not redistribute either program. Source code for the installer is included in the application bundle under Contents/Resources. Redact device serial numbers before sharing diagnostics.

- [Google Android Platform-Tools](https://developer.android.com/tools/releases/platform-tools)
- [Home Assistant Companion for Android](https://github.com/home-assistant/android/releases/tag/2026.10.1)

## Support
PortalRevive is free. Optional tips help support maintenance, testing and future releases: [Ko-fi / PortalRevive](https://ko-fi.com/portalrevive). No tip is required to use the app.

Provided as-is without warranty; use on your own devices and review the source and release details before installing.
