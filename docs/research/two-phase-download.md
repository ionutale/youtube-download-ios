# Research: Two-phase download feasibility — true background downloads of large YouTube media via URLSession

Ticket: [ionutale/youtube-download-ios#2](https://github.com/ionutale/youtube-download-ios/issues/2)
Branch: `research/two-phase-download`
Date: 2026-08-20

**Scope of this research.** Verify each claim in the proposed design against Apple's primary documentation (developer.apple.com / docs.developer.apple.com), Apple Developer Forums posts by Apple DTS engineers ("Quinn the Eskimo" and others), WWDC session transcripts, and primary real-world evidence (yt-dlp source and issues, live CDN header captures). No app code was written.

---

## Summary — verdicts

1. **One background session + per-download tasks against a resolved direct media URL — VIABLE and the recommended shape.** Apple's own guidance is to use *one* background session and enqueue many download tasks on it. Background transfers are performed by a separate daemon (`nsurlsessiond`) and continue while the app is suspended or terminated by the system.

2. **Custom HTTP headers — MOSTLY WORK, with caveats.** Config-level (`httpAdditionalHeaders`) and per-request headers are carried on the initial request to the media URL. However: (a) automatic cookie handling from the shared cookie storage is unreliable in background sessions (real-world reports, incl. a Stack Overflow thread with mitmproxy capture); (b) redirects are always followed and are *not* re-decorated with your headers, and `willPerformHTTPRedirection` is never called; (c) you should set `Cookie`/`User-Agent`/`Referer` explicitly on each `URLRequest`, not rely on the cookie jar. For YouTube direct URLs (no redirect once resolved) this is satisfiable. You do **not** hand-set `Range` — URLSession synthesizes Range/If-Range itself when resuming from resumeData.

3. **Pause/resume via `resumeData` — WORKS FOR FOREGROUND SESSIONS; for background sessions it is largely unnecessary because the system resumes automatically.** Apple's docs state: *"downloads that use a background configuration will handle resumption automatically, so manual resuming is only needed for non-background downloads."* WWDC23 confirms the background session retries interrupted transfers at increasing intervals, and restarts from the beginning only if the transfer is not resumable. The real constraint is **server cooperation**: resumability requires an HTTP/HTTPS GET, server support for byte-range requests, an `ETag` **or** `Last-Modified` header, an unchanged resource, and a partial file that the system has not deleted under disk pressure. **Live verification against googlevideo.com confirms all four HTTP requirements are met** (`Accept-Ranges: bytes`, `Last-Modified`, `206 Partial Content` with correct `Content-Range` on `Range` + `If-Range`). The killer risks are **URL expiry** (we measured a ~6-hour validity window via the `expire` param / `Expires` header) and **IP binding** (the URL embeds the requesting IP), either of which turns a resumed request into a 403/416 and forces a restart.

4. **Multiple concurrent background tasks — SUPPORTED, with system-controlled scheduling.** Apple's guidance caps background sessions at ~10 concurrent tasks (and recommends ≤4 for long-running transfers). A per-app "resume rate limiter" doubles the launch delay each time the system resumes/relaunches the app to service a background session, so the design must start many tasks in one batch rather than one-at-a-time.

5. **Large multi-GB / disk pressure / app kill vs suspend — WORKABLE, with explicit failure modes.** The temp file lives in app-private storage; under disk-space pressure the system can delete partial downloads (making them non-resumable). You must move the completed file out of the temporary location in `didFinishDownloadingTo` before returning. If the system terminates a suspended app, the app is relaunched in the background to deliver completion events; if the *user* force-quits from the multitasking UI, all background transfers are cancelled and the app is not relaunched.

6. **Separate foreground session for the active phase — YES, recommended.** Apple's guidance and WWDC23 both describe exactly this split: a standard/foreground session for immediate, interactive transfers (full control over redirects, auth challenges, per-task timeouts, headers) and a background session for transfers that must outlive the app. This validates the two-phase design.

---

## Findings (with citations)

### F1. Background sessions: one session, many tasks, outlive the app

- `URLSessionConfiguration.background(withIdentifier:)` "hands control of the transfers over to the system, which handles the transfers in a separate process. In iOS, this configuration makes it possible for transfers to continue even when the app itself is suspended or terminated." It also states that if the system terminates and relaunches the app, the same identifier re-creates the session and retrieves status of in-progress transfers; if the *user* force-quits, all transfers are cancelled. — https://developer.apple.com/documentation/foundation/urlsessionconfiguration/background(withidentifier:)

- The "Downloading files in the background" article recommends "a small number of background sessions — ideally just one — and use these sessions to start many download tasks at once." It also lists the hard limitations: session must have a delegate; only HTTP(S); **redirects are always followed and `willPerformHTTPRedirection` is not called**; only file-based uploads; and background-initiated tasks are treated as discretionary. — https://developer.apple.com/documentation/foundation/downloading-files-in-the-background

- Quinn (Apple DTS): "What the background URL session actually does is transfer your connection configuration information to nsurlsessiond so that nsurlsessiond can perform the actual transfer, NOT your app." — https://developer.apple.com/forums/thread/773557

- Quinn: background sessions "are optimised for transferring a small number of large resources. Moreover, it's best if the transfer is resumable." If the server cannot be made to cooperate (e.g. you don't control it), Quinn suggests either a proxy server you control, or dropping background sessions in favor of BackgroundTasks. — https://developer.apple.com/forums/thread/14853 (archived: https://web.archive.org/web/2024/https://developer.apple.com/forums/thread/14853)

### F2. Custom headers in background tasks

- `httpAdditionalHeaders` on the configuration: "additional headers that are added to all tasks within sessions based on this configuration." This is a config-level property, so it is serialized with the session. Per the same doc, if the same header appears on the request object, the request's value wins. — https://developer.apple.com/documentation/foundation/urlsessionconfiguration/httpadditionalheaders

- `httpCookieStorage`: "For default and background sessions, the default value is the shared cookie storage object." — https://developer.apple.com/documentation/foundation/urlsessionconfiguration/httpcookiestorage

- **But**: real-world report with a mitmproxy capture shows a background session does **not** send cookies from the shared cookie storage even when `httpCookieStorage = .shared` is set, while an ephemeral session with the same setting does. The accepted workaround is to set the `Cookie` header explicitly on the request (`request.allHTTPHeaderFields`). — https://stackoverflow.com/questions/57651965/ (via Stack Exchange API; question "Authorization fails (cookes not sent) in URLSessionConfiguration.background with HTTPCookieStorage.shared")

- Header loss on redirect: because background sessions always follow redirects and never call the redirection delegate, headers/cookies are not re-applied to the redirected request. Cross-host redirects also strip `Authorization` by standard URLSession security behavior. — https://developer.apple.com/documentation/foundation/downloading-files-in-the-background; https://stackoverflow.com/questions/49593674/urlsession-lost-the-header-authorization

- On resume, URLSession itself reconstructs the Range/If-Range request from the resumeData blob — the app does not (and should not) hand-roll the Range header. WWDC23: "you can use URLSession to handle all the details, like keeping track of the partial download data, ETag, and request headers." — https://developer.apple.com/videos/play/wwdc2023/10006/ (transcript, chapter "Pause and resume downloads with URLSession")

### F3. resumeData: requirements, behavior, and limits

- `cancel(byProducingResumeData:)` returns a `resumeData` blob only if: the resource has not changed; the task is an HTTP/HTTPS GET; the server provides `ETag` **or** `Last-Modified`; the server supports byte-range requests; and the temporary file has not been deleted under disk-space pressure. — https://developer.apple.com/documentation/foundation/urlsessiondownloadtask/cancel(byproducingresumedata:)

- The same conditions are restated on `downloadTask(withResumeData:completionHandler:)`, with the added note that "a download may also restart if the file on the server has been modified, or if the temporary file has been deleted because of low disk space." — https://developer.apple.com/documentation/foundation/urlsession/downloadtask(withresumedata:completionhandler:)

- "Downloads that use a background configuration will handle resumption automatically, so manual resuming is only needed for non-background downloads." — https://developer.apple.com/documentation/foundation/pausing-and-resuming-downloads

- WWDC23: "background session will handle resumption automatically for both download and upload tasks, if the server supports it. If a task is interrupted, the system will try to resume the task at increasing time intervals. If the task cannot be resumed, the system will automatically retry the task from the beginning." Also: "the temporary download file must not have been deleted by the system in response to disk space pressure." — https://developer.apple.com/videos/play/wwdc2023/10006/ (transcript)

- On failure, resumeData is delivered in the error's `userInfo` under `NSURLSessionDownloadTaskResumeData` (`URLError.downloadTaskResumeData` in Swift) — https://developer.apple.com/documentation/foundation/pausing-and-resuming-downloads

- resumeData is an opaque blob that encodes the exact resume endpoint/URL; if URLSession cannot canonicalize that URL to an absolute URL (or, in practice, if the URL is no longer valid), resumability is dropped and resumeData can be nil even though the download otherwise "looks" fine. — https://stackoverflow.com/questions/79845191/ ("Internally, the resume blob stores the exact resume endpoint…")

- **Live CDN verification (this research, 2026-08-20):** a googlevideo.com `videoplayback` URL resolved via yt-dlp's Android client returns, on a plain request:
  - `Accept-Ranges: bytes`
  - `Last-Modified: Mon, 02 Mar 2026 07:39:18 GMT` (no `ETag` present in this capture — `Last-Modified` alone satisfies Apple's requirement)
  - On `Range: bytes=100-200`: `HTTP/1.1 206 Partial Content`, `Content-Range: bytes 100-200/629172`, `Content-Length: 101`
  - On `Range: bytes=100-` + `If-Range: <Last-Modified>`: `206 Partial Content`, `Content-Range: bytes 100-629171/629172`
  - URL carries `expire=1787235924` while `now=1787214325` ⇒ **~6 hour validity window** (`Expires` header: `max-age=21299` ≈ 6h). The URL also embeds the requesting IP (`ip=…`), i.e. it is bound to the network that resolved it.

  Implications: the HTTP prerequisites for resumeData-based resume are met by the YouTube CDN, but the URL itself is time-limited and IP-bound. A multi-GB 4K download that outlives the ~6-hour window (or a network switch) will fail with 403/416 on a resumed request and must be restarted — unless the app re-resolves a fresh URL first.

### F4. Concurrency and scheduling of background tasks

- "We recommend no more than 100 concurrent tasks for the default URLSession and no more than 10 concurrent tasks for the background URLSession." — https://developer.apple.com/forums/thread/832148

- "My overall recommendation here would be to limit your tasks run in the background to 4 or less" (for long-running continuous background activity). — https://developer.apple.com/forums/thread/130364

- Resume rate limiter: `nsurlsessiond` doubles a per-app delay every time it resumes/relaunches the app; starting tasks one-at-a-time from a background wake-up causes the delay to double each cycle until it "looks like your app has stopped making progress"; the delay resets to 0 when the user brings the app to the foreground. Starting tasks in batches mitigates this. — https://developer.apple.com/forums/thread/14854 (archived: https://web.archive.org/web/20251229120209/https://developer.apple.com/forums/thread/14854); also covered in the official docs: https://developer.apple.com/documentation/foundation/downloading-files-in-the-background ("Use background sessions efficiently")

- `httpMaximumConnectionsPerHost` and `waitsForConnectivity` are configurable, but the system ultimately schedules background transfers; discretionary tasks may be delayed until Wi-Fi + power. — https://developer.apple.com/documentation/foundation/urlsessionconfiguration/httpmaximumconnectionsperhost; https://developer.apple.com/forums/thread/806116

### F5. Large files, disk pressure, and the app-lifecycle wake-up

- Disk pressure: the system can delete the partial temp file, which is one of the explicit conditions that make a download non-resumable (F3). No API reserves disk space for a transfer; the app should pre-flight free space and move the finished file promptly. — https://developer.apple.com/documentation/foundation/urlsessiondownloadtask/cancel(byproducingresumedata:); https://developer.apple.com/videos/play/wwdc2023/10006/

- Completion file handling: "you must either open the file for reading or move it to a permanent location in your app's sandbox container directory" inside `urlSession(_:downloadTask:didFinishDownloadingTo:)`. — https://developer.apple.com/documentation/foundation/urlsessiondownloadtask

- Wake lifecycle (suspended): when a background transfer finishes while the app is suspended, the system resumes the app and calls `application(_:handleEventsForBackgroundURLSession:completionHandler:)` with the session identifier; the handler must be stored and executed from `urlSessionDidFinishEvents(forBackgroundURLSession:)` once all events are delivered. — https://developer.apple.com/documentation/foundation/downloading-files-in-the-background

- Wake lifecycle (terminated): the system relaunches the app in the background; the app must recreate the background session with the same identifier at launch so the system can reassociate tasks and deliver events. — https://developer.apple.com/documentation/foundation/downloading-files-in-the-background

- Force quit: "When you remove an app from the multitasking UI (aka force quit it), the system interprets that as a strong indication that the app should do no more work in the background, and that includes URLSession background tasks." In iOS 8+ the session persists but all tasks are cancelled (see `NSURLErrorBackgroundTaskCancelledReasonKey`). The system will not relaunch a force-quit app to service background sessions. — https://developer.apple.com/forums/thread/14855 (archived: https://web.archive.org/web/20250728174416/https://developer.apple.com/forums/thread/14855); https://developer.apple.com/documentation/foundation/urlsessionconfiguration/background(withidentifier:)

- Debugging caveats: the debugger prevents suspension; the Simulator does not faithfully model suspend/resume; test on device, launched from the Home screen, and do not use force-quit to test the relaunch case. — https://developer.apple.com/forums/thread/14855

### F6. Foreground session for the active phase

- WWDC23: "For smaller tasks, or tasks that need to happen as soon as possible, you can use a standard URLSession." — https://developer.apple.com/videos/play/wwdc2023/10006/ (transcript)

- The URLSession overview explicitly describes the two-session pattern: "one session for interactive use and another for background downloads." — https://developer.apple.com/documentation/foundation/urlsession

- Apple engineer: "When you execute a task from the foreground, use the default initializer that only passes in the delegate." A foreground session retains full control: `willPerformHTTPRedirection`, auth challenges, per-task timeouts, `waitsForConnectivity`, and header handling are all under app control (all of which a background session forfeits). — https://developer.apple.com/forums/thread/127191 (archived: https://web.archive.org/web/2024/https://developer.apple.com/forums/thread/127191)

### F7. YouTube-specific failure modes observed in the field

- Range-based resume against the YouTube CDN can fail with `416 Requested range not satisfiable` (e.g. stale offset after the underlying object changed); yt-dlp treats 416 as "unable to resume" and restarts the file. — https://github.com/yt-dlp/yt-dlp/issues/8313; https://github.com/yt-dlp/yt-dlp/issues/12994

- YouTube throttles/stalls download throughput for certain clients; yt-dlp's "range fix" (chunked Range requests) is a workaround and continues to be fought by YouTube. This is relevant for long 4K downloads, which are exactly the ones most likely to be throttled. — https://github.com/yt-dlp/yt-dlp/issues/6400; https://github.com/yt-dlp/yt-dlp/issues/1257

- 429 Too Many Requests is observed on YouTube endpoints (subtitles, formats) under bursty automated access; the CDN can also return 403 for expired or IP-mismatched URLs. — https://github.com/yt-dlp/yt-dlp/issues/13831; https://github.com/yt-dlp/yt-dlp/issues/17406

- YouTube direct URLs are short-lived by design: the `expire` parameter and `Expires` response header we captured imply a ~6-hour window; the URL is also signed to the resolving IP. Any resume strategy must re-resolve a fresh URL when a 403/416 is received. — Live capture (this research, 2026-08-20); yt-dlp re-resolves by re-running extraction on failure (`extractor_retries`).

---

## Limitations and risks for the proposed design

1. **URL expiry is the central risk.** A single background task pointed at one resolved direct URL cannot survive the ~6-hour validity window. 4K/8K multi-GB files can exceed that window on slow links. The background session will automatically retry/resume, but a resumed request against an expired URL returns 403/416, and resumeData becomes unusable — the system restarts from byte 0, which may also hit the same expiry. **Mitigation**: keep the file in DASH/fragmented segments (each segment re-resolvable) or re-resolve the media URL on failure before restarting.

2. **IP binding.** URLs embed the resolving IP; a Wi-Fi→cellular handoff can invalidate them mid-transfer. Background sessions are exactly where network-interface transitions are most likely.

3. **Automatic resumption is invisible to your code.** You cannot intercept a background session's own resume attempt or its retry schedule; you only see the final `didCompleteWithError:`. Pause/resume UX in a background session is therefore *not* "your" call — it is the system's. If product needs user-facing pause/resume, implement it in the foreground session and hand off to the background session only when the app leaves the foreground (the two-phase design), or accept that background transfers are fire-and-forget with automatic retry.

4. **Manual resumeData is for foreground sessions.** Re-injecting `resumeData` into a *background* session is contrary to Apple's documented model (background handles resumption itself) and risks racing the system's own retry of the original task. If manual pause/resume is required, do it on the foreground session.

5. **Cookie handling.** Do not rely on the shared cookie jar in background sessions; set `Cookie`/`User-Agent`/`Referer` explicitly on every request. Watch for redirects (none expected for resolved googlevideo URLs) and for header-stripping on any future redirect.

6. **Disk pressure** can silently delete partial files, making downloads non-resumable. Pre-flight free space and move completed files out of the temp location immediately.

7. **Force-quit kills everything.** Users who swipe the app away cancel all background transfers with no relaunch. The UI must make this state visible.

8. **Concurrency ceiling.** Apple recommends ≤10 concurrent background tasks (and ≤4 for sustained use) plus the doubling resume-rate-limiter; the design should batch-enqueue and cap concurrency accordingly.

---

## Sources

Apple documentation
- https://developer.apple.com/documentation/foundation/urlsessionconfiguration/background(withidentifier:)
- https://developer.apple.com/documentation/foundation/downloading-files-in-the-background
- https://developer.apple.com/documentation/foundation/pausing-and-resuming-downloads
- https://developer.apple.com/documentation/foundation/urlsessiondownloadtask/cancel(byproducingresumedata:)
- https://developer.apple.com/documentation/foundation/urlsession/downloadtask(withresumedata:)
- https://developer.apple.com/documentation/foundation/urlsession/downloadtask(withresumedata:completionhandler:)
- https://developer.apple.com/documentation/foundation/urlsessiondownloadtask
- https://developer.apple.com/documentation/foundation/urlsessionconfiguration/httpadditionalheaders
- https://developer.apple.com/documentation/foundation/urlsessionconfiguration/httpcookiestorage
- https://developer.apple.com/documentation/foundation/urlsessionconfiguration/httpmaximumconnectionsperhost
- https://developer.apple.com/documentation/foundation/urlsession

WWDC
- https://developer.apple.com/videos/play/wwdc2023/10006/ (Build robust and resumable file transfers)

Apple Developer Forums (primary posts by Apple DTS / Quinn "The Eskimo")
- https://developer.apple.com/forums/thread/14855 — Testing Background Session Code
- https://developer.apple.com/forums/thread/14854 — NSURLSession's Resume Rate Limiter
- https://developer.apple.com/forums/thread/14853 — Moving to Fewer, Larger Transfers
- https://developer.apple.com/forums/thread/127191 — URLSession with background configuration
- https://developer.apple.com/forums/thread/773557 — background session transfers config to nsurlsessiond
- https://developer.apple.com/forums/thread/806116 — Expected timing/delays for background sessions
- https://developer.apple.com/forums/thread/832148 — Managing Concurrent Network Requests (100/10 recommendation)
- https://developer.apple.com/forums/thread/130364 — background file download (limit to 4)
- Archived copies used: web.archive.org (threads 14855, 14854, 14853, 127191) since developer.apple.com/forums requires JS

Stack Overflow (real-world reports; retrieved via the Stack Exchange API)
- https://stackoverflow.com/questions/57651965 — cookies not sent in background session (mitmproxy capture)
- https://stackoverflow.com/questions/49593674 — Authorization header lost on redirect
- https://stackoverflow.com/questions/79845191 — resumeData blob stores the exact resume endpoint

yt-dlp (primary consumer of YouTube direct URLs; source + issue tracker)
- https://github.com/yt-dlp/yt-dlp/blob/master/yt_dlp/downloader/http.py — Range/Content-Range/416 handling, "YouTube sometimes adds or removes a few bytes" comment
- https://github.com/yt-dlp/yt-dlp/issues/8313 — HTTP Error 416 on YouTube
- https://github.com/yt-dlp/yt-dlp/issues/12994 — resume fails after 416
- https://github.com/yt-dlp/yt-dlp/issues/6400 — throttling and the "range fix"
- https://github.com/yt-dlp/yt-dlp/issues/1257 — throttled-rate output
- https://github.com/yt-dlp/yt-dlp/issues/13831 — YouTube 429 on subtitles
- https://github.com/yt-dlp/yt-dlp/issues/17406 — YouTube broken, Error 429

Live network evidence (this research)
- googlevideo.com `videoplayback` URL resolved 2026-08-20 via `yt-dlp --extractor-args youtube:player_client=android`: headers `Accept-Ranges: bytes`, `Last-Modified`, `Expires`/`max-age≈6h`; `206 Partial Content` + correct `Content-Range` for `Range` and `Range`+`If-Range`; URL carries `expire=` (epoch) and `ip=` parameters.