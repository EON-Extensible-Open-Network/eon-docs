<!--
SPDX-License-Identifier: CC-BY-SA-4.0
SPDX-FileCopyrightText: 2026 EON contributors
-->

# Signing the Windows releases through SignPath Foundation

**Decided by the owner on 1 December 2026:** the free route first (SignPath Foundation's
programme for open source), a certificate in EON's own name later. Why Windows warns at
all, and the options compared: [`windows-warnings.md`](windows-warnings.md).

What switching later costs, stated up front: SmartScreen's reputation belongs to the
certificate, so the first releases signed with a new certificate start from zero and warn
again for a while. Releases already signed by SignPath Foundation stay valid. The workflow
change is one step.

## What is already in place

- **Every Windows executable carries version information and a manifest**, with the
  product name of its repository (`EON Stream`, `EON Download Manager`, `EON DNS`,
  `EON Converter`, `EON Zip`, `EON Browser`) and the publisher `EON contributors`. SignPath
  requires both to be set and enforced.
- **Each README has a "Code signing policy" section** (roles, what is signed, privacy),
  worded as pending. When the application is accepted, its first sentence becomes exactly:
  *"Free code signing provided by [SignPath.io](https://about.signpath.io), certificate by
  [SignPath Foundation](https://signpath.org)"*.
- **Each `release` workflow has the signing step**, switched off until the two values below
  exist. It uploads only EON's executables (in EON Browser, before the zip is made, so the
  GStreamer libraries beside them stay as their publisher built them), waits up to four
  hours for the owner's approval, puts the signed files back, and fails the release if any
  executable lacks a valid signature afterwards.

## The application — the owner sends it

At <https://signpath.org/apply>. The form itself was not readable by an automated fetch, so
these are the facts it is likely to ask for, in English, ready to paste:

| Field | Answer |
|---|---|
| Project | EON — Extensible Open Network |
| Home page | https://github.com/EON-Extensible-Open-Network |
| Repositories to sign | eon-stream-app, eon-download-manager-app, eon-dns-app, eon-converter-app, eon-zip-app, eon-browser-app |
| Licence | GPL-3.0-or-later (with a GPL section 7 additional permission for modules, the EON Module ABI Exception); no commercial dual licensing, no proprietary components |
| What it is | Free, open-source desktop programs with no telemetry and no account: a media viewer (EON Stream), a download manager, an encrypted-DNS client, a file converter, an archiver, and a web browser built on the Servo engine. |
| Build | GitHub Actions on GitHub-hosted runners, from tagged commits; the workflow is `.github/workflows/release.yml` in each repository. Releases already exist on each repository's Releases page. |
| Maintainer | SadikArici42 (sadikaricimail@gmail.com), the only maintainer and approver |
| Why signing | Windows SmartScreen and Defender's machine-learning verdicts flag the unsigned releases. |

Before sending, check two conditions that only the owner can confirm:

- **Multi-factor authentication** is on for the GitHub account (and will be for the
  SignPath account).
- **Reputation:** SignPath asks for "a certain verifiable reputation" and may decline a
  young, one-person project. If it does, the fallback is Certum's open-source certificate
  (€69, in the owner's name) — the workflow step changes, nothing else.

## After acceptance — once, in SignPath

1. **Projects:** one per repository, with the repository's name as the slug
   (`eon-browser-app`, …), and its repository URL (origin verification needs it).
2. **Trusted build system:** add the predefined *GitHub.com* one to the organisation and
   link it to every project; install the SignPath GitHub App.
3. **Signing policy** in each project, slug **`release-signing`**: the SignPath Foundation
   certificate; *Use approval process* on, approver SadikArici42; trusted build system
   verification and origin verification on; what may be signed restricted to the release
   tags (`v*`) as far as its branch settings allow; *require GitHub-hosted runners* on.
4. **Artifact configuration** (the default one) in each project. The upload is a zip with
   the executables at its root:

   ```xml
   <artifact-configuration xmlns="http://signpath.io/artifact-configuration/v1">
     <zip-file>
       <pe-file-set product-name="EON Browser" company-name="EON contributors">
         <include path="*.exe" max-matches="unbounded"/>
         <for-each>
           <authenticode-sign/>
         </for-each>
       </pe-file-set>
     </zip-file>
   </artifact-configuration>
   ```

   with `product-name` set per repository: `EON Stream`, `EON Download Manager`,
   `EON DNS`, `EON Converter`, `EON Zip`, `EON Browser`. A file whose metadata does not
   match is refused — that is the enforcement SignPath requires.
5. **A CI user** with submitter rights on the six projects; generate its API token (shown
   once).

## After acceptance — once, on GitHub

At the organisation's *Settings → Secrets and variables → Actions*, available to the six
repositories:

- variable **`SIGNPATH_ORGANIZATION_ID`**: the SignPath organisation's id;
- secret **`SIGNPATH_API_TOKEN`**: the CI user's token.

The next tag of any of the six signs itself. Each Windows build sends one request; SignPath
e-mails the owner, who approves it in SignPath's web application; the release publishes
when the approval arrives. Then change each README's first policy sentence to the exact
wording above, and verify the published file: `Get-AuthenticodeSignature` must say `Valid`.
