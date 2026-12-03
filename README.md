# Squid Ink

The **v2 makeover of [Ink Flight](https://github.com/tomashermes/ink-flight)** —
same one-button soul, now fully underwater. You are a kawaii octopus jet-flying
through a living coral tunnel. The core design law is unchanged: **fly lazy and
your own habit boxes you in.** Flapping repeatedly at the same height hangs a
glowing kelp stalactite ~1.6 s-of-scroll ahead of you, exactly where you keep
returning; it hardens, then dissolves. Vary your height and you grow nothing.

One **self-contained `index.html`** — canvas game, styling, and WebAudio sound
all in one file. (The only external references are the Fredoka webfont, with a
graceful system fallback when offline, and `squid-ink-icon.png` — the shipped
app icon, shown as the main-menu logo.)

## What changed vs Ink Flight v1

| | v1 (Ink Flight) | v2 (Squid Ink) |
|---|---|---|
| Theme | paper & black ink | turquoise→indigo ocean, coral cave |
| Player | black bird | pastel octopus: procedural wiggling tentacles, squash/stretch jet flaps, random blinks, velocity tilt, dizzy-eyes + ink-poof death |
| Flap feedback | wing tick | **cosmetic ink puff particle system** (6–12 blobs/flap, water drag, grow, ~1–1.5 s fade, blur-merged gooey look; never collides) |
| Hazards | black ink drips | bioluminescent kelp/tube-coral stalactites — **identical lifecycle, hitboxes & planting rule** |
| Ambience | static speckle | god rays, caustics, parallax fish shoal, rising bubbles, plankton, swaying seaweed/anemones/corals/shells, vignette |
| Audio | sfx only | **a playful underwater song** — WebAudio sequencer: bouncy C–G–Am–F riff on a wobbling triangle lead, walking sine bass, bubble offbeats, dotted-eighth echo, a whisper of current, distant whales · **squishy water-blob "gloop" on every flap** (pitch-diving body + noise spray + pop-back, randomized per puff) |
| UI | serif, paper | Fredoka HUD, glass round buttons, **dedicated ⏸ button + P/Esc + tab-blur auto-pause** (freezes physics, ink, animation and AudioContext; jump-free resume via per-frame delta-time) |

## Play

```bash
# just open it
xdg-open index.html          # or double-click

# or serve the folder
python3 -m http.server 8000  # → http://localhost:8000
```

Controls: **tap / click / Space / W / ↑** flap · **P / Esc / ⏸ button** pause ·
**♪ button** toggles music & sounds.

## Tuning knobs — one `CFG` object + one `PAL` object, both marked in-file

Physics/gameplay (`CFG`): `GRAV`, `FLAP_V`, `SPRAY_T`, `SOLID_T`, `FADE_T`,
`MAX_STROKES`, `MIN_GAP/HARD_GAP` (in `makeTunnel`), `SPEED0/SPEED_MAX/RAMP`,
ink system `INK_MIN/INK_MAX_COUNT/INK_CAP/INK_LIFE/INK_DRAG/INK_SINK/INK_GROWTH`.
Colors (`PAL`): water gradient, rock gradients, kelp variants, octopus pastels,
`inkBlur` (gooey amount). Sections are banner-commented:
`[PALETTE]`, `[ENGINE]`, `[OCTOPUS]`, `[INK PUFFS]`, `[PAUSE]`.

## Privacy (deliberate)

No accounts, no backend, no telemetry. Stored on-device in `localStorage`:
best distance (`squidink.best`) and sound preference (`squidink.sound`). No
streaks, timers, energy, ads, loot, or forced restarts — the run ends when you
crash and restarting is always your own click. Music/sfx are 100 % WebAudio
synthesis (no files, no downloads). Two ambience themes: the default playful
underwater song, or a bubbles-and-sea soundscape selected by setting
`window.SQUID_INK_AMBIENCE = "ocean"` before the first run (used by the
Android wrapper repo, `squid-ink-play`). The squishy flap sound is shared.

## Verification (run without a browser — 2026-11-14, Node 26)

The `[ENGINE]` block is DOM-free and Node-importable (marker comments
`// <<ENGINE>> … // <<END-ENGINE>>` allow `sed` extraction). Verified invariants:

- 6 same-height flaps → 5 kelp; height-changing flaps → **0** kelp
- rule-safe spacing (≥46 px between flap heights): 186 flaps / 50 seeds → 0 plants
- every flap emits 6–12 ink blobs; blobs expire in 1–1.5 s; hard cap 260; ink
  never participates in collision
- wet kelp passable → solid kelp kills (cause `kelp`) → dry kelp shrinks/vanishes
- tunnel gap ≥ 129 px everywhere at max difficulty (octopus R = 9) over
  100,000 samples × 20 seeds
- paused: physics/time/distance frozen; resume advances exactly one frame (no jump)
- smoke-harness (stubbed DOM/canvas/WebAudio): Dive→flap→pause→resume→blur
  auto-pause→sound toggle→death→restart→portrait resize, all green
- steady hovering pilot: 9/14 runs die to their own kelp, avg 12.0 s
  (matches v1's ~10/14, ~9 s — balance law intact)

## Known limitations

- Difficulty is simulation-tuned, not finger-tuned — expect a human feel pass
  on `GRAV`/`SOLID_T` and the 36 px smudge threshold (same caveat as v1).
- No visual screenshot verification here (headless environment); rendering code
  paths are exercised by the stub harness, pixel output is not asserted.
- Gooey ink uses canvas `blur` compositing (feature-detected); browsers without
  `ctx.filter` fall back to crisp overlapping blobs.

## AdMob readiness (nothing ships yet — deliberate)

The web game has **no ads and no SDK code**; AdMob cannot serve to browsers
anyway. For when this game is wrapped for the App Store / Google Play
(Capacitor path), `ads/` contains the prepared seam:

- `ads/admob.config.example.json` — Google's **official demo test** ad-unit
  IDs (verified against developers.google.com, 14.11.2026) + clearly marked
  `REPLACE_ME` slots for production IDs. Copy to `admob.config.json` (gitignored).
- `ads/AdsBridge.js` — not loaded by `index.html`; a no-op-in-browser state
  seam (`screenChanged('ready'|'flying'|'dead'|'paused')`) where the native
  wrapper attaches banner show/hide.
- `ads/ADMOB-README.md` — the full playbook: packaging steps, manifest /
  Info.plist entries, chosen format (bottom-anchored adaptive banner, **only
  on start & game-over screens — never during play**), UMP consent, ATT
  guidance (default: **not** requested, app tracks nothing), console checklists.

Note the tension honestly: "no ads" is part of this game's stated design.
The chosen placement + no-revive rule keeps ad policy and design law from
contradicting each other; anything beyond one menu banner should update this
section first.

© The code and this game are yours to do whatever you like with.
