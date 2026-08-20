# Embedding yt-dlp in a sandboxed iOS app — research findings

**Ticket:** #4 — "Facts needed to embed yt-dlp in a sandboxed iOS app (in-process, NO subprocess)"
**Research date:** 2026-08-20
**Scope:** Resolution only (`--dump-json` / format selection). No on-device HTTP download, no postprocessing, no ffmpeg.

---

## Summary

Embedding yt-dlp in an iOS app is **feasible today** and the tooling is mature. The cleanest route is the BeeWare **Python-Apple-support** prebuilt `Python.xcframework` (Python 3.13, `arm64` device + simulators, App-Store-compliance patched) + **PythonKit** as the Swift↔Python bridge. yt-dlp's **core ships with zero hard dependencies** (`dependencies = []`) and pure resolution (`extract_info(url, download=False)`) is entirely in-process — no subprocess, no ffmpeg. All non-stdlib dependencies are optional; the ones that need compiled C wheels (brotli, pycryptodomex, curl-cffi) have **no iOS wheels on PyPI** and are unnecessary for resolution. The added on-device size is roughly **35–40 MB uncompressed** (Python ~25 MB + yt-dlp ~10 MB + pure-Python deps ~1–3 MB).

The two real risks, both about **YouTube specifically** (not yt-dlp generally):

1. **JS runtime requirement.** Since the 2025 "jsc" refactor, full YouTube support requires `yt-dlp-ejs` **plus an external JS engine** (deno/node/bun/QuickJS binary). iOS cannot spawn/exec processes, and the pure-Python `JSInterpreter` was removed from the YouTube path. Without a JS engine, yt-dlp silently falls back to a single JS-less client (`visionos`), which is fragile and can lose formats. Mitigation: embed **QuickJS as an in-process library** and register a custom JS-challenge provider (the jsc framework is explicitly pluggable).
2. **Cancellation has no `YoutubeDL.interrupt()`.** The sanctioned abort mechanism is raising `yt_dlp.utils.DownloadCancelled` from a hook/filter. For pure extraction (no download) no hooks fire, so cancellation must be done by injecting an exception (e.g. `PyThreadState_SetAsyncExc`) or by timeouts.

No app code was written; this is research only.

---

## Findings

### 1. Python version support & arm64 (Python-Apple-support)

- The `main` branch of `beeware/Python-Apple-support` builds **Python 3.14**; branches `3.10`, `3.11`, `3.12`, `3.13` provide those versions. Prebuilt frameworks are published as GitHub release assets.
  - Source: https://github.com/beeware/Python-Apple-support (README)
- iOS packages use the **official PEP 730 iOS support** in CPython 3.13, backported to 3.10–3.12. They support **arm64 for iOS devices** plus arm64/x86_64 simulators, minimum **iOS 13.0**.
  - Source: https://github.com/beeware/Python-Apple-support (README, "The iOS, tvOS… packages … use the official PEP 730 code… binaries support x86_64 and arm64 for macOS; arm64 for iOS")
- Latest iOS release measured: `Python-3.13-iOS-support.b14.tar.gz` = **30.9 MB** compressed (contains all slices), built from **CPython 3.13.14** with OpenSSL 3.0.18, BZip2, libFFI, mpdecimal, XZ. The `3.14-b10` release bundles CPython 3.14.6.
  - Source: https://github.com/beeware/Python-Apple-support/releases (tags `3.13-b14`, `3.14-b10`); sizes verified via `api.github.com/repos/beeware/Python-Apple-support/releases/tags/3.13-b14`
- The XCFramework's device slice folder doubles as a `PYTHONHOME` (contains `bin/`, `include/`, `lib/`). The `bin` folder has no executables ("as they can't be invoked") — compiler *stubs* only, which are shell wrappers, i.e. building C extensions at runtime is not a thing on iOS.
  - Source: https://github.com/beeware/Python-Apple-support (README)

### 2. Embedding routes compared

| Route | Description | Verdict |
|---|---|---|
| **Python-Apple-support prebuilt XCFramework + PythonKit** | Official CPython-for-iOS build, drag into Xcode, `import Python` / `Py_Initialize`, bridge with PythonKit | ✅ **Recommended** |
| Pyto-style embedding | Pyto vendors its **own fork** of Python-Apple-Support, compiles its own CPython + a large set of wheels (numpy/pandas/…), and bridges via its own Objective-C++ `PytoCore` layer (raw `Python.h`), not PythonKit | ❌ Overkill for a single-purpose app; useful only as proof that compiled wheels for iOS are buildable with custom toolchains |
| Raw embedded C API only | `import Python` + `PyObject_*` from Swift; no third-party bridge | ✅ Viable fallback; PythonKit is more ergonomic and officially cross-referenced |

