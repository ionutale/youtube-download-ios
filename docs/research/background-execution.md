# Research: iOS background execution constraints (ticket #5)

**Branch:** `research/background-execution`
**Repo:** ionutale/youtube-download-ios
**Ticket:** #5 — Facts about what an iOS app can do while suspended/backgrounded
**Research date:** 2026-08-20

This report covers the background-execution facts our product decisions depend on:
RSS feed polling, schedule-window auto-resume, retention cleanup, webhook delivery,
completion notifications, and postprocessing (ffmpeg) continuation. Every claim is
traced to a primary source (Apple documentation or an official WWDC session).

---

## Summary

- iOS background execution is **always best-effort and never exact-time**. No API
  guarantees "run at time T"; `earliestBeginDate` only guarantees "not before T".
- **BGAppRefreshTask** gives the app **up to ~30 seconds** per launch, and iOS runs it
  roughly in tune with the user's actual usage habits — an app the user rarely opens
  is launched rarely. Good for RSS polling (schedule hourly-ish), not for real work.
- **BGProcessingTask** gives **several minutes** but only runs when the device is
  idle (typically overnight, plugged in), requires the `processing` background mode,
  and is terminated the moment the user starts using the device. Good for retention
  cleanup; optionally requires external power / network connectivity.
- **Background URLSession** transfers run in a separate system process and can
  continue while the app is suspended or even terminated. On completion the system
  wakes/relaunches the app and delivers delegate callbacks — a short-lived window
  enough to move files, fire a webhook, and post a local notification, but **not** a
  guarantee for long ffmpeg runs.
- **Local notifications and badge updates** work from the background and are the
  intended way to alert the user that a background download finished.
- A "schedule window that must resume downloads at the exact moment it opens" is
  **not implementable on iOS**: the OS cannot be asked to wake the app at an exact
  time. Downloads can only resume on (a) next foreground/launch, (b) completion of a
  background URLSession transfer, or (c) a best-effort BGTask launch.
- **Postprocessing (ffmpeg)** cannot be reliably driven by a background URLSession
  completion alone; it is CPU-heavy and the wake window is bounded. Options: defer
  heavy work to a BGProcessingTask (idle-only, minutes), a BGContinuedProcessingTask
  (iOS 26+, foreground-initiated, Live Activity surfaced, can run minutes or more),
  or run it when the app next comes to the foreground.

---

## Findings

### 1. BGTaskScheduler — the two task types

The BackgroundTasks framework (iOS 13+) schedules launch of your app in the background
to run registered tasks. Two task types are defined:

- **BGAppRefreshTask** — "an object representing a short task typically used to refresh
  content that's run while the app is in the background." Executing it requires the
  `fetch` UIBackgroundModes value.
  Source: https://developer.apple.com/documentation/BackgroundTasks/BGAppRefreshTask
- **BGProcessingTask** — "a time-consuming processing task that runs while the app is
  in the background." Requires the `processing` UIBackgroundModes value. "Although
  processing tasks can run for minutes, the system can interrupt the process" (use
  `expirationHandler`). "Processing tasks run only when the device is idle. The system
  terminates any background processing tasks running when the user starts using the
  device. Background refresh tasks aren't affected."
  Source: https://developer.apple.com/documentation/BackgroundTasks/BGProcessingTask

### 2. Duration and frequency

- **BGAppRefreshTask: up to 30 seconds.** "The system decides the best time to launch
  your background task, and provides your app up to 30 seconds of background runtime.
  Complete your work within this time period and call
  `setTaskCompleted(success:)`, or the system terminates your app."
  Source: https://developer.apple.com/documentation/BackgroundTasks/choosing-background-strategies-for-your-app
- WWDC19 session 707 (Advances in App Background Execution): "this is a new API, but
  it has the same policies as the existing one, which means your app will get 30
  seconds of run time, each time it's launched, to fetch new content and keep itself
  up to date throughout the day."
- **How often BGAppRefresh runs is driven by user usage.** "How often your app is
  launched and at what times depends on how the user has historically used your app.
  So, if the user typically uses your app in the morning, the afternoon, and the
  evening, the system will learn this pattern and start launching your app shortly
  before those times... an app that isn't used as frequently may not launch as
  frequently as well." (WWDC19 707 transcript)
  Source: https://developer.apple.com/videos/play/wwdc19/707/
- **BGProcessingTask: "several minutes."** "Background processing tasks give your apps
  several minutes of runtime at system friendly times so you can do that deferrable
  maintenance-level work." (WWDC19 707)
  Source: https://developer.apple.com/videos/play/wwdc19/707/
