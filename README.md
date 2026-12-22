# Jellyfin Avalonia — Android builds

Unofficial, self-built Android APKs of [crobibero/jellyfin-client-avalonia](https://github.com/crobibero/jellyfin-client-avalonia), the experimental Jellyfin client written in C# with Avalonia. Not affiliated with Jellyfin or the upstream author.

One APK covers phones, tablets, Android TV and Fire TV (the manifest declares the leanback launcher and a TV banner), as long as the device is **arm64-v8a**.

## Install

1. On the Android device, open the [Releases](../../releases) page and download the `.apk`.
2. Allow "install unknown apps" for the browser or file manager when prompted.
3. Open the downloaded file and install.

Or over adb:

```sh
adb install -r jellyfin-avalonia-<version>-android-arm64.apk
```

**Requirements:** Android 7.0 (API 24) or newer, arm64-v8a CPU (Samsung S24+, most phones from ~2018 on, Fire TV Stick 4K / Cube). Intel/x86 emulators and 32-bit-only devices are not supported by these builds.

## What is in the build

| | |
|---|---|
| Upstream commit | `b05d0d82dd63b4d94eda08df4b2432424cabf4ae` (2026-11-25) |
| Source changes | Local patch set (phone layout, player, Seerr) — see below |
| SDK | .NET 10.0.403, `net10.0-android`, JDK 21, Android SDK API 36 |
| minSdk / targetSdk | 24 / 36 |
| Player | libVLC 3.7.0-beta (natives bundled), MediaCodec capability detection |
| Version name | 0.1.43 |

Build command (from `src/`):

```sh
dotnet publish Jellyfin.Avalonia.Android -c Release -f net10.0-android \
  -r android-arm64 -p:RuntimeIdentifiers=android-arm64 \
  -p:JavaSdkDirectory=$HOME/jdk21 -p:AndroidSdkDirectory=$HOME/android-sdk \
  -p:Version=0.1.0
```

`-p:RuntimeIdentifiers=android-arm64` is required: the `VideoLAN.LibVLC.Android` package's targets key off the plural `$(RuntimeIdentifiers)`, so a plain `-r android-arm64` build silently omits the 41 MB `libvlc.so` and the app cannot play anything.

## Signing

APKs here are signed with a self-signed key (SHA-256 `3e77c5f8580aeaa815b5c1222277daef6d61aa30c6488a9b90ce6d80b1ac2901`), **not** a Play Store key and not an upstream key. Because Android requires a matching signature for updates, install future releases from this repo without uninstalling — a build signed with a different key will be rejected.

## License

Upstream is GPL-3.0; these builds are unmodified redistributions of it. Source: <https://github.com/crobibero/jellyfin-client-avalonia/tree/b05d0d82dd63b4d94eda08df4b2432424cabf4ae>.

## Caveats

- Upstream describes the client as experimental and pre-release; bugs are expected.
- Known missing features (upstream, not packaging): Live TV/DVR, SyncPlay, offline downloads, lyrics, outbound casting.
- Releases from this repo are built on demand, not on a schedule.

## Phone layout changes (0.1.2+)

These builds carry a small phone-specific patch set on top of upstream (the only local changes; everything else is untouched):

- Native Android hardware video surface, crash hardening & crash log viewer (0.1.43):
  - Switched Android video playback from software `vmem` (`RV32` CPU buffers + `WriteableBitmap` copies) to libVLC's native `AWindow` + hardware `SurfaceView` (`AndroidSurfaceMediaPlayer`, `AndroidVideoSurfaceHost`, `AndroidVideoViewFactory`) behind Avalonia's transparent surface, enabling zero-copy `MediaCodec` hardware decoding and proper overlay/subtitle layering.
  - Added `ICrashLogService` / `FileCrashLogService` hooked to `AppDomain`, `AndroidEnvironment`, and `TaskScheduler` unhandled exception events, viewable and clearable under Settings → About when a crash has occurred.
  - Hardened episode transitions by explicitly calling `_player.Stop()` before starting new media while playing, locking `VideoFrameBuffer.GetBackBuffer()`, and guarding `PlayNextNowAsync` / `SkipSegment` against rapid double-taps.
  - Bound `IsIndeterminate="{Binding IsBuffering}"` on the player spinner so it does not animate while hidden.
- Android background state restoration & detail actions placement (0.1.42):
  - Persisted lightweight navigation breadcrumbs (`NavigationSessionSnapshot` with `SavedAtUtcTicks`, active tab, stack routes, and player item/position/stream metadata) via `MainActivity.OnSaveInstanceState` / `OnCreate` with `AlwaysRetainTaskState = true` so switching away or OS process death restores your exact page for up to **1 hour** instead of resetting to Home.
  - Restoring into `PlayerViewModel` fetches the item (and series episode queue when applicable) and opens paused (`StartPaused` + LibVLC `:start-paused`, without applying resume rewind or stealing audio focus) at the saved timestamp with the overlay ready.
  - Back-stack pages below the restored top view re-hydrate lazily when navigating back.
  - Moved the `ItemDetailsView` action buttons (`Play`/`Resume`, `Restart`, `Shuffle`, `Trailer`, `Watched`, `Favorite`, `GoToSeries`) directly under genres above tagline/overview for easier reach on phones.
- Natural, gesture-faithful scroll physics (0.1.41):
  - Replaced window-averaged release velocity in `SmoothScrollGestureRecognizer` (`ScrollAxisLockBehavior.cs`) with a chronological `20 ms` exit-velocity EMA over recent samples so fast flicks launch at full gesture speed instead of braking against earlier touch-down frames.
  - Replaced `Friction = 2.2` exponential braking with an analytical viscous-drag + rolling-deceleration curve (`VelocityDrag = 0.85`, `RollingDeceleration = 950`, `MaxFlingVelocity = 14000`, `StopVelocity = 5`) for natural glide distance with a crisp settle.
  - Reduced drag axis-lock threshold (`AxisLockDistance` `8` → `5` dp, `HorizontalLockRatio` `1.2` → `1.15`) and tuned momentum chaining (`450 ms`, `0.80x`).
- Zero-reload shelves & fast startup image pipeline (0.1.40): replaced horizontal `ItemsRepeater` on small shelves (Home, Discover, Search's Seerr row) with plain `ItemsControl` (`StackPanel`) because `ItemsRepeater`'s `ViewportManager` was invalidating measure on every vertical scroll frame and tearing down/re-realizing every card when switching tabs; removed `v0.1.39`'s artificial throttles (16 ms row stagger, 4-way decode semaphore, `DiskCached` flash writes) back to a 400-item / 15-minute `RamCached` pipeline; cached `CardArtwork` theme brushes and unplayed badge `FormattedText` across renders; and delayed uncached BlurHash decoding by 120 ms so fast LAN posters skip BlurHash work completely.
- Smooth initial load, persistent tab switching & debug overlay removal (0.1.39): removed the temporary diagnostic FPS/frame-time overlay; kept all three top-level tabs (`Home`, `Search`, `Seerr`) alive across tab switches in both `NavigationService.SwitchTabAsync` and `MainView` (`Panel`-hosted kept views) so switching between tabs never detaches, re-fetches, or re-realizes views (clearing cleanly on logout/user switch); added a persistent 400-item poster disk + RAM cache (`ImageLoaderPipelineBuilder.DiskCached`); bounded concurrent image decodes to 4 in `PooledBitmapDecoder` so initial bursts don't stall the UI thread; reduced horizontal `ItemsRepeater` cache length to `0.5`; staggered initial Home and Discover row attachment 1 row per frame after parallel API fetches; and stopped `ScrollBackdropTimer` when a kept tab is hidden.
- Render-only cards, layout-free backdrops & live Home preservation (0.1.38): eliminated the two remaining Home scroll lag spike causes — kept `HomeView` / `HomeViewModel` alive in the root back stack across tab switches via `INavigationService.ReturnOrNavigateRootAsync` and skipped unchanged row reassignments so returning to Home no longer tears down and rebuilds every card row; replaced per-card `BlurHashImage` + `Image` + icon/badge/progress subtrees in `ItemCardTemplate` and `SeerrCardTemplate` with a single layout-free `CardArtwork` control that draws images, badges, and progress directly via `DrawingContext` (with synchronous RAM-cache fast path and off-UI-thread BlurHash decoding); replaced `BackdropImage`'s child `Image` controls with render-only `BackdropLayer` controls and switched `MainView`'s backdrop scrim toggle from `IsVisible` to `Opacity` so backdrop cross-fades never trigger full-window layout passes; and offloaded UI-thread `SkiaImageDecoder.DecodeAsync` calls onto the thread pool. Keeps the temporary FPS/layout/render diagnostic overlay for one more round.
- Clean arm64 build & diagnostic overlay (0.1.37): fixed an MSBuild incremental caching issue where `v0.1.34`–`v0.1.36` had reused stale `v0.1.33` shrunk assemblies when `-r android-arm64` was omitted; `v0.1.37` is a clean `-r android-arm64` build that genuinely bundles the `v0.1.34` dead-code cleanup & Home layout fixes, the `v0.1.35` VSync-locked `SmoothScrollGestureRecognizer`, and the temporary FPS/frame-time diagnostic overlay.
- VSync-locked kinetic flick scrolling (0.1.35): replaced Avalonia 12's stock `ScrollGestureRecognizer` inertia and `VelocityTracker` completely with a custom VSync-locked `SmoothScrollGestureRecognizer` inside `ScrollAxisLockBehavior`; updates scroll offsets synchronously inside `TopLevel.RequestAnimationFrame` (fixing Avalonia #22749 where `DispatcherPriority.Input` re-dispatch dropped `MediaContext` out of VSync every frame and starved Android flings), records touch samples from `PointerPressed` onward so short fast flicks never zero out velocity, uses frame-rate-independent exponential deceleration (`e^(-2.2t)`), and chains momentum across consecutive same-direction flicks.
- Home scroll smoothness & dead-code cleanup (0.1.34): replaced Avalonia's stock `ScrollGestureRecognizer` with an axis-locked recognizer (`ScrollAxisLockBehavior`) so slightly curved vertical thumb swipes on phones are never hijacked mid-gesture by inner horizontal carousels (horizontal rows now require `dx > 1.2 * dy` over an 8 dp threshold and disable scroll chaining); reverted the outer vertical list on Home and Discover from `ItemsRepeater` back to `ItemsControl` (keeping horizontal `ItemsRepeater` virtualization per row) to eliminate mid-scroll row realization freezes and `Extent.Height` jumps across mixed-height rows; gave card artwork explicit width/height and switched `BlurHashImage` hiding from `IsVisible` to `Opacity` so arriving poster images no longer trigger layout passes mid-scroll; disabled `.compact` card press transitions/scale-down; removed 120 Hz `DispatcherTimer` stop/start churn in `PageView`'s scroll-settle backdrop debounce; and tidied up dead code (`HomeViewModel` Seerr sheet leftovers, `PlayerViewModel.ReadInt`/`JumpToChapterAt`, `PlayerScrimBrush`, `DismissCircle` icon, `PlayerRoot` name, duplicate `BrightnessFill` transform, unused `HomeView` namespaces, and duplicate `Cancel` string resource).
- Removed custom aurora background (0.1.33): deleted `BackdropGlow` completely in favour of a clean flat dark shell background (`ColorBlueGray950`) behind the lag-free scroll-settled dynamic backdrops.
- Lag-free dynamic scroll backdrops (0.1.32): restored dynamic show/movie backdrops while browsing Home, Library, and Search on phones without hurting scroll framerate—scrolling never triggers downloads, tree walks, or cross-fades mid-gesture, and once scrolling settles (350 ms) the backdrop smoothly fades to the prominent visible card in the scrolled row/page (without rebuilding hidden header chips or downloading hidden logos); tuned `BackdropImage` to decode/blur at 384 px (~2.8× faster) with an 8-item RAM cache and snappier 250 ms cross-fade.
- Trickplay scrub previews & clean mobile Home background (0.1.31): added Native AOT-safe Trickplay scrub previews (reads `BaseItemDto.Trickplay` via Kiota's `UntypedObject` with zero reflection, fetches sprite tiles lazily via the Jellyfin SDK only while scrubbing with an 8-tile bounded LRU cache, crops directly on the GPU with zero intermediate bitmap allocations, slides above the seek thumb via `TranslateTransform`, and hides the centre transport buttons while scrubbing); stopped mobile browse pages (Home, Library, Search) from locking onto the first item's random show backdrop after 0.5 s so the aurora sky stays clean while browsing, while Item Details still shows each item's own backdrop.
- Front-page & player performance overhaul (0.1.30): moved `BackdropGlow` aurora rendering off the UI thread at capped 480 px resolution with the veil baked in and hid it during playback or when a backdrop covers it; stopped touch-scrolling across Home/Library cards from firing `FocusCardCommand` (which was downloading hidden logos and triggering full-screen backdrop cross-fades mid-scroll); switched `BlurHashImage` to 16×16 + fast bilinear scaling and hid it automatically once each poster loads; vertically virtualised Home and Discover rows with `ItemsRepeater`; disabled mobile `PageView` focus-polling timers and card hover/focus transitions; made the first skip/double-tap seek immediately (0 ms) while coalescing rapid spam taps; switched the player overlay to `IsVisible` with lightweight top/bottom scrim strips (no full-screen `SaveLayer` fade or hidden tick layouts); scoped `.overlay-open` to just the two floating prompts; throttled `EndsAtText` to minute boundaries; and quantised brightness swipes to 1% steps using `ScaleTransform`.
- Player UI bug audit & YouTube-style seeking (0.1.29): fixed the stuck seek-pill timer race (monotonic tick cutoff with 100 ms cushion + fallback cleanup); fixed Play/Pause and tapped controls turning dark/grey on phones (stopped directional auto-focus on mobile and suppressed sticky touch `:pointerover` / `PageView` `:focus-visible` inversion in favour of clean white icons + `:pressed` feedback); switched phone double-tap seeking to YouTube/Netflix style (only the left/right delta + target-time pill, no duplicate bottom seek bar, double-tap cancels single-tap immediately on Tap 2 touch-down, and rapid/back-and-forth skips chain and coalesce into one 150 ms libVLC seek); redesigned the compact Next Up card with a side-by-side thumbnail so it never clips into the top bar when the overlay and secondary Skip credits button are both open; fixed touch seek drags leaving `ChapterHint` or `IsScrubbing` stuck; and deduplicated Android volume slider binder calls.
- Modernised phone playback UI (0.1.28): credits segments with a next episode now promote directly to the Next Up prompt (even when filler/previews follow the credits) with a secondary "Skip credits" button when post-credits content remains and a dismiss button; the skip button and Next Up card sit in the bottom-right thumb zone (clear of Android's edge-back gesture) with larger tap targets and lift above the seek bar only while the overlay is open; added an optional left-side vertical swipe gesture for per-window screen brightness (with a Settings toggle, no right-side volume swipe) and an overlay Volume/Mute popover synced to Android's media stream; centred Play/Pause and skip transport controls over a top/bottom gradient scrim, added a floating scrub timestamp/chapter preview, cumulative double-tap seek pills, tap-to-toggle remaining time, Ends-at display, speed badge and zoom/speed HUD pills, and changed phone centre double-tap to toggle play/pause instead of leaving fullscreen.
- Player prompt rendering (0.1.27): the shared Button theme draws every button as a pill with a focus fill; focusing the whole up-next panel made that pill visible through its surface as a two-tone arc. The prompt now uses a normal rounded rectangle, suppresses the focus fill and transform, and draws on an opaque raised surface. The up-next, Finished and interrupted prompts are now single solid surfaces.
- Player prompt legibility (0.1.26): the up-next, Finished and interrupted panels use an opaque raised surface, so the bright and dark parts of the video behind no longer show through as a two-tone shape.
- Player robustness (0.1.25): the up-next prompt is one large bottom-right button whose whole surface plays the next item, and phones now use the compact layout in landscape too, so the panel, thumbnail and text fit; a stream that ends well before the item's duration offers a retry from the last position instead of being treated as finished; Back/Close stops playback immediately and reports the stop in the background; audio focus is requested before starting or resuming and a refused request stays paused; the next-up countdown pauses while the app is away; quality/track reloads and interrupted-stream retries keep the exact position; drag seeks no longer double-fire or snap back; and a pending Next/Previous cannot act on a replaced queue.
- Player panel and fullscreen (0.1.24): the up-next and finished panels no longer have a fixed 420 dp width, so they fit a phone in landscape, wrap their text and stay above the video controls so their buttons are clickable. Fullscreen is applied again after the window gains focus and once more after layout, with the fullscreen window flag as a fallback, so the status bar no longer occasionally stays visible when a video starts.
- Player lifecycle (0.1.23): Android audio focus is coordinated with the rest of the phone, so calls and other apps pause playback, transient interruptions duck or resume it, and unplugging headphones pauses it; all playback pauses when the app is minimised; the display stays awake while a video is buffering as well as playing; and the end of the queue shows a Finished panel with Replay and Close instead of dropping straight back to the library. The end-of-item credits panel respects the "Next up" setting, and cancelling it puts the skip button back.
- Backgrounding and the screen (0.1.22): a playing video pauses when the app is minimised or the phone returns to the home screen, and the display is held awake while a video plays so the inactivity timeout cannot dim it. A credits segment that ends at the end of the item now opens the up-next panel instead of leaving a skip button that could only seek to the last second; with no next item, skipping ends playback.
- The shell no longer scales the whole interface down to 55 % on narrow viewports. That downscale exists for TVs (a 960x540 TV reporting 960x540 dp); on a phone it made every label and tap target tiny. Phones now render at 100 % with phone margins.
- The `compact` layout class actually applies: Avalonia type selectors match the exact type, so the existing `UserControl.compact ...` rule never matched `MainView`. With that fixed, phones hide the browse headers and give the rows and grids the full width.
- Toolbar fits: 56 dp tall, 12 dp margins, 32 dp avatar, smaller buttons; the in-app clock no longer clips off the right edge.
- Item details: the poster column is hidden and the metadata uses the full width (previously the poster squeezed the text into one character per line).
- Playback: double tap on the left third of the picture seeks back 10 s, the right third seeks forward 30 s, the middle toggles fullscreen (lengths follow the Skip back/forward settings).
- The settings page keeps its labels readable on a phone (controls are 150 dp there instead of 260 dp).
- Chapters (0.1.11): ticks are hoverable (name tooltip), clickable (seek to chapter) and paired with previous/next chapter buttons; shapes are drawn rather than icon-font glyphs because the icon package lacks step glyphs.
- Full screen (0.1.21): `IFullScreenService.Exit()` resets via the activity, so leaving the player always releases landscape and restores the system bars; full screen is re-applied on every video start instead of only on the transition. Backdrop scrim lowered from 80% to 55%.
- Seek bar (0.1.20): elapsed/duration labels have fixed widths so the slider column cannot resize mid-drag; that was the jitter. Trickplay was removed in 0.1.19 as it was not worth the instability.
- Chapters (0.1.15): current chapter label with inline skip buttons; hovering a chapter segment shows its name. Requests: status wording matches Seerr (pending/approved both "Requested"), "Your requests" row on the Seerr tab, and the request sheet closes on navigation.
- Seerr (0.1.14): own tab (Discover page) with trending/movies/tv rows; Home is library-only; Search still merges a "From Seerr" section. Requests only for titles not already owned or requested. On phones the clock is hidden so three tabs fit. request bodies are built with `JsonObject` (Native AOT has no reflection based JSON; the old `JsonContent.Create` crashed the app on Request, and the trickplay reader had the same defect). Requests are only offered for titles not already owned or requested. Trending / Movies / TV rows on Home, a "From Seerr" section in Search, and a request sheet with per-season selection. Uses the Jellyfin Enhanced proxy (`/JellyfinEnhanced/jellyseerr/*`) with the Jellyfin token; no separate Seerr credentials.
- Player (0.1.10): chapter ticks on the seek bar, trickplay frame previews while scrubbing (shared with the desktop client), and landscape lock while a phone is in fullscreen playback.
- Player panel (0.1.7): optional buttons live top-right, the bottom block is two rows (transport, then elapsed/seek/duration), and the panel only opens on a tap of the picture — actions like play/pause, skips and volume no longer summon it.
- Playback fills the whole screen: the shell opts out of Avalonia's automatic safe-area padding while a video plays (that padding is what left a grey strip below the camera cutout), and the window draws into the cutout. The padding comes back when you leave the player.
- Playback is immersive: status and navigation bars are hidden while a video plays (they come back with a swipe from the edge), the picture draws into the display cutout, and the state is restored when the player closes or the device rotates.

Known remaining phone rough edges: the settings and search pages have not been reflowed for narrow screens, and the player controls are still the TV-sized ones.

The full patch is [`patches/phone-layout.patch`](patches/phone-layout.patch) (applies to the `b05d0d82` tree). To build with it: apply the patch to the upstream tree and pass `-p:ApplicationVersion=<n>` alongside `-p:Version=<x.y.z>` so upgrades install over older builds.
