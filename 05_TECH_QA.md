# Chancey Raids — technical architecture, delivery and QA

## 1. Stack decision

**React + strict TypeScript + Vite + PixiJS v8 + Zustand + Zod + Vitest + Playwright**, CSS modules/plain CSS tokens, native Web Audio. npm with lockfile, a supported Node LTS pinned by engines/.nvmrc. Choose compatible stable versions at implementation time and document them; no need to chase newest release. Use Pixi imperatively inside one React canvas host, not a React component per particle. This is a recommended stack for a UI-heavy 2D autobattler, not an assertion that it is universally best.

| Choice | Reason |
|---|---|
| Vite static SPA | Small build/deploy surface, rapid HMR, no server rendering or API routes; Vercel can host dist. |
| React DOM | Complex cards, tooltips, keyboard/focus, menus and modal UI are simpler and more accessible than a full canvas UI. |
| PixiJS v8 | GPU-accelerated 2D sprites and effects without an imposed physics/gameplay framework. Use WebGL initially, with supported fallback/error handling. |
| Pure TypeScript sim | Determinism, easy seed batches and headless tests, no renderer or platform lock-in. |
| Zustand | Small app/controller store for immutable snapshots and selectors; not authoritative combat frame loop. |
| Zod | Runtime schema validation at save/import and content boundary; not in hot tick path. |
| Web Audio | Local original audio, separate volume buses and predictable unlock on gesture. |
| Vitest / Playwright | Pure rule tests, integration and real-browser acceptance tests including production output. |

Alternatives considered: Phaser is good for scene-centric games, but a custom deterministic battle simulator plus DOM UI avoids duplicating game state with its engine scene lifecycle. Godot web export is possible but introduces a heavier runtime and less direct DOM control. Next.js/SSR and backend services add no value to this offline design. Canvas2D alone could work at small counts, but Pixi offers sprite batching and effects headroom. Keep libraries few; no UI mega-framework or animation library required.

