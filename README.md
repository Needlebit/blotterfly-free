# Blotterfly Free

Blotterfly is a local-first desktop workspace by [NeedleBit](https://needlebit.dev/). Keep useful web applications on your Windows desktop and track work without a mandatory Blotterfly account.

![Blotterfly desktop workspace with Google Calendar and Time Tracker](Blotterfly.webp)

*Blotterfly in action — Google Calendar desktop workspace with the integrated Time Tracker.*

This repository is the official public binary distribution channel. The workspace feature guide applies to 0.1.163001 and later. Offline Portable is being added as a separate release asset in the next approved release; check available assets for your version.

## Download and update

Choose the Windows x64 package from [GitHub Releases](https://github.com/Needlebit/blotterfly-free/releases/latest).

| Package | When to use |
| --- | --- |
| **Setup.exe** | Recommended for everyday use, installed application and update checks. |
| **Portable.zip** | Run without installing Blotterfly; uses system .NET 10 Desktop and Evergreen WebView2. |
| **Offline-Portable.zip** | Self-contained fallback for missing/broken runtimes, restricted installation access, or unreliable runtime downloads. Includes .NET 10 Desktop and Microsoft WebView2 Fixed Version; no separate runtime installation or download is needed. |

The ordinary installer and portable package are smaller and use system runtimes. Their dependency helper can assist if a prerequisite is missing. Extract portable archives completely to a local writable folder. For Offline Portable, exit any existing Blotterfly instance, read the included runtime terms and notices, then run **Blotterfly Offline.cmd**. It does not install or repair system runtimes. It is much larger because the required runtimes are bundled; Fixed Version does not update itself, so download a fresh Offline Portable release regularly for browser and runtime security fixes. Offline means dependency-independent launch, not offline access to Google Calendar or other online sites.

For installed copies, open tray > Updates > Check updates, then Apply update and restart when the package is ready. Existing Development installations can choose the public Free source in Settings > Updates. Public beta builds are unsigned; Windows may show security warnings, and applying updates requires explicit user action. Portable copies are updated manually by downloading a newer archive. The Offline Portable archive is separate from the ordinary updater and must also be replaced manually.

## Desktop workspace

- Multiple independently configured frames across displays, or shared content in duplicate mode. Add, select, show, hide, resize, lock and reload a frame from tray > Displays.
- Desktop-active (interactive), desktop-passive (click-through) and experimental behind-desktop-icons modes. Choose placement per frame; native behavior depends on the Windows shell. Restore interaction through Displays > frame > Show / activate.
- Google Calendar, configured websites and built-in native/offline Web Fixture scenes. Website main navigation is limited to the configured host and its subdomains; Google Calendar has a separate provider navigation policy.
- Windows-themed light/dark settings, per-frame transparency and title controls, startup registration, taskbar visibility, day-of-month tray icon, and configurable tray click/double-click actions.
- Settings and Time Tracker are constrained to the monitor work area with scrolling on small displays. If WebView2 fails to initialize, the affected frame shows an interactive recovery message instead of changing saved layout preferences; reload after installing or repairing the runtime.

## Tray menu

- **Displays:** each frame's visibility, mode, layout lock, size, title, reload and removal; add a frame on a connected screen.
- **Plugin actions:** Google Calendar shortcuts, Time Tracker, Start Tracking / Stop Tracking, and pending session review when applicable.
- **Settings:** Open Settings and quick switches for startup, taskbar, date, app notifications, Windows Focus tracking and update preferences.
- **Plugins:** enable or disable built-in modules without restarting. Existing preferences and profiles are retained.
- **Updates:** check for updates and apply a verified ready update.
- **Exit:** close Blotterfly.

Developer Tools are reserved for authorized Development sessions, not part of the public feature offer.

## Google Calendar

Select Google Calendar as the frame provider in Settings. Sign in through the embedded website; supported account popups use that frame's existing isolated browser profile. Open the desktop calendar or the ordinary system browser from the provider's menu. Notification permissions are managed in the frame settings; browser notifications remain browser-owned and depend on Windows and Google Calendar settings.

Calendar drafts from Time Tracker use the existing signed-in Google Calendar web profile. No separate Google API OAuth connection, structured event synchronization or automatic event save is provided.

## Time Tracker

Time Tracker is a built-in optional plugin included in this Free beta. Enable it in Plugins if necessary.

- Start Tracking directly from the tray: No limit, 15/25/30/45/60/90 min; Custom opens the tracker for a manually entered duration of 1–1440 minutes. Stop Tracking ends an active session. The editor has one Start/Stop timer and remembers the selected duration.
- Track Windows Focus sessions when supported and enabled. Start Windows Focus yourself with Win+N > Focus. A local Blotterfly timer does **not** start Windows Focus or silence system notifications.
- View current elapsed time, timed-session remaining time, today's recorded duration, session history and Pending only. Add or edit retrospective intervals, date and times, project, task and description; export completed intervals as CSV.
- Work intervals are recorded in local SQLite. Sleep/restart gaps are not counted as continuous work; sessions crossing local midnight can be represented by separate daily intervals. Review separate intervals individually.
- Save to Locally or Google Calendar (Ctrl+S also saves). Local-only review requires a task or description. Calendar saves locally first, then opens a prefilled event draft for the user to save.
- **In calendar** is explicit user confirmation, not verified remote synchronization. Confirm only after actually saving in Google Calendar. Open draft is available for saved, unconfirmed intervals; confirmation hides it. Clearing confirmation reopens pending review but does not delete a Google event. Editing a confirmed local record does not update its remote event.
- Optional completion notification, automatic opening of the calendar draft after stopping, and review prompt. Tray priority: running timer, brief completion check, pending session count, then date/brand. Click an attention indicator to review pending sessions.

## Notifications and privacy

Installed builds submit native Windows notifications for supported app actions such as timer completion and update availability/readiness; portable builds use a simpler tray notification fallback. Notification settings and Windows suppression still apply. Settings > General > Notifications offers a test; successful submission is not a guarantee that Windows displays a toast.

Workspace settings, browser profiles and tracker history remain local to the app. Online websites use their own accounts, cookies and network services. No Blotterfly cloud account or app usage telemetry is required. Microsoft runtimes are third-party components: WebView2 and Microsoft Defender SmartScreen may collect and transmit information to Microsoft, as described in the [Microsoft Privacy Statement](https://aka.ms/privacy) and [Edge privacy whitepaper](https://learn.microsoft.com/en-us/microsoft-edge/privacy-whitepaper#smartscreen). CSV export lets you retain completed time records.

## Beta limitations

This is a public beta, not a production compatibility guarantee. The Windows CI checks core-only builds, window-engine, settings, plugin-host and tracker regressions, packaging and release checksums. Real-device acceptance of desktop placement, mixed DPI, sign-in, notification delivery and calendar handoffs remains ongoing. Behind-icons placement depends on Explorer. Structured calendar event sync, meeting-link actions, transcription, AI features, enterprise management and third-party plugin installation are not included.

The public distribution repository contains binaries and documentation, not the private application source. Third-party notices, dependency inventory and SHA256 checksums accompany releases.