- Python-Apple-support's own USAGE.md documents **both** routes (Swift `import Python` + `Py_Initialize`, and PythonKit), and the CPython iOS docs recommend PythonKit for Swift: "if you are using Swift, you may find a library like PythonKit to be helpful."
  - Sources: https://github.com/beeware/Python-Apple-support/blob/main/USAGE.md ; https://docs.python.org/3/using/ios.html (§7.2.2, "Adding Python to an iOS project")
- Pyto's approach: the repo contains a `Python-Apple-Support` submodule/folder, a `python3_ios` module, and a large vendored `site-packages` of pre-compiled wheels (numpy, pandas, matplotlib, cv2…). It is a full IDE, not an embedding kit.
  - Source: https://github.com/ColdGrub1384/Pyto (repo layout; README "Python IDE for iOS with NumPy, Matplotlib, Pandas, SciPy and SciKit-Learn")

### 3. Swift↔yt-dlp calling pattern

**Initialization** (per CPython iOS guide, step 8, and USAGE.md): set `PYTHONHOME` to the app bundle's `python/` folder and `PYTHONPATH` to `python/lib/python3.X`, `python/lib/python3.X/lib-dynload`, and your `app/` folder; enable UTF-8 mode, disable buffered stdio and bytecode writing, install signal handlers, then `Py_Initialize()`.
  - Sources: https://docs.python.org/3/using/ios.html (§7.2.2 step 8) ; https://github.com/beeware/Python-Apple-support/blob/main/USAGE.md

**Threading / GIL.** PythonKit loads libPython via `dlopen`/`dlsym` and calls `Py_Initialize()` (PythonKit `Python.swift`, `PythonLibrary.swift`). **PythonKit performs no GIL management** — there is no `PyGILState_Ensure`/`PyEval_SaveThread` anywhere in its source. Practical consequence: initialize Python once and run **all** Python calls on the **same dedicated serial queue/thread** that initialized it (the GIL effectively stays held by that thread). Swift UI updates from progress hooks must dispatch back to the main queue.
  - Sources: https://github.com/pvieito/PythonKit (source, `Python.swift`/`PythonLibrary.swift`; verified by cloning)

**Reading result dicts.** Call `info = ydl.extract_info(url, download=False)`; the result is dict-like but not guaranteed JSON-serializable — pass it through `ydl.sanitize_info(info)` (documented in the official embedding example). Cleanest Swift boundary: `json.dumps(ydl.sanitize_info(info))` → decode with Swift `Codable`.
  - Source: https://github.com/yt-dlp/yt-dlp/blob/master/README.md ("Embedding examples → Extracting information")

**Progress hooks.** Pass `progress_hooks` in `YoutubeDL` params (or `ydl.add_progress_hook`). Each hook receives a dict: `status` ∈ {`"downloading"`, `"error"`, `"finished"`}, `info_dict`, plus `downloaded_bytes`, `total_bytes`, `speed`, `eta`, `filename` etc. **Note: hooks fire only during downloads** — with `download=False`/`skip_download` no progress hook is invoked (nothing is downloaded).
  - Source: `yt_dlp/YoutubeDL.py` (param docs ~L397, `add_progress_hook` L963, hook call site L3311)

**Cancellation.** **`YoutubeDL.interrupt()` does not exist** in current master (verified by full-source grep). The documented abort mechanism is `raise yt_dlp.utils.DownloadCancelled(msg)` from a progress hook, match filter, or postprocessor; it is caught by the download wrapper and cleanly aborts (`YoutubeDL.py` L466, L561, L1630, L1659, L3692; class defined at `utils/_utils.py` L1103). `KeyboardInterrupt` is handled in a few spots (wait loop L1796; comment extraction `extractor/common.py` L3895), but iOS delivers no signals and Python signal handlers only run on the main thread, so cancellation must be **programmatic**. For pure extraction there are no hooks to raise from; the practical options are injecting `KeyboardInterrupt` from the Swift side into the Python thread (`ctypes.pythonapi.PyThreadState_SetAsyncExc`), or relying on `socket_timeout`/`timeout` params.
  - Source: `yt_dlp` master (cloned 2026-08-20, version on PyPI **2026.8.19**)

