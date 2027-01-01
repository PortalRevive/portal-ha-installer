# PortalRevive — Portal HA Installer

Repurpose a Meta Portal as a dedicated Home Assistant dashboard using a Mac and USB data cable. This independent community project is not affiliated with Meta or Home Assistant.

## Features
- Universal macOS app for Apple Silicon and Intel; requires macOS 12 or newer.
- Detects a single USB-authorized Portal and checks its reported model.
- Installs and opens the Home Assistant Companion minimal APK.
- Opens built-in Portal settings for a manually confirmed factory reset.
- Can operate offline after local installation assets are ready; the Companion app needs access to your HA server.

## Getting started
1. Enable USB debugging on your own Portal, connect the USB data cable, and authorize the Mac on the Portal screen.
2. Extract the release ZIP and open Portal HA Installer.
3. Check connection, then choose Install & open Home Assistant.
4. Configure Home Assistant using your own server and account.

Tested on Intel and Apple Silicon Macs, with both Portal Plus and 10-inch Portal displays. Other Portal models are not yet verified. The app is ad-hoc signed, not Apple-notarized. Do not install unless you trust and have reviewed the release.

## Privacy
The installer has no account requirement, tracking code, or remote-management service. It does not include the developer’s Home Assistant server settings or credentials. USB diagnostic logs may contain your device serial; redact them before filing any public issue.

## Dependencies
Home Assistant Companion for Android: https://github.com/home-assistant/android (Apache-2.0). Android Debug Bridge: https://developer.android.com/tools/releases/platform-tools. Third-party software retains its own license and notices.

## Support
Downloads will remain free. Optional tips can help support future device compatibility and improvements.
