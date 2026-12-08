# Packaging vicash as an unsigned macOS `.app`

Research for [#5](https://github.com/KenRylo-One/vicash/issues/5) (map: #1).
Date: 2026-12-08. Checked against: winit 0.30.13 (the version in `Cargo.lock`),
cargo-bundle 0.12.0, cargo-packager 0.11.8, macOS 15.7 with Xcode CLT, rustc 1.94.

## Short answer

Use a hand-written script (`scripts/bundle-macos.sh`) instead of a packaging
tool: build `aarch64-apple-darwin` and `x86_64-apple-darwin`, merge them with
`lipo`, put the result in a `vicash.app` with a checked-in `Info.plist` and an
`.icns` made by `build.rs`, then run `codesign --force -s - vicash.app` to
ad-hoc sign the whole bundle. Do **not** turn on the hardened runtime. If it is
off, no entitlements are needed, but `NSCameraUsageDescription` and
`NSMicrophoneUsageDescription` are required. Users must allow the app once in
System Settings > Privacy & Security > Open Anyway (Control-click > Open no
longer works on macOS 15). Because ad-hoc signatures have no stable identity,
the camera and microphone prompts come back after every update.

cargo-bundle 0.12.0 is a good second choice. It now builds universal binaries
(`-t aarch64-apple-darwin -t x86_64-apple-darwin`) and converts PNG to ICNS, but
it does not ad-hoc sign, so the `codesign -s -` step is still needed afterwards.
cargo-packager is a poor fit: it has no `lipo` step, and when you give it a
signing identity it always adds `--options runtime` (the hardened runtime).

## 1. Info.plist keys

| Key | Value for vicash | Why |
|---|---|---|
| `CFBundleExecutable` | `vicash` | Lets macOS find the binary even if the user renames the bundle ([Apple][cfbundleexecutable]). |
| `CFBundleIdentifier` | e.g. `io.github.kenrylo-one.vicash` | Only letters, digits, `-` and `.`; reverse-DNS by convention. The OS uses it for preferences and Launch Services, and it "validates an app's signature" ([Apple][cfbundleidentifier]). |
| `CFBundleName`, `CFBundleShortVersionString`, `CFBundleVersion`, `CFBundlePackageType=APPL` | from `Cargo.toml` | Standard bundle keys; cargo-bundle writes all of these ([source][cb-plist]). |
| `CFBundleIconFile` | `vicash` (→ `Resources/vicash.icns`) | The file that holds the bundle's icon ([Apple][cfbundleiconfile]). |
| `NSCameraUsageDescription` | e.g. "vicash shows the picture from your capture card." | "This key is required if your app uses APIs that access the device's camera" ([Apple][nscamera]). |
| `NSMicrophoneUsageDescription` | e.g. "vicash plays and relays the audio from your capture card." | Same rule for the microphone ([Apple][nsmic]). Capture-card audio comes in as a Core Audio input device, so the microphone prompt applies to it too ([Apple][ent-audio]: "access audio input using Core Audio"). |
| `LSMinimumSystemVersion` | `11.0` | Rust's floor is macOS 11.0 on arm64 and 10.12 on x86_64 ([rustc book][rustc-darwin]). Set `MACOSX_DEPLOYMENT_TARGET` to the same value so the binary and the plist agree (advice in both [cargo-bundle][cb-readme] and [cargo-packager][cp-config] docs). |
| `NSHighResolutionCapable` | `true` | Marks the Cocoa app as supporting Retina displays ([Apple][nshighres]). cargo-bundle and cargo-packager always write it ([cb][cb-plist], [cp][cp-plist]). |
| `LSApplicationCategoryType` (optional) | `public.app-category.video` | Cosmetic. |

**What happens without the usage strings.** Apple's capture authorization
article says the app needs the `Info.plist` key "before it requests
authorization or attempts to use a capture device. Otherwise, the system
terminates your app" ([Apple][avauth]). So a missing key is a crash on first
camera or microphone use, not a silent denial.

**A bare binary works differently.** When you run `target/release/vicash` from
Terminal, TCC treats Terminal as the responsible app. The prompt says
"Terminal" and uses Terminal's own usage strings. The grant is stored for
Terminal, not for vicash. (This is common observed behaviour; Apple's docs only
describe the bundled case.) This is why development builds "just work" from a
terminal and then crash once they are bundled without the keys.

## 2. Tooling options

### Hand-written script + `lipo` (recommended)

Apple's guidance for non-Xcode builds: compile once per architecture and "merge
the resulting executable files into a single executable binary using the `lipo`
tool" ([Apple][universal]). Sketch:

```sh
export MACOSX_DEPLOYMENT_TARGET=11.0
cargo build --release --target aarch64-apple-darwin
cargo build --release --target x86_64-apple-darwin
APP=target/vicash.app
mkdir -p "$APP/Contents/MacOS" "$APP/Contents/Resources"
lipo -create -output "$APP/Contents/MacOS/vicash" \
  target/aarch64-apple-darwin/release/vicash \
  target/x86_64-apple-darwin/release/vicash
cp packaging/macos/Info.plist "$APP/Contents/Info.plist"   # version filled in by the script
cp "$ICNS_FROM_BUILD_RS" "$APP/Contents/Resources/vicash.icns"
codesign --force -s - "$APP"
codesign -v --strict "$APP"
lipo -archs "$APP/Contents/MacOS/vicash"   # expect: x86_64 arm64
```

Pros: no extra tool, every plist key in one reviewed file, signing is explicit.
Cons: about 40 lines of shell.

### cargo-bundle 0.12.0 (released 2026-09-20)

- Config goes in `[package.metadata.bundle]` (requires `identifier`). macOS-only
  keys go in `[package.metadata.bundle.osx]`: `minimum_system_version`,
  `info_plist_exts` (files appended as-is into the generated `<dict>`; use this
  for the two usage strings), `frameworks`, `url_schemes` ([README][cb-readme]).
- Universal: "`--target` may be repeated to build every architecture and combine
  them into a single universal binary with `lipo`" ([README][cb-readme];
  `lipo` call in [`src/main.rs`][cb-src]).
