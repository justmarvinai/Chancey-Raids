# Chancey Raids — UI/UX, art and presentation

## 1. Visual identity

Original sky-salvage industrial fantasy: weathered navy and slate surfaces, oxidized copper fittings, parchment-white text, amber dispatch lights and turquoise aether. Use illustrated mechanical panels, stenciled headings and chunky, expressive 2D crew silhouettes. A restrained pixel-inspired aesthetic is appropriate, but do not replicate Slotbound's framing, machine cabinet, sprites, palette, symbols or arrangement. A distinctive horizontal communications console, broad open sky arena and cargo manifest anchor our identity. No casino cash imagery, fake cash values, flashing loss cues or casino-style monetization.

Suggested palette: background #101D28, panels #1B2B38, elevated #263C49, text #F3E9D1, muted #B2C4C9, accent #E4A75D, secondary #58D5C4, warning #FFB568, danger #F27D78. These are starting tokens; verify contrast (4.5:1 normal text, 3:1 essential large text/control boundaries). Use a legible locally bundled font with a license, avoid tiny pixel fonts in body text. Heading font may be a distinctive display face. Maintain consistent 4/8px spacing; avoid generic cards everywhere and excessive gradients.

## 2. Layout: the raid screen

Desktop-first, responsive down to 1024×640; test 1280×720, 1280×800 (Deck), 1920×1080, and 1024×768. At narrow widths reflow to stacked tabs with a visible battle area and pinned actions, rather than shrink into unreadable text. No whole-page horizontal scrolling. For phone portrait, provide usable stacked controls; not a mobile release target. Layout uses React DOM/CSS for readable UI, Pixi canvas for battlefield only.

```text
┌─ Region / Wave track ───── Hull | Credits | Scrap | Deployed | Pause ┐
│                    WIDE BATTLEFIELD                                 │
│     rear       middle       front  → incoming enemies               │
│     [crew]     [crew]       [crew]       threat preview               │
│     [crew]     [crew]       [crew]       1x / 2x / 4x                │
├─ Reserve manifest ────────────────┬─ Selected crew / contextual info ┤
│ [crew cards and equipment]       │ stats, talent, protect, fuse     │
├─ Dispatch deck ──────────────────┴──────────────────────────────────┤
│ [3×3 glyph grid]  next cost / odds / misses / calibration            │
│ [Dispatch]        [Workshop] [Relics] [Codex]  [Begin raid →]         │
└─────────────────────────────────────────────────────────────────────┘
```

This is an information layout, not an instruction to render exact proportions. On larger displays reserve and inspector may be side-by-side; battle should dominate at least 40% of main usable height when no modal. Use open space around the grid, no fake browser chrome, no stock dashboard UI. When combat begins, recruitment controls disable with phase explanations and visual emphasis shifts to arena and speed controls. Do not mount/unmount the entire game on each wave.

### Screen inventory

| Screen | Must communicate and support |
|---|---|
| Main menu | New expedition, Continue if valid, Camp, Settings, Credits, version. No dead buttons. |
| Expedition selector | Region art, objective, unlock prerequisites, difficulty, doctrine, best record. |
| Preparation | Full raid layout; readable currencies, prices, capacity, threat, board, roster, protected status and action reasons. |
| Relic choice | Three cards with concrete effects, current build interaction, confirm; saved choice persists. |
| Workshop | Stock and next refresh, price, owned/equipped state, select recipient, unequip or sell confirmation. |
| Fusion | Receiver, selected donors, before/after stats, XP, talent and returned items; select/deselect and confirm. |
| Promotion/mastery | Compare two branch cards or three mastery cards, role changes and exact stats; keyboard selection. |
| Battle | Clear battlefield, readable HP bars, boss label, progress, pause/speed/skip, no interactive prep. |
| Report | Win/loss, Hull delta, earned resources, damage/healing/shield breakdown, useful observation, Continue. |
| Result | Expedition outcome, cleared waves, earned Charts, MVP by direct damage (ties stable ID), summary and Camp / Retry. |
| Camp | Research, codex, local achievements, records and build journal if unlocked. |
| Settings | Master/music/SFX, mute, animation speed, motion/flashes, text size, keyboard controls, save export/import, reset with confirmation. |
| Error/recovery | Recover backup, export damaged save for debugging if possible, explicit new profile choice. |

## 3. Interaction details

