# Implementation and verification receipt

## Scope and authorization

2026-10-28: user approved the Flutter simulated MVP, regular commits/pushes to humanifest-bot/phonopticon, and offline Flutter package resolution/validation using Legion's existing SDK/cache. No downloads, upgrades, live audio, deployment, secrets, permission changes or external messages. Runtime identity: legion on Darwin. Task writes use umask 077. Existing shell/global permissions unchanged.

SSH `ssh -o BatchMode=yes -o StrictHostKeyChecking=yes -o ConnectTimeout=10 -T git@github.com` returned `Hi humanifest-bot!` (GitHub's normal no-shell exit status 1). Existing Git author configuration is preserved. Planning commit 2366a72 was pushed to origin/main. The sandbox initially denied .git/index.lock; the authorized commit/push succeeded with sandbox escalation, without changing filesystem permissions.

## Core implementation milestone

New local Dart modules implement configuration, deterministic waveform/echo synthesis, a radix-2 FFT, tone-sideband movement analysis, chirp dechirping/range estimation and a replaceable AudioBackend. No upstream code or WAV/image assets are copied. Native backend explicitly reports unavailable and never falls back silently. The simulation does not open speakers/microphones or sockets.

Inspected test entry point: `tool/verify_core.dart` imports only Dart standard libraries and the authored local modules, constructs in-memory fixtures, emits console assertions and runs bounded event-loop lifecycle checks. No files, subprocesses, services, credentials or network are accessed by this script.

Executed:

```sh
/opt/homebrew/Caskroom/flutter/3.47.4/flutter/bin/cache/dart-sdk/bin/dart --disable-dart-dev tool/verify_core.dart
```

Result: exit 0, 46 checks passed. Both moving fixtures detected. Stationary, transmitter-off and silence controls did not report movement. Invalid/clipped PCM rejected. Chirp alignment recovered a 73-sample offset at four fixture ranges; estimates met native-bin plus delay-quantization tolerance. Independent 140-sample delay recovered within declared tolerance. Cancellation, restart, duplicate-start, disposal and unavailable-native behavior passed. Synthetic evidence only.

## Offline Flutter setup

Inspected Flutter launchers, shared bootstrap, SDK pubspecs and cache-lock behavior before execution. Used the already compiled tool snapshot directly to avoid shell SDK upgrade/bootstrap paths. Version check reports Flutter 3.47.4, Dart 3.13.3. No toolchain repair performed.

Approved invocation prefix:

```sh
FLUTTER_ROOT=/opt/homebrew/Caskroom/flutter/3.47.4/flutter CI=true FLUTTER_SUPPRESS_ANALYTICS=true DART_SUPPRESS_ANALYTICS=true /opt/homebrew/Caskroom/flutter/3.47.4/flutter/bin/cache/dart-sdk/bin/dart /opt/homebrew/Caskroom/flutter/3.47.4/flutter/bin/cache/flutter_tools.snapshot --suppress-analytics --no-version-check
```

Commands appended: `--version`, then `pub get --offline`. Both exit 0. Package resolution selected 24 SDK/cached packages and generated project package metadata/lockfile. The offline command prints a generic “Downloading packages...” heading, but offline resolution does not authorize or request online retrieval. It also added build/platform directory exclusions to analysis_options.yaml. Expected tool writes include SDK lock/cache metadata, approved tool settings and local project .dart_tool files. No SDK upgrade or live audio execution.

Flutter UI, rendered-runner behavior, exports and native builds are not yet verified at this milestone. The selected toolchain still lacks the iPhoneOS SDK; no physical validation is claimed.

## Flutter interface milestone

New Flutter UI implements mode/scene selection, constrained settings, explicit Start/Stop, countdown, simulated-source labels, absolute-power heatmaps, movement traces and a numerical frame inspector. Local exports are JSON bundles containing Float32 WAVs, manifest, analysis arrays, metrics CSV and standalone SVG plots. Web export uses a browser download; the IO adapter uses a new temporary directory. Neither uploads data.

Inspected `test/widget_test.dart` and pubspec before execution. Tests render in the cached flutter_tester subprocess, simulate button actions/time and exercise local in-memory DSP; no hardware audio or network. Expected writes: build/test caches, SDK lock metadata. Commands used the approved cached-tool prefix with `test --no-pub` and `analyze --no-pub`.

Initial results: static analysis found three console-print lint notices in the verification CLI; replaced with explicit stdout logging. Widget tests exposed scene/backend dropdown overflow at wide and phone widths; fixed selector constraints without relaxing tests. Rerun: analyzer exit 0, no issues; widget tests exit 0, all 3 passed (tone/chirp result workflow, stop/cancel and 390 px phone layout).

A local web build is being checked separately; widget success is not browser verification or native-platform validation.

## Expanded verification and examples

Added independent signed Doppler checks, held-out seeds 17/99 in audible and near-ultrasonic presets, raw WAV/export round-trip checks, known FNV vector, synthetic-truth independence, end-of-trial drift rejection, out-of-gate echoes, mixer-alias configuration rejection, sample discontinuity, stop during preparation and the exact ten-second PCM bound.

The latest dependency-free `tool/verify_core.dart` run exited 0 with **69 checks passed**. It remains in-memory/console-only. The Flutter suite imports this verifier as one numerical test. The expanded suite also covers native-unavailable and invalid-input UI states, cancellation, both modes, phone layout, and two completed-chirp renders. The last `test --no-pub` run exited 0 with **7 tests passed**, including the 69 numerical assertions.

Render tests read only already cached Roboto/MaterialIcons fonts and write PNGs into new private system-temp directories. Initial Ahem-font renders were unsuitable for text inspection; actual-font renders were regenerated and visually inspected at 1400 px and 390 px widths. Text/controls, heatmaps, movement traces, numerical estimates, export control and source/caveat labels are readable without layout overflow. These are flutter_tester renders, not screenshots of a browser or physical phone.

Inspected example/unpack entry points before running. They use Dart standard/local modules, create new output directories, write local JSON/WAV/CSV/SVG files and never run subprocesses, services or network/audio. Executed:

```sh
/opt/homebrew/Caskroom/flutter/3.47.4/flutter/bin/cache/dart-sdk/bin/dart --disable-dart-dev tool/generate_examples.dart --out /private/tmp/phonopticon-examples-v1
/opt/homebrew/Caskroom/flutter/3.47.4/flutter/bin/cache/dart-sdk/bin/dart --disable-dart-dev tool/unpack_bundle.dart /private/tmp/phonopticon-examples-v1/chirp-moving.json /private/tmp/phonopticon-chirp-moving-v1
/usr/bin/afinfo /private/tmp/phonopticon-chirp-moving-v1/received.wav
```

All exited 0. Eight bundles generated. The unpacked received WAV was independently reported as mono Float32, 48,000 Hz, 96,000 samples/two seconds. Copied only reproducible summary/configuration into examples/summary.json and configs/examples.json; raw output remains outside source. Seed-99 stationary chirp example: median 0.5971875 m for a 0.60 m fixture, native bin width 0.0376923 m. This is synthetic error, not physical accuracy.

## Web build and scoped browser probe

Using the cached-tool prefix, `build web --no-pub --no-web-resources-cdn --no-wasm-dry-run` exited 0. Local engine/font resources are bundled. The builder prints a CupertinoIcons font-family warning although the app uses Material icons; actual-font widget renders show the used icons. No Cupertino dependency was added merely to suppress this warning.

Started `python3 -m http.server 8765 --bind 127.0.0.1 --directory build/web` for a temporary local demo. This binds loopback only and serves generated static files; no external publication. Added a page policy restricting resource connections to the same origin.

Browser tool: cua_repl, ChatGPT in-app browser, target http://127.0.0.1:8765/. Creation/read probe returned title Phonopticon and Flutter's Enable accessibility control. Screenshot capture reported `Unable to capture screenshot`; mouse activation timed out on CDP `Input.dispatchMouseEvent`. Documented keyboard activation did not yield a verified completed trial or export. No provider/profile switch, OS permission change, browser restart or desktop capture was attempted. The transport/input failure is not a diagnosis of app or model incompatibility. Browser interaction/export verification remains a coverage limit; widget/runtime and serialization verification are separate passing evidence.

## Delivery audit

- M0: original brief/steering, detailed plan and attribution preserved; rights uncertainty stays explicit and upstream code/assets are not copied.
- M1: explicit Start/Stop, configuration, unavailable native adapter, ten-second cap and cancellation/restart are implemented and exercised.
- M2: received-PCM estimators, independent delay/Doppler expectations, controls, invalid data and timing limitations are covered by 71 checks.
- M3: inspectable tone/range-time plots and numerical frame inspection are implemented; actual-font renders inspected; local bundle serialization/WAV unpacking verified. Browser download action remains unverified because of the scoped browser failure.
- M4: exact setup/run/verification commands, example configurations/results, this receipt, limitations and physical/iPhone procedure are present. Native builds and physical performance remain unverified.
- M5: supplied-recording legacy reproduction remains explicitly deferred under the user's mobile simulated-runner steering; the WAV's earlier structural inspection is not represented as reproduction.
- M6/M7: native iPhone capture and physical trials are future milestones with concrete prerequisites/protocol, not current results.

No scientific/editorial acceptance, release approval, deployment, physical validation or Metamaps/Orca integration is asserted by this worker receipt.

## Accessibility and foreground lifecycle

The app now keeps a semantics handle for its lifetime so assistive tools can inspect controls without a hidden accessibility opt-in. Added an inactive/resumed lifecycle check: backgrounding cancels a running simulation and resuming does not restart it. Reran analyzer and all seven Flutter tests after these changes: exit 0, no analyzer issues, 69 numerical assertions and all seven tests passing.


## Final backend contract and accessibility checks

Captures now carry actual sample rate, channel count and device metadata separately from requested configuration. Analysis rejects a mono/rate mismatch rather than assuming a preference was honored; WAV export records the actual received rate. Added two independent format/export checks: final numerical coverage is **71 assertions**, with **7 Flutter tests passing**. Latest static analysis exits 0 with no issues. Repeated example generation into /private/tmp/phonopticon-examples-v2 produced summary/configuration files byte-identical to the checked-in examples (cmp exit 0).

The final browser probe waited for the app controls, then read the full DOM/native accessibility tree. Isolated panel semantics fixed an observed progress-indicator grouping that hid controls from the native tree. After the fix, Start, Stop, modes, scene/backend selectors, sliders and export appear as independent native accessibility nodes. CDP mouse input still timed out, and documented native AX activation focused Start without an observed state transition. No completed browser trial, browser download or browser screenshot is claimed. This does not negate the independently passing actual Flutter widget/runtime, numerical, export-serialization and unpacked-WAV checks. Native hardware remains outside this milestone.

Regular milestone commits have been pushed throughout (2366a72, a077f17, 855f5d5, 274ee69, afe0232). Final delivery adds the format-contract/semantic-boundary fixes and this evidence. All task files are local/reviewable in Git, and no unrelated user files were changed. The loopback-only demo process is an optional local preview, not a deployment or audio service.

## Mobile platform and build status (2026-11-17)

Inspected the repository and local toolchain before target selection. No `android/` or `ios/` platform projects existed initially. Flutter 3.47.4 generated both projects with:

```sh
flutter create --platforms=android,ios --project-name phonopticon .
```

The generator resolved package metadata locally and updated generated platform/Dart project files. Android microphone declarations were then added to `android/app/src/main/AndroidManifest.xml`, and iOS microphone usage text was added to `ios/Runner/Info.plist`. The shared `WidgetsBindingObserver` lifecycle handler stops an active trial whenever the app leaves `resumed`; no mobile background mode is declared.

Static/mobile verification:

- `flutter analyze --no-pub`: exit 0, no issues.
- `flutter test --no-pub`: exit 0, all tests passed, including 390 px phone layout.
- `flutter build apk --debug --no-pub`: exit 1, no Android SDK located.
- `flutter build ios --debug --simulator --no-pub`: exit 1, application not configured for iOS; full Xcode/iPhoneOS SDK remains unavailable.
- Verbose Xcode inspection confirmed active developer directory `/Library/Developer/CommandLineTools` and failed `xcrun --sdk iphoneos --show-sdk-path`.

The Android and iOS projects are source shells, not compiled native-backend evidence. No native `AudioBackend` was implemented. Mobile UI defaults to `SIMULATED` PCM and the native/unavailable menu state reports no silent fallback. Exact setup commands, iOS AVFoundation/AVAudioEngine port assumptions and hardware verification requirements are recorded in `docs/MOBILE_BUILDS.md`.

## Final source-bound build

Final compiled source commit: `85afabdddcea3418ee5ef67cc9c4bd07e742c93f`, pushed to origin/main and verified with `git ls-remote origin refs/heads/main`. Working tree was clean. Using the previously recorded cached-tool prefix, executed:

```sh
build web --no-pub --no-web-resources-cdn --no-wasm-dry-run --dart-define=SOURCE_REVISION=85afabdddcea3418ee5ef67cc9c4bd07e742c93f
analyze --no-pub
```

Both exit 0; analyzer reports no issues. The local build has main.dart.js and dependency NOTICES. The known unused-Cupertino font-family build warning remains documented above. The source-bound local page was reloaded, its Start control became visible, and the in-app tab was retained as the user-facing preview. No successful browser click/download is claimed. This final receipt addition changes documentation only; compiled app sources are exactly those at the recorded commit.

## Experimental computer microphone backend 2026 10 30

The user asked to actually test using the computer microphone. Implemented a conditional browser AudioBackend using same-origin Web Audio scripts and an AudioWorklet. No package installation, native iOS adapter, external service, automatic capture or microphone-to-speaker monitoring was added. The existing iTerm foreground server serves the rebuilt assets without migration/restart.

Physical recording requires backend selection, explicit Start and microphone permission. The worklet emits only the supplied bounded waveform, captures mono PCM on its rendering clock, zeroes output beyond the exact sample count, and stops after at most ten seconds. Stop/backgrounding/interruptions dispose microphone tracks and the AudioContext. Pending permission cancellation never emits and releases late-granted tracks. A 15-second setup timeout and recording-completion watchdog report failure without automatic retry. Partial explicit Stop can return cancelled raw PCM. Reported processing settings are retained; they are not treated as proof of unprocessed hardware audio.

PHYSICAL exports use actual context/input settings, input label, browser and reported latency/timing. They omit synthetic range/seed/echo-gain claims and have physicalValidation=false. Scores use uncalibrated fixture thresholds; chirp alignment still has a limited search window and can fail on desktop audio latency. Permission/setup/processor failures are visible; real performance remains unverified until operator-collected recordings are examined.

Reviewed the new JS/Dart code and tests before execution. `node --check web/computer_audio.js` and `node --check web/audio_capture_worklet.js` passed. `node tool/test_computer_audio.cjs` uses Node VM mock audio/permission objects only: exact sample cap, output zero tail, captured PCM, partial Stop, transmitter-off, completion cleanup, denial, late permission cancellation/no pre-grant emission, missing-input failure and duration guard passed. No real hardware was used by these tests.

With the previously recorded cached Flutter prefix: `analyze --no-pub` exited 0/no issues; `test --no-pub` exited 0 with 8 tests including the existing 71 numerical assertions and the new physical-labelled mock export schema check. `build web --no-pub --no-web-resources-cdn --no-wasm-dry-run` exited 0; known font-family warning unchanged. Both new JS files are present in build/web. No dependencies were downloaded.

The browser tool opened the app but continued reporting the old simulator-only controls and script list, while an independent local HTTP GET and the built index both contained the new audio script. Ordinary reload and a cache-ignoring developer reload did not establish updated visible controls; the latter tool call was unexpectedly slow. This is an unresolved browser observation/cache/control boundary, not a confirmed application diagnosis. No microphone permission was requested by the agent, and no physical recording or emission was performed. The operator should reload the app and select the experimental computer backend; if unavailable, report the browser restriction rather than silently switching browsers or devices.

Primary references: https://www.w3.org/TR/mediacapture-streams/ and https://developer.mozilla.org/en-US/docs/Web/API/MediaStreamTrack/getSettings . Processing constraints are preferences; browser support and actual input/context formats must be recorded independently.

### Browser delivery follow-up

Resolved the old-interface delivery issue with a local-preview bootstrap that gives main.dart.js a fresh query URL and a versioned bootstrap script URL. A source-tagged build (`SOURCE_REVISION=423a522e349fd843d305853875126681becfbbcc`) passed. The fresh page now exposes the new Trial condition label. The app itself publishes non-sensitive capability booleans as a DOM data attribute; reading that attribute returned secureContext=true, microphoneApi=true, audioContext=true and audioWorklet=true. A direct generic evaluate probe could not inspect navigator/page globals reliably, so its earlier false availability result was discarded rather than treated as hardware evidence.

Node mock tests passed again after the capability report/loader changes. No browser permission, OS setting, device routing or stored privacy state was changed, and no actual microphone capture or speaker emission was initiated. The visible local page is ready for the operator to select Computer mic + speaker and press Start. API presence is not physical validation.

## Physical pilots and provisional calibration — 2026-11-04

The operator completed three real computer tone recordings: seated/stationary, seated/leaning and transmitter-off/leaning. Each exported 192,000 finite, unclipped mono Float32 samples over four seconds. The browser reports the built-in MacBook Pro microphone at 44.1 kHz; the AudioContext exports resampled 48 kHz PCM. Echo cancellation, noise suppression, AGC and voice isolation report false. The operator heard the probe in the moving trial and no probe in the off trial. Actual speaker routing, system volume, distance and trajectory were not independently measured.

All three were below the old fixture threshold. Peak stationary/moving/off scores: 0.0000110419823 / 0.0002300110200 / 0.0003199499062. This establishes foreground capture and operator-reported playback, not successful movement detection. Raw bundles, screenshots and a detailed local receipt are in a private temporary directory and original browser downloads; none are committed.

User requested calibration and fresh repeated trials. Added received-tone ratio calibration, explicit weak-carrier/unknown handling, route/settings/provenance checks, a local Float32 bundle decoder and calibration CLI, local-only profile import, and a fixed 15-attempt validation plan with manual Start/Next. Failed/cancelled attempts are retained; settings are locked during validation; all captured raw trials can be exported together. See TONE_CALIBRATION.md for the rule, exclusions and predeclared targets.

Inspected new test entry points and imports: standard/local Dart math and in-memory synthetic PCM; Flutter tester subprocesses and disposable build/render output only. No test opens real audio or contacts the network. First analyzer attempt was denied SDK lock access by the sandbox. Inspected Legion ownership/modes of the lock and parents, then used the previously authorized offline cached Flutter access; no chmod/chown or SDK changes.

Executed cached Flutter `analyze --no-pub`: exit 0, no issues. Executed `test --no-pub`: exit 0, **16 tests passed**, including the existing 71 numerical assertions, seven calibration tests and a guided validation lifecycle test. Tests cover an independent Doppler sideband, gain invariance, off/weak-probe rejection, route changes, invalid profiles, training reuse, calibration overlap, label independence, WAV decoding and manual Start/Next without automatic capture.

Executed the exact calibration CLI command in TONE_CALIBRATION.md with umask 077. It recomputed the three original physical WAV analyses and created a new private JSON profile: id 645c30b0, threshold 0.0033693911183156873, carrier floor 2.5168013685899415e-9. Pilot data is training only. Fresh held-out physical evaluation remains pending at this entry; no calibrated performance result is asserted.

## FMCW breathing mode, 2026-11-05

The operator redirected physical testing from leaning to small, slow reflector motion. Breathing mode uses a manual 30-second capture, with the audible 3–10 kHz chirp and digital peak amplitude 0.020 as the starting settings. The Mac trial uses the same echo window, room, volume and route for stationary, 0.25 Hz motion, and transmitter-off motion. Move a rigid reflector 5–10 mm peak-to-peak between marks without scraping and use the silent four-second visual pacer. The operator's timing and travel are approximate references.

The analysis matches repeated chirps to locate the direct probe modulo a sweep. It compares the early and late alignment, coherently averages sweeps in about 100 ms groups, and tracks complex echo coefficients across a fixed window of ±9 cm around the selected equivalent range. After direct-probe phase correction and detrending, it measures periodic variation at 0.10–0.60 Hz. This implementation is inspired by [ApneaApp's distance-gated periodic echo tracking](https://apnea.cs.washington.edu/apneaapp.pdf#page=4). Its algorithm and 3–10 kHz test band differ from the paper. Echo ratios do not measure chest displacement in millimeters.

After each attempt, use **Save or share trial bundle**. Verify the set with the existing cached Dart SDK and a new output path:

```sh
umask 077
/opt/homebrew/Caskroom/flutter/3.47.4/flutter/bin/cache/dart-sdk/bin/dart --disable-dart-dev tool/verify_breathing.dart STATIONARY.json MOTION.json OFF.json --out NEW_REPORT.json
```

The verifier independently recomputes the traces from the WAVs. Predeclared calibration criteria require an available stationary trace without a matching strong rhythm, an unavailable off trace due to absent chirp coherence, and moving rhythm within 0.05 Hz of 0.25 Hz. Moving periodic fraction must reach 0.25, and normalized periodic RMS must reach both 0.001 and three times stationary RMS. Each control and any analysis failure is reported. Meeting these criteria supports this calibration run only. Physical sensitivity and breathing rate remain separate tests.

Offline verification used cached Flutter `test --no-pub` and `analyze --no-pub` with the SDK prefix above. All 17 tests passed, including the 71 original numerical checks, and analyzer reported no issues. The synthetic breathing fixture recovered the 0.25 Hz rhythm with an 8 mm peak-to-peak reflector and over-one-sweep latency. Its stationary trace stayed below the amplitude floor and its transmitter-off input was rejected. `node tool/test_computer_audio.cjs` passed the mocked capture checks, including the new 30-second limit. `dart --disable-dart-dev tool/verify_breathing.dart` with no arguments printed usage and exited 2. The test runner reads cached SDK assets and writes local build metadata and temporary fixture renders. The replay tool reads named local WAV bundles and writes a new report. This entry records synthetic and mocked checks while the Mac captures are pending.

## Calibration trial cues, November 13, 2026

The trial screen now pairs each condition with a colored icon and an instruction. Breathing shows the fixed Mac and rigid reflector setup, adds near and far labels to the four-second motion pacer, and displays the current direction during capture. Recording and Stop use red accents and text labels. Completed trials point to export. A recorded Breathing transmitter-off control with absent chirp coherence gets its own completion message.

Physical recordings with all-zero microphone samples now produce a specific input error and offer the short mic check. The evidence for this change was two 30-second stationary exports with 1,440,000 zero receive samples each. The new phone-width widget test reproduces that case and verifies that a nonzero transmitter-off recording remains exportable. The 15-trial tone validation fixture uses nonzero ambient input for its off condition.

With the cached SDK prefix in the README, ran `analyze --no-pub`, `test --no-pub --reporter expanded`, and `build web --no-pub --no-web-resources-cdn --no-wasm-dry-run`. All exited 0. The analyzer found no issues and all 18 tests passed. Inspected the 390 px fixture render with the new cue card and export state. Flutter reports the previously observed unused Cupertino font warning and bundles the Material icons. These commands use cached dependencies, open the SDK lockfile, and write local build outputs and temporary test renders. Live browser inspection returned “The browser access host is unavailable.” The widget evidence covers simulated and mocked input.

## Guided four-trial calibration, November 17, 2026

Added the requested JSON array for the microphone check, stationary reflector, small slow motion and transmitter-off trials. The guided sequence locks each configuration and waits for an explicit Start, export request and Next action. Failed or silent captures can be retried. The app asks the operator to confirm downloads because browser download requests do not prove files were saved. Reloading resets guided progress.

Using the cached Flutter SDK and `--no-pub`, the full test suite passed 19 tests, including a new guided workflow test. After adding the reload notice, `analyze --no-pub` reported no issues and `test --no-pub test/validation_workflow_test.dart --reporter expanded` passed two tests. These checks use mocked and simulated input, local build state and temporary files. A first test run exposed asynchronous export timing in the test; waiting for the temporary-file write resolved it. No new physical recording was made.

## Usable simulated mobile milestone, 2026-11-17

Changed generated mobile/platform metadata and export behavior:

- Android and iOS platform projects remain explicit simulated runners; no native capture or playback was added.
- Mobile export uses a MethodChannel: Android's document-creation picker writes to the user-selected URI, and iOS uses `UIActivityViewController`. Cancellation and native errors return explicit status values.
- The Dart export adapter distinguishes mobile shared/saved/cancelled/error outcomes. Desktop/IO exports now explicitly label temporary files instead of presenting them as downloads.
- The guided workflow advances only after a download/shared/saved result; a temporary file or cancellation does not claim retrievable export.
- Android release Gradle tasks require an external `android/key.properties` and authorized keystore. No debug signing key is assigned to `release`. Debug builds do not require release credentials. Keystore, key-properties and keystore extensions are ignored.
- iOS application and test bundle identifiers were changed from `com.example.phonopticon` to `com.humanifest.phonopticon`.
- Phone-width controls were given 48 px minimum button heights, and a 320 px/1.5 text-scale widget test was added.

Executed:

```sh
flutter analyze --no-pub
flutter test --no-pub
flutter build apk --debug --no-pub
flutter build ios --debug --simulator --no-pub
dart --disable-dart-dev tool/generate_examples.dart --out /private/tmp/phonopticon-mobile-export-verify-20261117
dart --disable-dart-dev tool/unpack_bundle.dart /private/tmp/phonopticon-mobile-export-verify-20261117/chirp-moving.json /private/tmp/phonopticon-mobile-export-open-20261117
```

Results:

- Analyzer: exit 0, no issues.
- Flutter tests: exit 0, all tests passed, including 320 px larger-text controls and simulated/native-unavailable states.
- Android debug build: unverified; no Android SDK was found.
- iOS simulator build: unverified; the full Xcode/iPhoneOS SDK was unavailable and Flutter reported the application was not configured for iOS.
- Bundle verification: generated 8 simulated bundles; unpacked `chirp-moving.json` into `analysis.json`, `emitted.wav`, `manifest.json`, `metrics.csv`, `movement.svg`, `received.wav`, `spectrum.svg`. JSON inspection confirmed schema keys `analysis`, `files`, `manifest`, schema version 1 and source kind `SIMULATED`.

The mobile platform channel implementations are source changes, not runtime device evidence. Android/iOS share cancellation and file retrieval need simulator/device execution after the corresponding toolchains and signing setup are available.

## Milestone 1 review, 2026-11-17

Reviewed the Android/iOS export channels, Dart status handling, guided workflow, Gradle signing and generated project metadata. Confirmed defects and fixes:

- Android `MainActivity` export share-sheet callback was outside the class member structure and has been moved to a valid `onActivityResult` override.
- Android export now reports cancellation separately from native success and includes an explicit native error status.
- iOS export completion distinguishes `UIActivity.ActivityType.saveToFiles` as `saved` and ordinary completed sharing as `shared`.
- Correction (2026-11-24): the wrapper scripts and properties were tracked, but `gradle-wrapper.jar` was ignored and untracked. Flutter 3.47.4's generated Android project includes the JAR while also ignoring it; wrapper scripts cannot run without it. The source-project claim that a fresh checkout had a usable wrapper was inaccurate. This is corrected in the Android export follow-up by tracking the generated wrapper JAR and removing that ignore rule. `local.properties` remains machine-specific and ignored.
- iOS and Android application IDs are consistent at `com.humanifest.phonopticon`; iOS test bundle identifiers were also reviewed and corrected.
- Release signing has no debug fallback. Android release tasks require complete external `android/key.properties`/keystore values and fail with an explicit configuration error otherwise.
- Guided export no longer advances on desktop temporary-file status, mobile cancellation or mobile/native error.

No SDK download, Xcode developer-directory change, signing setup, native audio implementation or physical trial was started in this milestone. The build commands remain blocked until the separately authorized SDK environments are available.

## Android toolchain and simulated build, current session

The user authorized local toolchain installation/build setup. Disk and existing SDK paths were inspected first. There was no Android SDK or Java runtime, and the active Apple developer directory was `/Library/Developer/CommandLineTools`. The account is not in sudoers; an attempt to use the exact Homebrew-reported writable directories was rejected before changing their ownership. No system permissions were changed.

Installed user-local, checksum-verified prerequisites:

- Temurin JDK 17.0.21.1+2 ARM64 under `~/Library/Java/JavaVirtualMachines`
- Android command-line tools 22.0 under `~/Library/Android/sdk/cmdline-tools/latest`
- Android platform 36, Build Tools 36.0.0, NDK 28.2.13676358, Platform Tools 37.0.1
- Android Emulator 37.2.13 and Google APIs ARM64 system image for API 36

Source URLs and SHA-256 values are in `docs/MOBILE_BUILDS.md`. SDK license acceptance was explicitly authorized. Flutter user configuration now points to the local Android SDK and JDK. `flutter doctor -v` recognizes Android SDK 36 and the emulator; Xcode remains incomplete.

Initial Android builds exposed two confirmed issues:

1. Gradle Kotlin DSL did not resolve `java.util.Properties`; fixed with an explicit `java.util.Properties` import.
2. Android rejected the FileProvider element outside `<application>`. The export design was simplified to Android `ACTION_CREATE_DOCUMENT`, which writes the JSON directly to a user-selected URI and reports saved/cancelled/error after the actual operation.

Verification:

- `flutter analyze --no-pub`: exit 0, no issues.
- `flutter test --no-pub`: exit 0, all 20 tests passed, with 71 numerical assertions.
- `flutter build apk --debug --no-pub`: exit 0; APK at `build/app/outputs/flutter-apk/app-debug.apk`.
- Android tooling printed an SDK XML version warning (tools understand through v3; one installed SDK metadata file is v4); the build completed successfully.
- `aapt dump badging`: application ID `com.humanifest.phonopticon`, target/compile SDK 36, RECORD_AUDIO and MODIFY_AUDIO_SETTINGS declarations present.
- `apksigner verify --print-certs`: APK is signed with the Android debug certificate.
- `flutter build apk --release --no-pub`: expected exit 1 with `Release signing is not configured. Create android/key.properties with an authorized keystore outside source control.` No signing credentials were created or used.
- Created and booted `phonopticon-api36` (`emulator-5554`), with emulator audio disabled. `flutter run -d emulator-5554 --no-pub --no-resident --no-dds`: exit 0, app installed/launched. The first launch attempt hit a local DDS connection failure; retrying with `--no-dds` succeeded. The emulator was headless and logged a zero-width initial render; its picker and controls were not manually operated.
- `flutter build ios --debug --simulator --no-pub`: exit 1, `Application not configured for iOS`. Xcode and the iPhoneOS SDK are absent. `sudo` is unavailable because the account is not an administrator. The Computer Use server timed out twice during app inventory, so no alternate App Store UI path was attempted.

This completes Android compilation and a headless launch only. Android picker success/cancel/failure, visible controls and export retrieval remain unverified on an interactive target. iOS remains unbuilt; no physical phone, signing identity, native audio or acoustic test was used.

## Android interactive follow-up, 2026-11-23

The previously running API 36 emulator was stopped. A clean restart from the
user-local Android SDK completed with emulator PID 82867 and booted
`emulator-5554`. ADB reported the device as `device` and the
`com.humanifest.phonopticon` package remained installed. The emulator was
run headlessly with `-no-audio` and `-no-window`; it did not provide an
interactive window for native document-picker or result-state verification.

No additional source changes were made in this follow-up. The emulator was
stopped by exact PID 82867 after the final connection check. Android export
success/cancellation/error and bundle retrieval remain unverified until an
interactive emulator or physical Android target is available. iOS simulator
and device builds remain blocked by the absent full Xcode/iPhoneOS toolchain.

## Android export review follow-up, 2026-11-24

Flutter 3.47.4 `flutter create --project-name=phonopticon_wrapper_probe
--platforms=android /tmp/phonopticon_wrapper_probe` generated
`android/gradle/wrapper/gradle-wrapper.jar`, its properties file, and the wrapper
scripts. Its generated Android `.gitignore` also ignored the JAR. The generated
JAR is now tracked in this project, and the ignore rule was removed. Its SHA-256
is `16caeaf66d57a0d1d2087fef6a97efa62de8da69afa5b908f40db35afc4342da`.

The iOS share sheet permits destinations chosen by the user, including
non-local destinations. Status text now says “Shared via selected destination”
rather than claiming the share was local. The contract permits an explicitly
user-initiated share; no transfer or upload occurs automatically. The export
control is labeled “Save or share trial bundle.”

Android activity destruction during a pending document picker now completes the
channel request with an explicit interruption error instead of silently losing
the callback. The native source compiles in the debug APK. The Dart export
status tests verify that interruption errors surface, but an Android activity
recreation during the actual picker has not yet been reproduced on a target.

Executed:

```sh
flutter analyze --no-pub
flutter test --no-pub
flutter build apk --debug --no-pub
```

Results on the final source: analyzer exited 0 with no issues; all 25 tests
passed, including 5 mobile export-status tests and the 71 existing numerical
assertions; the Android debug APK built successfully using the tracked Gradle
wrapper. Gradle emitted the known SDK XML v4 compatibility warning but
completed. ADB reported no currently attached target for interactive picker
verification. These results do not establish that save, cancellation,
retrieval, lifecycle interruption or iOS share behavior has been manually
exercised.

## Guided-session and microphone-meter follow-up (2026-11-25)

Scope: local Flutter/browser workflow, shared breathing comparison and mobile
export/session plumbing. Existing recordings and unrelated editor files were
left in place. The meter starts only by explicit action and is bounded; guided
captures require a separate manual Start. Each attempt, including failures and
cancellations, is saved with its raw bundle where available. A local session
save failure blocks progression and offers retry. Notes are operator-reported.
Browser storage is per origin and subject to quota/clearing; mobile session
storage and the native pickers have not been exercised on a device. The latest
mobile pointer and snapshot are replaced separately: if the pointer write fails,
the save reports failure even though a complete snapshot may have been replaced.

With the cached Flutter invocation documented in README and `umask 077`:

```sh
flutter_cached analyze --no-pub
flutter_cached test --no-pub --reporter compact
flutter_cached build web --no-pub --no-web-resources-cdn --no-wasm-dry-run
node tool/test_microphone_meter.cjs
node tool/test_computer_audio.cjs
```

The analyzer found no issues, the full suite passed 41 tests including 71
synthetic numerical assertions, and the web build succeeded with the known
unused Cupertino font-family warning. The JavaScript checks passed with mock
audio and permission flows. Tests spawn Flutter test processes and write local
build/tool metadata and disposable temporary fixture renders; the build uses
cached resources. The focused session tests use temporary directories and an
in-memory store. No live microphone, speaker, picker, or network was used.

The Android source compiled successfully with the existing cached JDK, Android
SDK and Gradle, without package resolution or a device:

```sh
cd android
JAVA_HOME=/Users/legion/Library/Java/JavaVirtualMachines/jdk-17.0.21.1+2/Contents/Home \
ANDROID_HOME=/Users/legion/Library/Android/sdk CI=true \
/Users/legion/.gradle/wrapper/dists/gradle-9.3.1-all/9ot9r568e8zfvvd4mn8rbu1j0/gradle-9.3.1/bin/gradle \
  --offline --no-daemon :app:compileDebugKotlin
```

This compiled Kotlin and Flutter debug assets; it is not an APK installation
or a device test. Gradle reported its existing deprecated-option and SDK XML
warnings. `xcode-select -p` returned `/Library/Developer/CommandLineTools`;
the full iOS toolchain and iOS build remain unavailable here.

The earlier physical captures were replayed independently using the shared CLI:

```sh
/opt/homebrew/Caskroom/flutter/3.47.4/flutter/bin/cache/dart-sdk/bin/dart \
  --disable-dart-dev tool/verify_breathing.dart \
  /Users/legion/Downloads/phonopticon-1794928910715000.json \
  /Users/legion/Downloads/phonopticon-1794929004716000.json \
  /Users/legion/Downloads/phonopticon-1794929199840000.json \
  --out /private/tmp/phonopticon-comparison-GArMhm/report-replay.json
```

It exited 0: stationary control quiet and transmitter-off rejected, while
moving cadence and the combined criteria were not met; the motion RMS
threshold was 0.002077077367857602. This replay does not establish breathing
detection or reliability. A local in-app browser probe reached the Phonopticon
tab title, but its accessibility tree exposed no app controls, so the new UI,
IndexedDB persistence and physical microphone behavior were not verified in a
live browser session.

## Interactive Android export verification (2026-11-30)

Source revision tested: `b45c3cebe5b0e2f40ab5331d8a15fa0b8bbed4`.
Target: API 36 Google APIs ARM64 emulator `emulator-5554`, Android 16, package
`com.humanifest.phonopticon`, emulator audio disabled, no physical Android
device. The current debug APK was rebuilt and streamed to the emulator.

Visible/ADB verification:

- The app launched and exposed `SIMULATED · feasibility runner`.
- The accessibility tree exposed `Audio backend`, `Simulated PCM`, and the
  `Start trial` control. A trial completed with
  `COMPLETE · Ready to export` and `Movement above fixture threshold`.
- `Save or share trial bundle` opened Android's `ACTION_CREATE_DOCUMENT`
  picker in the `Downloads` directory.
- Saving through the picker returned
  `Saved to selected destination: phonopticon-1795664902564588.json`.
- The JSON was retrieved from `/sdcard/Download/` as 2,418,192 bytes and
  unpacked locally. It contained schema version 1, source kind `SIMULATED`,
  and the expected `analysis.json`, `emitted.wav`, `manifest.json`,
  `metrics.csv`, `movement.svg`, `received.wav`, and `spectrum.svg`
  artifacts. The two WAV files have RIFF headers and 768,044 bytes each.
- Pressing Android Back while the picker was open returned
  `Share cancelled: phonopticon-...json`.
- Pressing Home while the picker was open, reopening the app, and then pressing
  Back left the app on the document picker and the subsequent cancellation
  reported the same explicit cancellation state.
- The `always_finish_activities` recreation setting was enabled and restored;
  it did not force recreation of the Flutter activity while DocumentsUI owned
  the top activity. Activity recreation during the actual Android picker is
  therefore source-handled but not live-verified. Process interruption and
  native error injection remain separate verification cases.

The emulator run establishes simulated UI, trial, save, cancellation,
background-return and bundle-retrieval behavior only. It does not establish
speaker or microphone operation, acoustic performance, iOS behavior, or native
capture.

## Recovery and calibration diagnostics follow-up (2026-11-25)

Scope: session listing and recovery, stable trial IDs, explicit attempt and
retry selection, recording-quality diagnostics, trace comparison, and a
held-out [calibration protocol](REPEATABLE_CALIBRATION.md). A selected trial's
original bundle is reused for its individual export. Guided per-attempt note
snapshots were intended here, but the later audit below found they were omitted;
malformed saved attempts are reported instead
of being rewritten. The fixed breathing-comparison criteria were not changed.
High-RMS windows and probe-band measurements are descriptive heuristics, not a
diagnosis of their cause or physical sound pressure. Trace time axes are
relative to each recording, not synchronized across trials.

After inspecting the test entry points, with `umask 077` and the cached Flutter
invocation in README, these commands ran without package resolution:

```sh
flutter_cached analyze --no-pub
flutter_cached test --no-pub --reporter expanded
flutter_cached build web --no-pub --no-web-resources-cdn --no-wasm-dry-run
```

The analyzer reported no issues; the full suite passed 56 tests, including the
71 synthetic numerical assertions; the web build succeeded with the existing
unused Cupertino font-family warning. Tests used in-memory fixtures, synthetic
PCM and disposable local files, spawning Flutter test processes and writing
project build/tool metadata and SDK lock metadata. The new targeted tests
cover opening an older session, session-opening races, rejecting malformed
snapshots without rewriting them, preventing incomplete completion, preserving
exported trial IDs and selecting the intended retry. Additional recovery tests
cover a structurally valid bundle with damaged WAV data and a legacy completed
session missing its required microphone check. Diagnostic fixtures check
silence, clipping, in-band energy, transient timing, weak nonzero RMS and
unreliable alignment. They do not validate real-world sensitivity.

A separate, visibly marked test fixture was built to a fresh temporary path:

```sh
flutter_cached build web --no-pub --no-web-resources-cdn --no-wasm-dry-run \
  --target=test/browser_workflow_fixture.dart \
  --output=/private/tmp/phonopticon-browser-fixture-7fgLC50I
python3 -B -m http.server 0 --bind 127.0.0.1 \
  --directory /private/tmp/phonopticon-browser-fixture-7fgLC50I
```

The temporary server selected loopback port 59865. In the in-app browser at
that separate origin, the fake meter displayed and stopped, a synthetic note
was saved and restored after reload, and an older session was reopened after
creating a second. The fixture backend could not open a real microphone or
speaker. The temporary server was stopped; its test-only browser storage and
build directory were not deleted. This browser check exercised IndexedDB and
the fixture UI, not physical audio, quota exhaustion, multi-tab conflicts, or
native mobile storage. The subsequent source-review safeguards were verified
with widget tests, not rerun in the browser fixture. No new physical trials
were recorded, and mobile capture and iOS hardware remain unverified.

## Evidence-integrity audit (2026-11-25)

The audit found and fixed: missing per-attempt guided notes and logging times;
unrelated guided notes included in tone-validation exports; browser FNV-1a
arithmetic that differed from the canonical VM result; silently overwritable
concurrent session saves; plots that compressed or connected across missing
frame times; and audio failure/Stop paths that could misrepresent the planned
waveform as fully emitted. The existing breathing criteria were not changed.
The UI labels reported route, volume and audio-processing limitations.

New guided attempts include a `loggedUtc` timestamp and a snapshot of operator
notes. `loggedUtc` is recorded after analysis and is not a measured audio-end
time. Existing `endedUtc` fields remain readable. Older tone-validation exports
may already contain unrelated notes; no historical files were scanned or
modified. Before this fix browser artifact fingerprints could be noncanonical;
the originals remain unchanged. New hashes use exact 32-bit FNV-1a arithmetic,
and tone reuse checks conservatively recognize both the canonical and legacy
browser calculations. These fingerprints are not cryptographic identity.

Cooperating current clients use guarded saves. When a session changes elsewhere,
the app retains its in-memory work and offers export or a separate copy. A
mobile per-session lock may remain after a crash; it is not removed
automatically. New sessions use a secure random ID and refuse an existing ID,
including one with identical content. A first mobile save that writes a snapshot
but fails updating its pointer can consequently conflict on retry; exporting or
saving a separate copy preserves the work. Older app versions can still bypass
these guards, and large-session memory and quota behavior is not established.

Inspected tests ran with `umask 077`, the cached SDK prefix documented in
README, local test/build/SDK-lock writes, and no installation or audio device:

```sh
flutter_cached test --no-pub --reporter expanded
flutter_cached analyze --no-pub
flutter_cached build web --no-pub --no-web-resources-cdn --no-wasm-dry-run
node --check web/computer_audio.js
node --check web/audio_capture_worklet.js
node --check tool/test_computer_audio.cjs
node tool/test_computer_audio.cjs
node tool/test_microphone_meter.cjs
/opt/homebrew/Caskroom/flutter/3.47.4/flutter/bin/cache/dart-sdk/bin/dart \
  --disable-dart-dev tool/verify_fingerprints.dart
/opt/homebrew/Caskroom/flutter/3.47.4/flutter/bin/cache/dart-sdk/bin/dart \
  compile js tool/verify_fingerprints.dart \
  --output=/private/tmp/phonopticon-fingerprint-2ZrSpcKs/check-final.js
node /private/tmp/phonopticon-fingerprint-2ZrSpcKs/check-final.js
```

The full Flutter suite passed 77 tests, including 71 synthetic numerical
assertions; static analysis reported no issues; the web build passed with the
existing unused Cupertino font warning. Mock JS checks passed for off/amplitude
guards, missing or nonfinite input, malformed/short completions, Stop races and
unknown output tails. Other tests exercised conflicting writes, strict session
ID collisions, a stale mobile lock, legacy-browser hash reuse, privacy of a
tone-validation export and timestamped per-attempt notes. Tests used temporary
fixture files and did not record microphone data.
The fingerprint command passed on both the Dart VM and its compiled JavaScript
run under Node: canonical/legacy values were `4f9f2cab`/`8da7dac0` for `hello`
and `50259ab5`/`4561c61a` for the independent 10,000-byte vector. Compilation
wrote only the named temporary JavaScript output and its associated files.

An isolated in-app browser test built `test/browser_workflow_fixture.dart` to
`/private/tmp/phonopticon-audit-browser-ar70F7gY` and served it temporarily on
`127.0.0.1:52283`. The fixture cannot access audio hardware. Two tabs opened
one test session: after one saved a synthetic note, the second was blocked from
overwriting it, saved a separate copy, and the first note was recovered. The
browser also displayed canonical FNV-1a `hello` = `4f9f2cab` and legacy browser
arithmetic = `8da7dac0`. The fixture server was stopped and no existing browser
session or recording was altered. This browser check preceded the later strict
creation and secure-ID refinement, which was tested in host fixtures but not
rerun in the browser.

Using the pre-existing local JDK, Android SDK and Gradle distribution, the
following command exited 0 and compiled Android debug Kotlin and Flutter debug
assets with offline dependency resolution:

```sh
cd android
JAVA_HOME=/Users/legion/Library/Java/JavaVirtualMachines/jdk-17.0.21.1+2/Contents/Home \
ANDROID_HOME=/Users/legion/Library/Android/sdk CI=true \
/Users/legion/.gradle/wrapper/dists/gradle-9.3.1-all/9ot9r568e8zfvvd4mn8rbu1j0/gradle-9.3.1/bin/gradle \
  --offline --no-daemon :app:compileDebugKotlin
```

The existing Android Gradle deprecation and SDK XML warnings remained. This was
not an APK install or an interactive device test. `xcode-select -p` returned
`/Library/Developer/CommandLineTools`; full Xcode/iOS compilation was not
available. Mobile device locking, actual microphone playback and breathing
detection remain unverified; no new physical trial was performed.