### 4. Dependencies: which need compiled wheels, and do iOS wheels exist?

- yt-dlp declares **`requires-python = ">=3.10"`** and **`dependencies = []`** — the core runs on the pure Python standard library alone. Everything else lives in optional extras.
  - Source: https://raw.githubusercontent.com/yt-dlp/yt-dlp/master/pyproject.toml
- The `default` extra is: `brotli` (only `implementation_name == 'cpython' and sys_platform != 'ios'` — **yt-dlp itself excludes brotli on iOS**), `brotlicffi` (non-cpython), `certifi`, `mutagen`, `pycryptodomex`, `requests`, `urllib3`, `websockets>=13`, `yt-dlp-ejs==0.8.0`. `curl-cffi` is a separate extra.
  - Source: https://raw.githubusercontent.com/yt-dlp/yt-dlp/master/pyproject.toml
- **Pure-Python, work as-is on iOS** (verified wheel metadata from PyPI JSON; all are `py3-none-any`):

  | package | version | wheel size | role |
  |---|---|---|---|
  | certifi | 2026.7.22 | 0.13 MB | SSL root certs (**effectively required**: OpenSSL on iOS has no system store; README: "certifi will be used for SSL root certificates, if installed") |
  | mutagen | 1.48.1 | 0.19 MB | thumbnail/audio metadata (only for `--embed-thumbnail`) |
  | websockets | 17.0.1 | 0.20 MB | websocket-based sites; C speedups are optional — source has `try: from ..speedups import apply_mask / except ImportError: from ..utils import apply_mask` |
  | requests / urllib3 / idna / charset-normalizer | 2.34.2 / 2.7.0 / 3.19 / 3.5.1 | ~0.1 MB each | HTTP convenience layer (yt-dlp works without them via stdlib urllib) |
  | yt-dlp-ejs | 0.8.0 | 0.05 MB | JS-challenge dispatcher; pure wheel with no dependencies, but **needs an external JS runtime** (see §5) |

  Sources: https://pypi.org/pypi/<pkg>/json (metadata/sizes); websockets fallback verified in cloned source `src/websockets/legacy/framing.py` & `frames.py`; README: https://github.com/yt-dlp/yt-dlp/blob/master/README.md
- **Compiled C extensions — NO iOS wheels on PyPI** (verified via PyPI JSON for each: **0** files with an `ios` platform tag): `brotli` (1.2.0), `pycryptodomex` (3.23.0), `curl-cffi` (0.16.0), `cryptography` (50.0.0), and `websockets` compiled builds. Mobile Forge has recipes for `brotli`/`cryptography`/`cffi` but the project is **semi-retired** (Aug 2025; no Python 3.13+/3.14 support). `cibuildwheel` now supports iOS for CPython 3.13–3.15, so these are **buildable, not downloadable**.
  - Sources: https://pypi.org/pypi/<pkg>/json ; https://github.com/beeware/mobile-forge (README: "semi-retired", recipe list) ; https://cibuildwheel.pypa.io/en/stable/ (platform table: iOS ✅ for CPython 3.13/3.14/3.15)
- **All compiled deps are optional for resolution.** Per the README's dependency list: brotli = "Brotli content encoding support" (servers fall back to identity/gzip), pycryptodomex = "decrypting AES-128 HLS streams" (only some DRM'd HLS), websockets = "downloading over websocket", curl-cffi = impersonation. None are needed to run `--dump-json`-style extraction for the common case.
  - Source: https://github.com/yt-dlp/yt-dlp/blob/master/README.md ("Dependencies" section)

### 5. Is pure resolution (no subprocess) feasible?

**Yes for the yt-dlp machinery itself.** `YoutubeDL.extract_info(url, download=False)` / the `skip_download` param perform extraction entirely in-process: network via stdlib `urllib`/`socket`, format selection, `--dump-json` equivalent via `sanitize_info`. No subprocess is spawned for extraction; subprocess use is limited to optional postprocessing (ffmpeg/AtomicParsley/etc.), which we are not doing. The OS-level constraint is confirmed in CPython itself: `Lib/subprocess.py` L78 — `_can_fork_exec = sys.platform not in {"emscripten", "wasi", "ios", "tvos", "watchos"}` — so `subprocess` is a non-starter on iOS regardless of yt-dlp.
  - Sources: https://github.com/yt-dlp/yt-dlp/blob/master/README.md (embedding example) ; `yt_dlp/YoutubeDL.py` (`skip_download`, `extract_info`) ; https://raw.githubusercontent.com/python/cpython/3.14/Lib/subprocess.py

