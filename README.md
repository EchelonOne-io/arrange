# Arrange

Arrange your iPhone and iPad Home Screen from your computer. Plug in over USB, drag things where you want
them, and apply. A desktop app for Mac (and Windows).
It detects which one is plugged in and shows its real grid: 6 × 5 pages on an iPad, 4 × 6 pages and a
4-item Dock on an iPhone.

- Drag icons between pages, the dock, folders and a parking **Shelf**
- Select several apps to make a folder or move them together; rename and sort folders
- **Remove apps from the Home Screen** (they stay installed, in the App Library), or add App-Library-only apps back
- Sort a page or everything A–Z, undo/redo, search
- **Organize by category**: sort apps into categories, each on its own page or in its own folder, with a
  preview where you can rename categories and drag apps between them. Categories come from the App Store,
  or from an AI you set up in **Settings** (⚙︎)
- Nothing changes until you press **Apply to iPad**. A backup is saved first, in
  `Documents/Arrange Backups`, and **Settings › Backups** restores any of them
  (backups from the app's earlier names, Home Screen Organizer and iPad Organizer, are moved there on first launch)

Try it without a device: click **Try it with a sample device** and pick the sample iPad or iPhone.

## For people using it

1. [Download the Mac app](https://github.com/EchelonOne-io/arrange-releases/releases/latest/download/Arrange.dmg),
   open the .dmg and drag Arrange to Applications. On Windows,
   [download the installer](https://github.com/EchelonOne-io/arrange-releases/releases/latest/download/Arrange-Setup.exe)
   and run it.
2. Plug the iPad in with a cable and unlock it.
3. First time only: on a Mac, open Finder, click the iPad in the sidebar and choose **Trust**, then tap
   **Trust** on the iPad. On Windows, install the **Apple Devices** app from the Microsoft Store first.
4. The Home Screen appears. Rearrange, then press **Apply to iPad**.

Arrange updates itself: new versions download in the background, and a notice asks you to restart
(**Settings › Help & updates**, or **Help › Check for Updates** on a Mac, checks right away).

Rearranging and the sample devices are free. Applying to your own device needs a license key: click
**Buy / Enter key**, buy one, and paste the key from your purchase email. After that, the license is under
**Settings › License** (⌘, on a Mac opens Settings).

**Settings › Help & updates** (and the Help menu on a Mac) opens a prefilled GitHub issue to report a problem,
send feedback, or send an error report with recent errors. Nothing is sent until you submit the issue.
Using Arrange means agreeing to the [Terms of Service](TERMS.md); the app asks once on first launch.

## For developers

```
npm install
npm start          # run the app
npm run demo       # run with the sample iPad
npm test           # unit tests
npm run dist:mac   # build a .dmg (run on a Mac)
npm run dist:mac:signed  # build a signed + notarized .dmg (see Signing below)
npm run dist:win   # build a Windows installer (run on Windows)
```

**License keys:** sold through [Polar](https://polar.sh). Set the organization ID and checkout link at the
top of `src/license.js`. To test against Polar's sandbox, run with `ARRANGE_POLAR_SANDBOX=1
ARRANGE_POLAR_ORG_ID=<sandbox org id> npm start`.

**Organize by category:** `src/categorize.js` looks up App Store genres (cached in
`appstore-genres.json` in the app's data folder), then either groups by genre or asks the AI. `src/ai.js`
runs the AI: an agent CLI found on the computer (Claude Code, Codex, Gemini CLI, Cursor Agent, OpenCode),
run in an empty temp folder with the prompt on stdin and tools off where the CLI allows it, or an API
(Claude, OpenAI, Gemini, or any OpenAI-compatible server). Settings are in `ai.json`, with API keys
encrypted by Electron `safeStorage`. Claude Code also runs without MCP servers, plugins or settings, which
keeps a call to a fraction of a cent.

**Help and terms:** problem reports, feedback and error reports open issues on the public
[arrange-releases](https://github.com/EchelonOne-io/arrange-releases/issues) repo (`src/support.js`). Errors
from the app are kept in `errors.json` in the app's data folder, with the home folder path hidden. The
terms dialog shows `TERMS.md`; bump `TERMS_VERSION` in `src/main.js` after changing it so everyone agrees
again.

**Releasing:** on GitHub, go to Releases → **Draft a new release**, create a tag like `v1.2.0`, and
publish. The workflow in `.github/workflows/build.yml` builds, signs and notarizes the Mac app, builds the
Windows installer, uses the tag as the app version, and attaches the .dmg and the .exe to the release in
about 10 minutes. Because this repo is private,
it also publishes the release to the public
[arrange-releases](https://github.com/EchelonOne-io/arrange-releases) repo, using the `RELEASES_TOKEN` secret
(a fine-grained token with Contents read and write on arrange-releases). The newest release is always at:

https://github.com/EchelonOne-io/arrange-releases/releases/latest/download/Arrange.dmg
https://github.com/EchelonOne-io/arrange-releases/releases/latest/download/Arrange-Setup.exe

Both apps update themselves from those releases (`latest-mac.yml` and `latest.yml`). Running the
workflow from the Actions tab builds the same installers as downloadable artifacts without releasing
anything.

**Windows signing:** the Windows installer is unsigned unless the repository secrets
`WIN_CERT_PFX_BASE64` (a Windows code-signing certificate .pfx, base64) and `WIN_CERT_PASSWORD` are set.
Unsigned, SmartScreen shows a warning on first run: click **More info → Run anyway**. The Apple certificate
does not work for Windows.

**Building for Windows by hand:** run these on a Windows PC with [Node.js 22](https://nodejs.org) and Git installed:

```powershell
git clone https://github.com/EchelonOne-io/arrange.git
cd arrange
npm ci
npm test
npm run dist:win
```

The installer lands in `dist\Arrange-Setup-<version>.exe`. It is unsigned, so on first run
Windows SmartScreen shows a warning: click **More info → Run anyway**. To sign it, get a Windows
code-signing certificate (.pfx) and set `CSC_LINK` (path to the .pfx) and `CSC_KEY_PASSWORD` before
`npm run dist:win`. The Apple certificate does not work for Windows. To use the app, the PC also needs the
**Apple Devices** app from the Microsoft Store, which provides the USB connection to the iPhone or iPad.

**Signing:** an unsigned Mac app needs right-click → Open on first launch. To sign and notarize it so it
opens normally for everyone, use a **Developer ID Application** certificate (from developer.apple.com →
Certificates; it must be in your login keychain). The app is built with the hardened runtime and the
entitlements in `build/entitlements.mac.plist`.

*On your Mac*, once, save notarization credentials in the keychain (needs an app-specific password from
account.apple.com → Sign-In and Security):

```bash
xcrun notarytool store-credentials hso-notary --apple-id you@example.com --team-id YOURTEAMID
```

Then `npm run dist:mac:signed` signs with the Developer ID in your keychain and notarizes the app.
Use `APPLE_KEYCHAIN_PROFILE=other-name` to pick a different saved profile.

*In GitHub Actions*, add these repository secrets: `MAC_CERT_P12_BASE64` (the certificate and its private
key exported from Keychain Access as a .p12, then `base64 -i cert.p12 | pbcopy`), `MAC_CERT_PASSWORD`,
`APPLE_ID`, `APPLE_APP_SPECIFIC_PASSWORD` and `APPLE_TEAM_ID`. Without them the workflow builds unsigned.

### How it works

- `src/device.js` talks to the iPad through Apple's usbmuxd (built into macOS; included with the Apple
  Devices app on Windows) using `appium-ios-device` for the lockdown handshake, then speaks the
  SpringBoard services protocol (`getIconState`, `setIconState`, `getIconPNGData`), the same channel
  iTunes once used to arrange apps.
- `src/bplist.js` is a lossless binary-plist codec. SpringBoard timestamps have sub-millisecond
  precision, and recent iPadOS versions reject layouts whose timestamps were rounded, so dates are kept
  as raw seconds rather than JavaScript Dates.
- `src/profile.js` picks the Home Screen shape (grid, Dock limit, wording) from the device's model
  (`ProductType`, e.g. `iPhone17,1` or `iPad14,3`).
- `src/layout.js` turns the layout into a simple tree for the interface and back, keeping every item
  it does not understand (widgets, stacks, new fields) exactly as the iPad sent it.
- After every apply, the app reads the layout back and reports whether the iPad kept it.

### Limits

- Widgets show as grey blocks: movable between pages, not editable.
- Apple does not document this protocol, so a future iPadOS update could change what it accepts.
