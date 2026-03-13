# AGENTS.md

## Cursor Cloud specific instructions

### Project overview

This repository contains a minimal native iOS application written in Objective-C, generated from the Xcode single-view application template (Xcode 8.1, iOS 10.1 target). The project is named "test" with bundle identifier `zlx.test`.

### Key files

- `test/test.xcodeproj/project.pbxproj` — Xcode project configuration
- `test/test/AppDelegate.{h,m}` — App delegate (standard boilerplate)
- `test/test/ViewController.{h,m}` — Single view controller (logs `123123123`)
- `test/test/main.m` — Entry point
- `test/testTests/testTests.m` — Unit test placeholder (XCTest)
- `test/testUITests/testUITests.m` — UI test placeholder (XCTest)

### Build and test requirements

This project **requires macOS with Xcode installed**. It cannot be built, run, or tested on Linux because:

- All source files import `UIKit/UIKit.h` (Apple-only framework)
- The build system is Xcode (`xcodebuild`)
- Tests use XCTest (Xcode testing framework)
- The target SDK is `iphoneos` (iOS 10.1)

### What works on Linux

- Reading and editing Objective-C source files
- Git operations

### What does NOT work on Linux

- Building (`xcodebuild` not available)
- Running the app (requires iOS Simulator or device)
- Running tests (`xcodebuild test` not available)
- Linting with clang (UIKit headers missing)
- Any compilation or syntax checking (Apple SDK headers unavailable)

### HBuilderX on Linux

HBuilderX v4.87 (both stable and alpha) has a **Qt library packaging bug** that prevents GUI display on Linux. The bundled `libQt5Core.so.5` provides up to `Qt_5.12`, but the xcb/dxcb platform plugins depend on `libQt5XcbQpa.so.5` which requires `Qt_5.15`. This causes the application to fall back to the `offscreen` platform plugin (no visible window). Replacing the bundled Qt5Core with system Qt 5.15 causes a segfault due to ABI incompatibility with the main binary. This is not fixable without a corrected HBuilderX build from DCloud.

### Dependencies

This project has **zero external dependencies**. No package managers (CocoaPods, Carthage, SPM, npm, etc.) are configured.

### Note on user context

The user described this as a "UniApp X framework" project, but the repository contains only a native iOS Xcode project with no UniApp, Vue, or web framework files.
