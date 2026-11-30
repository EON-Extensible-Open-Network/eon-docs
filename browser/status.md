<!--
SPDX-License-Identifier: CC-BY-SA-4.0
SPDX-FileCopyrightText: 2026 EON contributors
-->

# EON Browser — status

**As of 29 November 2026.** Plan madde 50; [research](research.md), [plan](plan.md),
[design](design.md), [parity](parity.md), [extensions](extensions.md).

| Repository | Version | CI | Notes |
|---|---|---|---|
| `eon-browser-core` | `v0.0.0` tagged; extensions stage 1 on `main` | green on Windows, Linux, macOS, with the real default lists | blocking, link cleaning, HTTPS-only, address bar, search engines, profile, user agent; extension packages, manifests, permissions in words, match patterns, `declarativeNetRequest` → the shield. No engine, no GUI, no network client |
| `eon-browser-app` | `v0.0.10` (downloads) published and verified; bookmarks bar on `main`; MSE on branch `feat/mse` | green on Windows, Linux, macOS (Windows without the offscreen self-test, see below) | Servo 0.8.0; the window drawn by Servo (sidebar, bar, panels, overlay); tabs that sleep, history, bookmarks, session, private window; the route (Tor through Arti, Tor's own proxy, SOCKS5 or HTTP servers) with download/upload limits; memory limit and monitor; command bar; extensions stage 1; import; video and audio on Windows (GStreamer); downloads (`main`, v0.0.10); `--selftest` 60 checks, `--compat` |

## Verified

- **v0.0.0 published file (Windows)**: SHA-256 matches `SHA256SUMS.txt`; `--selftest`
  26/26 on this machine; BBC News opens. **Defect found by that check**: the Windows file
  carried no blocking lists (the release script passed a POSIX path the build could not
  read). Disclosed in the release notes; fixed in v0.0.1, where the build refuses to finish
  without lists and the self-test checks they are there.
- **Tor** (v0.0.1): Arti bootstraps in 2–8 s on the owner's connection;
  check.torproject.org inside EON Browser says "Congratulations. This browser is configured
  to use Tor."; a site keeps its exit, another site gets another, New identity changes it;
  the route process refuses programs without the browser's secret and exits with the
  browser.
- **Extensions** (v0.0.1): the real uBlock Origin Lite (CRX3 from the Chrome Web Store)
  installs; 117,636 of its rules run in the shield, 1,147 are not translated yet
  (redirects, header changes, and rules with conditions the translator does not know —
  skipped rather than widened); on BBC News its rules alone block 21 trackers (release
  build). A debug build compiles that many rules too slowly for BBC's scripts; release
  builds load them from the cache.
- **Blocking** (core, real lists): compile 107 ms, from cache 18 ms, **5.2 µs per
  request**.
- **The release build** (Windows 11, lists inside): 126 MB; window in **1.1 s**; BBC News
  11 trackers blocked; **380 MB working set** for that one page — not light yet; memory is
  a v0.0.x target.

- **The v0.0.3 window** (debug build, Windows 11, real GPU): the three views composite
  in place (interface, page, overlay); Wikipedia draws beside the sidebar. Self-test 49/49:
  the page's place, a SOCKS5 server on 127.0.0.1 given the site's *name* (no local
  lookup), a tab put to sleep and woken at its address, the monitor's memory reading,
  limits set by clicking their buttons and kept, `Ctrl+K` running a command found by
  typing and the panel narrowing the page.

- **v0.0.3 published file (Windows)**: SHA-256 matches; `--version` 0.0.3-alpha;
  self-test 49/49 with 7 lists inside; BBC News in the window, 11 trackers blocked, 350 MB
  working set (v0.0.0: 380 MB). **Defect found by that check: no page opened over Tor**
  (`client error (Connect)`). The route's new meter wrote without flushing; Arti's stream
  holds bytes until flushed, a TCP stream does not, so only Tor broke and no test saw it.
  Fixed in v0.0.4 with a unit test that fails without the fix; check.torproject.org in
  the fixed window says "Congratulations".
- **v0.0.4 published file (Windows)**: SHA-256 matches; `--version` 0.0.4-alpha;
  self-test 49/49, 7 lists inside; from a fresh Tor folder, check.torproject.org says
  "Congratulations" within 30 s; BBC News opens directly (354 MB working set).

- **v0.0.5 published file (Windows)**, checked in the background while the owner's
  brother played (no window opened): SHA-256 matches, `--version` 0.0.5-alpha, self-test
  54/54, 7 lists inside. YouTube, Tor and the new window in a real window: pending.
- **Google sign-in (v0.0.6)**: the owner could not reach Gmail ("This browser or app may
  not be secure"). `--probe-signin` (offscreen, a made-up address) showed the cause: the
  borrowed Firefox ESR user agent was rejected 3 times in 4, Servo's honest one never.
  The user agent is now honest (madde 50f amended).

- **Import (v0.0.7)**: on the owner's computer the core found Chrome, Edge and Firefox (31
  bookmarks in 3 folders, 38,620 history pages) — counted by an ignored test that prints
  no address. The self-test imports a Chrome profile laid out per platform.

- **The most used sites (v0.0.8)**, with `--compat` (27 sites by Similarweb/Semrush 2026,
  world and Turkey, offscreen, through the network at 1 MB/s at most, play pressed where
  there is a video). Found and fixed: Instagram stopped the whole browser (style threads'
  512 KiB stack; now 4 MiB); `indexedDB is not defined` and other features Servo leaves
  off blanked TikTok, Google search, Reddit and YouTube's front page (Servo's
  "experimental" set turned on, minus anything that needs a permission prompt); no media
  back end (GStreamer 1.26.11 on Windows, its 36 plugins and 47 libraries beside the
  executable). After: **TikTok plays** (9.8 s of 10), **Instagram Reels decode and play**,
  GitHub's 4K videos and a plain MP4 play; Google, TikTok, Reddit, YouTube's front page
  show their content. Still broken: YouTube's videos (no Media Source Extensions in
  Servo 0.8), Twitch (HLS), ChatGPT and Outlook (nearly empty), WhatsApp Web, Facebook and
  X past their first screen. **WebGL crashed the process** offscreen (surfman creating a
  device on a software context, YouTube's front page): left out of the build until a real
  window has run it. `--compat` itself does not exit after the last site (to find).

- **v0.0.8 published file (Windows, 72.7 MB)**: SHA-256 matches; `--version` 0.0.8-alpha;
  self-test 59/59; with GStreamer *not* on `PATH`, only the libraries in the zip, an MP4
  page plays (9.7 s of 10, picture decoded); a private session writes nothing to the
  working folder.

- **The most used sites after v0.0.8 and 30 Nov's fixes** (`--compat`, screenshots read,
  not the white-pixel score, which misjudged clean white pages):

  | Site | State |
  |---|---|
  | Google search, Bing, DuckDuckGo, Yandex | results shown |
  | YouTube | front page and watch page open; the video does not play (MSE, branch `feat/mse`) |
  | Instagram, Facebook, X | sign-in pages shown; Reels play |
  | TikTok | plays |
  | WhatsApp Web | sign-in page shown (since the `Gecko/20100101` user agent, 30 Nov); no QR code: it never opens its WebSocket, first error points at the Cache API, which Servo lacks |
  | ChatGPT | its page shown |
  | Gmail, Outlook | signed out: product pages, as in any browser; Google sign-in accepted |
  | Trendyol, Amazon, e-Devlet, Sahibinden, Ekşi Sözlük, Hürriyet, Wikipedia, Reddit, GitHub | shown |
  | Twitch | page shown; live video needs MSE |

