# Capture card audio on macOS through cpal / CoreAudio

Ticket: https://github.com/KenRylo-One/vicash/issues/4

## Answer

Yes. cpal 0.15 can open a capture card's audio as a CoreAudio input and play it out on macOS. Three things must change first:

1. **Output rate:** open the macOS output stream at the *input's* sample rate. The output unit converts to the speaker rate.
2. **MS2109 audio:** add a de-interleave mode that reads the MS2109's fake "96 kHz mono" stream as 48 kHz stereo. The existing mono mix does nothing on macOS.
3. **Device matching:** match the audio device by a stable ID or by USB vendor/product ID, not by name.

## Findings

### 1. Device and name

- USB Audio Class cards show up as plain HAL input devices. No driver is needed.
- cpal 0.15.3 reads the name from `kAudioDevicePropertyDeviceNameCFString` (`macos/mod.rs:165`). That is the USB product string.
- One MS2109 firmware names its audio "FY HD Audio" and its video "FY HD Video" ([kunichiko/MS2109-mono-to-stereo-mac](https://github.com/kunichiko/MS2109-mono-to-stereo-mac)).
- vicash's fallback (`audio.rs:114-118`) looks for the video name inside the audio name. With these names it misses, and vicash quietly opens the MacBook mic instead.
- cpal 0.17+ has `DeviceTrait::id()`, which returns `kAudioDevicePropertyDeviceUID` (v0.18.2 `macos/device.rs:431`). cpal 0.15 has no public stable ID.

### 2. Microphone permission (TCC)

- The capture card counts as a microphone. Apple's audio-input entitlement covers "audio input using Core Audio".
- A bundled `.app` needs `NSMicrophoneUsageDescription`. With the Hardened Runtime it also needs `com.apple.security.device.audio-input`. Without them, Apple says the app is terminated.
- A binary run from Terminal is prompted under Terminal's name.
- If access is denied, cpal delivers all-zero samples and raises no error ([cpal #329](https://github.com/RustAudio/cpal/issues/329)). vicash should treat a long run of zeros as a likely permission problem and show a hint.
- See `docs/research/macos-app-bundle.md` on the `research/macos-app-bundle` branch for the bundle side.

### 3. MS2109 (USB ID 534d:2109)

- The Linux kernel's `sound/usb/quirks-table.h` says these cards "claim 96kHz 1ch in the descriptors, but are actually 48kHz 2ch".
- The stream also starts with left and right swapped and out of phase. Linux corrects this with `stream_offset_adj=2` in `quirks.c`.
- macOS has no such correction, so cpal sees 1 channel at 96 kHz. kunichiko, ToadKing ("first left channel sample missing") and the Iksas gist all confirm this.
- So `mix_to_mono` does nothing here, because there is only one channel to mix.
- vicash needs a mode that takes the samples in pairs as L/R frames at 48 kHz, with an optional one-sample offset.
- `audio_relay.rs` must then be told 48000 Hz and 2 channels. Otherwise it serves 96 kHz mono WAV.

### 4. MS2130 (USB ID 345f:2130)

- The Linux kernel has no quirk for it. MacroSilicon lists it as 48 kHz stereo, and one VideoHelp user reports correct stereo.
- I found no reports of left-only audio on macOS.
- Not checked on hardware.

### 5. Buffer size

Measured with cpal 0.15.3 on a MacBook Air running macOS 15.7.7:

- **Default:** `BufferSize::Default` leaves the device setting alone. On the built-in speakers that is 512 frames, about 11.6 ms.
- **Fixed sizes:** `BufferSize::Fixed(n)` sets `kAudioDevicePropertyBufferFrameSize`. `n` must be in the device's range (14 or 15 to 4096 here), or the stream fails with `StreamConfigNotSupported`.
  - Once set, the size stays for the rest of the process ([cpal #1427](https://github.com/RustAudio/cpal/issues/1427), and seen in the test).
  - It does not affect other apps.
- **Recommendation:** keep Default. vicash's own sync-delay buffer is far larger than the device buffer.
- **Input rate:** opening an input at a non-default rate changes the device rate for every app. vicash always uses the default config, so it does not do this.

### 6. Output switching

- `default_output_device()` uses the DefaultOutput unit, which follows the system output choice. vicash's start-up path uses it.
- A device picked by name, as `set_output` does, gets a HalOutput unit fixed to that device.
  - On disconnect, its listener pauses the stream and reports `DeviceNotAvailable`.
  - vicash only logs that error, so the audio just stops.
- The default input has no disconnect listener at all.
- The `output_name` vicash displays goes stale when the system default changes.
- Fixed in cpal after 0.15:
  - A non-default output failing with "Invalid property value": fixed in 0.16 ([#946](https://github.com/RustAudio/cpal/issues/946)). Did not happen in the test.
  - The default output going silent when its device is unplugged: fixed in 0.18, which adds a `DeviceChanged` error ([#1178](https://github.com/RustAudio/cpal/issues/1178)).
  - Integer input formats broken ([#891](https://github.com/RustAudio/cpal/issues/891), fixed in 0.16). Doesn't affect vicash: CoreAudio reports f32.

### 7. Sample-rate mismatch (measured)

- Output streams that asked for 48000 Hz on the 44.1 kHz built-in speakers consumed about 48000 frames per second. This held for both the default and the by-name output path. So the output unit resamples.
- TN2091 says the input side does not resample. There cpal changes the device rate instead.
- vicash today opens the output at the output device's rate (44.1 kHz) while the input runs at 48 or 96 kHz, with no resampling in between. The result is wrong pitch and dropped samples. This never showed on Windows, where both sides are usually 48 kHz.
- **Fix:** on macOS, `build_streams` should open the output at the input's rate.

## Still to check on the real card

- The actual audio and video device names, the CoreAudio UID and model UID, and whether those contain the USB VID/PID.
- The left/right order of an MS2109 after de-interleaving.
- Whether an MS2130 on macOS fills only the left channel.
- Whether an unsigned or ad-hoc-signed `.app` gets a microphone prompt for CoreAudio input, or just silent zeros.