- Icons: `icon = [...]` takes PNG, ICO, ICNS or SVG and builds an ICNS from the
  PNGs whose sizes match ICNS slots (`@2x` names count as Retina) ([README][cb-readme]).
- Signing: only with a `.p12` Developer ID (`apple_signing_p12`). With no `.p12`
  it returns without signing ([`signing.rs`][cb-src]). So the executable keeps
  only the linker's ad-hoc signature and the bundle is **not sealed** (see §3).
  Still run `codesign --force -s - vicash.app` afterwards.

### cargo-packager 0.11.8

- Config goes in `[package.metadata.packager]` or `Packager.toml`. macOS keys:
  `minimum-system-version`, `signing-identity`, `entitlements`,
  `info-plist-path` (merged over the generated plist), `frameworks`
  ([config source][cp-config]). It also turns PNGs into ICNS.
- No `lipo`: for a universal build you have to supply an already-merged binary
  for a `universal-apple-darwin` target triple ([config source][cp-config]).
- With `signing-identity = "-"` it runs `codesign --force -s - --options runtime --timestamp`
  ([`codesign/macos.rs`][cp-config]). That turns on the **hardened runtime**,
  which then requires the camera and audio-input entitlements (§3). Without a
  signing identity it does not sign at all.
- Its default `before-packaging-command` model does not build the binary for
  you ([docs][cp-docs]).

### Icon (`.icns`) and `build.rs`

- `build.rs` draws a 256×256 image and writes `icon.ico` into `OUT_DIR`. On
  Windows it also embeds the icon with windres. A macOS icon needs slots up to
  512@2x = 1024 px. `draw_icon()` uses fixed 256-px coordinates, so to get crisp
  large slots, render at 1024 with a `Transform::from_scale(4.0, 4.0)`; do not
  upscale the 256 image.
- Easiest route: add the `icns` crate (the same one cargo-bundle and
  cargo-packager use) to `[build-dependencies]` and write `OUT_DIR/icon.icns`
  next to `icon.ico`. Alternative: write an `.iconset` folder and run Apple's
  `iconutil -c icns`.
- `OUT_DIR` sits under a hashed path and is not a stable input for a packaging
  tool. Cargo only guarantees it as the build script's own output directory
  ([Cargo book][cargo-build-scripts]). Either the bundle script finds it
  (`cargo build --message-format=json` reports `out_dir` for
  `build-script-executed`), or the icon PNGs/ICNS are generated once and checked
  into `assets/` for cargo-bundle's `icon = [...]`.
