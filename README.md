# Maccy Screenshot Lab

<p align="center">
  <img src="docs/screenshot-lab/workflow.svg" alt="Illustration: save a screenshot, import its PNG into Maccy history, preserve the current clipboard." width="100%">
</p>

<p align="center">
  <strong>Screenshot history without an extra keyboard shortcut.</strong><br>
  An experimental macOS fork of <a href="https://github.com/p0deje/Maccy">Maccy</a> · MIT license · Native Swift
</p>

> [!IMPORTANT]
> This is an independent, early-stage experiment, not the official Maccy application. It is source-only; there is no notarized release or installer. For the official app, visit [maccy.app](https://maccy.app).

## The idea

Windows users are used to finding both text and screenshots in clipboard history. On a Mac, a normal screenshot is saved as a file, rather than copied to the clipboard. This experiment lets Maccy watch a folder you explicitly choose and import newly saved PNGs directly into its history.

| Normal screenshot | Screenshot Lab |
| --- | --- |
| Press `⇧⌘4` | Press the same shortcut |
| Image is saved to a file | New PNG also appears in clipboard history |
| Clipboard retains whatever was last copied | Clipboard stays exactly as it was until you choose another item |

The normal Maccy shortcuts and history remain familiar. Press **⇧⌘C** to open history; selecting an item copies it, and you can paste it manually.

## Try it locally

1. Install Xcode with macOS development support, then clone this repository.
2. Open `Maccy.xcodeproj` in Xcode and select the Maccy scheme. Use local ad-hoc signing for experimentation. Alternatively, build from the repository root:

   ```sh
   xcodebuild -project Maccy.xcodeproj -scheme Maccy \
     -configuration Debug -destination 'platform=macOS' \
     -derivedDataPath lab/build/DerivedData \
     CODE_SIGN_STYLE=Manual CODE_SIGN_IDENTITY=- DEVELOPMENT_TEAM= build
   ```

3. Start the locally built app at `lab/build/DerivedData/Build/Products/Debug/Maccy.app`. This fork uses a separate bundle identifier and history database from upstream Maccy. Quit any competing clipboard manager if you want to test without shortcut conflicts.
4. Create a dedicated screenshots folder. Use macOS's Screenshot toolbar (`⇧⌘5` → Options → Other Location) to save future screenshots there.
5. In Maccy → Preferences → Storage, choose that folder. Capture is opt-in for the current app session.
6. Try a normal screenshot. Wait briefly for the file to settle, then open history. Choose **Stop capture** when you no longer want to import screenshots.

## Design and safety

- No writes to the system clipboard merely because a screenshot arrives.
- No backfill of existing PNGs; no recursion or following symlinks.
- Read-only, user-selected folder access for the current session.
- Wait for the file to finish writing. Reject corrupt or oversized images (25 MiB or 40 megapixels), and bound capture work per scan.
- Pause or disable image capture to stop screenshot ingestion; choose the folder again to resume.
- The lab history is stored separately; the original app's history is not migrated.

**Privacy warning:** every new PNG in the selected folder may enter history, which can include sensitive screenshots. Normal clipboard history remains active while Maccy is running. The screenshot importer does not recognize password-manager markers. Avoid choosing Desktop/Downloads or capturing private content, and use a disposable local test account with dummy data. The local history is persistent, not separately encrypted. This is not an audited security product.

## Verification

| Check | Result |
| --- | --- |
| Full Xcode 27.3 ARM64 Debug build | Passed |
| Pinned Swift dependency revisions | 10/10 matched |
| Scanner scenarios | 16/16 passed |
| Local application code signature and sandbox entitlement | Verified |
| Actual saved PNG imported into isolated lab history | Passed, byte-for-byte match |
| Clipboard unchanged during screenshot import | Passed with dummy text |
| History visible by shortcut | Confirmed during a supervised test |
| Full production hardening, benchmarks, notarization | Not yet tested |

Run the scanner's standalone synthetic tests (no real clipboard access):

```sh
mkdir -p lab/build
swiftc -swift-version 6 Maccy/ScreenshotImportScanner.swift \
  lab/ScannerTests.swift -o lab/build/scanner-tests
lab/build/scanner-tests
```

## Roadmap

- [ ] Improve folder persistence as an explicit, revocable opt-in.
- [ ] Verify pause/resume, manual image paste, and relaunch end to end.
- [ ] Measure memory and idle CPU, and review dependency security.
- [ ] Simplify the local build and review a potential upstream contribution.

## Attribution

Based on [Maccy 2.8.0](https://github.com/p0deje/Maccy/tree/7c1644bfbed1dd0d703ecdbaf4a1b9a3a1d0b295) by Alex Rodionov and contributors. All upstream copyright notices and the [MIT license](LICENSE) are retained. The illustration above is a conceptual mockup, not an application screenshot.