- The system "decides the best time to launch your background task" and tends to do so
  when the device is charging and idle.
  Source: https://developer.apple.com/documentation/BackgroundTasks/choosing-background-strategies-for-your-app

### 3. Eligibility knobs (BGProcessingTaskRequest)

- `requiresNetworkConnectivity` — "defaults to false. You should make sure to set this
  to true if you actually require network connectivity for your task because otherwise
  we may launch your task at a time where there is no network." (WWDC19 707)
  Source: https://developer.apple.com/documentation/BackgroundTasks/BGProcessingTaskRequest
- `requiresExternalPower` — the system tends to launch processing tasks while plugged
  in anyway; set `true` for intensive work to preserve battery, and **setting it to
  true is also how you disable the CPU monitor** (which otherwise terminates apps that
  use too many CPU cycles in the background). (WWDC19 707)
  Source: https://developer.apple.com/documentation/BackgroundTasks/BGProcessingTaskRequest
- `BGAppRefreshTaskRequest` has no such network/power knobs — it is always best-effort
  and network availability is not part of the contract.
  Source: https://developer.apple.com/documentation/BackgroundTasks/BGAppRefreshTaskRequest

### 4. `earliestBeginDate` — a lower bound, never exact

- On `BGTaskRequest`: "The earliest date and time at which to run the task." The WWDC19
  session adds critical guidance: "don't set it too far in the future. If you set it
  too far in the future and the user doesn't come back to your app in the meantime, we
  may choose to not launch your task at all... we recommend that you keep... earliest
  begin date... down to a week or less."
  Source: https://developer.apple.com/documentation/BackgroundTasks/BGTaskRequest
  and https://developer.apple.com/videos/play/wwdc19/707/
- On `URLSessionTask.earliestBeginDate`: "the network load should not begin any earlier
  than this date. Setting this property does not guarantee that the load will begin at
  the specified date, but only that it will not begin sooner."
  Source: https://developer.apple.com/documentation/foundation/urlsessiontask/earliestbegindate

**Implication:** there is no mechanism to wake the app at an exact wall-clock time.
A "schedule window" feature cannot auto-resume downloads the instant a window opens.

### 5. Info.plist keys and registration

- `BGTaskSchedulerPermittedIdentifiers` — "An array of strings containing
  developer-specified task identifiers in reverse URL notation." Adding this key in
  iOS 13+ **disables** the legacy `application(_:performFetchWithCompletionHandler:)`
  and `setMinimumBackgroundFetchInterval(_:)` APIs.
  Source: https://developer.apple.com/documentation/BundleResources/Information-Property-List/BGTaskSchedulerPermittedIdentifiers
  and https://developer.apple.com/documentation/UIKit/using-background-tasks-to-update-your-app
- `UIBackgroundModes` — set `fetch` for BGAppRefreshTask and `processing` for
  BGProcessingTask.
  Source: https://developer.apple.com/documentation/BundleResources/Information-Property-List/UIBackgroundModes
  and https://developer.apple.com/documentation/UIKit/using-background-tasks-to-update-your-app
- Register all launch handlers "before the end of the app launch sequence." Submit with
  `BGTaskScheduler.submit(_:)`; resubmitting replaces the prior submission for that
  identifier. Each request corresponds to exactly one launch — to keep recurring work
  going, schedule the next request inside the launch handler.
  Source: https://developer.apple.com/documentation/UIKit/using-background-tasks-to-update-your-app
- **Time is allotted per launch, not per task.** If the system delivers multiple BGTask
  objects in one launch, handle them concurrently within the single time allotment.
  (WWDC19 707)
  Source: https://developer.apple.com/videos/play/wwdc19/707/
- `BGTaskScheduler.submit(_:)` is a blocking, synchronous call — call it on a
  background queue when scheduling during launch to avoid blocking the main thread.
  (WWDC19 707)
  Source: https://developer.apple.com/videos/play/wwdc19/707/
- Error codes to handle: `notPermitted`, `tooManyPendingTaskRequests`, `unavailable`,
  `immediateRunIneligible`.
  Source: https://developer.apple.com/documentation/BackgroundTasks/BGTaskScheduler/Error/Code

### 6. Background URLSession — wakes the app on transfer completion

- Background sessions run the actual transfer in a separate system process, so they
  continue while the app is suspended **or terminated**.
  Source: https://developer.apple.com/documentation/foundation/downloading-files-in-the-background