- **Latent bug to fix while doing this:** `#[cfg(target_os = "windows")]` in
  `build.rs` checks the **host**, not the target. The Cargo book says to read
  `CARGO_CFG_TARGET_OS` instead ([Cargo book][cargo-build-scripts]). Building
  the arm64 and x86_64 slices on a Mac is not affected (host = macOS in both
  cases), but anything that cross-compiles is.

## 3. Ad-hoc code signing and entitlements

- Since macOS 11, Apple-silicon Macs "enforce that any executable must be signed
  before it's allowed to run… a simple ad-hoc signature is sufficient". This
  rule does not apply to x86 code under Rosetta or to Intel Macs. `clang`/`ld`
  sign automatically at link time. If a tool such as `strip` changes the binary
  after linking, you "might need to manually call `codesign(1)`". Ad-hoc
  signatures "cannot pass through Gatekeeper" ([Apple Big Sur
  notes][bigsur]).
- Tested locally (macOS 15.7, CLT linker):
  - `ld` marks arm64 output `flags=adhoc,linker-signed`. Running `strip` on a
    linker-signed binary keeps it valid. Running `strip` on a binary that
    `codesign` signed **breaks** the signature. So `strip = true` in
    `[profile.release]` is fine as long as `codesign` runs last.
  - The x86_64 slice is **not** linker-signed. After `lipo`, `codesign -v`
    reports "code object is not signed at all".
  - A `.app` made of a linker-signed binary plus an `Info.plist` also fails
    `codesign -v` ("not signed at all"). The linker signature covers only the
    executable, not `Info.plist`/resources ([Apple][bigsur]).
  - `codesign --force -s - vicash.app` signs both slices and seals the bundle.
    After that, `codesign -v --strict` passes. The resulting designated
    requirement is `cdhash H"…" or cdhash H"…"`, one hash per slice.
- **Entitlements:** the camera entitlement is added "first [enabling] the App
  Sandbox or Hardened Runtime capability" ([Apple][ent-camera]). The audio-input
  one requires the Hardened Runtime ([Apple][ent-audio]). Entitlements only take
  effect as exceptions to those two systems. With neither on, nothing needs to
  be declared. The Hardened Runtime is mandatory only for notarization ([Apple
  Hardened Runtime][hardened]). Apple's capture article says "in macOS, you also
  need to enable [camera/audio-input entitlements]" because it assumes an
  Xcode app with sandbox/hardened runtime on ([Apple][avauth]). So: **no
  `--options runtime`, no entitlements file.** If a later ticket adds Developer
  ID + notarization, it must add both `com.apple.security.device.camera` and
  `com.apple.security.device.audio-input` at the same time. Without them the
  app is terminated on capture ([Apple][avauth]).
- **Permission prompts come back on every update.** "Ad hoc signed code… has a
  DR but it's tied to that specific version of the code… macOS can't reliably
  track the identity" across versions, so the microphone/camera prompt repeats
  ([TN3127][tn3127]). The local test confirms the DR is a pure cdhash. Every
  release (and every rebuild) is a new app to TCC. The README should say so.

## 4. What Gatekeeper shows, and README wording

- Browsers set the quarantine flag on downloads. On first launch Gatekeeper
  "requests user approval before opening downloaded software for the first
  time", and "when necessary, Gatekeeper opens apps from randomized, read-only
  locations" (App Translocation) ([Platform Security][gatekeeper]).
- **macOS 15 Sequoia and later:** "users will no longer be able to Control-click
  to override Gatekeeper when opening software that isn't signed correctly or
  notarized. They'll need to visit System Settings > Privacy & Security"
  ([Apple developer news, 2024-08-06][sequoia]). The current flow: try to open
  the app, then System Settings > Privacy & Security, scroll down, **Open
  Anyway**, confirm with **Open**. "The app is now saved as an exception"
  ([Apple Support 102445][support-open]).
- On macOS 11–14, Control-click > Open > Open still works.
- Command-line alternative for advanced users:
  `xattr -dr com.apple.quarantine /Applications/vicash.app`. This removes the
  quarantine flag, so Gatekeeper does not check the app and it is not
  translocated. (The `xattr` tool is standard; Apple does not document this use
  as a workaround.)

Suggested README text:

