# dengjen-apple

Dengjen as a system voice on macOS: a Swift host app and an `AVSpeechSynthesisProviderAudioUnit` extension over `Libdengjen.xcframework` from `ZirekHQ/dengjen`. Every screen must work with VoiceOver.

# Layout
- `App/`: the host app, a voice manager over the `LibdengjenVoices` C API.
- `Extension/`: the speech extension that offers the installed voices to the system.
- `Packages/DengjenCore/`: the pure Swift logic both targets share (SSML, prosody, PCM, sample queue, voice list). Its tests are under `Tests/DengjenCoreTests`.
- `project.yml` is the XcodeGen spec. `Dengjen.xcodeproj`, the `Info.plist` and entitlements files, `Frameworks/` and `build/` are generated and git-ignored. Edit `project.yml`, never the generated files.
- `libdengjen.lock` pins the `ZirekHQ/dengjen` build the app links (`source=release` with `version` and `sha256`, or `source=git` with a full commit `ref`). Edit the lock file, not `scripts/fetch-libdengjen.sh`.

# Verification
- `swift test --package-path Packages/DengjenCore`
- Full build needs macOS on Apple silicon, Xcode 16 or later, `brew install xcodegen llvm protobuf`, and `rustup` when the lock uses `source=git`:
  - `scripts/fetch-libdengjen.sh`
  - `xcodegen generate`
  - `xcodebuild -project Dengjen.xcodeproj -scheme Dengjen -configuration Release -destination 'platform=macOS,arch=arm64' -derivedDataPath build CODE_SIGNING_ALLOWED=NO build`
- Never edit a test to make it pass.

# Docs
- Update `README.md` in the same change as the code, and claim only what the code does.
- Run the check in `docs/voiceover-check.md` before tagging a release. A `vX.Y.Z` tag triggers `.github/workflows/release.yaml`.

# Git
- Contributors must sign the Dengjen CLA (linked from `README.md`).
- PRs are squash-merged. Use a Conventional Commit title ending in `(#issue)` or `NO_ISSUE`.
- Name branches `<type>/<issue>_<snake_case_description>` (`<issue>` is the bare number, e.g. `12`), or `<type>/NO_ISSUE_<snake_case_description>` when no issue exists.
- Keep pre-existing issues out of the change; file an issue instead.

# Org rules
These hold in every ZirekHQ repository. The reasons are in the [decision records](https://github.com/ZirekHQ/.github/blob/main/docs/decisions/README.md); the full list is [`ZirekHQ/.github/AGENTS.md`](https://github.com/ZirekHQ/.github/blob/main/AGENTS.md). If a rule here and a rule above disagree, open an issue in `ZirekHQ/.github` instead of choosing one.
- Nothing derived from eSpeak NG outside espeak-ng-oxide and the current Kurmanji data in eDeng's `edeng-kmr`: no code, data files, rules or recorded output.
- espeak-ng-oxide is a bridge for languages eDeng lacks: only dengjen's `espeak` feature reaches it, App Store builds leave it out, and it retires one language at a time.
- Text-to-phoneme rules, lexicons and normalization belong in eDeng. dengjen picks a language's phonemizer only in `dengjen-phonemizer`.
- eDeng is MPL-2.0 (`edeng-kmr` GPL until the clean pack). App Store builds use only permissive or MPL-2.0 dependencies.
- Every language data file names its real source and licence.
- A language moves to eDeng only with voices trained on its sound set.
- Each feature has one owning repository; check the [ownership table](https://github.com/ZirekHQ/.github/blob/main/docs/architecture.md#who-owns-what) before adding one.
