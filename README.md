# QtWebEngine extension patches

Thirty-four patches to QtWebEngine. Fourteen let it host a password manager's Chromium extension,
two add API that Omaweb's content blocking and certificate view ask for, one restores a trace macro
that slowed every page, one keeps an offscreen document from crashing the engine as it selects text,
one keeps the content scripts any extension registers across a restart, one keeps a profile from
crashing as it is deleted with an extension's message still waiting, one draws a favicon again when
the colour scheme changes, one shows a page's SVG icon rather than a raster one beside it, one lets
a page hear what its passkeys can reach in a build without Bluetooth, one answers a push
subscription the same in a window that keeps nothing, one lets a page write to the clipboard during
a click without a question, one gives every page Chrome's `chrome.app`, `chrome.csi` and
`chrome.loadTimes`, one lets the engine link without X11, one gives the application a debugging
session of one page that cannot reach any other, one lets it say which tab the reader selected, one
draws a darkened page by the role each colour plays, one keeps a page's own scripts in the first
document after a navigation to another site, one keeps a page's renderer alive when it replaces a
style sheet whose rules it has read only in part, one lets the application set the colour scheme its
pages are told, and one tests that a resource an extension serves under a dynamic URL stays out of
reach at its fixed one. Base is the released `qtwebengine-everywhere-src-6.140.1` tarball.