**The catch is YouTube's JS challenges.** The 2025 "jsc" refactor made YouTube's n-sig/signature solving provider-based (`yt_dlp/extractor/youtube/jsc/`). The pure-Python `JSInterpreter` is **no longer used by the YouTube extractor** (only vk/twitter/xhamster). Providers are: `ejs` (needs `yt-dlp-ejs` + an external engine: deno/bun/node/**quickjs** executable), `quickjs` (needs a `quickjs`/`quickjs-ng` **binary**), and deno/bun/node binaries. README: "**yt-dlp-ejs** … Required for full YouTube support. A JavaScript runtime/engine … is also required." When no runtime is available, `_video.py` detects it (`js_runtime_available = any(p.is_available() …)`) and falls back to `_DEFAULT_JSLESS_CLIENTS = ('visionos',)` — a single JS-less client that is fragile and can miss formats.
  - Sources: `yt_dlp` master (cloned): `extractor/youtube/_video.py` L143–144, L2972, L2994; `extractor/youtube/jsc/_builtin/{ejs,quickjs}.py`; `utils/_jsruntime.py`; `README.md` ("Dependencies", "Strongly recommended")
- **Mitigation:** compile **QuickJS** as a static/dynamic library for iOS (it is a small, self-contained C project) and expose it to the Python process via ctypes or a tiny C extension, then register a custom **JS challenge provider** using yt-dlp's pluggable `register_provider` API (`youtubejsc-<provider>` extractor args). This is real work (a build step + a provider implementation) but is the only in-process route to full YouTube support.
  - Source: https://github.com/yt-dlp/yt-dlp/blob/master/yt_dlp/extractor/youtube/jsc/README.md ("JS Challenge Provider" plugin API)

### 6. Bundle size added to the app

Measured from the actual `3.13-b14` iOS support tarball (downloaded and inspected):

- **Python 3.13 device slice (`ios-arm64`): ~25 MB** uncompressed — `Python.framework` binary 5.2 MB, `lib-arm64` stdlib 15 MB (68 `.so` modules), plus headers/bin/platform-config. (Full all-slice XCFramework tarball is 30.9 MB compressed.)
- **yt-dlp: ~9–11 MB** (9.2 MB of `.py` sources, 11 MB on disk, measured from a fresh clone; PyPI wheel `yt_dlp-2026.8.19` is ~9 MB).
- **Pure-Python deps: ~1–3 MB** uncompressed (see table in §4).
- **Total: ≈ 35–40 MB uncompressed** added to the app bundle; the App Store/OTA download delta after compression/App Thinning will be smaller (order of ~20–30 MB).
- If a compiled optional dep is added later (e.g. pycryptodomex for AES-HLS), budget roughly +3–5 MB, and it triggers the App-Store binary-module requirement below.

  Sources: measured locally from https://github.com/beeware/Python-Apple-support/releases/download/3.13-b14/Python-3.13-iOS-support.b14.tar.gz ; yt-dlp size from `pip`/PyPI wheel `yt_dlp-2026.8.19`.

### 7. App Store compliance constraints

- **Binary extension modules must be post-processed** into individual frameworks with `.fwork` marker files (one binary per framework in `Frameworks/`, `.origin` files, `AppleFrameworkLoader`) — CPython iOS docs §7.1.4. A **pure-Python bundle (no `.so`) avoids this entirely.**
- OpenSSL is on Apple's third-party-SDK privacy-manifest list; a `.xcprivacy` is required for binary modules that use it (§7.3.2). The Python-Apple-support iOS package ships OpenSSL and the app-store-compliance patch is applied automatically when building for iOS.
  - Source: https://docs.python.org/3/using/ios.html (§7.1.4, §7.3)

---

## Recommended embedding route

1. **Add the Python-Apple-support XCFramework (branch `3.13`, release `3.13-b14`)** to the Xcode project (Embed & Sign). Python 3.13 because it is the first with native PEP 730 iOS support, current (3.13.14), supported by the modern wheel toolchain (cibuildwheel), and matches yt-dlp's supported range (≥3.10). 3.14 is an acceptable alternative; do not use 3.10–3.12.
2. **Bridge with PythonKit** (SPM dependency, https://github.com/pvieito/PythonKit). Rationale: officially cross-referenced by both Python-Apple-support and the CPython iOS docs; ergonomic dynamic-member lookup; thin wrapper over the C API.
3. **Bundle as pure Python only:** `yt_dlp` + `certifi` + `mutagen` + `websockets` + `requests`/`urllib3` + `yt-dlp-ejs`, installed with `pip install --target` and processed with the documented `install_python` build step. **No compiled wheels** → no `.fwork` conversion, no OpenSSL-privacy-manifest complications beyond what the support package already handles.
4. **Run one dedicated serial queue** for all Python work: initialize once (`PYTHONHOME`/`PYTHONPATH` → bundle paths, `Py_Initialize`), then `extract_info(url, download=False)` → `sanitize_info` → `json.dumps` → Swift `Codable`. UI updates dispatch to the main queue.
5. **Cancel** by having the Swift layer raise `KeyboardInterrupt` into the Python thread (`PyThreadState_SetAsyncExc`), which yt-dlp treats as a user interrupt; or, for download-phase aborts, `raise yt_dlp.utils.DownloadCancelled`. Do not rely on a non-existent `YoutubeDL.interrupt()`.
6. **YouTube JS runtime (decision needed):** plan to embed QuickJS as an in-process library + a custom yt-dlp JS-challenge provider; otherwise accept the `visionos` jsless fallback and its format-availability risk.

---

## Limitations / Risks

- **YouTube JS challenges are the single biggest feasibility risk** for a YouTube-focused app. The ecosystem around this changes quickly (the whole jsc provider framework appeared in 2025); the jsless fallback is not a guarantee.
- **No `YoutubeDL.interrupt()`** — cancellation for pure extraction is DIY (exception injection / timeouts) and has no first-class API.
- **Compiled wheels must be self-built** if ever needed (no iOS wheels on PyPI; Mobile Forge semi-retired; cibuildwheel iOS is the current path). Building and app-store-processing them adds real complexity.
- **Threading discipline** is mandatory: PythonKit does no GIL management; all Python calls must live on the initializing thread.
- **Size**: +35–40 MB uncompressed (~20–30 MB after compression) is non-trivial for a small utility app; some of the Python stdlib can be pruned to shave the 15 MB stdlib, at the cost of maintenance complexity.
- **Network API stability**: yt-dlp's internal APIs (`extract_info`, `sanitize_info`) are stable and documented; the jsc provider API is newer and explicitly marked "no stability guarantees" for internals (only the provider plugin API is semi-stable).

---

## Sources

- https://github.com/beeware/Python-Apple-support (README, branches, releases; tarball downloaded and measured)
- https://github.com/beeware/Python-Apple-support/blob/main/USAGE.md
- https://github.com/beeware/Python-Apple-support/releases/tags/3.13-b14
- https://github.com/beeware/mobile-forge (README; recipe list)
- https://github.com/pvieito/PythonKit (README; source cloned and inspected)
- https://github.com/ColdGrub1384/Pyto (repo layout; README)
- https://github.com/yt-dlp/yt-dlp (README; `pyproject.toml`; `yt_dlp/YoutubeDL.py`; `yt_dlp/utils/_utils.py`; `yt_dlp/extractor/youtube/_video.py`; `yt_dlp/extractor/youtube/jsc/README.md`; `yt_dlp/extractor/youtube/jsc/_builtin/{ejs,quickjs}.py`; `yt_dlp/utils/_jsruntime.py`; `yt_dlp/jsinterp.py`; cloned 2026-08-20)
- https://pypi.org/pypi/yt-dlp/json (version 2026.8.19)
- https://pypi.org/pypi/{certifi,mutagen,websockets,requests,urllib3,idna,charset-normalizer,yt-dlp-ejs,pycryptodomex,brotli,curl-cffi,cryptography}/json (wheel metadata/sizes/`ios`-tag check)
- https://raw.githubusercontent.com/python/cpython/3.14/Lib/subprocess.py (`_can_fork_exec`)
- https://docs.python.org/3/using/ios.html (PEP 730 embedding guide; App Store compliance §§7.1.4, 7.3)
- https://cibuildwheel.pypa.io/en/stable/ (iOS support table)