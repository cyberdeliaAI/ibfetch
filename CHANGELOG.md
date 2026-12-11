# Changelog

## 1.8.4

- Update serde_json to 1.0.157 to address three RustSec advisories. Replace the withdrawn releases of serde, serde_core, serde_derive and pin-project-lite.
- Pin GitHub Actions to full commit SHAs and check the locked dependency graph for RustSec advisories on dependency changes and every week.

## 1.8.3

- Open sign-in links with the registered Windows browser and report a launch failure.
- Add **Copy sign-in link** to the desktop sign-in screen so you can open the approval page manually.

## 1.8.2

- Stop the download queue when iBroadcast reports that its download bandwidth limit has been reached, including after a sign-in token refresh. Start a new download manually once bandwidth is available again.

## 1.8.1

- Use ibfetch's own iBroadcast registration for new sign-ins. Existing sessions continue to refresh with their original client ID.

## 1.8.0

- Move the native desktop app, browser UI and CLI to a shared Rust executable. The desktop window uses egui.
- Use the existing ibfetch profile and OAuth registration. The app checks the official ibfetch release feed and opens release downloads for manual installation.
- Measure recent download speed across retries, including retransmitted audio when a streaming server ignores a resume request.

## 1.7.1

- Keep manual release checks and the automatic-check opt-out accessible from an available-update dialog on every platform.
- Add pointer-driven native coverage for opening update settings and returning to release notes without losing selections.

## 1.7.0

- Add Tagcast-style release notes, update progress, Later/Skip controls and optional automatic downloads, disabled by default.
- Enable confirmed in-app installation of future updates for signed Mac release copies; keep Homebrew and portable platforms on their own upgrade routes.
- Verify update package checksums, restrict installer feeds to official release files and require clean backend shutdown before installation; never install on ordinary Quit.

- Clear account-specific results, selections and filters immediately on sign-out or account change; reject library loads without an account ID.
- Reset only the desktop provider window's own stored sign-in after confirmed sign-out, with isolation and pending-login guards.
- Add whole-group selection for # artists, including names beyond the sidebar display limit.
- Sort album results by any column in either direction while retaining selected albums and the download list.
- Document an album-first layout for compilation downloads and the browser's Switch User option.

## 1.6.0

- Ship Developer ID signed and Apple-notarized Mac downloads for Apple Silicon and Intel.

- Update Electron to 44.10.2 and electron-builder to 26.18.0; patch affected minimatch build dependencies.
- Remember main/sign-in window sizes, clamp them to the current screen and retain normal dimensions across fullscreen.
- Validate original size and available remote validators before resuming streamed audio; preserve unsafe older partials.
- Stop a batch on local disk/permission failures, rejected sessions or TLS validation failures; keep socket errors retryable and preserve cancellation status.
- Retry briefly when Windows temporarily blocks an atomic settings/manifest replacement, preserving the previous file on failure.
- Report temporary token-renewal outages accurately while preserving the saved sign-in for a later retry.
- Verify actual packaged Electron versions and startup fuses, including the extracted archives.
- Bind Mac signing/notarization reports to each final archive checksum and require a complete verified release set.
- Use lightweight checks for known documentation-only changes; code, build inputs and explicit builds retain full verification.

## 1.5.0

- Open iBroadcast sign-in in an isolated desktop window, close it after approval and return to ibfetch.
- Open a separate popup in the Python/browser version, keeping browser and code fallbacks.
- Bind cancellation to the current attempt so a late window-close cannot cancel a newer login.
- Keep provider cookies in a separate desktop profile; passwords and tokens never enter the app page.
- Prepare explicit Developer ID signed and notarized macOS builds, with signature, ticket and Gatekeeper verification.
- Keep signing credentials out of dependency installs, Python freezing and launched apps.

## 1.4.0

- Add the official, unmodified Powered by iBroadcast logos and clear independent-app attribution.
- Add an ibfetch README header with its icon, Tests badge and MIT license badge.
- Use an original music-note/download-tray logo for the app, native icons and README.
- Check for stable GitHub releases in the background, at most once daily, with a header
  notification, manual check and saved opt-out. Downloads and installation remain manual.
- Keep update requests anonymous and bounded, without account data or redirects.

## 1.3.1

- Bundle Mozilla trusted CA certificates in desktop builds so HTTPS and sign-in work
  without Python or certificate files from the build machine.
- Preserve explicit SSL_CERT_FILE/SSL_CERT_DIR settings and certificate/hostname checks.
- Add isolated HTTPS regressions, validate the CA bundle in built/extracted apps, and
  distinguish certificate verification failures from general connection errors.

## 1.3.0

- First public release under the MIT license, with macOS Apple Silicon/Intel,
  Windows x64, Linux x64 and Python/browser downloads.
- Original files come from iBroadcast's download service by default, with the tags you
  edited in iBroadcast (per the account's Download Updated Metadata setting). In testing
  this was about three times faster than streaming.
- One ZIP per track, unpacked while it arrives. The end marker, ZIP sizes and CRC-32 are
  checked before a file is saved; a failed check downloads the track again.
- After three attempts a track falls back to streaming and is listed with a note.
- `--source stream` and "Streaming: exactly as uploaded" keep byte-for-byte uploads with resume.
  MP3 bitrates always stream.
- Finished files are recognised whichever source saved them.
- Tracks show a moving bar while the download service prepares them.
- Keep streaming-fallback notes and actual download provenance through work-folder
  retries, interrupted completion, verification and later skips.
- Accept equivalent AIFF, WAV, OGG and MP4/M4A filename extensions from the download
  service; different containers still trigger the safe fallback.
- Recover interrupted replacements even when an older baseline remains, using the
  completed receipt's identity, length and SHA-256 without overwriting existing audio.

## 1.2.1

- Prepare publication under the MIT license, with a clean history.
- Prepare standalone macOS Apple Silicon/Intel, Windows x64 and Linux x64 downloads,
  plus Python/browser and CLI instructions and a portable Python ZIP.
- Prepare a Homebrew desktop cask and Python/browser formula for cyberdeliaAI/apps.
- Include runtime licenses, download checksums and screenshots with synthetic data.
- Document that updated embedded metadata export is not supported by the current streaming downloader.

## 1.2.0

- One hidden .ibfetch.json per music folder for completed/partial download records.
- Safely consolidate recognized older per-track records when a folder is used.
- Preserve verification, partial resume, work-folder recovery and local modifications.
- Local OS locks protect parallel writers; NAS output and a local work folder are supported.

## Earlier development

- Asynchronous download planning, stable collision names and cached path plans.
- Standalone Electron interface alongside the Python/browser and command line.
- Forest, Ocean, Warm, iBroadcast-inspired and Amber palettes with saved light/dark appearance.
- Optional checksum verification and explicit adoption of trusted existing files.