- **v0.0.9 published file (Windows)**: SHA-256 matches; `--version` 0.0.9-alpha; self-test
  59/59; WhatsApp Web shows its sign-in page; an MP4 plays with only the bundled GStreamer;
  nothing written to the working folder.

- **v0.0.10 published file (Windows)**: SHA-256 matches; `--version` 0.0.10-alpha; self-test
  60/60; GitHub's repository ZIP downloads through it, whole. (The release's macOS job was
  cancelled by GitHub once; re-run, it published.)

## Not yet (each is in the roadmap)

- **No sandbox on Windows, no site isolation** (Servo). Not for banking yet.
- **Windows CI cannot run the offscreen self-test**: Servo's GL layer needs
  `WGL_NV_DX_interop`, which GPU drivers have and a GPU-less runner does not. Windows
  releases are self-tested on a real machine. ANGLE (v0.0.2) lifts it.
- **YouTube's videos**: YouTube streams through Media Source Extensions, which Servo 0.8
  does not implement. Work in progress on `eon-browser-app` branch `feat/mse` (patches to
  six Servo crates over GStreamer's GstMse). There, YouTube *uses* it — `sourceopen`, two
  SourceBuffers, the whole video appended and parsed — and a one-buffer MSE page plays.
  Not yet: two-buffer playback (YouTube's shape). Found in GstMse 1.26 (1.28 has no MSE
  fixes): (1) it announces the tracks it knows at each init segment and declares
  no-more-pads, so with two buffers one track may never become a stream (a race: a reduced
  page plays in some runs, hangs in others); (2) it signals `updateend` before the
  appended bytes are parsed, so `endOfStream()` right after cuts the rest; (3) once
  started, playback stalls after a fraction of a second. MSE stays off in releases:
  Instagram and TikTok play today through progressive MP4 *because* `MediaSource` is
  absent, and a half-working one would break them. Also found: `isTypeSupported` must
  check decoders, not only GstMse's parser (YouTube chose AV1 and nothing could decode it).
- **Video on Linux and macOS**: the packages must carry GStreamer first (a binary linked to
  it does not start without it). **HLS** (Twitch, live streams) is not in Servo's plugin set.
- **No WebGL**: offscreen it crashed the process; it needs a real-window check and
  libclang 19+ (the Windows build tools' STL refuses clang 18).
- **One line patched in Servo** (v0.0.5, `eon-browser-app/patches/`): hyper's 16 KiB
  limit for an HTTP/2 response's headers made YouTube fail with `client error
  (SendRequest)` (the `h2` crate reset the stream, `REQUEST_HEADER_FIELDS_TOO_LARGE`);
  the limit is now Chrome's 256 KiB. To report upstream (madde 50j) and drop the copy
  when Servo carries it.
- **`Sec-GPC` header not sent**: Servo's embedding API cannot add request headers; the
  script-side `navigator.globalPrivacyControl` is set. Raise upstream.
- **Permission prompts**: everything is refused until the prompt exists.
- **The colour picker** is not drawn yet (a page keeps its current colour). File uploads
  use the system's file dialog since v0.0.11 (`main`). Drop-downs, right-click menus and `alert`/`confirm`/`prompt` are drawn
  in the overlay since v0.0.11 (`main`). The browser's own interface still uses buttons
  where it would have used a drop-down list: Servo draws no popup for the interface view.
- **No CPU limiter** (Opera GX has one): slowing Servo's threads would stall pages rather
  than lighten the browser; the memory limit and sleeping tabs are the levers that work.
- **Extensions**: storage is in memory, no messaging, background pages or pop-ups
  (stage 2); content scripts share the page's world (Servo has no isolated worlds).
- List updates after consent, bookmarks in the interface — v0.0.2. Downloads came in v0.0.10 (`<a download>` not yet).