- `sessionSendsLaunchEvents` (default `true`) makes "the system wake up your app when
  a task completes and the app is in the background."
  Source: https://developer.apple.com/documentation/foundation/downloading-files-in-the-background
- If the app was suspended, the system resumes it and calls
  `application(_:handleEventsForBackgroundURLSession:completionHandler:)`, where you
  store the completion handler. When all events are delivered,
  `urlSessionDidFinishEvents(forBackgroundURLSession:)` is called — execute the stored
  handler there.
  Source: https://developer.apple.com/documentation/foundation/downloading-files-in-the-background
- If the app was terminated, the system relaunches it in the background; you must
  recreate the background session with the **same identifier** at launch to
  reassociate pending tasks.
  Source: https://developer.apple.com/documentation/foundation/downloading-files-in-the-background
- `urlSession(_:downloadTask:didFinishDownloadingTo:)` is called once the app is
  resumed; "the file is fully downloaded, and will be available until your delegate
  method returns." Move it to a permanent location (e.g. Documents) inside the
  delegate callback.
  Source: https://developer.apple.com/documentation/foundation/downloading-files-in-the-background
- `isDiscretionary` lets the system defer the transfer to optimal conditions
  (device plugged in, on Wi-Fi); transfers initiated while the app is in the
  background are always treated as discretionary.
  Source: https://developer.apple.com/documentation/foundation/downloading-files-in-the-background
- **Rate limiter:** each background wake/relaunch imposes a delay before new
  background downloads begin, and the delay grows if you repeatedly start new
  downloads from a background wake. Use a single background session and start many
  tasks at once; the delay resets when the user brings the app to the foreground.
  Source: https://developer.apple.com/documentation/foundation/downloading-files-in-the-background

### 7. What the wake window is good for

When a background transfer completes, the app is resumed/relaunched and receives
delegate callbacks. This is a short, best-effort runtime window. Apple's guidance for
finishing short foreground-initiated work is `beginBackgroundTask(withName:expirationHandler:)`,
"a limited amount of time" with an expiration handler; the system terminates the app
if you don't call `endBackgroundTask` — and for transfers, the recommendation is to
use URLSession instead.
Source: https://developer.apple.com/documentation/BackgroundTasks/choosing-background-strategies-for-your-app
and https://developer.apple.com/videos/play/wwdc19/707/

There is **no stated guaranteed budget** for the delegate-event wake window. In
practice it is short (the system expects the app to save its state, hand off work, and
return). It is reliable for: moving downloaded files, persisting state, firing a
webhook/HTTP request, and posting a local notification. It is **not** a reliable place
to run minutes of ffmpeg CPU work.

### 8. Local notifications and badges work from the background

- "A background app could ask the system to display an alert when your app finishes a
  particular task. Always use local notifications to convey important information that
  the user wants. If the delivery of the notification occurs when your app isn't
  running or in the background, the system interacts with the user for you."
  Source: https://developer.apple.com/documentation/usernotifications/scheduling-a-notification-locally-from-your-app
- Schedule via `UNUserNotificationCenter.current().add(_:withCompletionHandler:)`;
  triggers include time-interval, calendar, and location; `repeats` is supported.
  Cancel pending requests with `removePendingNotificationRequests(withIdentifiers:)`.
  Source: https://developer.apple.com/documentation/usernotifications/scheduling-a-notification-locally-from-your-app
- Badge count can be updated directly from the app in the background with
  `setBadgeCount(_:withCompletionHandler:)`.
  Source: https://developer.apple.com/documentation/usernotifications/unusernotificationcenter

### 9. Background pushes (alternative wake mechanism)

Silent pushes (`content-available: 1`, no alert/sound/badge, `apns-priority: 5`,
`apns-push-type: background`) wake the app for up to 30 seconds of work. **Rate
limited: sending more than ~3 per hour imposes throttling.**
Source: https://developer.apple.com/documentation/BackgroundTasks/choosing-background-strategies-for-your-app
and https://developer.apple.com/videos/play/wwdc19/707/

Relevant if the backend can push "new episode available" or "window opened" signals —
but subject to the 3/hour throttle and best-effort delivery, so it cannot back a
guaranteed schedule window either.

### 10. BGContinuedProcessingTask (iOS 26+) — foreground-initiated long work

