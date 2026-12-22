# Embedded browser and UI toolkit for a Rust app that saves nothing

Research for [issue #2](https://github.com/rahmed12/visNycDbUpdater/issues/2). Checked 2026-12-22 against official docs, source code and issue trackers. Nothing here was run or measured. "Unverified" marks claims without a primary source; "Inference" marks conclusions drawn from the sources.

## Short answer

**Prototype CEF (through `cef-rs`) under a native Rust UI first, and keep WebView2 as the fallback.** This is a recommendation, not a stack decision.

- **No option writes literally nothing to disk.** Each has a private mode that keeps cookies, cache and site storage in memory, but the engine still writes support files. The realistic promise is: no Portal or login data on disk, and the leftover folder is deleted when the browser closes.
- **The network rule separates the options.** The map allows connections only to the Portal. WebView2 has an open report of it contacting Microsoft sign-in services with sign-in turned off, and no supported off switch. CEF had a similar request to Google, but its maintainers fixed it.
- **Filling fields does not separate them.** All three engines are Chromium and expose the same DevTools Protocol for reading pages, iframes and custom dropdowns.
- **The price of CEF** is a larger installer, more setup work in Rust, and shipping browser security updates ourselves.

If Microsoft background traffic is acceptable, WebView2 is the simpler choice.

## Comparison

| | CEF + native Rust UI | WebView2 + native Rust UI | Tauri / wry (WebView2) | Electron + Rust core |
|---|---|---|---|---|
| Private mode | Empty `cache_path`, documented as in-memory | `IsInPrivateModeEnabled` | `with_incognito` sets the WebView2 flag | Partition without `persist:` |
| Still written | "Installation-specific data" | User data folder | Same as WebView2 | App data folder (contents unverified) |
| Background traffic | Known Google request fixed; remainder unmeasured | Open Microsoft sign-in reports, no supported off switch | Same as WebView2 | Spellcheck download documented; remainder unmeasured |
| Page control | DevTools Protocol, plus script per frame | DevTools Protocol, plus script per frame | Same, by reaching the raw WebView2 object | DevTools Protocol, plus script per frame |
| Login popups | `OnBeforePopup` | `NewWindowRequested` | New-window handler | `setWindowOpenHandler` |
| Size | 181 MB compressed (minimal build) | Near zero if the shared runtime is used; over 250 MB if pinned | Same as WebView2 | 159 MB zipped |
| Browser updates | Ours to ship | Microsoft's (shared) or ours (pinned) | Same as WebView2 | Ours to ship |
| Rust maturity | Bindings active; Tauri's CEF runtime is alpha | Bindings stable, small project | Mature; side-by-side webviews are behind `unstable` | Main process is Node, not Rust |
| Licence | CEF BSD; `cef` crate Apache-2.0/MIT | Runtime proprietary; `webview2-com` MIT | Apache-2.0/MIT | MIT |

## What reaches the disk

**Chromium, which underlies all of them**

- Chromium's security FAQ says Incognito [does not store new history, cookies or other state in non-volatile storage](https://chromium.googlesource.com/chromium/src/+/refs/heads/main/docs/security/faq.md#TOC-What-are-the-security-and-privacy-guarantees-of-Incognito-mode-).
- Its own containment test keeps an [allow-list of files known to change during Incognito](https://chromium.googlesource.com/chromium/src/+/refs/heads/main/chrome/browser/profiles/incognito_profile_containment_browsertest.cc). It includes `Preferences`, `Local State`, `Network Action Predictor`, `Reporting and NEL`, a GPU shader cache and, on Windows, `databases-off-the-record`. Several entries still await an audit, and the main storage test is currently marked `DISABLED_`. This is Chrome's list; which files an embedded build touches is unverified.
- Large in-page data (blobs) is only paged to disk when the profile is [not off the record](https://chromium.googlesource.com/chromium/src/+/refs/heads/main/content/browser/blob_storage/chrome_blob_storage_context.cc).

**CEF**

- With an empty `cache_path`, browsers run in "incognito mode" with in-memory caches and [no profile-specific data is persisted; installation-specific data still goes to `root_cache_path`](https://github.com/chromiumembedded/cef/blob/master/include/internal/cef_types.h).
- A user reported extra files after version 132. The maintainer [closed it as documented behaviour](https://github.com/chromiumembedded/cef/issues/3872).
- The [General Usage page](https://chromiumembedded.github.io/cef/general_usage) instead says a temporary disk cache is used for some features. The two texts conflict, so this must be tested.

**WebView2**

- [InPrivate mode](https://learn.microsoft.com/en-us/microsoft-edge/webview2/reference/win32/icorewebview2controlleroptions) exists, but the reference does not say what it still writes.
- A request for a true in-memory mode, open since 2023, reports that [InPrivate still creates a profile and persists some files](https://github.com/MicrosoftEdge/WebView2Feedback/issues/3637). A Microsoft contributor called it "fairly low on our backlog".
- Cleanup is supported: [`BrowserProcessExited`](https://learn.microsoft.com/en-us/microsoft-edge/webview2/reference/win32/icorewebview2environment5) fires after all resources, including the user data folder, are released. The folder can then be deleted.
- Crashes produce [minidumps that are sent to Microsoft](https://learn.microsoft.com/en-us/microsoft-edge/webview2/concepts/data-privacy) unless custom crash reporting is enabled. That setting stops the upload; the dump file still has to be deleted.
- General autofill [saves typed information by default](https://learn.microsoft.com/en-us/microsoft-edge/webview2/reference/win32/icorewebview2settings4), so it should be turned off.

**wry**

- Its Windows code sets the InPrivate flag, but if the runtime lacks the needed interface it [silently creates a normal, non-private webview](https://github.com/tauri-apps/wry/blob/dev/src/webview2/mod.rs). The app would have to check the profile's private flag and refuse to continue.

**Electron**

- A partition without `persist:` [uses an in-memory session](https://github.com/electron/electron/blob/main/docs/api/session.md). `sessionData` still defaults to [a folder in the user's app data](https://github.com/electron/electron/blob/main/docs/api/app.md) that can hold network state and compiled shaders. What an in-memory session leaves there is unverified.

**For every option (inference)**

- Use a new random folder per patient, delete it once the browser exits, and delete any leftovers at the next start in case of a crash.
- Block downloads, printing and password saving.
- Page memory belongs to the browser's processes. Our memory locking and wiping cannot cover it.

## Background network traffic

**WebView2**

- [WebView2Feedback #5760](https://github.com/MicrosoftEdge/WebView2Feedback/issues/5760), opened October 2026 and still open, reports connections to Microsoft sign-in and Office hosts with single sign-on left off. Three separate developers report it, two of them using Rust or Tauri.
- They report that a dead proxy, Chromium's DNS rules and the background-networking switches did not stop it. Undocumented feature switches worked on some runtime versions and failed on later ones. There was no Microsoft reply when checked.
- These are user reports, not confirmed by Microsoft. They describe sign-in traffic, not page content being sent.
- Microsoft says required diagnostic data is [collected regardless of the Windows setting](https://learn.microsoft.com/en-us/microsoft-edge/webview2/concepts/data-privacy), and that production apps [should not use browser flags](https://learn.microsoft.com/en-us/microsoft-edge/webview2/concepts/webview-features-flags).
- SmartScreen can be turned off through a [supported setting](https://learn.microsoft.com/en-us/microsoft-edge/webview2/reference/win32/icorewebview2settings8).

**CEF**

- [CEF #4276](https://github.com/chromiumembedded/cef/issues/4276) reported a request to a Google accounts address about half a second after start, even with no page open. It was [fixed on 2026-09-29](https://github.com/chromiumembedded/cef/commit/ff57d4eae16d36457895f2de115a71d502e85a08); the 156 and 158 release branches contain the fix.
- Chromium has switches to [disable background networking and component updates](https://chromium.googlesource.com/chromium/src/+/refs/heads/main/chrome/common/chrome_switches.h). The first is described as being for performance testing, not as a privacy guarantee.
- Whether any other request remains is unverified.

**Electron**

- By default it [downloads spellcheck dictionaries from a Chromium CDN](https://github.com/electron/electron/blob/main/docs/api/session.md); this can be disabled. Other traffic is unverified.

**Enforcement (inference).** An allow-list inside the browser is not enough proof for any option. A Windows Firewall or packet-level audit of the app's whole process tree should be part of the pass mark. The allow-list also has to include any separate login host the Portal uses.

## Reading and filling fields

All three engines accept DevTools Protocol commands inside the app. None needs an open debugging port, which should stay closed.

- **CEF:** [`SendDevToolsMessage` and `ExecuteDevToolsMethod`](https://github.com/chromiumembedded/cef/blob/master/include/cef_browser.h) work without a remote-debugging session. Scripts can also run [per frame](https://github.com/chromiumembedded/cef/blob/master/include/cef_frame.h).
- **WebView2:** [`CallDevToolsProtocolMethodForSession`](https://learn.microsoft.com/en-us/microsoft-edge/webview2/reference/win32/icorewebview2_11) covers iframes from another origin, which are separate targets.
- **Electron:** [`debugger.sendCommand`](https://github.com/electron/electron/blob/main/docs/api/debugger.md) also takes a session ID.

| Need | Approach |
|---|---|
| Find questions and labels | [Accessibility tree](https://chromedevtools.github.io/devtools-protocol/tot/Accessibility/#method-getFullAXTree) per frame, plus the [DOM with `pierce`](https://chromedevtools.github.io/devtools-protocol/tot/DOM/#method-getDocument) for shadow roots and iframes |
| Iframes from another origin | [`Target.setAutoAttach`](https://chromedevtools.github.io/devtools-protocol/tot/Target/#method-setAutoAttach) with `flatten`, applied recursively |
| Text fields | Focus, then [`Input.insertText`](https://chromedevtools.github.io/devtools-protocol/tot/Input/#method-insertText) |
| Native dropdowns | Set the value by script and fire the page's change events (inference) |
| Custom dropdowns | Click to open, re-read the page, click the matching option (inference) |
| Every field | Read the value back and report a mismatch (inference) |

Two cautions:

- Some of these commands, including `insertText` and `getFullAXTree`, are marked experimental. Pinning the browser version, which CEF does by nature, protects against changes.
- Events made by page script have [`isTrusted` set to false](https://dom.spec.whatwg.org/#dom-event-istrusted), and a site can ignore them. Protocol-level input is the safer default. How the real Portal behaves is unknown.

CEF's DevTools code passes messages [straight to Chromium's agent](https://github.com/chromiumembedded/cef/blob/master/libcef/browser/devtools/devtools_controller.cc), so flat iframe sessions should work. The header does not document `sessionId`, so treat this as unverified until prototyped.

## Login popups

A login popup must share the first page's session and keep its link to the opener.

- **CEF:** [`OnBeforePopup`](https://github.com/chromiumembedded/cef/blob/master/include/cef_life_span_handler.h) can allow, block or re-parent the popup. The default is a popup window.
- **WebView2:** [`put_NewWindow`](https://learn.microsoft.com/en-us/microsoft-edge/webview2/reference/win32/icorewebview2newwindowrequestedeventargs) keeps the opener link. The new view must use the same environment and profile and must not have navigated before.
- **wry:** exposes [allow, create or deny](https://github.com/tauri-apps/wry/blob/dev/src/lib.rs). The created view must use the opener's environment.
- **Electron:** [`setWindowOpenHandler`](https://github.com/electron/electron/blob/main/docs/api/web-contents.md).

## Size, maturity and licence

**CEF**

- Build 158.0.7 for 64-bit Windows is 181 MB compressed in its minimal form ([build index](https://cef-builds.spotifycdn.com/index.html)). Installed size was not measured.
- CEF is [BSD-licensed, and apps are told to keep it up to date](https://github.com/chromiumembedded/cef/blob/master/README.md) because Chromium flaws are likely to affect it. The normal stable channel gets [about two weeks of broad fixes](https://chromiumembedded.github.io/cef/branches_and_building); extended gets about eight.
- [`cef-rs`](https://github.com/tauri-apps/cef-rs) is maintained under the Tauri organisation and released 158.1.1 on 2026-12-12. Open issues include [string-list](https://github.com/tauri-apps/cef-rs/issues/517) and [empty-string](https://github.com/tauri-apps/cef-rs/issues/507) bugs in the bindings.
- On Windows, keeping the browser sandbox means [building the app as a DLL started by CEF's `bootstrap.exe`](https://github.com/chromiumembedded/cef/blob/master/docs/sandbox_setup.md). The `cef-rs` [bundling tool supports this](https://github.com/tauri-apps/cef-rs/blob/dev/README.md).
- [No CEF calls are allowed after `CefShutdown`](https://github.com/chromiumembedded/cef/blob/master/include/cef_app.h). "New patient" would therefore either relaunch the app or run the browser in a helper process. Relaunching is simpler and also clears our own memory (inference).

**WebView2**

- The shared runtime is [preinstalled on Windows 11 and pushed to eligible Windows 10 devices](https://learn.microsoft.com/en-us/microsoft-edge/webview2/concepts/evergreen-vs-fixed-version), and updates itself. A pinned copy is [over 250 MB](https://learn.microsoft.com/en-us/microsoft-edge/webview2/concepts/distribution).
- [`webview2-com`](https://github.com/wravery/webview2-rs) is MIT and last released in March 2026.

**Tauri**

- Two webviews in one window [require the `unstable` feature](https://github.com/tauri-apps/tauri/blob/dev/crates/tauri/src/webview/mod.rs).
- Tauri 3 has a [CEF runtime](https://github.com/tauri-apps/tauri/tree/v3/crates/tauri-runtime-cef), at 3.0.0-alpha.8. It is worth another look once stable.

**Electron**

- Version 45.8.2 for 64-bit Windows is [159 MB zipped](https://github.com/electron/electron/releases/tag/v45.8.2), [MIT-licensed](https://github.com/electron/electron/blob/main/LICENSE), and only the [latest three major versions are supported](https://github.com/electron/electron/blob/main/docs/tutorial/electron-timelines.md).
- It gives the reference layout most directly, but Rust becomes a secondary part, and Intake Form data shown in the chat also passes through JavaScript memory (inference).

## UI toolkit

The browser sits in its own native window beside the chat, so the toolkit choice is mostly about looks and effort.

| Toolkit | For | Against |
|---|---|---|
| [GPUI](https://github.com/zed-industries/gpui) with [GPUI Kit](https://github.com/longbridge/gpui-kit) | Closest to the Arke look; Apache-2.0; ready-made components and Markdown | GPUI is pre-1.0 and warns of breaking changes |
| [Slint](https://github.com/slint-ui/slint/blob/master/LICENSE.md) | Past 1.0 | GPL, royalty-free with disclosure, or paid |
| [egui](https://github.com/emilk/egui) | MIT/Apache-2.0; simple | Plainer look (opinion) |
| HTML chat in Tauri or a second CEF view | Easiest styling | Puts patient answers in a second browser's memory |

**Suggestion: GPUI with GPUI Kit**, since the desired look comes from it, with egui as the low-risk fallback.

- GPUI Kit's [webview add-on](https://github.com/longbridge/gpui-kit/tree/main/crates/webview) is experimental and uses wry, so it helps only with WebView2. On Windows the page covers any GPUI menu or dialog that overlaps it. A native CEF window should behave the same way (inference), so menus and dialogs must stay on the chat side.
- No published example of CEF inside GPUI was found. CEF can run its [message loop on its own thread on Windows](https://github.com/chromiumembedded/cef/blob/master/include/internal/cef_types.h), which should avoid a clash with the toolkit's loop (inference).

## Open risks

1. **CEF inside GPUI is unproven.** Focus, resizing, screen scaling and shutdown need a prototype.
2. **CEF may still make other background requests.** Only one was found and fixed; the rest is unmeasured.
3. **Leftover files are unmeasured** for every option.
4. **Security updates become our job** with CEF, Electron or a pinned WebView2.
5. **Real Portal behaviour is unknown:** login method, iframes, popups, and whether it accepts an embedded browser.

## Suggested prototype check

Build a small window with a CEF page beside a GPUI chat panel, pointed at the mock portal, and confirm:

1. Log in through a popup, and fill text, native dropdown, custom dropdown and cross-origin iframe fields.
2. Search every file written during the session for a marker typed into the page and for the login cookie. Expect no hits.
3. Record all connections from the process tree for 10 minutes. Expect only the mock portal.
4. Press "New patient", then confirm the browser processes and folder are gone. Repeat after a forced crash.

Run checks 2 and 3 against WebView2 as well. If CEF fails check 1 or 3, WebView2 is the fallback, with its Microsoft traffic disclosed.
