# Changelog

All notable changes to this project are documented here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and the project
follows [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Fixed

- **`start()` no longer leaves video running when audio fails to start** ([#33]). Video is stopped before the audio error is returned, and you can call `start()` again. If stopping video fails too, that error is logged.

## [0.2.9] - 2026-11-02

Windows audio now drops stale packets instead of fresh ones when you fall
behind, and pinray is easier to find on crates.io. Thanks to @AndreIsraelAO
for the Windows fix, their first contribution to pinray.

### Fixed

- **Windows system audio drops the oldest packets, not the newest** ([#38], fixes [#36], by @AndreIsraelAO). When you fell behind, WASAPI kept the stale packets and threw away fresh ones, so you heard old audio after catching up. It now matches Linux: the oldest queued packets are dropped first, and `sequence` jumps still show the gap.

### Changed

- Better crates.io search metadata ([#40]): the description mentions Wayland and screen recording, keywords now match what pinray does (`screenshot` removed until there's a screenshot API), and crates are listed in the specific video and audio categories, with each platform crate under its own OS API category.

## [0.2.8] - 2026-11-01

Wayland now lists displays without opening the portal dialog, thanks to
@prushton2. The rest is documentation: every public item is documented, and
the platform docs now match what each backend actually does.

### Added

- **Wayland lists displays without a portal dialog** ([#26], by @prushton2). `enumerate_sources()` on a Wayland session used to return only the system-audio source. It now lists every monitor from the compositor's `wl_output` globals, with fractional scale from `xdg-output` where available. The ids are informational: the ScreenCast portal can't be told which output to capture, so the user still picks it in the dialog. Windows aren't listed on Wayland.

### Changed

- The crates.io descriptions are more specific: `pinray` covers audio and names the native backends, and each sub-crate describes only what it contains.

### Documentation

- Every public item now has doc comments with examples and `# Errors` sections ([#28], closes [#6]).
- Fixed inaccurate platform docs (X11 default frame rate, audio drop policy, macOS `next_audio`), added `CONTRIBUTING.md`, `SECURITY.md`, and a bug report form, and the README examples are now compiled as doctests ([#35]).

## [0.2.7] - 2026-10-14

macOS capture now comes out at the right size. Window capture is sized from
the window, and display capture uses the display's real scale instead of
assuming 2x. Both fixes were tested on real hardware by @MohammediYunus.

### Fixed

- **macOS window capture is sized from the window** ([#19], fixes [#15]).
  Window frames were sized to the whole display, so the window got scaled and
  letterboxed into a display-sized buffer. The output now matches the window's
  own pixel size at session start.
- **macOS display capture uses the display's actual scale** ([#21], fixes
  [#20]). Every display was assumed to be 2x, so a 1080p monitor at 1x came out
  as 3840x2160. It now comes out at 1920x1080, and Retina is unchanged. On 1x
  displays that is 75% less pixel data per frame.

### Behavior change

- **macOS 13.0 is now the minimum** ([#18], closes [#16]). The stream setup
  always uses audio settings that only exist on 13.0+, so sessions on 12.x
  most likely crashed. On older versions `available_backends()` is now empty
  and `try_resolve()` returns `BackendUnavailable`.

### Also

- On macOS 13, both sizing paths fall back to the display mode's pixel/point
  ratio, since the content-filter size APIs are 14+ only.

## [0.2.6] - 2026-10-03

Wayland `frame_rate` and `queue_depth` now actually do something, and dropped
frames show up as gaps in `sequence` on every backend.

### Fixed

- **Wayland `frame_rate` reaches the portal** ([#12], from [#11]). Screencast
  portals offer a variable `framerate` (0/1) and pace by `maxFramerate`, but
  pinray only capped `framerate`, so the limit never applied. It now goes into
  `maxFramerate`. `frame_rate(None)` is uncapped and lands on the portal's own
  maximum, instead of silently becoming 60.
- **Wayland honors `queue_depth`** ([#12]). The event channel was unbounded,
  so `queue_depth` did nothing and memory could grow without limit behind a
  slow consumer. It is now bounded and drops the newest frame when full, like
  the other backends.
- **Wayland frames are no longer batched** ([#12]). Frames sat in a queue that
  was only drained every 20 ms, adding up to 20 ms of latency and delivering
  them in bursts. They are now sent straight from the PipeWire callback.
- **macOS frame drops show up in `sequence`** ([#14], tracked in [#13]). The
  video and audio counters only advanced when a frame made it into the
  `queue_depth` channel, so frames dropped on a full queue left no gap and
  callers could not tell anything was lost. They now advance for every
  extracted frame, matching the other backends.

### Behavior change

On Wayland, the default `frame_rate: Some(60)` is now passed to the portal as
a maximum. Portals that honor `maxFramerate` will cap a faster display at 60
fps where earlier versions ran at whatever the portal produced. Pass
`.frame_rate(None)` for uncapped. How strictly the cap is enforced is up to the
portal: xdg-desktop-portal-hyprland, for example, overshoots it (about 40 fps
delivered for a 30 fps cap).

Wayland capture rate itself is set by the compositor's portal, which only
produces a frame when the screen content changes. Capture below the refresh
rate on a busy screen is usually the portal, not pinray. See [#11] for the
measurements.

### Also

- `VideoFrame::sequence` and the getting-started guide now describe the
  counter correctly: it advances per captured frame, including frames dropped
  on a full queue, and frames skipped by `frame_rate` pacing are not counted.
- `docs/platforms.md` explains how the Wayland frame cadence works.

## [0.2.5] - 2026-09-22

`frame_rate` is now honored on Windows. Both backends previously ignored it, so
a session asking for 30 fps was handed frames at whatever rate the display or
desktop produced.

### Added

- `CaptureSession::restore_token()` surfaces the Wayland portal restore token to
  callers, so a later session can skip the permission dialog. This landed after
  the 0.2.4 release and ships here.

### Fixed

- **WGC honors `frame_rate`** ([#8], reported in [#7]). The free-threaded frame
  pool delivered a frame on every DWM composition, and frames overflowing the
  bounded channel were discarded only after `texture_to_host` had already run,
  so the GPU to CPU staging copy was paid for frames no consumer ever saw.
  Pacing now happens in the arrival callback before the copy. Measured at
  1920x1080 @ 60 Hz with an encoder consuming at 30 fps, wasted copies went from
  309 to 8 over ten seconds and CPU from 29% of a core to 15%.
- **DXGI honors `frame_rate`** ([#10], tracked in [#9]). Duplication is pull
  model, so it never wasted work, but a caller who set `.frame_rate(Some(30))`
  and looped on `next_event` got frames as fast as the desktop changed. On a
  144 Hz panel that is 144 fps of full frame copies into the encoder. The
  acquire is now held off until the frame is due, so a skipped frame is never
  copied. Unthrottled to 30 fps at 1080p, that is 59.9 fps and 32% of a core
  down to 29.6 fps and 11%.
- `IGraphicsCaptureSession5::MinUpdateInterval` is set on WGC where the OS
  supports it, so the compositor throttles at the source. This is Windows 11
  only; Windows 10 returns `E_NOINTERFACE` and the software pacing carries the
  rate limit there.

### Changed

- **On a display faster than 60 Hz, the default `frame_rate: Some(60)` now caps
  delivery at 60 fps** where earlier versions ran at full refresh. This is what
  the setting has always meant on the Linux and macOS backends. Pass
  `.frame_rate(None)` to keep the old behavior and take every frame the display
  or desktop produces.
- Internal crate dependencies are pinned to the exact workspace version instead
  of the `0.2` range. With the range, `pinray` could resolve against an older
  `pinray-core` that lacks APIs it calls, which is not theoretical: `pinray`
  0.2.5 calls `CaptureSession::restore_token`, absent from the published
  `pinray-core` 0.2.4.
- `docs/platforms.md` records what each Windows backend does with `frame_rate`,
  and the feature matrix is corrected.
- Adopted `as_chunks_mut` across the platform crates for
  `clippy::chunks_exact_to_as_chunks`, new in Rust 1.98.

### Notes

Pacing is a ceiling, not a floor. A desktop changing more slowly than the
requested rate still delivers at its own rate.

Two details worth knowing if exact spacing matters:

- WGC can only select whole vblanks, so where the refresh rate is not an integer
  multiple of the request (60 fps on a 90 Hz panel) the gap between delivered
  frames alternates while the average holds.
- Frames skipped by pacing are not reported as `Gap` or `Dropped`, because the
  caller asked for that rate.

Verified on Windows 10 19045, 1920x1080 @ 60 Hz, Intel UHD Graphics. Both
backends deliver within 1% of the requested rate at 60, 30, 15 and 5 fps, with
CPU and staging bandwidth scaling linearly. The `MinUpdateInterval` success path
is compile verified only, since it needs a Windows 11 build exposing
`IGraphicsCaptureSession5`.

## [0.2.4] - 2026-07-08

### Changed

- Banner artwork and aspect ratio. No library changes.

## [0.2.2] - 2026-07-08

### Added

- `VideoFrame::to_tight_bytes()` for consumers that cannot handle stride
  padding.
- `llms.txt`, an agent oriented crate reference.

### Changed

- The getting started guide is rewritten around muxing footguns and the audio
  only path, and embedded into the crate level docs so it renders on docs.rs.
- README links point at GitHub, and the project mascot was added.

0.2.1 was released in this window and carried only the version bump.

## [0.2.0] - 2026-07-07

### Added

- X11 backend, plus hardening and publish ready documentation.

## [0.1.1]

Initial published release.

<!--
0.2.3 exists on crates.io but has no corresponding commit or tag in this
repository, so it is deliberately left undocumented here.
-->

[Unreleased]: https://github.com/Itz-Agasta/pinray/compare/v0.2.7...HEAD
[0.2.7]: https://github.com/Itz-Agasta/pinray/compare/v0.2.6...v0.2.7
[0.2.6]: https://github.com/Itz-Agasta/pinray/compare/v0.2.5...v0.2.6
[0.2.5]: https://github.com/Itz-Agasta/pinray/compare/v0.2.4...v0.2.5
[0.2.4]: https://github.com/Itz-Agasta/pinray/compare/v0.2.2...v0.2.4
[0.2.2]: https://github.com/Itz-Agasta/pinray/compare/v0.2.0...v0.2.2
[0.2.0]: https://github.com/Itz-Agasta/pinray/releases/tag/v0.2.0
[#7]: https://github.com/Itz-Agasta/pinray/issues/7
[#8]: https://github.com/Itz-Agasta/pinray/pull/8
[#9]: https://github.com/Itz-Agasta/pinray/issues/9
[#10]: https://github.com/Itz-Agasta/pinray/pull/10
[#11]: https://github.com/Itz-Agasta/pinray/issues/11
[#12]: https://github.com/Itz-Agasta/pinray/pull/12
[#13]: https://github.com/Itz-Agasta/pinray/issues/13
[#14]: https://github.com/Itz-Agasta/pinray/pull/14
[#15]: https://github.com/Itz-Agasta/pinray/issues/15
[#16]: https://github.com/Itz-Agasta/pinray/issues/16
[#18]: https://github.com/Itz-Agasta/pinray/pull/18
[#19]: https://github.com/Itz-Agasta/pinray/pull/19
[#20]: https://github.com/Itz-Agasta/pinray/issues/20
[#21]: https://github.com/Itz-Agasta/pinray/pull/21
[#6]: https://github.com/Itz-Agasta/pinray/issues/6
[#28]: https://github.com/Itz-Agasta/pinray/pull/28
[#35]: https://github.com/Itz-Agasta/pinray/pull/35
[#26]: https://github.com/Itz-Agasta/pinray/pull/26
[#36]: https://github.com/Itz-Agasta/pinray/issues/36
[#38]: https://github.com/Itz-Agasta/pinray/pull/38
[#40]: https://github.com/Itz-Agasta/pinray/pull/40
[#33]: https://github.com/Itz-Agasta/pinray/issues/33