- A task that "starts in the foreground and can continue running in the background as
  needed... critical work that can take minutes or more, to complete in the background
  if a person backgrounds the app before the job completes." Runs only in response to a
  person's action (e.g. tapping a button). In the background it can use the network,
  GPU (with entitlement + capability), and CPU-intensive operations — Apple's examples
  are video export, image processing.
  Source: https://developer.apple.com/documentation/BackgroundTasks/performing-long-running-tasks-on-ios-and-ipados
  and https://developer.apple.com/documentation/BackgroundTasks/BGContinuedProcessingTask
- Progress is surfaced in a Live Activity; the person can cancel; the system can
  terminate it abruptly under resource constraints (prioritizing tasks showing little
  progress); closing the app in the app switcher cancels running tasks without
  notification.
  Source: https://developer.apple.com/documentation/BackgroundTasks/BGContinuedProcessingTask

This is the closest iOS gets to "finish a long ffmpeg job after the user leaves the
app" — but it requires the user to have started the job in the foreground, and it is
only available on iOS 26+.

### 11. File protection for background tasks

- Processing tasks typically run while the device is locked: "make sure any files you
  need to access during a processing task are accessible when the device is locked
  because that's the time when we'll typically launch your task... we do guarantee that
  we won't start your task until the user first unlocks their device, so make sure any
  files you need to access are at most file protection type complete until first user
  authentication." (WWDC19 707)
  Source: https://developer.apple.com/videos/play/wwdc19/707/

---

## Design implications for our features

### RSS feed polling
- Use **BGAppRefreshTask** scheduled with `earliestBeginDate` ≈ now + 15–60 min,
  re-scheduling the next poll inside the launch handler. Expect **roughly hourly**
  cadence for a normally-used app; accept that iOS decides actual timing and that an
  infrequently-used app is polled rarely. 30-second budget is plenty for fetching an
  RSS feed and diffing against stored state.
  - Sources: sections 2, 4, 5.

### Schedule-window auto-resume
- **Cannot be exact.** iOS provides no "wake me at this wall-clock time" API.
  - `BGTaskRequest.earliestBeginDate` and `URLSessionTask.earliestBeginDate` are
    lower bounds only (section 4).
  - The window can only be serviced when the app is (a) foregrounded by the user,
    (b) launched by the system for a BGTask (best-effort, usage-driven, section 2),
    (c) woken by a completed background URLSession transfer (section 6), or (d)
    woken by a silent push (throttled to ~3/hr, section 9).
- **Practical approach:** when a download is scheduled for a future window, hand it to
  a background URLSession with `earliestBeginDate` set to the window's open time and
  `isDiscretionary = true` — the system will start the transfer "no sooner than" that
  time and will wake the app to postprocess on completion. Do not promise exact resume
  timing in the UI; state "before/around window time, best effort."

