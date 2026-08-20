# Bundling FFmpeg in-process on iOS (ticket #3)

**Branch:** `research/ffmpeg-ios`
**Date:** 2026-08-20
**Scope:** Research only — how to bundle FFmpeg for in-process (no subprocess) postprocessing parity with yt-dlp, for a TestFlight/sideload iOS app. No app code written.

## Summary

- **FFmpegKit is retired.** The repo (`arthenica/ffmpeg-kit`) was archived read-only by the owner on **Jul 2, 2026**, and **all prebuilt release binaries (XCFramework zips) have been deleted** — the v6.0 release now has zero assets and every download URL returns 404.
- The official continuation is **FFmpegKitNext** (`arthenica/ffmpeg-kit-next`), maintained by the original author. It is **source-only**: you build it locally with Nix, and it emits XCFrameworks + a Swift Package manifest. No CocoaPods/Maven/pub/npm packages are published. Currently at FFmpeg 8.1.2 (tag v8.1.1, Jul 28 2026), iOS 12.1+, arm64/arm64e/simulator/catalyst slices.
- **Community mirrors of the deleted v6.0 binaries exist** (e.g. `luthviar/ffmpeg-kit-ios-full`, 48★, CocoaPods-compatible; verified working, LGPL contents despite a mislabeled GPL-3.0 podspec).
- **All postprocessing parity needs are covered by an LGPL build** — no GPL libraries required. The only GPL-only items (libx264, libx265, libxvid, vid.stab) are either not needed (yt-dlp's merge/remux/recode/audio-extract paths use `-c copy` remuxes plus native/BSD/LGPL encoders and filters) or can be replaced by Apple's **VideoToolbox** hardware encoders (`h264_videotoolbox`/`hevc_videotoolbox`), which FFmpegKit builds with `--enable-videotoolbox` in non-GPL builds.
- **In-process API:** the FFmpegKit/FFmpegKitNext Apple API is a thin Objective-C wrapper (importable from Swift) around the libav* C stack: `FFmpegKit.executeAsync(...)` with complete/log/statistics callbacks, `Statistics.getTime()` (double, ms) for progress, and `session.cancel()` / `FFmpegKit.cancel(id)` for cancellation. No subprocess needed.
- **Size:** official v6.0 iOS XCFramework zips ranged 35.2 MB (`min`) → 64.2 MB (`full-gpl`). A device-only arm64 slice of the `full` (LGPL) build measures **~22 MB** (measured from the mirror), so the app-size hit for a TestFlight device build is on the order of **22–30 MB**.

## Findings (with citations)

### 1. FFmpegKit retirement status

- The repository page itself shows: *"This repository was archived by the owner on Jul 2, 2026. It is now read-only."* — <https://github.com/arthenica/ffmpeg-kit>
- The README carries an "Update (July 2026)" banner: *"`FFmpegKit` has been officially retired. Historical releases and documentation remain available... If you're looking for the actively maintained continuation of FFmpegKit, please see `FFmpegKitNext`."* — same URL.
- The author's announcement essay ("Saying Goodbye to FFmpegKit") exists at <https://tanersener.medium.com/saying-goodbye-to-ffmpegkit-33ae939767e1> (currently behind a Cloudflare bot-check; cite the GitHub README as the authoritative source).

### 2. Prebuilt XCFrameworks: no longer downloadable from the official repo

- The v6.0 release API listing returns an **empty `assets` array** (`curl https://api.github.com/repos/arthenica/ffmpeg-kit/releases/tags/v6.0` → `assets: []`; release id 118272600, published 2023-09-18).
- The historical download URL 404s: `GET https://github.com/arthenica/ffmpeg-kit/releases/download/v6.0/ffmpeg-kit-ios-full-gpl-6.0.xcframework.zip` → HTTP 404.
- Same for v5.1 (also empty). The per-release asset endpoint confirms zero assets (`releases/118272600/assets` → `count: 0`).
- **Historical sizes of those official zips are preserved in the Wayback Machine** snapshot of the expanded-assets page: <http://web.archive.org/web/20250223000301/https://github.com/arthenica/ffmpeg-kit/releases/expanded_assets/v6.0>

  | iOS xcframework zip | size |
  |---|---|
  | `ffmpeg-kit-min-6.0-ios-xcframework.zip` | 35.2 MB |
  | `ffmpeg-kit-min-gpl-6.0-ios-xcframework.zip` | 43.0 MB |
  | `ffmpeg-kit-audio-6.0-ios-xcframework.zip` | 39.5 MB |
  | `ffmpeg-kit-https-6.0-ios-xcframework.zip` | 40.2 MB |
  | `ffmpeg-kit-video-6.0-ios-xcframework.zip` | 47.8 MB |
  | `ffmpeg-kit-full-6.0-ios-xcframework.zip` | 56.4 MB |
  | `ffmpeg-kit-full-gpl-6.0-ios-xcframework.zip` | 64.2 MB |

- The CocoaPods pods (`ffmpeg-kit-ios-*`) are no longer installable: their podspecs pointed at the deleted GitHub release assets (the in-repo podspecs were also removed — `apple/ffmpeg-kit-ios-full-gpl.podspec` returns 404).

### 3. FFmpegKitNext — the official continuation

- Repo: <https://github.com/arthenica/ffmpeg-kit-next> — created 2026-06-01, last push 2026-08-13, license LGPL-3.0.
- README (same URL) states: *"`FFmpegKitNext` does not publish ready-to-use packages to `Maven Central`, `CocoaPods`, `pub.dev`, or `npm`... To use it, build it locally for your target platform via Nix, then integrate the generated artifacts."*
- Versions: v6.1.0 (FFmpeg 6.1.2, Jun 2026) … v8.1.1 (FFmpeg 8.1.2, Jul 28 2026). Release assets are empty (verified: `v8.1.1` → `assets: 0`). Confirms **source-only**.
- iOS build: `nix-ios.sh`, deployment target **iOS 12.1+**, architectures `arm64`, `arm64-simulator`, `arm64e`, `x86_64`, `x86_64-mac-catalyst`, `arm64-mac-catalyst`; emits local shared frameworks **and XCFrameworks plus a local `Package.swift`** (`-x --spm`) — <https://github.com/arthenica/ffmpeg-kit-next/blob/main/apple/README.md>
- External libraries available at build time include: dav1d, kvazaar, lame, libass, libiconv, libtheora, libvorbis, libvpx, libwebp, opus, x264, x265, xvidcore, vid.stab, libaom, svt-av1, etc. — <https://github.com/arthenica/ffmpeg-kit-next#10-external-libraries>
- Same Objective-C Apple API as FFmpegKit (see §5).

### 4. Build variants and what covers what (yt-dlp parity mapping)

Variant → external libraries (from the FFmpegKit README package table): <https://github.com/arthenica/ffmpeg-kit#9-packages>

- **min** — FFmpeg core only (LGPL). Contains everything needed for remux (`-c copy`), concat demuxer, `mov_text`/`ffmetadata`, section cuts (`-ss`/`-to`), and the `loudnorm` filter (all native, LGPL).
- **audio** — + lame, libilbc, libvorbis, opencore-amr, **opus**, shine, soxr, speex, twolame, vo-amrwbenc.
- **video** — + dav1d, fontconfig, freetype, fribidi, **kvazaar**, **libass**, libtheora, **libvpx** (VP8/VP9), libwebp, snappy, zimg.
- **full** — everything non-GPL above (no x264/x265/xvid/vid.stab).
- **full-gpl** — full + **x264, x265, xvidcore, vid.stab**.
- iOS system libs enabled in Main builds: bzip2, **AudioToolbox, AVFoundation, VideoToolbox**, iconv, zlib — VideoToolbox/AVFoundation are *not* in the LTS builds. Same README §9, and build script `scripts/apple/ffmpeg.sh` shows `--enable-videotoolbox` (line ~357) and `--enable-version3` (LGPLv3) always, `--enable-gpl` only when GPL libs requested (line ~413) — <https://github.com/arthenica/ffmpeg-kit/blob/main/scripts/apple/ffmpeg.sh>

**What yt-dlp actually invokes** (verified against current source):

- Merge/remux (video+audio → mkv, `--remux-video`, `--recode-video`, `--merge-output-format mp4`): stream copy, i.e. `-c copy` (+ `-bsf:a aac_adtstoasc` when merging HLS AAC into mp4). **No encoder needed.** — `yt_dlp/postprocessor/ffmpeg.py`: `stream_copy_opts(False)`, `FFmpegMergerPP`/`FFmpegVideoConvertorPP`; <https://github.com/yt-dlp/yt-dlp/blob/master/yt_dlp/postprocessor/ffmpeg.py>
- `--recode-video avi` is the only encode case: adds `-c:v libxvid -vtag XVID` (**libxvidcore = GPL**) — niche, skippable. Same file, `FFmpegVideoConvertorPP._options`.
- Audio extraction (`-x`): codec map is `mp3 → libmp3lame`, `aac → aac` (native) or `libfdk_aac` if present, `opus → libopus`, `vorbis → libvorbis`. — ffmpeg.py lines 52–56, 490–503. So: **libmp3lame (LGPL) or native FFmpeg `aac`/`opus`/`vorbis` encoders** cover this. Native AAC/Opus/Vorbis encoders are FFmpeg core (LGPL) — verified present via a local `ffmpeg -encoders` (`aac`, `opus`, `vorbis`; note **no native MP3 encoder** — MP3 requires `libmp3lame`, LGPL).
- Embed subtitles: `-c:s mov_text` — FFmpeg-native subtitle codec (LGPL). ffmpeg.py line 221.
- Embed metadata + chapters: `-map_metadata 1`, per-stream `-metadata ...`, and an `FFMETADATA1` chapter file with `-map_chapters` — all native FFmpeg (LGPL). ffmpeg.py lines 712–794.
- Concat / sections / split-chapters: concat demuxer (`-f concat -safe 0`, `ffconcat` spec) and `ModifyChaptersPP` cutting via concat with `inpoint`/`outpoint` — native demuxer (LGPL). ffmpeg.py lines 400–424; <https://github.com/yt-dlp/yt-dlp/blob/master/yt_dlp/postprocessor/modify_chapters.py>
- Loudnorm (EBU R128 normalization): not used by current yt-dlp core postprocessors (searched `ffmpeg.py`, `modify_chapters.py`, `audio.py`, README). It is a **built-in FFmpeg filter** (LGPL, no external lib) if the app wants it — <https://ffmpeg.org/ffmpeg-filters.html#loudnorm>

**Where GPL would actually be needed** (for completeness): H.264/HEVC *software* encoding (libx264/libx265) and AVIs via libxvid, vid.stab stabilization. None are on the standard YouTube download path. If H.264/HEVC encode is ever required, the LGPL build already ships **VideoToolbox** HW encoders (`h264_videotoolbox`, `hevc_videotoolbox` — verified present in the non-GPL mirror binary strings and in the local `ffmpeg -encoders` output).

### 5. In-process API shape (no subprocess)

Apple API is Objective-C, callable from Swift, documented in the Apple README: <https://github.com/arthenica/ffmpeg-kit/blob/main/apple/README.md>

- Synchronous: `FFmpegSession *s = [FFmpegKit execute:@"-i ..."]`; result via `[s getReturnCode]`, `[ReturnCode isSuccess:]` / `isCancel:`.
- Asynchronous with progress + cancellation:

  ```objc
  FFmpegSession *s = [FFmpegKit executeAsync:@"-i in.mkv -c copy out.mp4"
                        withCompleteCallback:^(FFmpegSession *session){ ... }
                              withLogCallback:^(Log *log){ ... }
                       withStatisticsCallback:^(Statistics *stats){
                           // progress: [stats getTime] (double, ms)
                           double elapsedMs = [stats getTime];
                       }];
  // cancel later:
  [s cancel];            // or
  [FFmpegKit cancel:sid]; // or
  [FFmpegKit cancel];
  ```

- Progress: `Statistics` exposes `getTime` (double, ms), `getSize`, `getBitrate` — <https://github.com/arthenica/ffmpeg-kit/blob/main/apple/src/Statistics.h>. Compute % against total duration from `[FFprobeKit getMediaInformation:path]`.
- Raw libav* C API from Swift is possible (avformat/avcodec/avfilter graphs) but is a large undertaking and gives no command-line equivalence; the `FFmpegKit.execute*` wrapper is the documented, maintained in-process pattern.

### 6. Alternatives assessed

- **Community XCFramework mirrors of the deleted v6.0 binaries:** `luthviar/ffmpeg-kit-ios-full` (<https://github.com/luthviar/ffmpeg-kit-ios-full>, 48★, one release `ffmpeg-kit-ios-full.zip` = 59,655,863 B, CocoaPods podspec, pushed 2025-04). **Downloaded and inspected in this research:** contains the 7 lib XCFrameworks + `ffmpegkit` wrapper with slices `ios-arm64`, `ios-arm64_x86_64-simulator`, `ios-arm64_x86_64-maccatalyst`. `strings` on the arm64 slice shows `h264_videotoolbox`, `hevc_videotoolbox`, `libvpx`, `libopus`, `libvorbis`, `libmp3lame`, `libdav1d`, `libkvazaar`, `libass`, `mov_text`, `concat`, `ffmetadata`, `loudnorm` and **no** libx264/libx265/libxvid/vidstab → it is effectively the **LGPL `full`** build. Caveat: its podspec mislabels it "GPL-3.0" and claims it includes "libfdk-aac" (FDK-AAC is non-free and was never in official builds) — treat the license metadata as unreliable, verify the binary (as done here).
- `safastak/ffmpeg-kit-ios-full-lgpl` ("LGPL binaries... based on retired ffmpeg-kit package", pushed 2026-04) — no releases; binaries appear vendored in the repo's `Frameworks/` dir. Less transparent provenance.
- `superuser404notfound/FFmpegBuild` (FFmpeg 8.1, LGPL-2.1, actively pushed) — **decode-focused** slim build: no CLI, no encoders except FLAC/EAC3, only MP4/MOV/HLS muxers, trimmed filters — **not** suitable for yt-dlp-style postprocessing parity. <https://github.com/superuser404notfound/FFmpegBuild>
- No repository named `ffmpeg-kit-retired` exists; that was a hypothetical in the ticket.

### 7. Licensing (for a TestFlight / sideload app)

- FFmpeg itself is **LGPL v2.1+ by default**; it becomes **GPL v2.0+** if built with `--enable-gpl`. LGPL-vs-GPL compliance guidance: <https://ffmpeg.org/legal.html> (*"Make sure your program is not using any GPL libraries (notably libx264)"*, include notices, offer sources, prefer dynamic linking).
- FFmpegKit/FFmpegKitNext bundles: **LGPL v3.0 by default; GPL v3.0 if built `--enable-gpl`**, and a GPL bundle "makes the whole bundle effectively subject to the GPL v3.0". — <https://github.com/arthenica/ffmpeg-kit#14-license> and <https://github.com/arthenica/ffmpeg-kit-next#14-license>
- Per-library licenses (FFmpegKit wiki, still reachable): **x264 = GPL v2.0+**, **x265 = GPL v2.0+**, xvidcore = GPL, libvpx = **BSD-3**, libvorbis = **BSD-3**, lame = **LGPL v2.0**, kvazaar = **BSD-3** (repo license field, <https://github.com/ultravideo/kvazaar>), opus/libopus = BSD, libass = ISC/BSD, dav1d = BSD — <https://github.com/arthenica/ffmpeg-kit/wiki/Licenses>; x264: <https://www.videolan.org/developers/x264.html>; x265: <https://bitbucket.org/multicoreware/x265_git/raw/master/COPYING>.
- **Practical implication:** an **LGPL `full` (or custom) build keeps the app closed-source** with LGPL v3 obligations: license/attribution notices, provide a way for users to obtain/replace the LGPL library and its source, and permit reverse engineering for debugging. A **GPL build (x264/x265) forces the whole app under GPL v3** — incompatible with a closed-source TestFlight app unless you intend to open-source it.
- The mirror podspec being labeled GPL-3.0 is misleading (binary is LGPL `full`); if used, re-verify the binary and ship the bundled `LICENSE.*` files (the XCFrameworks embed per-library LICENSE files — verified present in the mirror).
- Patents: H.264/H.265/AV1 etc. are subject to patents in some jurisdictions (ffmpeg.org/legal.html; FFmpegKit §15/16). VideoToolbox encodes are covered by Apple's licenses; software x264/x265 may require royalty handling in some countries. Not legal advice.

## Recommended option

**Build FFmpegKitNext locally (Nix) as an LGPL "full" variant and vendor the resulting XCFrameworks (or use its SPM manifest), keeping the FFmpegKit Objective-C API.** Rationale:

1. It is the **only officially maintained** path (FFmpeg 8.1.2, active as of Aug 2026).
2. An LGPL build covers **all** parity needs in §4: remux/merge (copy), audio extraction (libmp3lame/libopus/libvorbis/native aac), `mov_text` subtitles, metadata + chapters, concat/sections, `loudnorm` — and H.264/HEVC encode via VideoToolbox if ever needed. **No GPL dependency**, so the app stays closed-source.
3. Command list to enable the needed libs, e.g.: `./nix-ios.sh -x --spm --enable-libvpx --enable-opus --enable-libvorbis --enable-lame --enable-kvazaar --enable-dav1d --enable-libass --enable-zimg` then `nix-apple.sh` to assemble the umbrella XCFramework (docs: <https://github.com/arthenica/ffmpeg-kit-next/blob/main/apple/README.md>).
4. In-process execution with progress + cancel via `FFmpegKit executeAsync:...withStatisticsCallback:` + `session.cancel()`.

**Fallback:** if the Nix build is impractical in this environment, use the prebuilt `luthviar/ffmpeg-kit-ios-full` mirror (verified LGPL `full`, CocoaPods-compatible, FFmpeg 6.0) — accepting a frozen FFmpeg version and the podspec's unreliable license label. Avoid forks bundling FDK-AAC (non-free) or GPL encoders unless the app is intended to be GPL.

## Size estimate

- Official v6.0 iOS XCFramework **zips** (Wayback, §2): `min` 35.2 MB, `audio` 39.5 MB, `https` 40.2 MB, `video` 47.8 MB, `full` 56.4 MB, `full-gpl` 64.2 MB.
- **Installed** XCFramework bundle (all slices: arm64 device + arm64/x86_64 simulator + catalyst), measured from the mirror's `full`: **117 MB** on disk.
- **Device-only arm64 slice** (what actually ships in a device/TestFlight binary after App Slicing): **~22.4 MB** total for all 8 frameworks (libavcodec 11.7 MB, libavformat 3.7 MB, libavfilter 4.1 MB, libavutil 1.4 MB, swresample 0.3 MB, swscale 0.4 MB, avdevice 0.1 MB, ffmpegkit 0.8 MB).
- **Bottom line for the app:** budget **~22–30 MB** of added binary size for a TestFlight device build (LGPL `full`); `full-gpl` slightly larger (~25–35 MB). Simulator builds are bigger (e.g. simulator-slice `libavcodec` alone is 26.3 MB vs 11.1 MB device). App-store/TestFlight download size will be lower than the zip due to Apple compression, but the on-device footprint is the slice size above.

## Sources

1. https://github.com/arthenica/ffmpeg-kit — retirement notice ("archived by the owner on Jul 2, 2026"), README update, package table, license section, version/LTS tables.
2. https://api.github.com/repos/arthenica/ffmpeg-kit/releases/tags/v6.0 — empty assets; https://api.github.com/repos/arthenica/ffmpeg-kit/releases/118272600/assets → count 0; direct download URL returns 404.
3. http://web.archive.org/web/20250223000301/https://github.com/arthenica/ffmpeg-kit/releases/expanded_assets/v6.0 — preserved official asset sizes; release tag page snapshot http://web.archive.org/web/20260526033449/https://github.com/arthenica/ffmpeg-kit/releases/tag/v6.0.
4. https://github.com/arthenica/ffmpeg-kit-next — official continuation, source-only, Nix builds, iOS 12.1+, FFmpeg 6.1.2/8.1.2, LGPL-3.0/GPL-3.0; release v8.1.1 assets empty.
5. https://github.com/arthenica/ffmpeg-kit/blob/main/apple/README.md — Objective-C API (execute/executeAsync/statistics/cancel), CocoaPods pods, framework/XCFramework output.
6. https://github.com/arthenica/ffmpeg-kit/blob/main/apple/src/Statistics.h — `getTime` (double, ms), `getSize`, `getBitrate`.
7. https://github.com/arthenica/ffmpeg-kit/blob/main/scripts/apple/ffmpeg.sh — `--enable-videotoolbox`, `--enable-gpl`, `--enable-version3`.
8. https://github.com/arthenica/ffmpeg-kit/wiki/Licenses — per-library license table (x264/x265 GPLv2+, libvpx/libvorbis BSD-3, lame LGPLv2).
9. https://ffmpeg.org/legal.html — FFmpeg LGPL v2.1+ / GPL via --enable-gpl; LGPL compliance guidance; "notably libx264".
10. https://ffmpeg.org/ffmpeg-filters.html#loudnorm — loudnorm is a built-in FFmpeg filter.
11. https://ffmpeg.org/ffmpeg-formats.html (concat demuxer; mov/mp4 muxer; ffmetadata) and https://ffmpeg.org/ffmpeg.html (`-ss`, `-to`, `-fs`, `-map_metadata`, `-metadata`, `-map_chapters`, `-c:s`).
12. https://ffmpeg.org/ffmpeg-codecs.html — native `aac` (8.1) and `opus` (8.4) encoders, `libmp3lame` (8.7), `libvpx` VP8/VP9 (9.16), `libx265` (9.20); local `ffmpeg -encoders` confirmed native aac/opus/vorbis and absence of a native mp3 encoder.
13. https://github.com/yt-dlp/yt-dlp/blob/master/yt_dlp/postprocessor/ffmpeg.py and .../modify_chapters.py — codec maps, mov_text, concat, chapters, metadata, stream-copy remux behavior.
14. https://github.com/luthviar/ffmpeg-kit-ios-full — mirror of v6.0 binaries; zip downloaded (59,655,863 B) and inspected (slices, embedded codecs/filters via `strings`, 117 MB installed, 22.4 MB device slice).
15. https://github.com/superuser404notfound/FFmpegBuild — decode-only slim alternative (not suitable for postprocessing parity).
16. https://www.videolan.org/developers/x264.html — x264 GPL. https://bitbucket.org/multicoreware/x265_git/raw/master/COPYING — x265 GPL v2. https://github.com/ultravideo/kvazaar — BSD-3.
17. https://tanersener.medium.com/saying-goodbye-to-ffmpegkit-33ae939767e1 — author's retirement essay (behind Cloudflare; secondary).