Built for [omaweb#344](https://github.com/villekivela/omaweb/issues/344), which asks whether Omaweb
can host Bitwarden and 1Password. The findings live in `docs/research/password-manager-extensions.md`
in that repository.

Nine of the thirty-four are ordinary bug fixes headed for Gerrit, and 0027 is Qt's own change. The
rest wait on one question to Qt, in `upstream/QTBUG-draft.md`. If Qt takes the work, this repository
is deleted rather than maintained.

## Running it

```sh
scripts/refresh.sh 6.140.1    # fetch, unpack, apply the series, configure
<tree>/build.sh               # hours
scripts/verify.sh <tree>      # tests, twice
scripts/package-locally.sh 6.140.1  # package here, sign here
```

x86_64 is built with clang, LLD and ThinLTO and Chrome's PGO profile, aarch64 with GCC.
`build-inside.sh`, which the local and rented builds run, takes that default from
`scripts/engine-toolchain.sh`. `refresh.sh` run by hand configures Qt's own choice, GCC, unless
`OMAWEB_ENGINE_TOOLCHAIN=clang` is set. `toolchain/README.md` says why and how.

`PROCESS.md` has the rest, including what to do when a patch conflicts and what a Chromium bump
costs.

## The series

**0001, keep ExtensionPrefs valid when the PrefService is rebuilt.** Changing a profile's storage
path replaces the pref service. Qt replaces the `ExtensionPrefs` instance too, while other keyed
services keep the pointer they cached, and `setExtensionEnabled` then crashes. _A bug fix with a
test. Submit as is._

**0002, offer the tabs, windows, permissions and event namespaces.** Compiles Chrome's schemas with
the unimplemented functions marked `nocompile`, and implements the read side of `tabs` and `windows`
on a tab registry behind an embedder delegate. _A feature. Needs public API first, see below._

**0003, offer the scripting namespace.** Chrome's `scripting_api.cc` compiles with two include paths
changed. It reaches a tab through the delegate from 0002. _Follows 0002._

**0004, connect an extension to a native messaging host.** Chrome's host manifest parser, process
launcher and port dispatcher, with the manifest looked up through QtWebEngine path keys. _Follows
0002._

**0005, let an extension ask the application to open a page.** `tabs.create` and `windows.create`
arrive where a page's own `window.open()` arrives, so the application decides what opening a page
means. Bitwarden reaches this when its popup asks to open in a window of its own, which is how it
shows its settings: it has no options page, only routes inside the popup document. _Follows 0002._

**0006, test the order a reader actually takes.** The browser is open, a page is up, and then an
extension is turned on. Every earlier case loads an extension into a profile running nothing. _Tests
only._

**0007, answer webNavigation.getFrame and getAllFrames.** A password manager's worker registers its
listener inside asynchronous set-up, so the first page's message is dropped, in Chrome as here; the
worker then reaches back into every frame of every open tab, and that needs `getAllFrames`. Answered
off the tab registry and the frame's own state, without Chrome's tab-strip observer. The events stay
declared and unraised. _Follows 0002._

**0008, keep a running extension working when its path is loaded again.** Loading a loaded path sent
the extension round as a reload, which disabled it and handed the reload to an empty delegate: the
worker went and never came back. _A bug fix with a test. Submit as is._

**0009, offer the notifications namespace.** 1Password registers `notifications.onClicked` at the top
level of its worker, so without the namespace the worker throws on its first line and never starts.
A notification goes to the application the way a page's does, and the reader's answer comes back as
`onClicked` and `onClosed`. _A feature. Follows 0002._

**0010, answer every function the schemas declare.** A function a schema declares and nothing
registers throws where the extension called it, so twenty-one of them did. `action` and
`contextMenus` keep what an extension asks the chrome to show and answer with it; `commands.getAll`
reports the manifest's. _A feature. Follows 0002._

**0011, look up a trace category at compile time again.** Qt's copy of Perfetto drops the
`constexpr` variable that forces a trace point's category index to be computed while compiling, so
clang left the lookup to run on every call: a string search through 275 categories, with tracing
off, behind every `TRACE_EVENT`. Blink puts one on each canvas 2D call, and Speedometer 3.1 in a
bare `WebEngineView` went from 25.5 to 33.9. The header is Chromium 140's, unchanged. See
[omaweb#355](https://github.com/villekivela/omaweb/issues/355). _A bug fix, for
[QTBUG-149450](https://qt-project.atlassian.net/browse/QTBUG-149450). The Windows build needs a
form MSVC accepts._

**0012, let a request interceptor ask for the host's DNS aliases.** A tracker served from a
subdomain of the page's own site, with a CNAME pointing at the tracker's real host, never shows the
tracker's name to an interceptor. `QWebEngineUrlRequestInfo::requestDnsAliases()` asks for them:
the host is resolved through the profile's own network context and host cache, and the interceptor
is called once more with `dnsAliases()`, the names in the host's CNAME chain. No lookup is made for a main-frame
navigation, an IP address, or behind a proxy, and a profile remembers each host's answer for a
minute, so a page's later requests to that host wait for nothing. Qt runs Chromium's own DNS client
only under secure DNS, so that is where the whole chain comes back; through the system resolver the
lookup asks for the canonical name and gets the chain's last name only.
`scripts/check-real-dns.sh <tree>` asks real public hosts under both modes, which the gate cannot
because it has no DNS server and no internet. This is the one patch that is not about extensions,
and Omaweb's content blocking is what asks. See
[omaweb#354](https://github.com/villekivela/omaweb/issues/354) and ADR 0050. _A feature with tests,
written as Qt API. Propose it as one._

**0013, report the certificate chain a page arrived over.** A certificate failure carries the chain
it was raised for, and a page whose certificate verified raises nothing, so an application has no
way to show the reader the certificate of the page on show. `QWebEngineLoadingInfo::certificateChain()`
returns it for a finished main-frame load: the chain Chromium's verifier built, from the server's
certificate to the trust anchor, taken from the navigation's SSL info as the response headers are.
A load that made no TLS connection carries none. See
[omaweb#325](https://github.com/villekivela/omaweb/issues/325) and ADR 0054. _A feature with tests,
written as Qt API. Propose it as one._

**0014, report where a window is, as the application says.** `chrome.windows` answered with one
window carrying no `left`, `top`, `width` or `height`, and Chrome always reports all four. Bitwarden
places its passkey prompt at `window.left + window.width - popupWidth - 15`, which without them is
`NaN`, and the schema refuses the `windows.create` that follows. Only the application knows where
the window holding a page is, so `QWebEngineExtensionManager::setWindowGeometryProvider` lets it
say: the engine calls it with the page the call came from, or with null for a worker's call, and
puts the answer in every window it reports, `windows.create`'s and populated ones included. Without
a provider the window is at `0, 0` with the size of the asking view. See
[omaweb#684](https://github.com/villekivela/omaweb/issues/684) and ADR 0064. _Part of the tab model
the open question below is about. Propose it with 0002._

**0015, keep registered content scripts across a restart.** A content script an extension registers
with `chrome.scripting` persists across sessions unless it says otherwise, and every one was gone
after a restart, because `ExtensionSystemQt` had no store to keep them in. A regular profile now has
Chrome's, under `Extension Scripts` in its storage path. An off-the-record profile has none, and its
loader refuses an extension anyway. A navigation to a page an enabled extension's scripts are for
waits until they are read, as Chrome's `UserScriptListener` makes it, which Qt's tree does not
carry. Kept scripts count only for an extension with the `scripting` or `userScripts` permission, as
the manager reads them only then, so a tab restored as the extension is turned on runs them on its
first load. Loading a version other than the one loaded last is an update, and forgets what the old
version registered, as Chrome's install does. Uninstalling now tells the registry's observers, as
Chrome's registrar does, so the store forgets what an uninstalled extension registered, the patterns
kept for it are cleared, and the extension's service worker registration is deleted too; unloading
keeps both, as disabling does in Chrome. Kept scripts live in two stores, the scripts in the LevelDB
and their patterns in the extension's prefs, which are written in batches, so a crash between the
two writes loses them, as in Chrome. Prefs are written in the background and read as a profile is
made, so a profile made again on the same path, as the tests restart one, could read them before the
last write and start without the patterns, and the scripts it kept were never read. A profile now
waits for that write when it is deleted or set up on another path. The patch also fixes Chromium's
`updateContentScripts`, which turned a persistent script into a session one whenever the update left
`persistAcrossSessions` out, because it looked the old value up in a set it had not filled yet.
Chromium's `main` has the same code. See [omaweb#686](https://github.com/villekivela/omaweb/issues/686).
_Follows 0003. Report the update bug to Chromium._

**0016, tell an extension the window it opened closed.** `windows.create` answered with the one id
every window call reports, so the page an extension opened had no id of its own, and the series
raised none of the `tabs` and `windows` events it declares. Bitwarden ends a passkey request, and
lets the site fall back, when its prompt's window is removed, so a reader who closed the prompt
waited out the site's timeout. Now that page is a window of its own, holding one tab, under an id
unique for the session. `windows` and `tabs`, `tabs.query` included, report it in that window, so
an extension finds its prompt by address and removes it, as Bitwarden does. When its `WebContents`
goes, however it went, every extension listening hears `tabs.onRemoved` and then
`windows.onRemoved`, as in Chrome, and a stopped worker is woken to hear them. `windows.remove` and
`tabs.remove` close such a page the way its own `window.close()` does, and refuse the browser's
window and the reader's tabs. The engine cannot see where the application shows the page, so 0019
lets the application say when it shows one as a tab. See
[omaweb#687](https://github.com/villekivela/omaweb/issues/687). _Part of the tab model the open
question below is about. Propose it with 0002._

**0017, let a profile go while a message waits for a worker.** A message to an extension's worker
waits in the worker's task queue until the worker is registered and started for it, and every
message does, because the start is a round trip even for a running worker. Deleting the profile in
that wait crashed the application on a `CHECK`: the queue drops its messages as the profile's
services are deleted, and each message's port then asked `ExtensionsBrowserClientQt::IsValidContext`
whether to report to `MessageTracker`. That answered true for any pointer, so the port looked a
service up on a destroyed context. Chrome answers from its `ProfileManager`, which a profile leaves
before it is destroyed. Now `ProfileQt` keeps the set of profiles whose destruction has not begun
and leaves it first, and `IsValidContext` answers from that set without following the pointer. It is
what made 0009's `theReadersAnswerToANotificationReachesTheExtension` crash in about one run in
fifteen alone and one full-suite run in thirty: its last poll leaves a message waiting. See
[omaweb#696](https://github.com/villekivela/omaweb/issues/696). _A bug fix with a test. Submit as
is._

**0018, draw a favicon again when the colour scheme changes.** An SVG favicon can follow
`prefers-color-scheme`, as chatgpt.com's does, and the engine draws it under the scheme the page is
told. The application's scheme changing left every page on show with the earlier drawing. The web
theme took the new scheme and nothing told the pages, so the one `QStyleHints` connection, now made
once rather than per page, calls `NotifyOnNativeThemeUpdated` when the scheme changes. The favicon
driver then marks the page's icon out of date, as a reload does, and draws it again, and the
profile's favicon service marks every drawing it keeps out of date, so a page not on show draws its
icon afresh on its next visit. Both act on every notice rather than keeping a scheme of their own,
which the first page and profile of a run would take from Chromium's default. The driver also
updated the page and the view only when an icon's address changed, so a new drawing at the same
address was dropped. It now reports a drawing whose pixels differ as cleared and then as the address
again, the address on the next turn of the event loop, because the Quick view reads its icon
property a turn after it is told. See [omaweb#700](https://github.com/villekivela/omaweb/issues/700).
_A bug fix with tests. Submit as is._

**0019, let the application say a page is a tab.** A page an extension opened with `windows.create`
is a window of its own from 0016 on, and an application may show it as one of the reader's tabs
instead, as Omaweb does with Glance off or when the reader keeps a Glance. The extension then held a
window the reader could not see, could close the reader's tab with `tabs.remove`, and did not find
the page among the browser window's tabs. `QWebEngineExtensionManager::setPageIsTab` takes the
`QWebEnginePage` or `WebEngineView`, and is invokable from QML. The page leaves its window for the
browser's: `tabs.query` lists it there, `windows.get` no longer answers for the window, and
`tabs.remove` refuses it as it refuses every tab the application keeps. The extension hears no
`windows.onRemoved` or `tabs.onRemoved`, then or when the page closes, because Bitwarden abandons a
passkey request when its prompt's window goes and the prompt is still open. Said while the
application is being handed the page, before `windows.create` answers, the page is never a window:
the call answers with the browser's window. The mark lives on the `WebContents`, so an extension's
own page shown as a tab is listed as one, where the delegate leaves every other extension page out.
See [omaweb#694](https://github.com/villekivela/omaweb/issues/694). _Part of the tab model the open
question below is about: the first thing the application says about which pages are tabs. Propose
it with 0002._

**0020, rank a page's SVG icon above its raster ones.** chatgpt.com declares a black ICO for any size
ahead of an SVG that follows `prefers-color-scheme`, so 0018 had nothing to redraw: the tab showed
the ICO. Chromium's `FaviconHandler` ranks an icon declared for any size, or for none, at 1 before
fetching it, scores an SVG's one drawing, made at the largest size wanted, below 1 against the 16
and 32 pixels a tab wants, and goes on to a raster with exact frames, which scores 1. Chromium's
main branch ranks the same way. The handler for small icons now tries a page's SVG icons first and
scores a drawn SVG at 1, so it stops there; an SVG that cannot be fetched leaves the raster. A
candidate carries no type from its `<link>`, so an SVG is known by its address: a path ending in
`.svg`, or a `data:` URL of `image/svg+xml`. Nothing a page can see changes. See
[omaweb#700](https://github.com/villekivela/omaweb/issues/700). _A behaviour change with tests,
where upstream may prefer the `<link>` type carried through Blink. Propose it with that question._

**0021, say there is no Bluetooth LE in a build without BlueZ.** The engine is built with
`use_bluez=false`, so `BluetoothAdapter::CreateAdapter()` is Chromium's stub and makes no adapter,
and Qt's `BluetoothAdapterFactory::GetAdapter()` drops its callers' callbacks when there is none.
`PublicKeyCredential.getClientCapabilities()` waits on every capability it reports, the hybrid
transport among them, and the hybrid transport asks for the adapter, so the promise never settled.
Chromium 152 on the same machine answers at once; no Chromium 140 was at hand, and 140's
`GetClientCapabilities` waits on the same five checks. `IsLowEnergySupported()` now says false on
Linux built without BlueZ, so the hybrid transport is reported unavailable without asking for an
adapter, and the security key request and digital credentials stop asking for one too. A page hears
what the engine reaches: no phone over hybrid transport and no platform authenticator, with
conditional mediation reported available, as Chromium on Linux reports it. See
[omaweb#711](https://github.com/villekivela/omaweb/issues/711). _A bug fix for Qt's build without
BlueZ, headed for Gerrit._

**0022, answer a push subscription alike in a window that keeps nothing.** The engine has no push
service unless the application switches one on, and Omaweb never does. Where there is none,
`PushMessagingManager::Register` rejects with `SERVICE_NOT_AVAILABLE` at once, except in an
off-the-record profile: there Chromium hides the missing service by asking for the notifications
permission and rejecting with `INCOGNITO_PERMISSION_DENIED` whatever the answer. An application that
asks its reader gets a question that leads nowhere, and a site tells the two profiles apart.
`Register` now answers `SERVICE_NOT_AVAILABLE` in every profile, and the request, its callback and
the console message are gone. `Notification.requestPermission()` does not pass through it and is
unchanged. See [omaweb#421](https://github.com/villekivela/omaweb/issues/421). _A behaviour change
that drops Chromium's incognito disguise, which only means something where a push service exists._

**0023, grant a sanitized clipboard write during a gesture.** Blink asks for
`CLIPBOARD_SANITIZED_WRITE` only when a page writes text or a known image format during a click or a
key press, and Chrome grants it by default. Qt granted it only with `JavascriptCanAccessClipboard`
on, which also lets `document.execCommand("copy")` write with no gesture at all, and otherwise
reported it as `ClipboardReadWrite`, the same type as a read, so an application asked about every
copy button. `getStatusFromSettings` now grants it whatever the settings say, for the request and
for `navigator.permissions.query`. A read, and a write without a gesture or in a format Chrome
cannot sanitize, is still `CLIPBOARD_READ_WRITE` and still asks. See
[omaweb#745](https://github.com/villekivela/omaweb/issues/745). _A behaviour change to Chrome's
answer._

**0024, answer an extension's clipboardRead and clipboardWrite.** Blink asks the frame's content
settings client before the asynchronous clipboard requests a permission and before
`document.execCommand` reads or writes, and Qt's `ContentSettingsObserverQt` answered no. It now
answers from the extension context of the script running, as Chrome's
`ChromeContentSettingsAgentDelegate` does: `clipboardRead` reads, and `clipboardWrite` or a
privileged extension page other than a service worker writes. A password manager's offscreen
document copies with no gesture and no view to ask from, so the answer has to come from the
renderer. See [omaweb#745](https://github.com/villekivela/omaweb/issues/745). _Part of the extension
runtime the open question below is about. Propose it with 0002._

**0025, let an offscreen document select text.** A password manager copies from its offscreen
document by selecting the password in a text area. The document's view has no delegate, as
QTBUG-151304 found, and the text input state, selection and focused node changes the selection
reports each reached for it, so the first such copy took the browser down. Each now returns first
when there is no delegate. Stock QtWebEngine 6.11.2 crashes the same way. See
[omaweb#745](https://github.com/villekivela/omaweb/issues/745). _A bug fix with a test. Submit as
is._

**0026, give every page chrome.app, chrome.csi and chrome.loadTimes.** Chrome's renderer defines the
three on every page, and Google's sign-in turns away a Chrome-like browser without `chrome.app`
(`rrk=46`). A script can define a stand-in, but a page reads a function's source and finds plain
JavaScript where Chrome's reads `[native code]`. The extension bindings system already offers the
`app` namespace to every web page (`kWebAvailableFeatures`), so the patch copies Chrome's `app.json`
into QtWebEngine's uncompiled schemas, gives it Chrome's feature less the blocklist of Google's own
extensions, and registers Chrome's `AppHooksDelegate`, which answers every function in the renderer.
`installState()` asks the browser, where `ExtensionFrameHost` answered with an empty string;
QtWebEngine installs no hosted app, so it now answers `not_installed`, as Chrome does for such a
page. `chrome.csi` and `chrome.loadTimes` are Chrome's v8 extension, registered when the render
thread starts, as `ChromeContentRendererClient` does. See
[omaweb#766](https://github.com/villekivela/omaweb/issues/766). _A behaviour change to Chrome's
answer. Propose it with the extension runtime, since `chrome.app` needs its bindings._

**0027, link without X11 where Qt has GLX.** The engine failed to link where `webengine_ozone_x11`
is off and Qt's `xcb_glx_plugin` is on, as both of Omaweb's builds are: `GbmBufferFactory` asked for
the GLX helper, which is compiled only with ozone X11. Qt fixed it in qtwebengine `ca137f50e`, on
`dev` and picked to 6.12 but not to the 6.140.0 or 6.140.1 release, and 0027 is that change
backported with its Change-Id. It was found building 6.140.0-rc for aarch64, and x86_64 links the
same way ([omaweb#484](https://github.com/villekivela/omaweb/issues/484)). _Qt's change. It drops
when the series moves to an engine that carries it._

**0028, give a page an untrusted debugging session.** The remote debugging server is the one way an
application speaks the DevTools protocol, and it serves every page of every profile, Private ones
included, to anything that connects to its port. `QWebEngineDevToolsSession` attaches to one page
by the `devToolsId` that `QWebEnginePage` and `WebEngineView` already report, and carries protocol
JSON both ways. Its `DevToolsAgentHostClient` says it is not trusted, so Chromium refuses it
`Target.getTargets`, `setDiscoverTargets`, `createTarget`, `attachToTarget` and
`attachToBrowserTarget`: it cannot list, open or reach another page or the browser. Its only other
targets are the children `Target.setAutoAttach` brings, which are a cross-site frame, a dedicated
worker, and a service worker whose scope holds one of the page's frames. That worker serves the
profile's other pages of its scope too. An untrusted session cannot detach a child, so an
application that wants fewer passes `setAutoAttach` a filter, as Omaweb does to take frames alone.
It may not read or write local files. An id that is not a page's own is refused at attach, and a
slot on `detached` may delete the session. Omaweb reads an Agent tab's network through it
([omaweb#373](https://github.com/villekivela/omaweb/issues/373)). _New API, general rather than
Omaweb's. Propose it as is._

**0029, let the application say which tab the reader selected.** `tabs.query({ active: true })`
answered the last page on show in the profile, the one guess the engine could make. A split shows
two pages at once, and so do two windows, and the reader is using one of them: Bitwarden asked for
the active tab after the reader moved to the other page, and suggested a login for the page they
had left. `QWebEngineExtensionManager::setSelectedPage` takes the `QWebEnginePage` or
`WebEngineView`, and is invokable from QML. That page is the browser window's active tab, to
`tabs.query` and in every tab an extension is told about, until the application selects another,
passes `nullptr`, or deletes the page. The manager holds the page by a `QPointer` and finds its
`WebContents` on each question, so a page selected before it first loads is found once it has. A
page that is not one of the browser window's tabs is never answered, and without a selected page
the page on show answers as before. See [omaweb#961](https://github.com/villekivela/omaweb/issues/961).
_Part of the tab model the open question below is about: the application says which page is
active. Propose it with 0002._

**0030, draw a darkened page by the role each colour plays.** Forced dark mode inverted the
lightness of every colour it chose to change, so a darkened page looked inverted rather than drawn
dark: a background above a brightness of 205 was inverted and one at or below it kept, so `#d0d0d0`
turned dark beside a `#cccccc` that stayed light, and white became `#121212` whatever the
application looked like. Blink already gives each colour's role to the filter. A fifth inversion
algorithm, `InversionAlgorithm=4` in `--dark-mode-settings`, maps each colour by that role with Dark
Reader's colour functions, which are MIT licensed: a background, selection or gradient stop toward a
ground colour, text and list markers toward a text colour, a border onto a mid to dark range. SVG
fills, strokes and text share one role, so a light SVG colour takes the background mapping and a
dark one the text mapping; under the background mapping alone, Wikipedia's dark wordmark went dark
on the dark ground. Every background is mapped, with no threshold, and a dark one stays dark. Text
is held at 4.5:1 against its own background, or the ground where it has none. The filter's inverted
colour cache is keyed on colour and role. Images keep the classifier and the inversion they had. The
two colours are each page's: `QWebEngineSettings::setForceDarkModeGroundColor` and
`setForceDarkModeTextColor`, and `forceDarkModeGroundColor` and `forceDarkModeTextColor` on
`WebEngineSettings` in Qt Quick, reach Blink's settings through `WebPreferences`, and a change
repaints a page already showing, with no reload. Unset, they are Dark Reader's `#181a1b` and
`#e8e6e3`. The other algorithms ignore them. Omaweb draws darkened pages in its Browser theme's
colours with it ([omaweb#975](https://github.com/villekivela/omaweb/issues/975)). _New API and a new
algorithm, general rather than Omaweb's. Propose it as is._

**0031, keep a page's scripts across a cross-site navigation.** A renderer keeps the data of its
user scripts once per process, by script id, and dropped a script's data when a main frame holding
it was cleared or went. A navigation to another site commits in a new main frame, made while the one
it replaces is still there, and both hold the page's scripts by the same ids. Where the two share a
renderer process, the old frame going took the new frame's script data with it, so the first
document after a link to another site, or after Back or Forward across sites, ran none of the page's
own scripts: `QWebEnginePage::scripts()` and `WebEngineView.userScripts`. Profile-wide scripts were
not affected, and a reload ran the page's scripts again. A script's data now goes only once neither
the profile nor any main frame in the process holds it, so a script a page removes still goes from
its subframes. This is QTBUG-62898, fixed in 5.9.2, come back. See
[omaweb#988](https://github.com/villekivela/omaweb/issues/988). _A bug fix with a test. Submit as
is._

**0032, keep the renderer alive when a sheet with unread rules is replaced.** A style sheet keeps a
CSSOM wrapper for each rule a script has read, and an empty slot for each rule it has not.
Replacing the sheet's text detaches the wrappers, and since Qt's backport of Chromium
`458bc999e859` for CVE-2026-11076 it did so without looking for the empty slots, so the renderer
died on the first one. Reading one of two rules and calling `replaceSync()` was enough, from any
page. This is Chromium `b22873295b4f` (crbug.com/505257136), the fix upstream made two weeks after
the change the backport brought in, with its unit test. See
[omaweb#994](https://github.com/villekivela/omaweb/issues/994). _Chromium's own fix, missing from
Qt's 140-based branch. Report it to Qt for a backport._

**0033, let the application set the colour scheme pages read.** A page was told the colour scheme
`QStyleHints::colorScheme()` reports, which is the platform theme's answer, read again for every
page the engine makes. A platform theme may not take `QStyleHints::setColorScheme()`: Qt's base
theme drops it, and so does `qtengine`, which Omarchy 4.6 sets for every Qt application, so an
application drawn dark could not tell its pages so and each was told light.
`QWebEngineSettings::setPreferredColorScheme()` and `WebEngineSettings.preferredColorScheme` set
the scheme a page is told: what `prefers-color-scheme` matches, which side a `light dark` page is
drawn in, and its root scrollbar's. A page's settings take their profile's, and
`Qt::ColorScheme::Unknown` leaves the scheme to the platform. The scheme is applied last whenever a
page's preferences are worked out, a native theme update included, so a later answer from the
platform does not undo it. See [omaweb#1003](https://github.com/villekivela/omaweb/issues/1003).
_New API in the shape of 0030's colours. Propose it with them._

**0034, test that a dynamic-URL resource is reachable only under it.** Qt's fix for web accessible
resources, which this series carried until 6.140.1 brought it, came with a test that a page can load
one. It left out the other half: a resource declared with `use_dynamic_url` is reachable only under
the id the extension is given at runtime, so a page cannot tell from a fixed URL which extensions
are installed. Bitwarden declares its resources that way.
`aResourceWithADynamicUrlIsReachableOnlyUnderIt` asserts both halves, because passing one while
failing the other is the shape of both the bug and the overcorrection. _Tests only. Qt change
773908, in review._

## The open question

`TabsDelegateQt` is internal, and `ExtensionsBrowserClientQt` fills it by treating every page of the
profile as a tab. That guess is fine for a prototype and wrong for Qt: the extension's own popup
turns up in `tabs.query()`.

Before 0002 can be proposed, an application needs a way to say which of its pages are tabs and which
one is active. That is what the QTBUG draft asks for. Ask before writing the API. 0019 and 0029 are
the two answers Omaweb needed first, a page shown as a tab and the tab selected, as calls on the
extension manager rather than the delegate the draft proposes.

## Tests

Every case passes with the series applied, and some fail or crash on a stock build, which is why
they are worth having. `scripts/verify.sh` names those in its stock pass and says what each does
there, so the list is kept in one place. That pass needs a stock engine installed, and none of the
recent builds had one.

Patch 0012's eight cases live in Qt's own `tst_qwebengineurlrequestinterceptor`, and the gate runs
only those, beside the extension tests. Patch 0013's case lives in Qt's `tst_certificateerror`,
which has the test server's certificate, and the gate runs it the same way. `scripts/verify.sh` runs
all three and reports them. Neither compiles against a stock build, which has no API for them to
call, so there is no stock run to compare: removing the line that keeps the chain fails 0013's case.
Patch 0014's three cases, `aWindowIsWhereTheApplicationSaysItIs`,
`withoutAnAnswerAWindowIsWhereItsViewIs` and `aProviderCanReplaceItselfWhileItIsAsked`, are in the
extension tests and do not compile without the patch either. Taking the four numbers out of
`windows_api.cc` fails the first two, and calling the stored provider rather than a copy fails the
third. Patch 0016's cases, `anExtensionIsToldTheWindowItOpenedClosed`,
`everyWayTheWindowClosesIsReported`, `anExtensionFindsItsWindowByAddressAndClosesIt` and
`aWindowClosedWhileTheNextPageOpensIsNotAnswered`, fail on the series without it: `windows.create`
answers with the browser's window, no event arrives, `tabs.query` cannot find the window's tab, and
`windows.remove` and `tabs.remove` are refused. `aStoppedWorkerIsWokenToHearItsWindowClosed` waits
for the worker's thirty-second idle stop, and fails when the router does not wake it.
Patch 0019's cases, `aWindowTheApplicationShowsAsATabJoinsTheBrowsersWindow` and
`aPageTakenAsATabWhileItOpensIsNeverAWindow`, do not compile without the patch, which adds the call
they make. With the call doing nothing they fail: `tabs.query` finds the page in its own window, and
`windows.create` answers with that window.

Patch 0029's cases, `theTabTheApplicationSelectedIsActive`,
`withNoTabSelectedThePageOnShowIsActive` and `aSelectedTabThatClosesLeavesThePageOnShowActive`, do
not compile without the patch, which adds the call they make. With the call doing nothing, each
fails at its first selection: `tabs.query` answers the last page on show. Answering the selected
page before asking whether it is a tab fails the second at the extension page it selects, and a
`nullptr` that does not clear the selection fails it at the page on show.

Patch 0028's eleven cases are in Qt's `tst_devtools`, and the gate runs only those. They do not
compile against a stock build, which has no session to open. Answering `IsTrusted()` with true fails
`sessionCannotListTargets`, `sessionCannotAttachToAnotherPage` and
`sessionCannotDiscoverOrCreateTargets`, and not saying the session ended when the page's host closes
fails `sessionEndsWhenThePageCloses`. Attaching again without ending the session it had fails
`sessionEndsBeforeAttachingAgain`. Touching the session after `detached`, when the page closes or on
`detach()`, crashes `sessionMayBeDeletedWhenItEnds` with `MALLOC_PERTURB_` set, as the gate sets it.
`sessionAutoAttachesWhatItsFilterAdmits` shows what Chromium brings, a service worker and a
dedicated worker, and that a filter of frames brings neither.

Patch 0030's cases are in Qt's `tst_qwebenginesettings`, which starts its engine with
`InversionAlgorithm=4`, and the gate runs only those. They do not compile against a stock build,
which has no colours to set. `roleAwareDarkMode` reads the pixel a colour is drawn as in each role,
against values worked from Dark Reader's functions, and with the algorithm drawn by the CIELAB
filter each of its first fourteen rows failed: white is `#121212`, `#cccccc` is left light and
`#222` text is `#f6f6f6`. Its black SVG row came after Wikipedia's wordmark, and failed under the
background mapping alone, drawn `#000000`, and its oklch row came after Omaweb's own oklch case: the
filter read `oklch(1 0 0)` with its float noise and drew `#0085a3` until it read 8 bits a channel.
Leaving text at the colour its mapping gives fails `roleAwareDarkModeRaisesTextContrast` at 2.6:1,
and measuring the raised colour before it is rounded to 8 bits failed it at 4.49:1. A colour that is
not sent to the page fails `roleAwareDarkModeFollowsAColorChange`, and a page's colour that does not
fall back to its profile's fails `forceDarkModeColors`.

Patch 0031's cases are in Qt's `tst_qwebenginescript`, and the gate runs them on the patched engine.
`crossSiteNavigation` follows a link from `127.0.0.1` to `localhost` with a click, then Back and
Forward, and reads a page script's global in each document. With the renderer's script data dropped
as a stock engine drops it, it fails on the first document after the link, where the global is
undefined, so the gate's stock pass runs it too. A link followed by `runJavaScript` rather than a
click cannot test Back: Chromium skips an entry left without a user gesture.
`removedScriptLeavesSubframes` guards the patch's first version, which kept a script's data while
any frame held it, so a script the page removed could stay with its subframes. It passes on a stock
engine and on both versions of the patch, because Chromium 140 gives a subframe a new frame for each
of its documents, and it fails when the script is not removed.

Patch 0032's case is in Qt's `tst_qwebenginepage`, since Qt builds no Blink unit tests.
`replaceStyleSheetWithUnreadRules` replaces a constructed sheet's text after reading one of its two
rules and asks the page for the result. A stock engine's renderer dies there, so the page never
answers, and the gate's stock pass runs it too.

Patch 0033's cases are in Qt's `tst_qwebenginesettings`, under the offscreen platform, whose theme
drops `QStyleHints::setColorScheme()` as `qtengine` does. They do not compile against a stock
engine, which has no scheme to set, so the gate runs them on the patched engine only. A page reads
the dark scheme when both `matchMedia` and the `Canvas` colour of a `light dark` page say so.
`preferredColorScheme` checks that a page's settings fall back to the profile's.
`preferredColorSchemeReachesPages` checks a page open before a change and one made after it.
`preferredColorSchemeHoldsAgainstThePlatform` announces dark and then light through
`QStyleHints::colorSchemeChanged`, as a desktop theme switch does, and watches a page whose settings
set nothing follow it while a page set dark stays dark. Without the scheme in a page's preferences,
the second and third cases fail. Without the fallback to the profile's, all three fail. With the
scheme put into the native theme the pages share, as the platform's is, the second and third fail.

Patch 0015's nine cases restart a profile on the same storage path, disable and enable the
extension, or load it again changed. They compile on the series without 0015. Five of the first six,
all but the disabled case, were run there, and each failed, because no store is written. The update
and restored-tab cases came with the patch's second version and failed on its first, which kept the
old version's script and let a page load before the kept script was read. The lost-permission case
came with the third and failed on the second, whose throttle waited for good. With the patch, each
is red with its part broken:

- `aRegisteredContentScriptIsKeptAcrossARestart` fails without the store
- `aScriptNotPersistedAcrossSessionsIsGoneAfterARestart` fails when every registered script is
  made to persist
- `whatIsKeptFollowsUnregisterAndUpdate` fails when an unregistered script is not written out, and
  when an update looks up the old persistence where Chromium does
- `anUninstalledExtensionTakesItsKeptScriptsWithIt` fails without telling the registry
- `aDisabledExtensionKeepsItsScripts` fails when disabling forgets the scripts as uninstalling does
- `anOffTheRecordProfileKeepsNoScriptStore` fails when the off-the-record loader accepts an
  extension
- `anUpdateForgetsWhatTheOldVersionRegistered` fails when loading an extension does not compare its
  version with the one whose scripts are kept
- `aPageOpenedAsTheExtensionIsEnabledRunsItsKeptScripts` fails without the navigation throttle. Its
  script carries 32 MB of comment, because a small one is read before a page from this machine
  arrives and the case passes without the throttle; at 8 MB it still passed
- `aPageDoesNotWaitForScriptsTheExtensionMayNoLongerRun` fails when the throttle waits for kept
  scripts of an extension without the `scripting` or `userScripts` permission, which the manager
  never reads

The four restart cases, `aRegisteredContentScriptIsKeptAcrossARestart`,
`aScriptNotPersistedAcrossSessionsIsGoneAfterARestart`, `whatIsKeptFollowsUnregisterAndUpdate` and
`aPageOpenedAsTheExtensionIsEnabledRunsItsKeptScripts`, also fail when a deleted profile does not
wait for its last prefs write. The next profile on the path then reads `user_prefs.json` before that
write lands. The aarch64 build lost the race on every run and x86_64 on none, until the test was
pinned to one CPU, where six runs of ten failed.

`anOffTheRecordProfileKeepsNoScriptStore` pins the loader's refusal because that is what keeps an
off-the-record profile off the disk: past it, the extension's pages do not run their scripts, so
nothing could register. The patch's own check that such a profile gets no store has no case that can
fail today for the same reason.

Patch 0017's case, `aProfileMayGoWhileAMessageWaitsForTheWorker`, crashes on every run without it:
its worker's script runs for a second and a half before the worker can be registered, and its
content script messages the worker as the page loads, so `cleanup()` deletes the profile with the
message still waiting behind the registration. With `late_listener_ext`, whose content script pings
the same way but whose worker script runs at once, the unfixed engine crashed in fifteen runs of
thirty. Answering true from `IsValidContext` again crashes it, and so does leaving the set at the
end of `~ProfileQt` rather than at the start. The fix touches only stock Qt code, but the case's
fixture comes with 0007, so the case does not exist on a stock build.

Patch 0018's cases live in Qt's favicon tests: `redrawOnColorSchemeChange`,
`redrawOnNextVisitAfterColorSchemeChange`, `redrawAfterAPageStartsUnderAnotherScheme` and
`sameDrawingIsNotReportedAgain` in `tst_favicon`, and
`test_faviconRedrawnWhenColorSchemeChanges` in the Quick tests' `tst_favicon.qml`, which the gate
runs with the engine's QML module from the build. Each loads a page whose SVG icon is black under a
light scheme and white under a dark one. The offscreen platform takes no colour scheme request, so
the cases emit `QStyleHints::colorSchemeChanged` themselves where a request does not take, as a
platform does. The first three fail on a stock engine, which never tells a page the new scheme, and
the gate's stock run checks them. `sameDrawingIsNotReportedAgain` passes there, because a stock
engine drops every drawing at an address it already shows: it guards the patch's own reporting.
Each part is red when broken:

- without `NotifyOnNativeThemeUpdated`, all three fail: the page is never told the dark scheme
- without the driver's redraw, `redrawOnColorSchemeChange` and the Quick case fail
- without the profile's mark, `redrawOnNextVisitAfterColorSchemeChange` fails
- when the driver keeps the scheme it was built under, `redrawAfterAPageStartsUnderAnotherScheme`
  fails: built under one scheme and told another, the page misses the change back
- when a drawing at the same address is not taken as new, the page cases fail
- when any new copy of a drawing counts as new, `sameDrawingIsNotReportedAgain` fails: a
  same-document navigation reports the icon as cleared
- when the address is reported again at once rather than on the next turn, the Quick case fails:
  the view never reports the empty address

Patch 0020's cases, `svgRanksAboveARasterBesideIt`, `svgRanksAboveARasterDeclaredAfterIt` and
`rasterShownWhenTheSvgFails`, are in `tst_favicon` beside 0018's. Each loads a page that declares
`qtmulti.ico`, with 16, 32 and 64 pixel frames, for any size beside an SVG. The first declares the
ICO first, as chatgpt.com does; the second declares the SVG first, which Blink reports last, so the
ICO was fetched first and the SVG never was, and only the sort makes it pass. Both fail on a stock
engine, which shows the ICO, and the gate's stock run checks them. The third names an SVG that does
not exist and passes there too: it guards the fallback the patch keeps.

V8's write barriers have no test case, because what turns them off is how V8 is compiled. The gate
reads that instead. `scripts/check-write-barriers.sh` fails a tree whose V8 is compiled with
`-DV8_DISABLE_WRITE_BARRIERS`, as Qt's 6.11.2 is, and names the ninja file it read. 6.11.3 and
6.140.0 turn the barriers on themselves, so the check is what notices a later Qt that turns them off
again.

The link level has no test case either. `scripts/check-lto-level.sh` fails a tree whose engine
library links with ThinLTO below `--lto-O2`, or names no level, and names the response file it read.
`clang.patch` gives the library Chrome's level; see `toolchain/README.md`.

Nor does the rounding of the GCC engine. `scripts/check-fp-contract.sh` fails a tree whose C++
compiler is GCC and whose Blink platform library, which holds dark mode's colour filter, is compiled
without `-ffp-contract=off`, and names the ninja file it read. `gcc.patch` adds the flag (#34).

Patch 0021's case, `clientCapabilitiesAnswerWithoutBluetooth`, is in `tst_qwebenginepage`. It
loads a page at an `https` address, a secure context, asks `getClientCapabilities()`, and checks
that the answer comes within ten seconds with no hybrid transport, no platform authenticator, no
passkey platform authenticator and conditional mediation available. On a stock engine, built without
BlueZ as Arch's is, no answer comes, and the gate's stock run checks that.

Patch 0022's cases are in `tst_qwebenginepage` too. `pushSubscribeAnswersAlikeOffTheRecord`
registers a service worker from a page on an off-the-record and on an on-the-record profile,
subscribes, and checks that the application is never asked for a permission and that both reject
with `AbortError: Registration failed - push service not available`. Off the record, an engine
without the patch asks once, and the gate's stock run expects that case to fail.
`notificationRequestStillReachesTheApplicationOffTheRecord` checks that
`Notification.requestPermission()` still reaches the application off the record; it passes on both
engines, as the control for the first.

Patch 0023's cases are in `tst_qwebenginepermission`. `clickedWriteIsNotAsked` writes text from a
script, which is asked about and denied, and then from a click, which writes without a request. The
clipboard-write rows of `clipboardReadWritePermissionInitialState` and
`clipboardReadWritePermission` expect `granted`, because that query asks about a sanitized write
with a gesture. A stock engine reports `prompt` for the first row, which the gate's stock run
checks.

Patch 0026's case is in `tst_qwebenginepage`. `windowChromeAnswersAsChromeDoes` reads
`window.chrome` in a page's main world and in a same-origin, an `about:blank` and a `srcdoc` frame,
and compares it with Chromium 154's answer for a page that is not an installed app: the members of
`chrome.app`, `isInstalled` false, `getDetails` reading `function getDetails() { [native code] }`
and returning null, `runningState()` `cannot_run`, `csi()` and `loadTimes()` returning their fields
from functions that read `[native code]`, and `installState()` calling back with `not_installed`. A
stock engine gives an empty `window.chrome`, and the gate's stock run checks that.

Patches 0024 and 0025 have cases in `tst_qwebengineextension`, which the gate runs whole.
`anExtensionUsesTheClipboardItsPermissionsAllow` checks that a web page can neither copy nor paste
with `execCommand` and no gesture, and that an extension that declares both permissions pastes from
its page and copies from its offscreen document. The offscreen document is not a privileged page, so
its copy is the one that needs `clipboardWrite`. A second extension that declares neither permission
copies from its own page and is refused a paste. `anOffscreenDocumentCanSelectText` selects text in
an offscreen document and removes the text area; a stock engine dies with SIGSEGV in
`RenderWidgetHostViewQt::OnUpdateTextInputStateCalled`.

## Rebase record

| Release | Applying | Build | Tests | People's time |
| ------- | -------- | ----- | ----- | ------------- |
| 6.11.2  | 6 of 6, no conflicts | clean | 22 of 22 | none |
| 6.11.2, series grown to 9 | 2 more, no conflicts | incremental | 28 of 28 | none |
| 6.11.2, series grown to 12 | 3 more, no conflicts | incremental | 33 of 33 | none |
| 6.11.2, series grown to 18 | 1 more, no conflicts | incremental | 50 of 50 | none |
| 6.11.2-5, rebuilt for speed | already applied | incremental | 50 of 50 | none |
| 6.11.2-6, on Qt 6.12, series grown to 20 | 19 already applied, 1 more, no conflicts | incremental | 51 of 51 | minutes: 0020, after the tests did not build |
| 6.11.2-8, series grown to 21 | 20 already applied, 1 more, no conflicts | incremental | 54 of 54 | none |
| 6.11.2-9, series grown to 22 | 20 already applied, 2 more, no conflicts | incremental | 63 of 63 | none |
| 6.11.2-10, series grown to 23 | 21 already applied, 2 more, no conflicts | incremental | 71 of 71 | none |
| 6.11.2-11, series grown to 24 | 21 already applied, 3 more, no conflicts | incremental | 72 of 72 | none |
| 6.11.2-13, series grown to 25 | 21 already applied, 4 more, no conflicts | incremental | 81 of 81 | none |
| 6.11.2-14, series grown to 26 | x86_64 25 already applied, 1 more; aarch64 24 already applied, 2 more; no conflicts | incremental | 84 of 84 on each | none |
| 6.11.2-15, series grown to 29 | 26 already applied, 3 more, no conflicts | incremental | 93 of 93 on each | none |
| 6.140.0, series 30 | 28 rebased, 2 dropped as upstream, 1 added; then 30 of 30 on a fresh tarball, no conflicts | incremental | 112 of 112 on each | an afternoon: test-file conflicts in 0001 and beside upstream's offscreen test |
| 6.140.0-2, series grown to 32 | x86_64 32 applied by `git am` to the 6.140.0 tarball; aarch64 30 already applied, 2 more; no conflicts | incremental | 128 of 128 on each | none |
| 6.140.0-3, series grown to 33 | 32 already applied, 1 more, no conflicts | incremental | 149 of 149 on each | none |
| 6.140.1, series 34 | 33 rebased, 3 dropped as upstream, 1 added; then 34 of 34 on a fresh tarball, no conflicts | clean | 157 of 157 on each | a morning: test-file and BUILD.gn conflicts in ten patches, and a variable Qt renamed under `clang.patch` |

The rows after the first are the series growing, and the last is the same series rebuilt with each
architecture's toolchain and published as 6.11.2-5 (omaweb#576), rather than Qt moving. They
measure `refresh.sh` picking up a tree it has already patched rather than a rebase. The next
release is the next real measurement.

6.11.2-6 is the first time Qt moved a minor under the series: the same engine rebuilt against Qt
6.12, with 0019 for omaweb#646 (omaweb#660). The x86_64 build applied 19 patches to a fresh tarball
and compiled the engine clean, then stopped where the tests compile, because Qt 6.12 removed
`QTEST_DISABLE_KEYPAD_NAVIGATION`. 0020 is Qt's own one-line removal, and the row is the run that
added it to that tree. aarch64 was built on the Mac from the same commit, `32be1d7`, against Arch
Linux ARM's Qt 6.11.2, and its gate read the same: 37 of 37, 10 of 10, 3 of 3 and 1 of 1.

That row is the easy case. 6.11.1 and 6.11.2 share a Chromium base, so nothing under patches 0005
and 0006 moved.

The expensive case is a Chromium bump, measured across 140 to 146, six major versions apart:

- the copied Chrome files moved 4 to 13 lines each, so re-copying them is mechanical
- patch 0003 lost two of the six calls it makes, because those migrations finished upstream
- all five embedder hooks the design rests on survived, with the same names

Call it an hour. Qt's `dev` is still on the 140-based fork, so the real bump lands in 6.12 or 6.13.

6.140.0 is the first engine Qt released on its own (omaweb#484). It is Chromium 140.0.7339.264, as
6.11.3 is, with security fixes up to 157.0.8103.50, so nothing under the copied Chrome files moved.
The work was in the tests: Qt's own `anOffscreenDocumentCanBeCreated` landed in the file the series
adds its tests to. 0017 and 0018 went upstream and were dropped, and 0030 is Qt's fix that lets
the engine link without X11. Both architectures built their kept trees incrementally, x86_64 in
engine-686 and aarch64 on the Mac. The aarch64 build added `gcc.patch` (#34), whose check failed
its first gate because GCC was named `c++`; the check was fixed and the gate run again without a
recompile.

6.140.0-2 adds 0031, the untrusted debugging session (omaweb#373), and 0032, the selected page
(omaweb#961). x86_64 was built in engine-686 from the series at `73d25ec`, and aarch64 on the Mac in
its kept volume, `omaweb-engine-work`. Both gates read 128 of 128. x86_64's stock-engine pass was
skipped for want of an installed stock engine, as for 6.140.0-1.

6.140.0-3 adds 0033, a dark mode that darkens a page by the role each colour plays (omaweb#975).
x86_64 was built in engine-686 from the series at `7dce3cd`, and aarch64 on the Mac in its kept
volume, `omaweb-engine-work`. Both gates read 149 of 149, 21 of them for the new dark mode. Neither
build had a stock engine installed, so the stock comparison was skipped.

6.140.1 is Chromium 140.0.7339.264 again, with security fixes up to 158.0.8127.89 (omaweb#1009).
Qt took three of the series' fixes into it, so 0001, 0010 and 0013 were dropped, and the
dynamic-URL test that 0013 carried and Qt did not take is now 0034 on its own. Ten patches
conflicted, all in tests or in `BUILD.gn` lists that Qt's own fixes had grown, and `clang.patch`
followed `QWELibClang_BASE_PATH` to its new name, `QWELibClang_LLVM_BASE_PATH`. x86_64 was built
cold in engine-686, in a tree of its own beside the kept 6.140.0 one, and its gate read 157 of
157. aarch64 was built from a fresh tarball on the Mac at `c5e6ae2`, beside the kept trees in
`omaweb-engine-work`, with six cores and 20 GB. The build, the gate and the package took 1h40m, and
the gate read 157 of 157. Neither build had a stock engine to compare against. Both were published as
`engine-6.140.1` (omaweb#1008).

## Licence

The patches carry Qt WebEngine and Chromium source and are derivative works of both. Qt files are
LGPL-3.0, GPL-2.0, GPL-3.0 or the Qt commercial licence. Chromium files are BSD-3-Clause. Every file
keeps the headers it arrived with, and nothing here is under Omaweb's licence.
