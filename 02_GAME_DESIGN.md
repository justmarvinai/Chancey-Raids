# Chancey Raids — game design specification

## 1. Vision and scope

A single-player, offline-capable 2D strategy roguelite for desktop browsers, later packaged for Steam. You captain a sky-salvage crew protecting its mobile refinery against raiders and ancient machines. A malfunctioning dispatch console recruits crew from uncertain signals. Shape the results into a functioning squad, recover valuable cargo, and escape escalating expeditions.

**Player fantasy:** turn an imperfect draw into an ingenious squad. **Design pillars:** chance supplies options; skill decides what to do; every recruit has a use; growth changes playstyle; each battle teaches something. No real-money wagering, purchases, cash-out or paid randomized rewards. All resources are fictional and earned through play. The game has no daily login, forced timer or online dependency.

### Browser v1 scope

- Three regions, 12 waves each, two difficulties (Standard, Hazard), 3 distinct final bosses and 3 mini-bosses; reusable enemy families with regional variants.
- Five base classes, ten branching specializations (15 crew definitions), three grades, eight talents, 12 relics, 12 equipment items, 3 doctrines, 12 local achievements, 8 research unlocks, codex and an endless expedition after campaign completion.
- Full recruitment, calibration, line payouts, salvage, fusion, promotion, inventory, placement, deterministic battle, results, meta progression, tutorial, menus, settings, save/resume and import/export.
- Original stylized 2D art and audio; locally bundled. No network-dependent runtime. English text with translation-ready IDs. Mouse, keyboard and touch-friendly click actions; controller action abstraction and basic gamepad menu/raid navigation target (see QA). No multiplayer, online leaderboards, modding, cloud sync, Steam SDK or Electron installer in browser v1.
- Target Standard run length 20–35 minutes after tutorial, shorter with fast animations. Scope is intentionally not a content-parity recreation of Slotbound.

## 2. State and expedition flow

Main menu → New expedition / Continue → region + difficulty + doctrine → tutorial if first run → preparation → battle → report → next preparation → extraction victory or defeat → summary → camp (research, codex, records).

Single active run. Starting another requires explicit confirmation. Tutorial is skippable and integrated into first Standard run; fixed initial squad and coached sample recruitment; skipping removes prompts, not rewards or options. No permanent tutorial advantage.

Preparation has no timer. Player can inspect, roll, calibrate, fuse, deploy, buy/equip and choose relics in any valid order. Start battle is a deliberate action with confirmation only if reserves remain undeployed or field is empty (empty is prohibited). Combat has pause, 1×/2×/4× and skip-to-result (fast simulation, no outcome difference). No gameplay actions during battle. Report shows casualties, damage, healing, shields, objectives and one actionable factual observation. Continue commits the next wave. Save checkpoint at every committed prep action, battle start and battle completion, plus report transitions. Close during battle resumes the exact deterministic battle from its start snapshot; no reward duplication.

## 3. Recruitment — Dispatch Console

### Rules

The 3×3 board contains weighted class glyphs (see content file). Each paid dispatch replaces all nine cells using the run RNG. Rows, columns, and both diagonals are eight stable, ordered lines: R0,R1,R2,C0,C1,C2,D0,D1. Each matching three-cell line creates one recruit; overlapping lines pay separately. A uniform nine-cell board yields all eight recruits, last upgraded to at least Elite, and grants 3 scrap. No default wilds. A relic can introduce a Relay wild: one wild matches two identical ordinary glyphs; two wilds match one ordinary glyph; an all-wild line yields a random base class drawn from normal weights. Jackpot requires at least one ordinary glyph and all non-wild glyphs identical; evaluate all-wild boards as ordinary 8-line wins. Process lines in stable order. Animate only after results are committed. Every newly created recruit gets unique ID, grade and talent rolled independently, unless a documented effect overrides it.

### Cost, limits and bad-luck protection