### Retention cleanup
- Use **BGProcessingTask**, `requiresNetworkConnectivity = false` (local cleanup),
  optionally `requiresExternalPower = true` for heavy I/O. Schedule at most **weekly**
  (Apple's own sample guards "if it hasn't been at least a week since I last cleaned,
  don't schedule" — WWDC19 707). Runs only when the device is idle; expect it to happen
  overnight while charging, and design it to be interruptible via `expirationHandler`
  (resume-compatible cleanup, e.g. process files in chunks and persist progress).
  - Sources: sections 2, 3, 11.

### Webhook delivery
- Fire webhooks from the **background URLSession wake window** (section 6): inside the
  `didFinishDownloadingTo:` / `urlSessionDidFinishEvents` flow. The window is short, so
  keep the webhook call bounded with a timeout and don't block it on anything slow.
  Do not rely on a BGTask for webhook delivery — it may not run for hours.

### Completion notifications
- Post a **local notification** from the background wake (works when app is
  suspended/terminated; system presents it). Update the **badge** with
  `setBadgeCount(_:withCompletionHandler:)`. Clear pending notifications when the user
  opens the app.
  - Sources: sections 7, 8.

### Postprocessing continuation (ffmpeg)
- A background URLSession wake is **enough to kick off limited postprocessing but not
  a guarantee** for long CPU-heavy ffmpeg jobs (sections 6, 7).
- Options, in order of fit:
  1. **Start ffmpeg in the foreground** and protect it with a
     `BGContinuedProcessingTask` (iOS 26+) — the only supported way to get "minutes or
     more" of background runtime for CPU/GPU-heavy work; surfaced via Live Activity,
     user-cancellable, system-terminable under pressure (section 10).
  2. **Defer postprocessing to a BGProcessingTask** when the device is idle — works on
     iOS 13+, but the run may be hours away and can be terminated when the user picks
     up the device (section 2).
  3. **Defer to next foreground** — simplest and most reliable for correctness; show a
     "processing pending" state and finish when the app opens.
- Design postprocessing to be **resumable/chunked and interrupt-safe** either way;
  none of the background mechanisms guarantee completion.

---

## Gotchas (checklist for implementation)

1. **Never promise exact background timing to users or tests.** All background
   execution is best-effort; `earliestBeginDate` is a floor, not a time.
2. **Keep `earliestBeginDate` ≤ ~1 week** or the system may never launch the task.
   (section 4)
3. **Register handlers before launch completes; recreate the background URLSession
   with the same identifier after termination.** (sections 5, 6)
4. **Call `setTaskCompleted(success:)` on every delivered BGTask** even after
   expiration, or the system may terminate the app and hurt future launch performance.
   Time is per-launch, not per-task. (sections 2, 5)
5. **BGProcessingTask is killed when the user starts using the device; BGAppRefresh
   is not.** (section 1)
6. **`BGTaskScheduler.submit` blocks** — schedule on a background queue at launch.
   (section 5)
7. **Handle `tooManyPendingTaskRequests` / `notPermitted` / `unavailable`** errors from
   `submit`. (section 5)
8. **Background download rate limiter:** starting new downloads from a background wake
   increases delay; batch tasks into one session. (section 6)
9. **File protection:** files touched by processing tasks must be readable at
   `completeUntilFirstUserAuthentication` at most. (section 11)
10. **Adding `BGTaskSchedulerPermittedIdentifiers` disables the legacy
    `performFetch`/`setMinimumBackgroundFetchInterval` APIs.** (section 5)
11. **Silent pushes throttle at ~3/hour** — cannot be a high-frequency wake source.
    (section 9)
12. **App-switcher close cancels BGContinuedProcessingTasks without callback.**
    (section 10)

---

## Sources

Apple documentation (primary):
- Background Tasks framework: https://developer.apple.com/documentation/backgroundtasks
- BGTaskScheduler: https://developer.apple.com/documentation/BackgroundTasks/BGTaskScheduler
- BGTaskScheduler.Error.Code: https://developer.apple.com/documentation/BackgroundTasks/BGTaskScheduler/Error/Code
- BGAppRefreshTask: https://developer.apple.com/documentation/BackgroundTasks/BGAppRefreshTask
- BGProcessingTask: https://developer.apple.com/documentation/BackgroundTasks/BGProcessingTask
- BGAppRefreshTaskRequest: https://developer.apple.com/documentation/BackgroundTasks/BGAppRefreshTaskRequest
- BGProcessingTaskRequest: https://developer.apple.com/documentation/BackgroundTasks/BGProcessingTaskRequest
- BGTaskRequest: https://developer.apple.com/documentation/BackgroundTasks/BGTaskRequest
- Choosing Background Strategies for Your App: https://developer.apple.com/documentation/BackgroundTasks/choosing-background-strategies-for-your-app
- Refreshing and Maintaining Your App Using Background Tasks (sample, links WWDC19 707): https://developer.apple.com/documentation/BackgroundTasks/refreshing-and-maintaining-your-app-using-background-tasks
- Using background tasks to update your app: https://developer.apple.com/documentation/UIKit/using-background-tasks-to-update-your-app
- BGTaskSchedulerPermittedIdentifiers: https://developer.apple.com/documentation/BundleResources/Information-Property-List/BGTaskSchedulerPermittedIdentifiers
- UIBackgroundModes: https://developer.apple.com/documentation/BundleResources/Information-Property-List/UIBackgroundModes
- Downloading files in the background: https://developer.apple.com/documentation/foundation/downloading-files-in-the-background
- URLSessionTask.earliestBeginDate: https://developer.apple.com/documentation/foundation/urlsessiontask/earliestbegindate
- UNUserNotificationCenter: https://developer.apple.com/documentation/usernotifications/unusernotificationcenter
- Scheduling a notification locally from your app: https://developer.apple.com/documentation/usernotifications/scheduling-a-notification-locally-from-your-app
- Performing long-running tasks on iOS and iPadOS: https://developer.apple.com/documentation/BackgroundTasks/performing-long-running-tasks-on-ios-and-ipados
- BGContinuedProcessingTask: https://developer.apple.com/documentation/BackgroundTasks/BGContinuedProcessingTask

WWDC (primary):
- WWDC19 session 707, "Advances in App Background Execution": https://developer.apple.com/videos/play/wwdc19/707/