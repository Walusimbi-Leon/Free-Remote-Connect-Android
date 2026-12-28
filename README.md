<p align="center">
  <img src="res/free-remote-connect-icon.png" alt="Free Remote Connect Icon" width="144" height="144" />
</p>

<h1 align="center">Free Remote Connect (Android)</h1>

<p align="center">
  <strong>Open-source remote desktop &amp; mobile screen-sharing client for Android</strong><br/>
  Developed &amp; maintained by <strong>SGSS</strong> · Package ID: <code>org.sgss.freeremoteconnect</code>
</p>

---

## Overview

**Free Remote Connect** is a fast, open-source remote desktop application for Android that lets you control computers (Windows, macOS, Linux) and other mobile devices directly from your phone or tablet — and securely share or allow remote control of your Android device when you approve a session.

It works out of the box with zero subscriptions, supports self-hosted relay/ID servers, uses end-to-end encryption, and keeps you in complete control of every incoming and outgoing connection.

## Key Features

- **Cross-Platform Remote Control**
  - Connect to and control remote desktops and Android devices with smooth touch, mouse, and keyboard input modes.
  - Supports multi-display switching, pinch-to-zoom, trackpad gestures, and hardware keyboard shortcuts.
- **Mobile Screen Sharing & Remote Support**
  - Share your Android screen with trusted partners or grant touch control via Android's **Accessibility Service** (always requiring explicit user permission).
  - Optional background availability and foreground notification controls for unattended access on your own devices.
- **File Transfer & Clipboard Sync**
  - Browse remote directories, upload/download files directly between your phone and PC, and synchronize clipboard text seamlessly.
- **Voice Call, Chat & Audio Forwarding**
  - Built-in session chat, audio streaming, and microphone support during active remote sessions.
- **Security & Self-Hosting Ready**
  - End-to-end encrypted peer connections using modern TLS/NaCl cryptography.
  - Optional two-factor authentication (2FA), permanent/one-time passwords, IP/ID access controls, and custom self-hosted ID/relay server configuration.
- **Privacy Controls & Scam Protection**
  - Clear on-screen indicators for active connections, one-tap disconnect, and built-in scam-awareness warnings.
  - No forced accounts or intrusive ads.

## Specifications

| Property | Value |
|---|---|
| App Name | **Free Remote Connect** |
| Android Package ID | `org.sgss.freeremoteconnect` |
| Minimum Android Version | Android 5.1 Lollipop (API 22) |
| Target / Compile SDK | Android 16 (API 36) |
| Architecture | `arm64-v8a` |
| License | GNU Affero General Public License v3.0 (AGPL-3.0) |

## Downloading & Installing

Download the latest signed APK directly from the **[Releases](https://github.com/English-Hub1/Free-Remote-Connect-Android/releases)** page.

Every release APK is built automatically via GitHub Actions and signed with the permanent **Free Remote Connect** release keystore (valid until May 2054) so updates install cleanly over previous versions.

## Building from Source

Release builds are automated via `.github/workflows/build-release-apk.yml` using:
- `flutter_rust_bridge` (`1.80.1`) + Rust `1.75`
- Flutter `3.24.5` + Android NDK `r28c` + `vcpkg` (`arm64-android`)
- Permanent PKCS#12 release keystore stored in encrypted GitHub Actions secrets (`SIGNING_KEYSTORE_BASE64`, `SIGNING_STORE_PASSWORD`, `SIGNING_KEY_ALIAS`, `SIGNING_KEY_PASSWORD`)

## Connect & Support SGSS

If Free Remote Connect helps you stay connected and productive, consider supporting ongoing development:

- **Donate / Support Developer:** [https://donate-to-sgss.pages.dev/](https://donate-to-sgss.pages.dev/)
- **Amazon Author Page:** [https://www.amazon.com/author/walusimbileon](https://www.amazon.com/author/walusimbileon)
- **GitHub:** [https://www.github.com/Walusimbi-Leon](https://www.github.com/Walusimbi-Leon)
- **LinkedIn:** [https://www.linkedin.com/in/walusimbileon](https://www.linkedin.com/in/walusimbileon)
- **SGSS on LinkedIn:** [https://www.linkedin.com/company/sgss-org](https://www.linkedin.com/company/sgss-org)
- **Join the community on Discord:** [https://discord.gg/sRdgEJmDwp](https://discord.gg/sRdgEJmDwp)
- **Email:** [walusimbileon2@gmail.com](mailto:walusimbileon2@gmail.com)

## License

Free Remote Connect is free and open-source software licensed under the **GNU Affero General Public License v3.0 (AGPL-3.0)**. See the [`LICENCE`](LICENCE) file for full details.
