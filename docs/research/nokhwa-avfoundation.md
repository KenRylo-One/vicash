# nokhwa's AVFoundation backend vs a direct objc2 capture

Research for [#3](https://github.com/KenRylo-One/vicash/issues/3), part of the macOS port map [#1](https://github.com/KenRylo-One/vicash/issues/1).

**Question:** Is nokhwa 0.10's macOS backend (`input-avfoundation`, pulled in by `input-native`) good enough to replace the Media Foundation path in `src/capture.rs`, or should vicash call AVFoundation directly (for example through `objc2-av-foundation`)?

## Answer

**Call AVFoundation directly through `objc2-av-foundation`, behind the same `CaptureController` / `SharedFrame` seam that `src/capture.rs` already uses.** Keep nokhwa for Windows.

nokhwa 0.10.11 with `nokhwa-bindings-macos` 0.2.4 (the versions in `Cargo.lock`) cannot hand back NV12. It labels NV12 device formats as YUYV and asks AVFoundation for packed 4:2:2 (`yuvs`). It can abort the whole process when it opens UVC devices that list more than one pixel format at the same resolution, which is what capture cards do. It also queues frames in an unbounded channel and returns the oldest one. The fixes are in open PRs that nobody has merged, and the maintainer says the macOS backend will be rewritten for 0.11. A direct backend is about 400 to 600 lines. It reuses the objc2 crate family that is already in `Cargo.lock`, and it gives vicash NV12 with no CPU conversion, device IDs that stay the same, an explicit choice of format and frame rate, and latest-frame-wins delivery.

Fallback: if the direct backend is late, nokhwa can be a stop-gap only with a `[patch.crates-io]` fork of `nokhwa-bindings-macos` that includes PR #246 (or #248), the same way vicash already vendors `nokhwa-bindings-windows`. Even then the frames arrive as YUYV and go through the CPU RGB decode.

## What vicash needs from capture

From `src/capture.rs`, `src/frame.rs` and `vendor/nokhwa-bindings-windows`:

- **NV12 fast path.** When the chosen mode is `FrameFormat::NV12`, vicash copies `width*height*3/2` bytes into `FrameData::Nv12` and the shader converts YUV to RGB. Every other format goes through `buf.decode_image::<RgbFormat>()` on the CPU (`src/capture.rs`, `run_once`). Note: `pixel_priority` puts YUYV *above* NV12, so on Windows a card that offers both gets the CPU decode path.
- **Mode selection.** vicash enumerates `compatible_camera_formats()` itself, scores them (`format_priority`: pixel format, then >= 30 fps, then fps, then closeness to 720p) and applies the result with `RequestedFormatType::Exact`.
- **Device by name.** `config.capture.device_name` stores `CameraInfo::human_name()`. `src/main.rs` maps it back to an index by comparing names, and the camera is then opened with `CameraIndex::Index`.
- **Low latency.** `SharedFrame` is a single latest-frame slot. The vendored Windows bindings set `MF_LOW_LATENCY = 1` on the source reader (`vendor/nokhwa-bindings-windows/src/lib.rs` around line 487).
- **Restart.** Changing the resolution or device stops the stream, drops the camera, sleeps 200 ms and opens it again.

## Findings: nokhwa 0.10.11 / nokhwa-bindings-macos 0.2.4

All line numbers refer to the crates.io sources of `nokhwa-0.10.11` (`src/backends/capture/avfoundation.rs`) and `nokhwa-bindings-macos-0.2.4` (`src/lib.rs`).

### Pixel formats: no NV12, CPU conversion always

- **NV12 is labelled as YUYV.** `raw_fcc_to_frameformat` maps `kCVPixelFormatType_420YpCbCr8BiPlanarVideoRange` (`420v`), `...FullRange` (`420f`) and the 10-bit `x420` all to `FrameFormat::YUYV` (bindings lib.rs:401-403). This came from upstream PR #193, "macOS: use YUYV for certain pixel types", which was a workaround for #100 (no usable frames on M1). #208 (M3, buffer about twice the NV12 size) was reported after it.
- **The output then asks for packed 4:2:2.** `open_stream` calls `output.set_frame_format(self.camera_format().format())` (avfoundation.rs:256). For YUYV that sets `videoSettings` to `kCMPixelFormat_422YpCbCr8_yuvs` (lib.rs:2339). So a card that is natively `420v` gets converted to `yuvs` by AVFoundation, and vicash then decodes YUYV to RGB on the CPU.
- **Asking for NV12 explicitly gives the wrong format.** `FrameFormat::NV12` maps to `kCVPixelFormatType_420YpCbCr10BiPlanarVideoRange`, which is 10-bit (lib.rs:2342). Upstream PR #246 says: "nokhwa doesn't actually seem to support 10-bit video ... `420f` shouldn't be mapped to YUYV (which is 4:2:2); this happens to work because AVFoundation happily converts the format internally".
- **`2vuy` (UYVY byte order) is also labelled YUYV** (`kCMVideoCodecType_422YpCbCr8`, lib.rs:396). The output still asks for `yuvs`, so AVFoundation hides the mismatch.
- **MJPEG.** `jpeg` and `dmb1` map to MJPEG (lib.rs:399), and the output asks for `kCMVideoCodecType_JPEG`.
- **One unknown FourCC breaks everything.** `AVCaptureDeviceFormat::try_from` returns `Err` for any FourCC that is not mapped (lib.rs:832-839). `try_ns_arr_to_vec` uses `?` (lib.rs:371-384), so one unusual format on a card makes `supported_formats()` fail, and with it `Camera::new`.
- **Row stride is ignored.** The frame callback copies `CVPixelBufferGetDataSize` bytes from `CVPixelBufferGetBaseAddress` (lib.rs:444-455). It never reads `bytesPerRow`, and for a planar buffer it never reads the per-plane addresses. PR #246: "AVFoundation actually returns planar data, but it's strided for alignment ... causing 'bad input buffer size'". In vicash, an RGB buffer of the wrong size is a hard `Err` that ends the capture thread (`src/capture.rs`, "unexpected frame size").
- Every frame is copied once into a `Vec` inside the callback (`.to_vec()`, lib.rs:452-454). vicash copies once more into its `Arc<Vec<u8>>`. That matches what vicash does on Windows.

### Resolution and fps selection

- **Picking a mode can abort the process.** `AVCaptureDevice::set_all` (lib.rs:1031-1087) loops over every format with the requested width and height. It keeps overwriting `selected_format`, but `selected_range` can still point at an earlier format. It also never compares the pixel format. Setting `activeVideoMinFrameDuration` to a range that does not belong to the active format makes AVFoundation throw `NSInvalidArgumentException`. Apple: "Attempting to set this property to a value not found in the active format's `videoSupportedFrameRateRanges` array raises an exception" ([activeVideoMinFrameDuration](https://developer.apple.com/documentation/avfoundation/avcapturedevice/activevideominframeduration)). That exception crosses a function that cannot unwind, so the process aborts. `Err` is never returned. Reported as upstream #247 (open, macOS 15/26, Apple Silicon, nokhwa 0.10.11): "aborts the whole process ... for cameras that expose more than one `AVCaptureDeviceFormat` at the same resolution — which includes most Logitech UVC webcams (420v + MJPEG variants per resolution)". Related: #180 (C922) and #202 (external UVC webcam). Fix PRs #246, #248 and #249 are all **open and not merged** as of 2026-12-08.
- `Camera::new` already calls `set_all` (avfoundation.rs:77) with whatever `RequestedFormatType::None` picks first. So vicash's probe-then-apply flow passes through the crashing path twice.
- **The fps list contains values that cannot be set.** `supported_formats` reports both the `minFrameRate` and the `maxFrameRate` of every range (lib.rs:812-825). `set_all` only accepts an fps that matches a range's **max** (lib.rs:1054-1058). So selecting a range minimum such as 15 in a 15-30 range fails with `SetPropertyError`. nokhwa's own docs say: "FPS adjustment does not work" (avfoundation.rs:45).
- `compatible_list_by_resolution` filters with `!=` instead of `==` (avfoundation.rs:159), so it returns every format *except* the requested one (PR #246). vicash does not call it.
- **Locking is broken.** `lock()` never sets `self.locked = true` (lib.rs:993-1021), so `unlock()` never calls `unlockForConfiguration`. The error check also passes a null pointer instead of an out-pointer, so it never detects a failure. As a side effect the lock stays held while `startRunning` runs, which stops the session from resetting the format. ffmpeg keeps the lock on purpose: "Unlock device configuration only after the session is started so it does not reset the capture formats" ([libavdevice/avfoundation.m](https://github.com/FFmpeg/FFmpeg/blob/master/libavdevice/avfoundation.m), around line 1418). A comment on #247 reports that the same bug causes `Lock Rejected` on the next format change.
- Apple says to set `activeFormat`, `activeVideoMinFrameDuration` and `activeVideoMaxFrameDuration` together, between `beginConfiguration()` and `commitConfiguration()` ([activeFormat](https://developer.apple.com/documentation/avfoundation/avcapturedevice/activeformat)). nokhwa sets the format in `new()` with no session at all, then sets it again in `open_stream` after `addInput`, with the comment "hurr durr im an apple api" (avfoundation.rs:250).

### Device names and IDs across reconnects

- `CameraInfo` holds `human_name = localizedName`, `description = "manufacturer: modelID - deviceType, position fN"` and `misc = uniqueID` (lib.rs:583-597).
- Apple: the `uniqueID` "persists on one system across device connections and disconnections, application restarts, and reboots of the system itself. You can store the value returned by this property to recall or track the status of a specific device in the future" ([uniqueID](https://developer.apple.com/documentation/avfoundation/avcapturedevice/uniqueid)). `localizedName` is only "a localized device name for display in the user interface" ([localizedName](https://developer.apple.com/documentation/avfoundation/avcapturedevice/localizedname)). Two identical cards have the same name.
- nokhwa can open a device by its uniqueID (`CameraIndex::String(id)` calls `deviceWithUniqueID:`, lib.rs:924-949). `CameraIndex::Index(n)` runs the query again and looks up the uniqueID of entry `n` (lib.rs:908-923), so the index is only as stable as the discovery order.
- **Enumeration.** `query_avfoundation` uses a discovery session with `BuiltIn*` types plus `AVCaptureDeviceTypeExternal` (lib.rs:572-581). Apple: `external` is available from **macOS 14.0**. `externalUnknown` is deprecated as of macOS 14.0, and its docs say "In macOS, use this type to specify external devices" ([external](https://developer.apple.com/documentation/avfoundation/avcapturedevice/devicetype-swift.struct/external), [externalUnknown](https://developer.apple.com/documentation/avfoundation/avcapturedevice/devicetype-swift.struct/externalunknown)). nokhwa 0.10.11 passes only `External`, so **capture cards are probably not listed on macOS 13 or earlier**. Upstream history: #98 (an HDMI capture device was not found), #155 and #172 (rename `externalUnknown` to `external`).
- For vicash: on macOS, persist `uniqueID` as the key and keep `human_name` only for display and as a fallback. That is a config change on both backends, because MSMF has a symbolic link that plays the same role.

### Low latency / buffering

- nokhwa never touches `alwaysDiscardsLateVideoFrames`, so it stays at Apple's default of `true`. Apple: "the output immediately discard frames that captured while the dispatch queue handling existing frames blocks in the `captureOutput(_:didOutput:from:)` delegate method" ([alwaysDiscardsLateVideoFrames](https://developer.apple.com/documentation/avfoundation/avcapturevideodataoutput/alwaysdiscardslatevideoframes)). This is the closest macOS equivalent of `MF_LOW_LATENCY`. AVFoundation has no "low latency" attribute for the source.
- **nokhwa defeats it.** The delegate copies each frame and pushes it into a `flume::unbounded()` channel (avfoundation.rs:88, lib.rs:496). The delegate queue never blocks, so AVFoundation never drops anything, and frames pile up in nokhwa's channel instead. `frame()` then calls `recv()` (the **oldest** queued frame) and drains everything newer (avfoundation.rs:285-291). Whenever vicash's capture loop falls behind, for example in the CPU YUYV to RGB decode at 1080p60, it gets the *stalest* frame and throws away the fresh ones.
- `frame()` also calls `refresh_camera_format()` on every frame (avfoundation.rs:283). That sends Objective-C messages to rebuild the fps list each time. The cost is small but it runs on the hot path.
- Apple also warns that holding sample buffers starves the device's buffer pool: "If multiple sample buffers reference such pools of memory for too long, inputs will no longer be able to copy new samples into memory and those samples will be dropped" ([captureOutput(_:didOutput:from:)](https://developer.apple.com/documentation/avfoundation/avcapturevideodataoutputsamplebufferdelegate/captureoutput(_:didoutput:from:))). A direct backend should copy and release inside the callback, which is what nokhwa does.

### Threading, run loop, permission

- **Threading.** The delegate is attached with `setSampleBufferDelegate:queue:` on a private serial GCD queue made by `dispatch_queue_create` (lib.rs:755-757, 2326-2333). No main-thread run loop is needed, so capture works from vicash's `capture` thread while winit owns the main thread. Apple: the delegate "is called on the dispatch queue specified by the output's `sampleBufferCallbackQueue`". `startRunning()` "is synchronous and blocks until the session starts running or it fails" ([startRunning](https://developer.apple.com/documentation/avfoundation/avcapturesession/startrunning())), so keep it off the UI thread. vicash already does.
- **Permission.** `nokhwa_initialize(cb)` calls `requestAccessForMediaType:` and `nokhwa_check()` reads `authorizationStatusForMediaType:` (nokhwa `src/init.rs:62-71`). vicash calls neither today. Apple: "The first time you create an `AVCaptureDeviceInput` ... the system automatically displays an alert", "Calling this method or attempting to start a capture session without a usage description raises an exception", and "until the [user] grants permission, the system only vends black video frames" ([requestAccess](https://developer.apple.com/documentation/avfoundation/avcapturedevice/requestaccess(for:completionhandler:))). The `.app` needs `NSCameraUsageDescription` in `Info.plist`. The macOS guide also lists the `com.apple.security.device.camera` entitlement ([Requesting authorization](https://developer.apple.com/documentation/avfoundation/requesting-authorization-to-capture-and-save-media)). Upstream #232 confirms that an entitlements file plus codesigning was needed. This is the same with either backend. Packaging is ticket #5.
- **Black frames.** Black frames before permission is granted look exactly like the "OBS shows a black feed" symptom in #1. Rule this out in #2.

### Other known open upstream issues (macOS)

| Issue | State | Summary |
|---|---|---|
| [#247](https://github.com/l1npengfih/nokhwa/issues/247) / [#180](https://github.com/l1npengfih/nokhwa/issues/180) / [#202](https://github.com/l1npengfih/nokhwa/issues/202) | open | `set_all` format/range mismatch, `NSInvalidArgumentException`, process abort on UVC devices |
| [#246](https://github.com/l1npengfih/nokhwa/pull/246), [#248](https://github.com/l1npengfih/nokhwa/pull/248), [#249](https://github.com/l1npengfih/nokhwa/pull/249) | open PRs | fixes for the above, plus the NV12/10-bit mapping, stride, and `compatible_list_by_resolution` |
| [#145](https://github.com/l1npengfih/nokhwa/issues/145) | open | two wired cameras at once raise an `NSException` panic |
| [#204](https://github.com/l1npengfih/nokhwa/issues/204) | open | `Camera::new` hangs with `AbsoluteHighest*`, and `None` gives "Not Found/Rejected/Unsupported" |
| [#208](https://github.com/l1npengfih/nokhwa/issues/208), [#100](https://github.com/l1npengfih/nokhwa/issues/100) | open | buffer is about twice the expected NV12 size (planar header and stride) |
| [#224](https://github.com/l1npengfih/nokhwa/issues/224) | open | camera not fully released after `stop_stream()` |
| [#245](https://github.com/l1npengfih/nokhwa/issues/245) | open | 0.10.11 fails to build if Cargo resolves `nokhwa-bindings-macos` 0.2.3 instead of 0.2.4 |
| [#86](https://github.com/l1npengfih/nokhwa/issues/86) | open | 0.11 roadmap: "Re-write MacOS backend" is not ticked |

Maintainer on #180: "The MacOS backend was written with pure tears and pain. I don't know either. Someone else wrote a complete from-scratch rewrite of macos backend using newly available crates, this will probably be fixed 0.11". The upstream repo has moved to `github.com/l1npengfih/nokhwa`. The `0.10` branch's last release is 0.10.11 (2026-05-15). The `senpai` (0.11) branch's macOS bindings still depend on `objc 0.2` plus `av-foundation 0.3`, and its last commit is from 2026-04-13.

Also in the source: the bindings create Objective-C objects with `alloc`/`new` (session, input, output, delegate, dispatch queue) and never release them. No `release` call or `Drop` exists for these in lib.rs, so every vicash restart (resolution or device change) leaks a session.

## What a direct objc2 AVFoundation backend takes

Crates: `objc2-av-foundation` 0.3.2, `objc2-core-media` 0.3.2, `objc2-core-video` 0.3.2, plus `objc2` 0.6, `block2` and `dispatch2`. Most AVFoundation features are on by default. `objc2-core-media` is **not** on by default and must be enabled ([features](https://docs.rs/crate/objc2-av-foundation/0.3.2/features)). `objc2` 0.6.x and `objc2-foundation` / `objc2-core-foundation` 0.3.2 are already in `Cargo.lock` through the GUI dependencies, so this adds little to the build. All generated methods are `unsafe fn` ([AVCaptureVideoDataOutput](https://docs.rs/objc2-av-foundation/0.3.2/objc2_av_foundation/struct.AVCaptureVideoDataOutput.html)). The API surface vicash needs is small:

1. **Enumerate.** Use `AVCaptureDeviceDiscoverySession` with `AVCaptureDeviceTypeExternal` on macOS 14 and later, and `AVCaptureDeviceTypeExternalUnknown` on older versions (optionally also `BuiltInWideAngleCamera`). Return `(uniqueID, localizedName, modelID)`.
2. **List modes.** For each entry in `device.formats`, read the media subtype FourCC (`CMFormatDescriptionGetMediaSubType`), the size (`CMVideoFormatDescriptionGetDimensions`) and each `videoSupportedFrameRateRanges` max. Map `420v`/`420f` to NV12, `yuvs`/`2vuy` to YUY2/UYVY and `dmb1`/`jpeg` to MJPEG. Keep unknown formats as "other" instead of failing. vicash's own `format_priority` can then score them. Put NV12 first on macOS.
3. **Configure** the same way ffmpeg does: `beginConfiguration`, `addInput`, `lockForConfiguration`, set `activeFormat` plus min and max frame duration from **the same** format's range, `addOutput`, set `videoSettings = { kCVPixelBufferPixelFormatTypeKey: '420v' }` (or `[:]` for device-native) and `alwaysDiscardsLateVideoFrames = true`, `commitConfiguration`, `startRunning`, then `unlockForConfiguration` after the start. Wrap the property setters in `objc2::exception::catch` so a rejected mode returns `Err` instead of aborting.
4. **Delegate.** Use `define_class!` to implement `AVCaptureVideoDataOutputSampleBufferDelegate` on a serial `dispatch2` queue. In `captureOutput:didOutputSampleBuffer:fromConnection:`, take the `CVPixelBuffer` and lock it read-only. Copy plane 0 (Y) and plane 1 (CbCr) row by row using `CVPixelBufferGetBytesPerRowOfPlane` into a tight `width*height*3/2` `Vec`, then unlock. Call `SharedFrame::publish` **directly** and send `UiEvent::FrameReady`. No channel, so the newest frame always wins, and AVFoundation's own late-frame dropping works.
5. **Lifecycle.** `stopRunning` on restart, with `Retained<>` handling release. Observe `AVCaptureDeviceWasDisconnectedNotification` and `AVCaptureSessionRuntimeErrorNotification` to surface errors and reconnect. Check permission with `authorizationStatusForMediaType` / `requestAccessForMediaType`.
6. **Optional later step: true zero-copy.** AVFoundation pixel buffers are IOSurface-backed. A Metal texture could be wrapped through `CVMetalTextureCache` and imported into wgpu via wgpu-hal. That removes the CPU copy, but it ties the backend to wgpu internals. Not needed for v1.

Size: about 400 to 600 lines in one `cfg(target_os = "macos")` module that exposes the same `enumerate / probe / spawn -> CaptureController` surface as `src/capture.rs`. ffmpeg's `libavdevice/avfoundation.m` (format/range pairing, lock across `startRunning`, `setAlwaysDiscardsLateVideoFrames`) is a proven reference for the call order.

## Comparison

| Need | nokhwa 0.10.11 on macOS | direct objc2 |
|---|---|---|
| NV12 with no CPU conversion | no: reported as YUYV, output forced to `yuvs`, CPU RGB decode | yes: `420v` through `videoSettings`, stride handled |
| Mode selection with UVC cards | can abort the process (#247), fps list has values that cannot be set | explicit, exceptions caught |
| Stable device key | `misc()` = uniqueID is available, Index depends on query order | uniqueID |
| Low-latency delivery | unbounded queue, returns oldest frame | latest-frame slot, AVFoundation drops late frames |
| macOS < 14 external devices | not listed | `ExternalUnknown` fallback |
| Maintenance | fixes in unmerged PRs, rewrite planned for 0.11 | owned in-tree, about 500 lines |
| Effort to first frame | small (already a dependency) | moderate |

## Sources

- nokhwa 0.10.11 crate source: `src/backends/capture/avfoundation.rs`, `src/init.rs`, `src/query.rs` (https://crates.io/crates/nokhwa/0.10.11)
- nokhwa-bindings-macos 0.2.4 crate source: `src/lib.rs` (https://crates.io/crates/nokhwa-bindings-macos/0.2.4)
- nokhwa-core 0.1.9: `RequestedFormat::fulfill`, `buf_yuyv422_to_rgb`
- Upstream issues and PRs: https://github.com/l1npengfih/nokhwa (issues listed above)
- Apple AVFoundation docs (linked inline): `alwaysDiscardsLateVideoFrames`, `uniqueID`, `localizedName`, `activeFormat`, `activeVideoMinFrameDuration`, `DeviceType.external` / `.externalUnknown`, `videoSettings`, `availableVideoPixelFormatTypes`, `startRunning()`, `captureOutput(_:didOutput:from:)`, `requestAccess(for:completionHandler:)`, "Requesting authorization to capture and save media", `AVCaptureSession.Preset.inputPriority` (not available on macOS)
- objc2-av-foundation 0.3.2 docs: https://docs.rs/objc2-av-foundation/0.3.2
- FFmpeg `libavdevice/avfoundation.m`: https://github.com/FFmpeg/FFmpeg/blob/master/libavdevice/avfoundation.m
- vicash: `src/capture.rs`, `src/frame.rs`, `src/main.rs`, `vendor/nokhwa-bindings-windows/src/lib.rs`, `Cargo.lock`