Five paid dispatches per wave; prices 60, 90, 120, 150, 180 credits. Unspent credits carry; dispatch count resets. A paid miss earns 1 scrap and advances a visible bad-luck meter. After two consecutive paid misses, the next paid dispatch is explicitly guaranteed: sample all nine glyphs normally, choose one of eight lines uniformly, choose one normal glyph by current weights, overwrite the three cells. This guarantee resets after any paid hit; a successful calibration does not reset the paid-miss counter. The UI distinguishes base weights, active effects and guaranteed rolls. No fabricated near-misses or retroactive odds changes. The guarantee still consumes a paid dispatch. Costs/limits subject only to explicit relic modifiers, never below 0. No negative resources.

### Calibration

Once per wave after a paid dispatch, select any single visible cell and redraw its glyph independently from current weights (the same glyph can appear). It costs no credits. The tool is optional, not available before a paid dispatch. Evaluate only previously unpaid line IDs on that board revision; retain paid line history through calibration, so an unchanged or already paid line never pays twice. Reset history on next paid dispatch. No scrap for failed calibration, no relic-counter progress, no bad-luck adjustment. If calibration first completes a qualifying jackpot, grant its bonus once per board; if no new line paid, no bonus. Highlight candidate lines and explain redraw uncertainty; do not promise completion. Each wave clears the board/history and resets the tool. Relics can allow more uses or improve selected-cell odds, described in content.

### Capacity and dispatch reward safety

Six deployable formation slots (2×3) plus six reserve slots; a transient overflow can temporarily exceed total capacity after a multi-win. A roll/calibration is permitted only with total roster <12, but all generated recruits are awarded. No silent loss. While total roster >=12, prevent further recruitment and explain how to reduce count. Start battle requires total <=12 and at least one deployed crew. Reserve units never fight; preview unused reserves. Player may dismantle a reserve or deployed unit for 1 scrap (confirmation; protected unit must be explicitly unlocked). This ensures overflow can always be resolved. Relic events may add rewards using the same overflow policy. Do not truncate results on load.

## 4. Crew and fusion

Each crew instance: stable unique ID; base class; optional specialization; grade; level (1–12); growth XP; talent; one inherited talent slot; one equipment slot; protected flag; formation position or reserve. Base grade multipliers and role definitions in content file. Display derived HP, attack, armor, interval, range, role and ability. Health resets between waves for surviving roster; combat deaths are battle-only, not permanent squad deletion. Defeat costs Hull instead. Grade never changes through ordinary fusion.

**Fusion:** choose receiver then one or more donors (any class); preview XP, level, talent/equipment changes; confirm once. Donors are permanently removed, equipment returned to inventory. Receiver earns donor XP: 1/2/3 by grade plus floor((donor.level-1)/2). XP thresholds in content file. Each donor has a native talent; for single fusion optionally inherit it into receiver's one inherited slot (replace existing or decline). Native talent remains; identical native/inherited IDs cannot stack. Multi-donor fusion converts donors to XP only, with an explicit summary. Protected units cannot be consumed or dismantled; new Elite units and promoted units auto-protect. Receiver may be protected. Reject self-fusion, stale IDs, duplicates, pending promotion and illegal phases. No undo after confirmation (preview and cancel before). At level 12, reject XP-only fusion unless receiver can inherit a new talent. XP above max is discarded only with explicit preview; allow alternate receiver or dismantle.

**Promotion:** first crossing level 4 opens a mandatory choice of two distinct specializations for the base class. Preserve grade, native/inherited talent, equipment and position. Apply branch stats/ability immediately and continue XP progression. If a batch crosses level 8 too, queue choice of mastery after promotion. At level 8 choose one mastery: Bulwark (+20% HP), Edge (+15% damage including healing base), or Tempo (attack/ability interval ×0.85). One mastery per unit. Never overwrite earlier decisions or grant twice. Pending choices are saved and block further gameplay until resolved. No second specialization swap.

## 5. Relics, equipment and currency

Credits pay dispatches. Scrap is earned by misses, victories and dismantling; buy equipment in the workshop. Charts are meta rewards (not spendable in raid). No conversion to or from real money.

