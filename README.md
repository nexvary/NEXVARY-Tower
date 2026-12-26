<div align="center">

<img src="app/src/main/res/mipmap-xxxhdpi/ic_launcher.png" width="112" alt="NEXVARY Tower Guard app icon">

# NEXVARY Tower Guard

**Cellular intelligence. Privacy by design.**

A privacy-first Android application for monitoring cellular network changes, understanding signal behavior, and reviewing unusual patterns directly on your device.

[![Android](https://img.shields.io/badge/Android-10%2B-3DDC84?style=for-the-badge&logo=android&logoColor=white)](https://github.com/nexvary/NEXVARY-Tower/releases/tag/v0.7.0)
[![Release](https://img.shields.io/badge/Release-v0.7.0-1F6FEB?style=for-the-badge)](https://github.com/nexvary/NEXVARY-Tower/releases/tag/v0.7.0)
[![Privacy](https://img.shields.io/badge/Privacy-On--device-30363D?style=for-the-badge)](#privacy-and-security)
[![NEXVARY](https://img.shields.io/badge/NEXVARY-Inc.-B89B5E?style=for-the-badge)](https://nexvary.com/)

<a href="https://github.com/nexvary/NEXVARY-Tower/releases/download/v0.7.0/NEXVARY-Tower-Guard-0.7.0-vc10-release.apk"><img src="docs/media/download-en.png" width="310" alt="Download the signed Android APK"></a>

**[Download APK](https://github.com/nexvary/NEXVARY-Tower/releases/download/v0.7.0/NEXVARY-Tower-Guard-0.7.0-vc10-release.apk)** · [Release notes](https://github.com/nexvary/NEXVARY-Tower/releases/tag/v0.7.0) · [Official website](https://nexvary.com/)

Android 10 or newer · Version 0.7.0 · Build 10

[Overview](#overview) · [Features](#core-features) · [Screenshots](#application-gallery) · [Privacy](#privacy-and-security) · [Installation](#installation) · [Company](#nexvary-inc)

</div>

---

## Overview

NEXVARY Tower Guard turns the cellular observations exposed by Android into a clear, actionable view of your mobile network environment. Its dashboard brings together radio measurements, cell transitions and an explainable anomaly indicator, while its local history helps you review changes over time.

Designed for personal network awareness, technical users and privacy-conscious mobile users, Tower Guard performs its analysis on the device without requiring an Internet permission.

> **Important:** Tower Guard is a defensive awareness tool, not a definitive detector of interception or fraudulent cell towers. An unusual observation may have an ordinary network explanation. A low anomaly score does not certify a connection as safe.

## Application gallery

Actual Android application screenshots. Carrier information and cell and channel identifiers are masked in the published dashboard captures. Select any image to view it in full size.

### English interface

<table align="center">
  <tr>
    <td align="center" width="33%"><a href="docs/media/dashboard-en.jpg"><img src="docs/media/dashboard-en.jpg" width="250" alt="English live cellular monitoring dashboard"></a></td>
    <td align="center" width="33%"><a href="docs/media/settings-en.jpg"><img src="docs/media/settings-en.jpg" width="250" alt="English settings screen"></a></td>
    <td align="center" width="33%"><a href="docs/media/contact-en.jpg"><img src="docs/media/contact-en.jpg" width="250" alt="English company contact screen"></a></td>
  </tr>
  <tr>
    <td align="center"><strong>Live Dashboard</strong></td>
    <td align="center"><strong>Settings &amp; Preferences</strong></td>
    <td align="center"><strong>Company &amp; Contact</strong></td>
  </tr>
</table>

### Arabic interface

The application also supports a right-to-left Arabic experience. The following captures demonstrate the localized product.

<table align="center">
  <tr>
    <td align="center" width="25%"><a href="docs/media/dashboard-ar.jpg"><img src="docs/media/dashboard-ar.jpg" width="185" alt="Arabic cellular dashboard"></a></td>
    <td align="center" width="25%"><a href="docs/media/security-center-ar.jpg"><img src="docs/media/security-center-ar.jpg" width="185" alt="Arabic Security Knowledge Center"></a></td>
    <td align="center" width="25%"><a href="docs/media/settings-ar.jpg"><img src="docs/media/settings-ar.jpg" width="185" alt="Arabic settings screen"></a></td>
    <td align="center" width="25%"><a href="docs/media/contact-ar.jpg"><img src="docs/media/contact-ar.jpg" width="185" alt="Arabic company contact screen"></a></td>
  </tr>
  <tr>
    <td align="center"><strong>Dashboard</strong></td>
    <td align="center"><strong>Security Knowledge</strong></td>
    <td align="center"><strong>Settings</strong></td>
    <td align="center"><strong>Contact</strong></td>
  </tr>
</table>

## Core features

| Capability | Description |
| --- | --- |
| **Live cellular dashboard** | Monitor available cellular metrics, network generation and cell changes while the application is open. |
| **Radio signal intelligence** | Review RSRP, RSRQ, SINR and RSSI where supported by the handset and network. Unavailable measurements are distinguished from real readings. |
| **Cell information** | Explore available serving and neighboring cell details provided by Android, subject to device and permission limitations. |
| **Cell transition visualization** | Follow observed network changes using a logical transition graph, not a geographic tower map. |
| **Explainable anomaly assessment** | Review a 0–100 indicator and reasons associated with correlated changes observed over short time windows. |
| **Trusted baselines** | Maintain trusted cellular observations as a reference for subsequent review. |
| **Encrypted local history** | Review previous observations and assessment reasons in on-device encrypted storage. |
| **PDF reporting** | Generate reports and choose whether to share them using Android's sharing mechanism. |
| **Security Knowledge Center** | Access offline guidance to help understand cellular security concepts and monitoring limitations. |
| **Localized experience** | English and Arabic interfaces, including right-to-left Arabic layouts. |
| **Privacy controls** | Manage monitoring and local information, with optional screenshot protection. |

### How the assessment works

Tower Guard reviews patterns such as rapid cell changes, repeated radio-generation changes, repeated 2G observations and simultaneous changes in cells and signal behavior. It presents an indicator and contextual reasons for further review rather than making a conclusive judgment about the network.

<div align="center">
<a href="docs/media/tower-network-illustration-en.png"><img src="docs/media/tower-network-illustration-en.png" width="720" alt="Conceptual illustration of cellular network awareness and anomaly monitoring"></a>

<em>Educational illustration; not a live network capture or evidence of interception.</em>
</div>

Further reading: [Cell-site simulators and IMSI catchers — EFF](https://sls.eff.org/technologies/cell-site-simulators-imsi-catchers).

## Explore the application

| Section | Purpose |
| --- | --- |
| **Dashboard** | Live measurements, monitoring state and anomaly assessment. |
| **Cells** | Available cellular network and signal details. |
| **History** | Review previously recorded local observations. |
| **Reports** | Prepare and share PDF reports when needed. |
| **More** | Settings, baselines, language choices, security guidance and company information. |

## Privacy and security

- **On-device processing:** The release manifest does not request Android's Internet permission.
- **Encrypted storage:** Local history uses AES-GCM encryption with Android Keystore-backed keys.
- **Foreground monitoring:** The product is designed to monitor observations during active use, not covert background collection.
- **User-controlled sharing:** Report sharing is initiated by the user; external company links open through Android handlers.
- **Limited permissions:** Location and phone-state access support Android cellular observations. The application is not designed to collect IMSI or IMEI identifiers or store GPS coordinates.
- **Passive observation:** No active radio probing or interception of communications.

Measurement availability depends on Android, the handset, its modem, network conditions, SIM configuration and granted permissions. The application cannot establish whether interception has occurred or locate physical towers from cell identifiers.

## Installation

1. Download the official signed APK using the link below.
2. Open the file on an Android 10 or newer device.
3. Follow Android's installation prompts. If required, allow installation from the specific trusted source and revoke that allowance afterward.
4. Launch Tower Guard and review the requested permissions.
5. Open the dashboard to begin cellular awareness monitoring.

<div align="center">

<a href="https://github.com/nexvary/NEXVARY-Tower/releases/download/v0.7.0/NEXVARY-Tower-Guard-0.7.0-vc10-release.apk"><img src="docs/media/download-en.png" width="270" alt="Download NEXVARY Tower Guard Android APK"></a>

[All releases](https://github.com/nexvary/NEXVARY-Tower/releases) · [Release v0.7.0 source](https://github.com/nexvary/NEXVARY-Tower/tree/v0.7.0)

</div>

For an existing installation, verify signing compatibility before updating. If Android reports a signature mismatch, do not uninstall blindly; preserve important local data and verify the package source first.

## Release verification

| Property | Value |
| --- | --- |
| Product | NEXVARY Tower Guard |
| Release | `0.7.0` |
| Build number | `10` |
| Android package | `com.nexvary.imsi` |
| Minimum Android | Android 10 (API 29) |
| APK SHA-256 | `e48f986f391fc4d265848957eb201a67e8057c16b25140f74b407b70ef5e2a3f` |
| Signing certificate SHA-256 | `eb79a4e6c1b03bc5a1b8ca04b65afac672744d4bf8e3cbd2092c2eba08171725` |

The details above refer to the published v0.7.0 APK. For the matching source and engineering records, use the release tag rather than assuming that the default branch represents the same build. Engineering records include historical acceptance gaps; the gallery does not establish full handset or accessibility test coverage.

[Feature parity and verification records](https://github.com/nexvary/NEXVARY-Tower/blob/v0.7.0/docs/FEATURE-PARITY.md) · [Development log](https://github.com/nexvary/NEXVARY-Tower/blob/v0.7.0/docs/DEVELOPMENT-LOG.md)

---

## NEXVARY Inc.

<div align="center">

<img src="app/src/main/res/drawable-nodpi/nexvary_logo.png" width="150" alt="NEXVARY Inc. logo">

**Developed by NEXVARY Inc.**

[![Website](https://img.shields.io/badge/Website-NEXVARY-B89B5E?style=for-the-badge)](https://nexvary.com/)
[![Facebook](https://img.shields.io/badge/Facebook-1877F2?style=for-the-badge&logo=facebook&logoColor=white)](https://www.facebook.com/share/14p9krEn5ij/)
[![YouTube](https://img.shields.io/badge/YouTube-FF0000?style=for-the-badge&logo=youtube&logoColor=white)](https://www.youtube.com/@NexvaryInc)
[![X](https://img.shields.io/badge/X-000000?style=for-the-badge&logo=x&logoColor=white)](https://x.com/Nexvary)
[![Email](https://img.shields.io/badge/Email-Contact-30363D?style=for-the-badge)](mailto:info@nexvary.com)
[![GitHub](https://img.shields.io/badge/GitHub-NEXVARY-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/nexvary)

[Official website](https://nexvary.com/) · [info@nexvary.com](mailto:info@nexvary.com)

</div>
