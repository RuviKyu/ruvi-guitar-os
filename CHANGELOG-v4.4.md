# Guitar Respec OS v4.4

The instrument mix now starts with the selected PLAY PART at **100%** and every accompaniment part at **85%**. Changing the selected instrument moves that focus automatically. The built-in band follows the same levels: lead 100%, rhythm, bass and drums 85%.

## Balanced instrument output

Sampled instruments have different natural output levels. During sound preparation, the app renders a small set of reference notes from each program's actual register and measures their stereo RMS and peak levels. Reference velocity is fixed at 100; performance velocities, expression, envelopes and timbres are preserved. Calibration boosts quieter instruments and reduces louder ones, with bounded gain and transient peak protection. Measurements are reused within the audio session, and no additional sound library is downloaded.

Each part has a shared gain bus. Sustained-note overlap compensates for chord density, so a three-note rhythm part does not automatically overpower a single-note line. Drum balance uses hit onsets in real seconds and a one-second energy window, accounting for overlapping sample tails rather than short MIDI gate lengths. Arrangements with more than eight audible parts receive proportional headroom while keeping the same focus ratio.

The 100% / 85% faders apply after this calibration. Gain changes use short, smooth ramps and affect already sounding notes. The selected line's fader is applied once; it is no longer multiplied into both its source envelope and its instrument bus. Mute, solo, zero levels, pause/seek/reset voice stopping and equivalent cloud part-id remapping continue to work.

## Mixer controls

- The MIDI/Guitar Pro mixer shows each part's percentage and marks the selected line as MAIN.
- **Balance mix · 100% / 85%** restores the preset while preserving mute, solo, playhead and score.
- Fine-tuned faders persist through local/cloud state and Ruvi JSON reloads. Selecting another PLAY PART or pressing Balance mix reapplies the focus preset.
- Existing arrangements receive the new preset when first activated; a version marker prevents later reloads from overwriting manual adjustments.
- The highway's **Mix** button and the left cabinet's **Open instrument mixer** now expand and scroll directly to the instrument controls.
- The MIDI import preview describes sampled playback and expression accurately.

The visual design, song notes, techniques, tab layout and original uploaded files are retained. Calibration is local playback behavior. Standard MIDI exports still use the external player's own instrument library; Ruvi JSON retains mixer levels.

## Verification

41 automated regression tests pass, including a check that silent part buses do not consume the main instrument's voice budget. The existing 54 browser checks and 13 sound checks pass, including MIDI/Guitar Pro imports, expressive voices, playback, state preservation and sample decoding. Eleven focused balance/browser checks cover 100% / 85% defaults and part switching, the two supplied arrangements, measured reference output, live fader ramps, mute/solo, reset behavior, persistence, an audible full arrangement and desktop/phone controls.

At equal reference dynamics, sampled guitar measured 0.0350 RMS; bass and clarinet at 85% measured 0.02975 RMS. Drum transients use a separate peak bound. In a dense five-part Guitar Pro passage, isolated stems measured approximately 0.0354–0.0395 RMS; the complete mix peaked at 0.3954 before any user boost beyond the tested default. These are waveform checks in Chrome, not a guarantee of equal perceived loudness for every note, arrangement or listening system. Musical dynamics and intentional mute/solo remain in effect.

Both release HTML mirrors are byte-identical. Browser tests isolate personal cloud state. The sample bank, its licence and its checksum remain unchanged.


## UI polish · v4.4.1

The ribbon's tiny `SPD` slider has been replaced with a dedicated tempo module. It includes a −/+ stepper for coarse 5% steps, a wider slider with single-degree precision (`step=1`), and a tappable percentage label that opens a numeric input for exact BPM entry (10–240 range, clamped). Keyboard shortcuts `[` and `]` still adjust speed by 5% increments. The `labSpeedPct` control remains the single source of truth; all other speed inputs (score modal, ribbon) call the same `setLabSpeedPct` function.

Duplicate action buttons have been removed to reduce visual noise: the header's "Import/Export" button and the song-library modal's "Import" button are gone — Import/Export now lives only in the right rail. The ribbon's "Songs" button is removed (the bottom nav bar keeps it). The right-rail's "AI Studio" bookmark is removed (the header button remains). Each action now has one canonical location.

The bottom transport row is reorganised into labelled zones: **Zone A** (primary playback: play, restart, test hit), **Zone B** (beat scrubber with full-width layout on mobile), **Zone C** (practice: section filter, wait-note toggle, loop toggle), and **Zone D** (library: tabs and songs). Low-use controls collapse gracefully on small screens via responsive text (`hidden sm:inline` / `sm:hidden` patterns).

## Mobile UX & tempo precision — v4.4.2

**Tempo precision.** The tempo module gains a **TAP** button (`#labTapTempoBtn`) that averages the last four-to-six tap intervals into a BPM (40–300, clamped), with a flash feedback on each tap, plus **preset chips (60 / 90 / 120 / 140 / 160)** and a **Song BPM** reset chip that returns the chart to its original tempo. All three route through `setLabBPM()` → `setLabSpeedPct()`, so `labSettings.speedPct` remains the single source of truth; changing tempo mid-playback applies immediately without restarting the transport (Option B behaviour, verified against `applyYoutubePlaybackRate()` live-rate application).

**Mobile transport.** Zone C practice controls (section select, wait-note toggle, loop toggle) collapse into a disclosure dropdown (`#dawPracticeToggle` with `aria-expanded` / `aria-controls`) below 640 px, so the play/scrub row stays one-line on phones. Outside-pointer and Escape handlers close the dropdown. A landscape media query (`orientation: landscape` + `max-height: 480px`) trims the brand row (identity hidden, row compressed to 2.25rem) and tightens transport padding so the highway keeps maximum height on rotated phones.

**Touch targets.** A `(pointer: coarse)` media query enforces 44 px minimum targets on toolbar buttons, nav buttons, header buttons and the tempo module's buttons/number input.

**Swipe gestures.** Left/right swipe on the DAW transport bar cycles the practice section filter via `cycleLabSection()`, with a toast confirmation; control targets are excluded so taps on buttons never trigger a section change.

**State & persistence.** `sanitizeAndMergeState()` clamps `labSettings.speedPct` to the 25–125 slider range on load, so a corrupt or old-version save can never inject an out-of-range tempo. Tempo changes persist through the existing debounced `commitStateChange()` path (localStorage + BroadcastChannel + cloud sync).