Choose one of three unique offered relics after clearing waves 2, 5, 8 and 10; sample from eligible not-owned pool without replacement using reward RNG. No rerolls. Relic effects persist for run, four total in campaign; show active effects and changed odds/costs. If pool exhausted (endless), grant 4 scrap instead. Unlock gating must never make fewer than three eligible at campaign start; offer fewer if pool exhausted. Trigger once per cleared wave, saved offer. A workshop offers three distinct eligible equipment definitions at waves 1, 4, 7, 10; stock remains until next refresh and each entry can be purchased once. Equipment goes to inventory and may be equipped/unequipped/reassigned in prep without cost. Inventory max 12 including equipped; no item destruction unless explicitly sold for 1 scrap. One item per unit. Scrap cannot be negative. Shop is accessible from prep; no modal spam on refresh.

## 6. Formation and battle rules

2 rows × 3 columns; columns are rear/middle/front, front nearest right-side enemies. Slot assignment via click-select and click-slot or drag; occupied slots swap, reserve drop removes from formation. At combat start project slots to fixed world coordinates, see technical doc. Enemies advance from right; units move horizontally toward targets only if outside range. Units do not change row except a ranged unit may target across rows with a distance penalty (no actual lateral motion). Melee units can target across rows only when no live enemy in their row, using the same distance penalty; enemies follow the same rule. This prevents a permanently stalled lane. Frontline protection is spatial, not an arbitrary taunt unless an ability says otherwise. Target nearest living enemy by effective distance, ties lowest stable entity ID. All units autoattack. No manual target or real-time spending.

Fixed 20 Hz simulation; per-tick order: spawn events → status expiry/periodic effects → target/movement → attacks and abilities in stable ID order → deaths → terminal evaluation. Damage, armor, shields and stats use formulas in content. Apply damage immediately and skip dead actors (stable order advantage documented); deterministic target selection. Do not simulate physics collisions; prevent crossing opposing target via stopping at attack range. Units may overlap cosmetically; offset sprite y slightly without changing combat. Projectiles and flashes are visual, damage occurs on tick. Cap active units and enemy counts in content. Battles end when all scheduled enemies are defeated, all deployed crew die, or 75 simulated seconds elapse; timeout is loss. Hull is not a combat entity; regular defeat costs 1 Hull; mini-boss defeat costs 2. Final boss loss always ends expedition. Regular or mini loss still awards partial credits, not relics/clear rewards. Advance wave if Hull remains and not final boss. Hull cannot become negative. Win means final boss wave cleared; if Hull remains, extraction succeeds.

## 7. Campaign and meta

Region 1 available initially. Standard clear unlocks next region Standard and Hazard of cleared region. Hazard uses same wave schedule with multipliers. Region 3 Standard clear unlocks Endless; endless uses region 3 environment plus rotating wave families with increasing pressure. Endless starts a fresh expedition with its own starting resources; normal wave loss costs Hull, mini-boss every 6th wave costs 2, boss every 12th costs 2 (not immediate run end); stop voluntarily at preparation to bank earned Charts. Endless runs are finite in practice but capped at 120 waves for v1 performance/QA, completing wave 120 counts as victory. Relic rewards every 3rd cleared wave, shop refresh every 3rd wave starting 1, no repeated relics. All new runs reset run inventory, squad and currencies. Meta never permits paid random rewards.

Camp research uses Charts, mainly unlocks options rather than flat power. Award Charts only once when run ends (including voluntary endless extraction, not abandoning campaign). See formula and unlock catalog. Codex records seen units (including promotions), enemies, relics, equipment, talents; hidden entries show silhouettes and counts. Local achievements update on actual events, not fake Steam calls. Personal records per region/difficulty, best endless wave, recent 10 runs. No online rank.

## 8. Success and tuning criteria

A player should understand the console and basic fusion by wave 3; no mandatory losses to unlock a viable squad. At least three distinct strategies should plausibly beat first region (frontline + ranged, sustain, tempo/splash). Every class should have at least one useful role. Initial target for Standard first-region wins: 45–70% for informed basic heuristic in seeded tests, not a marketing promise. Human playtest first-run win rates and time separately. No exact clone balancing; modify numeric defaults in content with documented tests. If the combat simulation has exploitable infinity loops, prevent via caps and tests rather than remove all interesting synergy.