Technical references (verified during research, 13 Dec 2026): [Vite build](https://vite.dev/guide/build), [Vercel Vite deployment](https://vercel.com/docs/frameworks/frontend/vite), [Pixi application](https://pixijs.com/8.x/guides/components/application), [Pixi rendering](https://pixijs.com/guides/components/renderers/), [Playwright web server](https://playwright.dev/docs/test-webserver), [Vitest](https://vitest.dev/), [Electron security](https://www.electronjs.org/docs/latest/tutorial/security/), [Electron protocols](https://www.electronjs.org/docs/latest/api/protocol/).

## 2. Repo structure (suggested)

```text
AGENTS.md
README.md
IMPLEMENTATION_STATUS.md
ASSET_CREDITS.md
package.json / package-lock.json / tsconfig*.json / vite.config.ts
index.html / vercel.json
src/
  main.tsx
  app/                 # screens, routing by app state, game controller
  game/
    domain/            # types, IDs, pure selectors, rule errors
    rng/               # seeded PRNG, stream derivation, serialization
    recruitment/       # draw, line detection, calibration, payouts
    growth/            # fusion, promotion, traits, derived stats
    combat/            # fixed-step sim, targeting, abilities, reports
    progression/       # run flow, rewards, unlocks, achievement events
    content/           # typed tables, validation, balance config
  ui/                  # DOM components, design tokens, accessibility
  render/              # Pixi host, sprites, interpolation, VFX
  audio/               # audio service, local assets, settings
  platform/            # storage and future native boundary
  assets/              # original images/fonts/audio
  styles/
public/                # local favicon, static content if required
tests/                 # unit, integration, fixtures
e2e/                  # real browser tests
scripts/               # balance harness, content validation, asset audit
```

Avoid routes requiring rewrites; app state navigation suffices. Separate UI ephemeral state (selected card, tab, hover) from persistent profile/run state. Core never imports React, Zustand, Pixi, storage or browser APIs. No Date.now or Math.random in gameplay logic. Use simple classes or pure functions, not a custom ECS unless profiling proves necessary.

## 3. State contract and deterministic transitions

Use JSON-compatible plain state with explicit stable IDs. Core contracts can be adapted but preserve semantics:

```ts
type Phase = 'prep' | 'relic' | 'promotion' | 'mastery' | 'battle' | 'report' | 'finished';
type Profile = { schemaVersion: number; charts: number; unlocks: string[];
  discoveries: Record<string, string[]>; achievements: Record<string, boolean>;
  records: Record<string, unknown>; settings: Settings; activeRun: Run | null };
type Run = { id: string; seed: string; rng: RngStreams; phase: Phase;
  regionId: string; difficulty: 'standard' | 'hazard'; mode: 'campaign' | 'endless';
  wave: number; hull: number; maxHull: number; credits: number; scrap: number;
  board: BoardState | null; dispatches: number; paidMissStreak: number;
  calibrations: number; crew: Crew[]; inventory: ItemInstance[]; relics: string[];
  pending: PendingChoice[]; clearedWaves: number; battleStart: BattleSnapshot | null;
  lastReport: BattleReport | null; awarded: boolean; nextEntityId: number };
```

Add doctrine, shop state, counters, paid line IDs, jackpot tracking, battle history, tutorial and content-version fields as needed. `unknown` is schematic, use typed record shapes in implementation. Monotonic IDs within a run; no collision after resume. `dispatch(action)` calls pure validate/transition function -> next state + domain events or a structured error; commit state and persistent save before presentation. Reject stale actions (run/phase/revision mismatch), negative spending, duplicate clicks, invalid IDs and pending choices. Animation does not own payout, state or transitions. All actions idempotent on a repeated revision or transaction ID. Report step and rewards commit atomically; pending choice queue and offered IDs saved before rendering.

RNG: implement a documented 32-bit seeded PRNG (e.g. Mulberry32 with explicit uint32 state), derive separate streams from seed plus labels: recruitment (board), crew (grade/talent), rewards (shop/relic), combat (crits). Use integer-safe uniform selection and weighted sampling, stable iteration order; no random sorting. Provide known-seed test vectors, serialize exact states. Seed new runs with `crypto.getRandomValues` at app boundary. UI cosmetics can use separate unpersisted RNG and must not affect game state. Each battle snapshot captures combat stream state; replay deterministic. Runtime speed/pause/resize does not alter sim outcomes. Avoid using seeded client RNG for anything security-sensitive; local scores are not trusted online rankings.

## 4. Combat/render boundary

Core fixed-step 20 ticks/s; use integer counters for durations and deterministic tie-breaks. Movement x may use fixed-point integer units (e.g. thousandths), or consistent rounded increments; no wall-clock input. Headless `runBattle(snapshot)` loops up to 1500 ticks and returns report/final RNG state. Live battle uses same `stepBattle` repeatedly, accumulator from requestAnimationFrame; cap per-render work, preserve pending sim steps while visible, pause on hidden. Speed scales accumulation, not tick duration. Skip runs remaining ticks in bounded chunks (or a worker if needed), same input/state. No mutation of crew's permanent HP by battle. No UI frame state persisted as sim state. Render consumes snapshots/interpolates, Pixi sprite pooling and bounded particle counts (e.g. max 150). React receives low-frequency battle summary (5–10Hz or on important events), not per-sprite updates. Clean up ticker, textures and listeners on teardown; handle failed async Pixi initialization and React StrictMode double-mount safely. On context loss show pause/retry and preserve run.

## 5. Save, recovery and platform abstraction

Interface `SaveAdapter` (load, save, backup, export/import through app UI); browser implementation uses localStorage for compact JSON envelope. If save size grows materially, migrate adapter to IndexedDB, not a server. Whole-profile snapshot in one key (`chancey-raids.profile.v1`), backup key, monotonic revision, schemaVersion and contentVersion, created/updated metadata outside RNG. On save validate before write, write old valid profile to backup then replace primary in one setItem; if quota/security errors occur keep in-memory run, display explicit save failure and offer export. Do not clear old save on failed writes. Validate imports before replacing anything: size cap 1 MiB, strict schema + referential/resource/phase invariants, known version migration, explicit confirmation and backup. Avoid executing imported content or HTML. On corrupt primary, try valid backup and inform user; preserve corrupted raw data if possible. Newer incompatible schema: do not overwrite automatically. Save export uses local Blob download and import file picker; include settings/profile/run and no secrets.

Battle start snapshot persists before sim begins; close/reload reruns from that checkpoint, exactly same result. Once battle completes, apply rewards, discoveries, Hull and `phase=report` in same save; reload report cannot award twice. Finish run and meta charts committed together; preserve last summary if active run cleared. Save before closing only as extra precaution, not sole mechanism. Detect other tab via storage event or lock: warn, make second tab read-only until explicit takeover; avoid silent overwrite of higher revision. Vercel preview URLs and production origins have separate browser saves; show export/import option, don't imply automatic sync. Offline requirement: gameplay after page load requires no network; initial browser load/reload still needs hosted files unless later adding PWA cache (out of scope). Electron bundle must launch entirely offline.

## 6. Vercel deployment (required in browser v1)

- Static Vite app, `npm ci`, `npm run build` → `dist/`. No server functions, edge middleware, external API, secrets, environment variables required or remote fonts. Use `base: './'` for portable relative built asset references; import assets via Vite or `import.meta.env.BASE_URL` for public assets. Avoid `/assets/...` literals. Navigation stays at app root.
- Vercel project framework preset Vite, install `npm ci`, build `npm run build`, output directory `dist`, Node version matching supported project LTS. Minimal optional `vercel.json`: `{ "framework": "vite", "buildCommand": "npm run build", "outputDirectory": "dist" }`. No rewrite needed with state-based navigation. Test production preview via `npm run preview -- --host 127.0.0.1`. Inspect compiled asset paths and network requests. Prefer CSP restricting to self and local blob/data only as needed; verify actual Vite/Pixi requirements rather than blindly adding unsafe directives.
- Git-based Vercel deployments for previews and production. User supplies account/repo connection; do not claim remote deployment unless actual tools/credentials available. Acceptance is build-ready with verified local production preview and documented Vercel instructions; actual URL smoke test when deployed.

## 7. Electron/Steam portability (later milestone)

Keep `src/platform` interface for save, achievements, fullscreen and app exit. Web implementation uses browser/local no-op for native-only actions with clear availability; don't show disabled fake Steam buttons. Desktop implementation can use Electron main process plus narrow preload `contextBridge` IPC for durable file saves, Steam achievements and cloud later. No Node or Electron imports in browser source. Electron packages built `dist` locally; prefer custom `app://bundle/` protocol registered standard/secure with fetch support, restrict to bundled root, validate normalized paths to avoid traversal, CSP and no arbitrary remote navigation. `contextIsolation: true`, `nodeIntegration: false`, `sandbox: true`, `webSecurity: true`; restrict IPC sender, validate payloads, deny external windows by default. Never ship wrapper loading live Vercel URL. Use Electron Forge packaging as candidate (check current support); no need to depend on experimental Forge Vite plugin if packaging already-built static assets. Test native builds offline, save directory permissions and migration from exported browser save. Steam native integration behind adapter, evaluate maintained bindings, supported OS/architecture, SDK redistribution rules and Steam Deck controls at that time. Steam Cloud uses appropriate local file storage, not Vercel backend. Steam achievements mirror actual local event IDs, handle offline retry. No paid/random cash economy.

Commercial checklist (later, not verified here): original asset provenance and IP/trademark clearance; platform content/age-rating review for simulated gambling mechanics in intended regions; accurate AI content disclosure if applicable; build/store review, Steam Input, Deck 1280×800 legibility, controller-only flow, suspend/resume, offline launch, crash recovery, cloud conflict tests, platform-specific packaging/signing. See [Steamworks Content Survey](https://partner.steamgames.com/doc/gettingstarted/contentsurvey?l=english) and [Review Process](https://partner.steamgames.com/doc/store/Review_Process). No certification or legal compliance claim is made by this specification.

## 8. Milestone implementation sequence

1. **Foundation:** scaffold repo, strict TypeScript, content schema, seed RNG, action/state transitions, basic CSS, test scripts. Deliver bootable menu and initial run.
2. **Recruitment slice:** working console, costs, paylines, miss meter, calibration, capacity, reserve, save/resume. Pure tests first. No fake payout visuals.
3. **Squad and one full expedition:** formation, fusion, promotions, core combat engine, Pixi scene, reports, 12 waves of Rust Docks with win/loss. A fully playable vertical slice precedes catalog expansion.
4. **Build diversity:** all talents, relics, items, masters, shops, threat details and synergy effects. Add remaining regions, difficulty, endless and progression.
5. **Presentation:** original asset families, effects/audio, tutorial, settings, codex, keyboard/gamepad actions, responsive UI, coherent final art. Inspect screenshots at target sizes.
6. **Hardening:** deterministic/balance harness, regression suite, corrupted save and interrupted battle tests, performance profile, actual browser smoke tests and static build/deploy instructions. Resolve blockers; record actual evidence. Never call an unfinished slice full v1.

## 9. Required QA and acceptance gates

Implement npm scripts: `dev`, `build`, `preview`, `typecheck`, `lint`, `test` (Vitest nonwatch), `test:e2e` (Playwright), `balance`, `validate:content`. Document any browser binary setup (`npx playwright install chromium` etc.). Run all in a clean install where possible. Set scripts to exit nonzero on failure. Add CI if repo allows (npm ci, tests, production build; browser dependency setup). Do not rely solely on manual inspection or screenshot snapshots.

### Pure unit/integration cases

- Seed vectors and serialized RNG replay; weighted distribution across sufficiently large seeded batches, line enumeration order; no hit, all 8, overlapping lines, wild and all-wild, one-cell calibration and no double pay, jackpot bonus exactly once, guarantee after 2 misses, reset rules, free calibration does not advance miss counter; test actual edge boards using fixtures rather than random hope.
- Credits/limits/capacity guard, all multi-payouts retained, invalid/double action rejection, overflow resolution, reserves do not fight. Relic cost and grade changes applied once and visible. Shop purchases never duplicate, prices and inventory cap valid.
- Fusion rejects protected/self/stale/repeated donors; XP thresholds exact, returns item, native/inherited duplication blocked, mastery and promotion queue crossing both thresholds, cap handling, no silent data loss. Equip/reassign effects correct.
- Battle target ties stable, lane fallback, movement range, crit/shield/armor/heal/DOT caps, periodic timing, special enemy and every talent/relic/equipment effect tested. Death, spawn queue, 75s timeout, identical skip vs speed vs resumed battle result. Hull loss and all 12 wave transitions correct. Endless cap and progression unlocks. Achievements and Charts award once; no resource underflow.
- Save schema/migrations/backup fallback, invalid imported IDs, corrupt data, repeated report reload, midbattle reload, pending choices, quota error and cross-tab conflict.

### Browser E2E and visual review

- New profile tutorial or skip, dispatch, inspect odds, calibrate, move roster, fuse, promote, buy/equip, select relic, battle, report, advance, victory and loss, research unlock, continue and save export/import. Use test fixtures or debug-only scenario injection to accelerate coverage; no debug buttons in production. At least one real unmodified fresh run played end-to-end via browser or manual steps with recorded seed and result.
- Test keyboard-only core flow and modal focus; test reduced motion, volume, text scale, 1280×720, 1280×800, 1920×1080, 1024×768 and a narrow layout. Capture actual screenshots, check overlap, text legibility, contrast and focus. Test real pointer and touch emulation for move/fuse. Gamepad basic navigation if hardware or emulation available; disclose untested hardware.
- Run smoke tests against production preview, no uncaught errors, missing assets or third-party requests; simulate offline after load and verify gameplay/save. Browser initial offline reload not promised. Test Chromium and Firefox (WebGL support environment permitting); if WebGL unavailable provide clear recovery not blank canvas.
- Performance target: 60 FPS typical 1280×800 on reasonably modern integrated GPU, at least 30 FPS in dense battle; log actual device/runtime and measure, no invented FPS. 20 Hz simulation remains correct, bounded entity/event counts, no increasing memory after repeated battles. Limit initial compressed payload target to <8 MB including art/audio (measure, explain if exceeded). Avoid full React rerender per tick. Run seeded batch described in content file and record actual rates, limitations and tuning changes.

### Definition of done

All scope in game design implemented; every visible feature functional, 3 regions + 2 difficulties + endless reachable through real unlocks; original coherent art/audio; complete run and meta loop; local persistence and recovery; typecheck/lint/tests/build successful or concrete documented blocker; no backend and production assets relative; browser preview verified; instructions for Vercel and later Electron. A commercial Steam-ready game still requires human balance/UX playtesting, legal/IP/content review, platform integration, real hardware performance checks and store review. Report actual status in `IMPLEMENTATION_STATUS.md`: done/partial/not started, commands and exit codes, test counts, screenshots paths, benchmark environment, unresolved defects and deliberate deviations. Do not claim testing or deployment you did not perform.