- Primary action text: **Dispatch — 90 credits**, with remaining dispatches and next cost below. Once guaranteed, show “Guaranteed line on next dispatch” before clicking. Do not conceal a cost until after action.
- Odds panel lists normal relative weights converted to percentages, grade distribution, wild presence, guarantee rule, active effects. Distinguish expected line count from chance of any hit; if displaying the latter compute/simulate accurately and label estimates.
- Grid cells are real focusable controls when calibration is eligible. Highlight rows/columns/diagonals that could complete on redraw, and show that same glyph may recur unless a relic prevents it. Paylines appear briefly with class text and a payout list; intersecting wins remain countable.
- After no match, say “No line • +1 scrap” (or actual value), not a celebratory win. Do not show invented near-miss boards. After many-line win, show all recruits and clear queue; player can skip animations immediately.
- Reserve cards: portrait, name, class role, grade via color + shape + label, level, talent/equipment and protect indicator. Tooltip on hover/focus; click opens persistent inspector. Use stable IDs to bind selection and prevent stale target bugs.
- Formation: drag optional; click card then slot always works with keyboard and touch. Occupied slot highlights swap. Show reserve count and explain reserve does not fight. Overflow warning states how many units must be removed before combat.
- Fusion: use explicit mode, selected receiver and donors, not global hold-to-consume. Auto-select fodder may suggest unprotected low-grade reserve units, but never execute without review. If donor contains item, preview its return. Protected donor cannot be selected. Confirm button names count and receiver. Promotion prompts block only while pending.
- Threat preview: enemy types, roles, counts, special abilities and risk marker for mini/final bosses. Do not imply a guaranteed win. Report observations derive from actual stats: e.g., “Frontline absorbed 61% of damage” or “No healing was performed.” No invented tactical prediction.
- Escape closes non-mandatory panels; modal focus trap and return focus. Pause when tab hidden; no gameplay while focus is lost. For keyboard, Tab/Shift+Tab navigate, Enter/Space activate focused controls, D dispatch, C calibration mode, F fusion, B battle start (guarded by focus/phase), Esc back/pause. Ignore shortcuts in text fields and when modal blocks them. No mandatory hotkeys.
- Controller: map directional focus, confirm/back and pause through action abstraction; no direct keyboard-only action. Show active input glyphs where available. Gamepad support is a target, not a Deck certification claim.

## 4. Feedback timing and audio

Timing is presentation-only; the simulation commits before animation. Default dispatch 450–650ms; cell reveal stagger ~80ms; immediate skip available. Fast Dispatch research cosmetic mode 150ms; reduced-motion mode instant or simple fade. Calibration 150–250ms. Normal line flash 200ms; multi-line display 500ms with persistent textual result, jackpot 900ms max (skip). No screen-blocking animation after every routine action. Promotion 400ms pop and new silhouette; visible stat comparison stays until selection. Hits use small directional effects, short hit stop visually only, optional damage numbers. Boss actions telegraph in advance via cosmetic warning and cooldown marker; don't change sim timing with speed settings. Avoid rapid flashes, excessive shake, and effects obscuring health bars. Optional combat shake off by default.

Audio: short mechanical dispatch clicks, line chime, calibration snap, fusion forge, equip click, attack impacts, boss warning, muted loss cue, victory melody. Distinct outcomes, not slot casino samples. Create original synthesized effects (Web Audio, seeded cosmetic noise or pre-generated WAV/OGG) and an original subtle looping ambient music track or properly licensed local music. Audio starts only after user interaction; master/music/SFX bus controls saved. Pause audio on blur or respect explicit setting. Voice acting not required.

## 5. Asset production and performance

Create original assets under `src/assets` or `public/assets`, with `ASSET_CREDITS.md` entry for each source family and license. Recommended initial workflow: hand-authored vector art exported as transparent PNG atlases or SVG for DOM icons, and original sprite frame variants for Pixi. Never hotlink, scrape or trace reference assets. If an asset-generation tool is unavailable, create coherent original procedural/vector art; don't postpone art with unstyled placeholders. Avoid emoji-as-final-art. Original typography and intentional scene composition matter as much as asset count.

Minimum inventory: 15 crew sprites with distinct class silhouettes/branch marks; 6 regular enemy silhouettes and 6 boss silhouettes; 3 arena backgrounds with foreground/mid/background layers; five normal glyphs + relay; icons for 8 talents, 12 relics, 12 equipment items, 8 research nodes and core currencies; UI buttons, damage/shield/selection effects; title lockup and favicon; music and sound cues. Reuse shared rigs/materials, but distinct branch shapes and boss tells. Sprite states idle, move, attack, hit, defeat (simple original tween/frames acceptable). Create atlas/texture caching; no per-frame texture generation. CSS UI remains crisp at devicePixelRatio. Bound DPR to 2 for battlefield, use reduced effects on low quality; no layout thrashing on animation.

## 6. Accessibility and UI acceptance

Critical information must not be conveyed by hue alone. All controls have accessible names, focus indicators, labels, disabled reason text and pointer targets at least 40px (44 preferred for touch). Canvas information mirrored via DOM roster, threat and report summaries; do not make a canvas-only interface. Screen reader announcements limited to meaningful recruitment/result changes, not every hit. No timing requirement for prep. Text-size options should not clip tooltips or buttons; support 125% browser zoom. Check contrast and keyboard-only completion from menu to results; optional touch test and gamepad test. Provide animation skip and reduced motion without progression gating. Settings are available during runs without changing deterministic state. Keep every placeholder, locked button and failure path clear: only expose features that actually work.
