# AltTab Community

This GPL-3.0 fork enables every locally implemented feature without a license key. It does not write mock license data or contact the upstream license API. Official Sparkle updates are disabled because installing an upstream binary would replace the community build.

Build locally:

```sh
scripts/codesign/setup_local.sh
DEVELOPER_DIR=/Applications/Xcode.app/Contents/Developer xcodebuild \
  -project alt-tab-macos.xcodeproj -scheme Release -configuration Release \
  -derivedDataPath DerivedData
open "DerivedData/Build/Products/Release/AltTab Community.app"
```

Release signs with upstream's Developer ID unless the gitignored `config/local.xcconfig`
points it at the local certificate (`security find-identity -v -p codesigning` prints its SHA-1):

```
CODE_SIGN_IDENTITY = <SHA-1 of the local certificate>
OTHER_CODE_SIGN_FLAGS = --timestamp=none
```

Install the Release build. The Debug build from `ai/build.sh` is unoptimized and includes
the `#if DEBUG` QA menu and tools; use it only to check that the app compiles.

The fork uses the distinct bundle identifier `com.dbunk903.alt-tab-macos-community`, so it does not share preferences, permissions, login items, or Keychain records with the official app. Modified versions and redistributed binaries remain subject to GPL-3.0; keep the license and provide the corresponding source.

## Maintenance

Current baseline: upstream `v11.10.2`, Community version `11.10.2.1`.

To update, merge a reviewed upstream release tag into the Community branch, retain the
Community product identity and feature behavior, and increment `CURRENT_PROJECT_VERSION`.
Run the build and the complete test suite before replacing an installed app:

```sh
DEVELOPER_DIR=/Applications/Xcode.app/Contents/Developer bash ai/test.sh
```

`ai/test.sh` first checks that every translated catalog matches the strings extracted from
source, so Community-only UI strings are plain English literals, not `NSLocalizedString`.

Keep the existing local signing certificate when rebuilding: a new certificate changes the
designated requirement, so macOS asks for Accessibility and Screen Recording again.
`setup_local.sh` issues it for ten years; the current one expires on 2036-10-20. Verify the
finished bundle with `codesign --verify --deep --strict`. Back up the installed bundle
and preferences before replacing it. Validate window discovery and switcher open/close
on an unlocked desktop; macOS can return no accessibility windows while locked.
Official automatic updates remain disabled, so new upstream releases require this
manual merge, test, build, and installation cycle.

## Upstream project

<div align="center">

<a href="https://alt-tab.app/"><img src="docs/readme/main.svg" alt="AltTab — Find the right window. Keep your flow. See every window, even within the same app. Pick up where you left off. Download free for Mac." width="900"/></a>

<a href="https://jb.gg/OpenSource"><img src="docs/readme/sponsor.svg" alt="Sponsored by JetBrains" width="900"/></a>

</div>