> vicash for macOS is not notarized (that needs a paid Apple Developer account).
> The first time you open it, macOS says it "cannot verify" the app.
> 1. Drag `vicash.app` to **Applications**, then double-click it and click **Done**.
> 2. Open **System Settings → Privacy & Security**, scroll down and click **Open Anyway** next to vicash, then click **Open**.
>    (On macOS 14 or older you can instead Control-click the app and choose **Open**.)
> 3. Allow camera and microphone access when asked. macOS asks again after each vicash update, because the build is not signed with a developer certificate.
>
> Terminal alternative: `xattr -dr com.apple.quarantine /Applications/vicash.app`

## 5. F1–F12 and the close button inside a `.app` vs a bare binary

**Window and activation (winit 0.30.13):**
- Unbundled: winit calls `setActivationPolicy(Regular)` itself. Bundled (has a
  bundle identifier) and no policy set: winit leaves it alone "to allow the
  package manifest to define the behavior via `LSUIElement`"
  ([`app_state.rs`][winit-app-state]; doc on `with_activation_policy` in
  [`platform/macos.rs`][winit-macos]). Without `LSUIElement` the default is a
  regular app, so a Dock icon and menu bar show up both ways. **Do not set
  `LSUIElement`.**
- The close button sends `WindowEvent::CloseRequested`, and
  `src/preview.rs:424` calls `event_loop.exit()`. This behaves the same in both
  cases.
- winit adds a default menu with "Quit vicash" bound to `terminate:` (⌘Q)
  ([`menu.rs`][winit-menu]). On terminate, winit dispatches `LoopExiting`
  ([`app_state.rs`][winit-app-state]), and then AppKit ends the process. Code
  after `run_app` returns and drops on the main stack may not run. This is the
  same bundled or not, but anything that must flush on exit (recording
  finalisation, config save) belongs in the `exiting` handler, not after
  `run_app`. Worth checking in the port.

**Function keys:**
- winit maps hardware scancodes to `KeyCode::F1…F20` (e.g. `0x7a → F1`,
  `0x67 → F11`) ([`event.rs`][winit-event]). vicash matches on
  `PhysicalKey::Code(KeyCode::F1/F9/F10/F11)`. None of this depends on the
  bundle.
- What differs is the Mac keyboard: "the top row of keys… control different
  functions" (brightness, Mission Control, media). F-keys only reach the app
  with **Fn** held, or after turning on System Settings > Keyboard > Keyboard
  Shortcuts > Function Keys > "Use F1, F2, etc. keys as standard function keys"
  ([Apple Support 102439][support-fkeys]).
- **F11 conflict:** macOS binds "Fn-F11: Show the desktop" by default ([Apple
  Support 102650][support-shortcuts]). So vicash's F11 handler is intercepted
  unless the user turns off that shortcut. No default macOS shortcut uses F1,
  F9 or F10 (same source).
- Bundled or bare makes no difference to key delivery. The issues above are
  macOS-wide and need either README notes or ⌘-based fallbacks (e.g. ⌘, for
  the settings panel, ⌃⌘F for fullscreen, which is the macOS convention).

## 6. Other things in the codebase that change inside a `.app`

Found while reading the source; each may need its own ticket:

- **Self-updater (`src/updater.rs`)** swaps `current_exe()` in place. Inside a
  `.app` that is `vicash.app/Contents/MacOS/vicash`. Replacing it breaks the
  bundle seal from §3 and gives TCC yet another new identity. If the app is
  running translocated (still quarantined, launched from Downloads), the
  location is read-only ([Platform Security][gatekeeper]), so the swap fails.
  A macOS updater should download and replace the whole `.app`, or just open
  the release page.
- **ffmpeg lookup next to the exe (`src/ffmpeg.rs:24`)** would look in
  `Contents/MacOS/`. On macOS, Homebrew paths (`/opt/homebrew/bin`,
  `/usr/local/bin`) matter more. Also, a `.app` launched from Finder does not
  inherit the shell's `PATH`.
- **Interactive device picker (`src/capture.rs:67`)** already falls back when
  there is no terminal. That is the normal case for a `.app` launched from
  Finder, so the fallback becomes the main path on macOS.

## Sources

