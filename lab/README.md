# Maccy screenshot lab (experimental source build)
December 22, 2026. Upstream Maccy 2.8.0, commit 7c1644bfbed1dd0d703ecdbaf4a1b9a3a1d0b295, branch lab/screenshot-capture. MIT license and original attribution retained.

## Scope
- Session-only opt-in from the Storage settings. Choose a dedicated screenshot folder. No existing files imported; new PNGs are admitted after two stable scans.
- Direct history insertion (no system clipboard writes), normal Maccy OCR/history UI. No screenshot notification; avoids changing clipboard session bookkeeping.
- Stop when paused or image capture disabled; reselect a folder to resume. No persistent folder permission, launch-at-login UI, or upstream updater UI/feed.
- Read-only folder access; no recursion, no symlinks, bounded PNG size (25 MiB) and decode dimensions (40 megapixels); at most two read/decode attempts per scan.
- This is deliberately **not** a production privacy guarantee. All new PNGs in that selected folder may be captured, including images of confidential content. Maccy's normal sensitive clipboard markers do not apply to screenshots. Use only a dedicated folder with fictional data for initial testing. The separate lab database is still local persistent history, not encrypted separately; no real work data.
- Sandbox permission and separate bundle id/storage path remain unverified in the actual packaged app.

## Verification
From the checkout, on the Mac:
```
mkdir -p lab/build
/usr/bin/swiftc -swift-version 6 Maccy/ScreenshotImportScanner.swift lab/ScannerTests.swift -o lab/build/scanner-tests
lab/build/scanner-tests
plutil -lint Maccy/Info.plist Maccy.xcodeproj/project.pbxproj
/usr/bin/swiftc -frontend -parse Maccy/ScreenshotCaptureSession.swift Maccy/Settings/StorageSettingsPane.swift Maccy/Observables/History.swift Maccy/Settings/GeneralSettingsPane.swift
git diff --check
```
16 scanner checks use generated images in a temporary directory; no real clipboard or existing screenshot folder was accessed. Swift syntax and project files validated. Xcode 27.3 was installed locally and first-launch readiness passed on December 22 at 8:37 p.m. Eastern. Full debug arm64 build passed, all 10 package checkouts matched the pinned revisions, and 16 scanner tests passed again with Xcode. Package manifests and target build phases inspected; not a comprehensive dependency security audit. The debug app has been launched in a supervised test. A real saved PNG matched the imported history blob exactly, and a dummy clipboard sentinel stayed unchanged. Do not launch the lab app, grant Accessibility, change screenshot destination, or turn on login launch without coordinating a synthetic-data test with the operator. End-to-end paste/permission verification and idle CPU/memory measurements remain pending. Test in a disposable macOS user or VM if possible.

## Build result (December 22, 2026)
- Xcode local Debug build succeeded at 8:38 p.m. Eastern. App: `lab/build/DerivedData/Build/Products/Debug/Maccy.app` (16 MiB); the ignored lab build directory is about 622 MiB.
- Ad hoc local signing verified recursively; unique bundle ID `com.martinshin.MaccyScreenshotLab`; app sandbox and user-selected read-only file entitlement present. Debug/ad hoc build has get-task-allow and Xcode disables hardened runtime; not notarized or a distribution build. No installation or global developer-directory change performed during the build. Folder selection and clipboard verification were performed separately with operator consent.
- Next supervised test: close any competing clipboard manager if the operator chooses, use a disposable test user and dedicated fictional screenshot folder, copy a dummy sentinel; save one normal screenshot there and verify existing paste still returns sentinel. Verify history shows new PNG and paste manually (no Accessibility grant). Pause, make a second screenshot, and verify resume does not backfill. Then quit lab, check storage isolation, and restore any explicitly approved screenshot-folder change.
