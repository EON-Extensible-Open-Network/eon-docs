<!--
SPDX-License-Identifier: CC-BY-SA-4.0
SPDX-FileCopyrightText: 2026 EON contributors
-->

# Windows calling EON programs dangerous

**As of 30 November 2026.** The owner reported that Windows treats every EON program
except the Office apps as a virus. What was measured, what was changed, and what only a
code-signing certificate fixes.

## What was measured

The latest Windows file of each product, downloaded from its release, scanned by Microsoft
Defender on the owner's computer (`MpCmdRun -Scan -ScanType 3 -File … -DisableRemediation`,
which reports and removes nothing):

| File | Defender's scan | Version information | Manifest | Signed |
|---|---|---|---|---|
| EON Stream v0.33 | clean | yes | yes | no |
| EON Stream CLI v0.33 | clean | **no** | **no** | no |
| EON Download Manager v0.0.3 | clean | yes | yes | no |
| EON DNS v0.0.3 | clean | yes | yes | no |
| EON Converter v0.0.0 | clean | yes | yes | no |
| EON Zip v0.0.1 | clean | yes | yes | no |
| EON Browser v0.0.10 (and its route process) | clean | **no** | **no** | no |
| EON Notes v0.2.0 (Office) | clean | yes | yes | no |

No signature matches any of them. Defender's history on this computer shows no detection
of an EON program. What people meet instead is **reputation**, not a signature:

- **SmartScreen**: "Windows protected your PC" for a downloaded program nobody has run
  before and nobody has signed.
- **Defender's cloud machine learning**: a verdict such as `Trojan:Win32/Wacatac.B!ml`
  (the `!ml` is the model, not a known virus) for an unsigned file that does what malware
  also does.
- **The browser's download warning** ("not commonly downloaded").

The Office apps are spared because they do little that resembles malware. The others do
exactly the things such models watch for: EON DNS installs a service and a network driver,
EON Stream runs a torrent engine and starts mpv, EON Download Manager registers a native
messaging host, EON Converter downloads and runs FFmpeg, EON Zip writes a right-click menu
into the registry, EON Browser runs Tor and a local proxy.

## What was changed (no cost, no decision needed)

Every Windows executable now carries **version information** (product, publisher "EON
contributors", description, version) and an **application manifest** (`asInvoker`,
Windows 10/11, DPI awareness, long paths). The Tauri apps had them; EON Browser, its route
process and EON Stream's command-line build did not, and a blank file is judged far more
harshly. Written by each `build.rs` from `Cargo.toml`, so it cannot drift.

Every release already publishes `SHA256SUMS.txt`.

## What only signing fixes

**Decided 1 December 2026: SignPath Foundation first, a certificate in EON's own name
later.** The steps are in [`signpath.md`](signpath.md).

A **code-signing certificate** is the fix: SmartScreen and Defender then judge the
publisher, and its reputation grows with every download. Options, as their pages stated
them on 30 November 2026:

| Option | Cost | Publisher shown | Fits EON? |
|---|---|---|---|
| **SignPath Foundation** (signpath.org) | free for OSI-licensed open source | "SignPath Foundation", not EON | Conditions written for teams: separate reviewer and approver roles, MFA, manual approval of each release, a "code signing policy" on the project page, and "a certain verifiable reputation" first. Whether a one-person project is accepted is not stated; SignPath decides. |
| **Certum Open Source Code Signing** (shop.certum.eu) | €69 (card, reader, certificate) | "Open Source Developer" + the owner's name | Issued to a natural person after identity checks. The key lives on a **physical smart card**, so signing happens on the owner's computer after CI builds, not in CI. Validity period and Turkey eligibility are not on the page. |
| **Microsoft Artifact Signing** (formerly Trusted Signing) | monthly; price not on the overview page | the verified name | Eligibility of individuals and countries not stated on the overview; needs an Azure account. Integrates with GitHub Actions. |

Whichever is chosen, the release workflows sign the Windows files before publishing (and
the browser's GStreamer libraries with it). Madde 30's rule about signing keys concerns
EON Stream's module trust set, not this; still, a certificate in the owner's name is the
owner's call.

## Until then

- **Report the false positive to Microsoft** for each release that gets flagged:
  https://www.microsoft.com/en-us/wdsi/filesubmission — "Software developer", the file,
  "Incorrectly detected as malware/malicious". Detections are usually lifted within days,
  and the submissions build the files' reputation.
- **For people downloading:** check the file against `SHA256SUMS.txt`; at "Windows protected
  your PC", "More info" → "Run anyway". The release notes say so.