[avauth]: https://developer.apple.com/documentation/avfoundation/requesting-authorization-to-capture-and-save-media
[nscamera]: https://developer.apple.com/documentation/bundleresources/information-property-list/nscamerausagedescription
[nsmic]: https://developer.apple.com/documentation/bundleresources/information-property-list/nsmicrophoneusagedescription
[nshighres]: https://developer.apple.com/documentation/bundleresources/information-property-list/nshighresolutioncapable
[cfbundleidentifier]: https://developer.apple.com/documentation/bundleresources/information-property-list/cfbundleidentifier
[cfbundleexecutable]: https://developer.apple.com/documentation/bundleresources/information-property-list/cfbundleexecutable
[cfbundleiconfile]: https://developer.apple.com/documentation/bundleresources/information-property-list/cfbundleiconfile
[ent-camera]: https://developer.apple.com/documentation/bundleresources/entitlements/com.apple.security.device.camera
[ent-audio]: https://developer.apple.com/documentation/bundleresources/entitlements/com.apple.security.device.audio-input
[hardened]: https://developer.apple.com/documentation/security/hardened-runtime
[universal]: https://developer.apple.com/documentation/apple-silicon/building-a-universal-macos-binary
[bigsur]: https://developer.apple.com/documentation/macos-release-notes/macos-big-sur-11_0_1-universal-apps-release-notes
[tn3127]: https://developer.apple.com/documentation/technotes/tn3127-inside-code-signing-requirements
[sequoia]: https://developer.apple.com/news/?id=saqachfa
[support-open]: https://support.apple.com/en-us/102445
[support-fkeys]: https://support.apple.com/en-us/102439
[support-shortcuts]: https://support.apple.com/en-us/102650
[gatekeeper]: https://support.apple.com/guide/security/gatekeeper-and-runtime-protection-sec5599b66df/web
[rustc-darwin]: https://doc.rust-lang.org/rustc/platform-support/apple-darwin.html
[cargo-build-scripts]: https://doc.rust-lang.org/cargo/reference/build-scripts.html
[cb-readme]: https://github.com/burtonageo/cargo-bundle/blob/master/README.md
[cb-src]: https://docs.rs/crate/cargo-bundle/0.12.0/source/src/
[cb-plist]: https://docs.rs/crate/cargo-bundle/0.12.0/source/src/bundle/osx_bundle.rs
[cp-docs]: https://docs.crabnebula.dev/packager/
[cp-config]: https://docs.rs/crate/cargo-packager/0.11.8/source/src/
[cp-plist]: https://docs.rs/crate/cargo-packager/0.11.8/source/src/package/app/mod.rs
[winit-app-state]: https://docs.rs/crate/winit/0.30.13/source/src/platform_impl/macos/app_state.rs
[winit-menu]: https://docs.rs/crate/winit/0.30.13/source/src/platform_impl/macos/menu.rs
[winit-event]: https://docs.rs/crate/winit/0.30.13/source/src/platform_impl/macos/event.rs
[winit-macos]: https://docs.rs/crate/winit/0.30.13/source/src/platform/macos.rs

- Apple: [Requesting authorization to capture and save media][avauth], [NSCameraUsageDescription][nscamera], [NSMicrophoneUsageDescription][nsmic], [NSHighResolutionCapable][nshighres], [CFBundleIdentifier][cfbundleidentifier], [CFBundleExecutable][cfbundleexecutable], [CFBundleIconFile][cfbundleiconfile], [camera entitlement][ent-camera], [audio-input entitlement][ent-audio], [Hardened Runtime][hardened], [Building a universal macOS binary][universal], [Big Sur universal apps release notes][bigsur], [TN3127][tn3127], [Sequoia runtime protection news][sequoia]
- Apple Support / Platform Security: [Safely open apps (102445)][support-open], [Function keys (102439)][support-fkeys], [Keyboard shortcuts (102650)][support-shortcuts], [Gatekeeper and runtime protection][gatekeeper]
- Rust: [rustc apple-darwin platform support][rustc-darwin], [Cargo build scripts][cargo-build-scripts]
- Tools (source read at the stated versions): [cargo-bundle README][cb-readme], [cargo-bundle source][cb-src], [cargo-packager docs][cp-docs], [cargo-packager source][cp-config], winit 0.30.13 macOS backend ([app_state][winit-app-state], [menu][winit-menu], [event][winit-event], [platform/macos][winit-macos])
- Local experiments: `cc`/`strip`/`lipo`/`codesign` on macOS 15.7.7, Command Line Tools linker
