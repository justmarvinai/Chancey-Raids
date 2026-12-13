# Chancey Raids — original content and balance data

All numbers are proposed v1 starting values, not extracted from Slotbound or playtested. Implement as typed data tables, stable IDs derived from slugs below, centralized balance config and validators. Display values from the same functions used by simulation. Do not claim tuned balance until tests and playtests run. All equipment/relic/talent definitions must have actual effects, not placeholders.

## 1. Economy and recruitment

| Parameter | Default |
|---|---:|
| Starting credits / scrap / Hull | 240 / 2 / 4 |
| Starting crew | Standard-grade Bulwark + Marksman, level 1, no inherited talent, native talent Steady (Bulwark), Keen (Marksman) |
| Paid dispatches | 5 per wave |
| Cost (index 0–4) | 60 + 30 × index |
| Win credits | 110 + 15 × wave + 45 if mini-boss or final boss |
| Loss credits | floor(0.45 × normal wave credit formula, including bonus if applicable) |
| Win scrap | 1 + 1 if mini-boss/final boss |
| Paid miss scrap | 1 |
| Dismantle / sell item | 1 scrap |
| Jackpot bonus | 3 scrap + upgrade last recruit to Elite if any new payout |
| Deployment / total roster | 6 / 12 (temporary overflow allowed) |
| Grades | Standard 76%, Veteran 20%, Elite 4% |
| Grade HP and attack | 1.00 / 1.20 / 1.45 |
| Campaign Charts at end | floor(cleared waves / 2) + 4 for victory + 2 if Hazard victory |
| Endless Charts at end | floor(cleared waves / 4) + 8 if wave 120 cleared |

Five glyph weights: Bulwark 25, Marksman 24, Piker 20, Mender 17, Spark 14. Relative integer weights; sum normal weights =100. Per-cell sampling independent except explicitly guaranteed and relic-altered cells. Relay wild adds weight, not percentage points (e.g. weight 8 / total 108). Base expected lines = 8 × sum(p_i³) ≈ 0.36085; use enumeration/Monte Carlo to measure at-least-one, not assume lines independent. Grade roll separate from class. Native talents uniformly sampled from the 8 eligible talents. Starting crew are fixed across seeds for onboarding. Doctrine changes applied after baseline setup.

## 2. Stats and growth

Base stats before grade/level/mastery/talent/item/relic effects. Range in world units; interval seconds. World unit scale independent of canvas pixels. Base movement 1.5 units/s for crew, 1.1–2.2 for enemies. Integer HP and damage (round at final derived stat or impact); use integer ticks for intervals, min 4 ticks. Level 1 XP=0; cumulative thresholds by level: 1:0, 2:1, 3:3, 4:6, 5:9, 6:13, 7:18, 8:24, 9:31, 10:39, 11:48, 12:58. Each additional level +7% base HP and +5% base attack, linear, not multiplicative per level. Grade multiplier applies separately. Mastery at 8. Derived HP/ATK = base × grade × (1 + growth + additive percentage modifiers) × mastery (if applicable); flat HP/ATK bonuses added at end. Armor flat additive, clamp 0–30. Interval multiplier effects multiply, clamp 0.20s min. Crit chance capped 50%; crit multiplier 1.5. Damage = max(1, round(attack × ability multiplier × crit multiplier − armor)); bleed/burn ignore armor and do not crit; healing max HP, no resurrection. Shield absorbs damage before HP; cap total shield at 50% max HP. All timing rounded up to ticks. No recursive triggered attacks; periodic/status damage cannot trigger on-hit again.

### Crew classes and promotions

| ID | HP | ATK | Armor | Interval | Range | Role/ability |
|---|---:|---:|---:|---:|---:|---|
| Bulwark | 150 | 18 | 5 | 1.1 | 0.8 | Tank; regular attack |
| Marksman | 75 | 23 | 1 | 1.1 | 5.5 | Ranged single-target |
| Piker | 105 | 22 | 2 | 0.95 | 1.5 | Reach; attacks nearest target |
| Mender | 85 | 13 | 1 | 1.3 | 4.5 | At each action heal lowest HP% wounded ally in range (including self) by ATK; if none attack enemy |
| Spark | 70 | 25 | 0 | 1.5 | 4.0 | Splash: second nearest enemy within 1.5 of primary takes 40% ATK |
| Bastion (Bulwark) | 220 | 20 | 8 | 1.2 | 0.8 | Every 3rd attack shields self and nearest ally for 12 each |
| Breaker (Bulwark) | 170 | 34 | 4 | 1.05 | 0.9 | Every 3rd attack deals ×1.6 damage |
| Longshot (Marksman) | 90 | 40 | 1 | 1.3 | 7.0 | +15 percentage points crit |
| Repeater (Marksman) | 95 | 23 | 2 | 0.65 | 5.0 | Every 4th attack hits a second enemy at 80% ATK if in range |
| Harpooner (Piker) | 135 | 32 | 3 | 0.95 | 2.2 | On hit slow target movement 25% for 2s; refresh, no stacking |
| Skirmisher (Piker) | 125 | 27 | 2 | 0.65 | 1.3 | Move speed ×1.4; every 4th attack ×1.5 |
| Field Medic (Mender) | 110 | 23 | 2 | 1.05 | 5.0 | Same healing priority; every 3rd action also heals second wounded ally at 50% ATK |
| Wardwright (Mender) | 130 | 19 | 4 | 1.15 | 4.5 | Heal as base; every 3rd action shields nearest two allies including self for 12 |
| Stormcaller (Spark) | 90 | 37 | 1 | 1.35 | 4.7 | Splash up to two other enemies within 1.5, 60% ATK each |
| Cindertech (Spark) | 100 | 30 | 2 | 1.15 | 4.0 | Hit applies burn 5 damage/s for 3s; same source refreshes |

Promotion replaces base stats, preserves modifiers. Abilities tied to action count increment once on an actual attack or heal, not every tick. Healing targets lowest HP fraction, then stable ID; shield targets nearest with stable ID tie. For abilities that choose additional enemies, exclude primary and dead units; if none available, no extra hit. Same status type from different sources may stack to max 3 total; deterministic oldest replacement; reapplication from same source refreshes. Slow is strongest active slow, capped 50%. All DOT tick at 1s intervals, expires after final due tick. Use visual role markers.

## 3. Native/inherited talents (8)

| Talent | Actual effect |
|---|---|
| Steady | +10% HP |
| Keen | +10 percentage points crit chance |
| Quickhands | interval ×0.90 |
| Plated | +2 armor |
| Grit | once per battle when HP first drops below 30% and still alive, shield 20% max HP |
| Leech | heal self 8% of direct damage actually applied to enemy HP, round down |
| Reach | +0.6 range |
| Focused | +12% attack (also affects heal amount) |

Identical IDs on native/inherited cannot stack. Direct damage excludes DOT and damage absorbed by shields. Grit does not revive; shield applied after damage, before next attack.

## 4. Relics (12)

Relics are run-wide, one copy each. Start with first eight eligible (R1–R8); research unlocks remaining two pairs. All hooks apply from selection onward. Do not retroactively grant effects unless stated.

| ID | Name | Actual rule |
|---|---|---|
| R1 | Spare Bearings | Second and later paid dispatches cost 15 fewer credits |
| R2 | Brass Compass | +1 calibration use per wave; when acquired in prep, grants +1 current use |
| R3 | Salvage Net | Paid misses grant +1 scrap |
| R4 | Reinforced Hull | +1 max Hull and restore 1 current Hull immediately (once) |
| R5 | Veteran Manifest | Move 10 percentage points from Standard to Veteran grade |
| R6 | Signal Booster | Add Relay wild with weight 8 to paid/calibration draws |
| R7 | Field Rations | All deployed crew +12% HP |
| R8 | Twin Contract | First paid winning line each wave creates an extra independently graded recruit of same class; not itself another line |
| R9 | Workshop Charter | Equipment price reduced by 1 scrap, minimum 1 |
| R10 | Precise Dial | Calibration excludes current glyph from weighted sample (UI discloses) |
| R11 | Elite Charter | Move 6 percentage points from Standard to Elite grade |
| R12 | Shared Valor | All deployed crew +3% attack per occupied formation slot at battle start (max 18%) |

On jackpot, upgrade the final normal line recruit (not Twin Contract bonus); if calibration completes jackpot with new lines, upgrade last newly paid line recruit. Jackpot does not alter original talent roll. When forced line guarantee is active, glyph choice excludes wild, line evaluation includes wild naturally. First-paid-line tracking resets per wave; calibration doesn't trigger Twin Contract. Relics with a choice pool already sampled remain stable on reload.

## 5. Equipment (12)

| Item | Scrap | Effect on wearer |
|---|---:|---|
| Riveted Coat | 2 | +30 HP |
| Sight Glass | 2 | +0.8 range |
| Balanced Grip | 2 | +10% attack |
| Clockwork Spring | 3 | interval ×0.85 |
| Scrap Shield | 3 | +4 armor |
| Ember Vial | 3 | on direct primary hit apply 3 damage/s burn for 3s (separate source from Cindertech) |
| Rescue Kit | 3 | first action of each battle heals self and nearest wounded ally within range for 20 each (no duplicate self heal) |
| Storm Lens | 4 | every 5th primary attack hits a second enemy within 2 of primary for 50% ATK |
| Razor Badge | 3 | +15 percentage points crit |
| Heavy Boots | 2 | +15% HP; movement ×0.8 |
| Rally Flag | 4 | all deployed allies except wearer +5% attack; max 2 flags contribute to any unit |
| Aether Cell | 4 | wearer starts combat with shield 25% max HP |

Shop all 12 available from start, no duplicate IDs in a single offer, duplicates across refreshes allowed and unique item instance IDs. Item effects recalculate at battle start; no stacking exploit via repeated equip.

## 6. Regions and enemies

Battle coordinates x=0..18, two rows at y=0,2. Crew rear/mid/front x=3,5,7; enemy spawn x=17 or 18. Effective distance = abs(dx) + 1.5 when rows differ; for close-range cross-row fallback use horizontal distance for range/movement if no enemy remains in actor row, keeping 1.5 target-selection penalty. This makes contact achievable. Healing/shields use same effective distance unless ability has no range qualifier. No travel past target. 75-second timeout. Cap simultaneous enemies 36, total scheduled per wave 60; defer queued spawns until room exists (still within timeout).

### Enemy archetypes (base before wave/region scaling)

| ID | HP | ATK | Armor | Interval | Range | Speed | Behavior |
|---|---:|---:|---:|---:|---:|---:|---|
| Scrapper | 45 | 9 | 0 | 1.2 | 0.7 | 1.5 | Basic melee |
| Runner | 28 | 8 | 0 | 0.75 | 0.7 | 2.2 | Fast pressure |
| Lobber | 38 | 13 | 0 | 1.5 | 4.0 | 1.1 | Ranged |
| Husk | 95 | 13 | 4 | 1.5 | 0.8 | 0.9 | Durable |
| Sapper | 55 | 17 | 1 | 1.6 | 3.5 | 1.2 | On attack, extra 40% ATK to second target within 1.5 |
| Binder | 65 | 10 | 2 | 1.4 | 3.0 | 1.1 | On hit slow movement 25% for 2s |
| Dock Crusher | 210 | 22 | 4 | 1.4 | 1.0 | 1.0 | Region 1 mini; every 3rd attack ×1.5 |
| Gale Warden | 230 | 24 | 3 | 1.2 | 4.0 | 1.1 | Region 2 mini; splash second at 50% |
| Vault Hound | 260 | 26 | 5 | 1.2 | 0.8 | 1.5 | Region 3 mini; every 4th attack ×1.8 |
| Iron Maw | 450 | 30 | 6 | 1.4 | 1.1 | 0.9 | Region 1 final; every 3rd action splash up to two secondary targets within 2 at 60% |
| Tempest Engine | 475 | 32 | 4 | 1.5 | 4.5 | 1.0 | Region 2 final; every 3rd action targets second crew anywhere for 70% |
| Archive Sentinel | 520 | 35 | 7 | 1.3 | 1.5 | 1.0 | Region 3 final; starts with 25% HP shield; every 4th attack ×1.8 |

Use original visual variants per region for the six basic families (not 18 extra AI patterns). Region names: **Rust Docks** (copper, cargo cranes), **Gale Reaches** (storm blue, broken turbines), **Glass Vault** (violet glass, ancient machinery). Region multiplier HP and ATK respectively: 1.0/1.0, 1.12/1.08, 1.25/1.15. Hazard additional 1.22 HP / 1.18 ATK; starting Hull unchanged. Wave HP factor = 1 + 0.075 × (wave−1); ATK factor = 1 + 0.045 × (wave−1). Round derived values; armor does not scale. Endless use same regional factor and wave factors to wave 120, plus 1.0 Standard difficulty (no Hazard selector for endless). Balance must remain bounded and coherent.

### Wave template (each region)

| Wave | Scheduled enemies | Special |
|---:|---|---|
| 1 | 4 Scrapper | Tutorial |
| 2 | 4 Scrapper, 2 Runner | Relic after win |
| 3 | 4 Runner, 3 Lobber | — |
| 4 | 4 Scrapper, 2 Husk, 2 Lobber | Shop refresh |
| 5 | 5 Runner, 3 Sapper | Relic |
| 6 | 1 regional mini, 4 Scrapper, 2 Lobber | Mini-boss |
| 7 | 4 Husk, 4 Runner, 2 Binder | Shop refresh |
| 8 | 5 Lobber, 4 Scrapper, 2 Sapper | Relic |
| 9 | 5 Runner, 4 Husk, 3 Binder | — |
| 10 | 4 Sapper, 4 Lobber, 4 Scrapper | Relic + shop refresh at prep |
| 11 | 5 Husk, 4 Runner, 4 Lobber, 2 Binder | — |
| 12 | 1 regional final, 4 Scrapper, 3 Sapper | Final boss |

Spawn special enemy at t=0 in row 0; basic enemies interleave archetypes round-robin in listed order, alternating row 0/1, two at t=0, then one every 0.75s. Preview all types/counts. Region 2 replace one Scrapper (if present) per wave with Binder; region 3 replace one Scrapper with Sapper, one Runner with Husk (if present). Endless use template ((wave−1)%12)+1 with corresponding region boss, add floor((wave−1)/12) basic Scrappers capped total 60, cycling region variants. Every 6th non-12th wave mini; every 12th boss. Loss still advances if Hull remains. Special enemy abilities must be visible and in codex.

## 7. Doctrines and research

Doctrines selected at run start, one at a time: **Surveyors** (default, no modification), **Quartermasters** (+60 starting credits, −1 starting scrap), **Rescuers** (+1 starting Hull/max Hull, −60 starting credits). All unlock options are permanent profile booleans. Eight research nodes with explicit cost and prerequisites; no additional unimplemented nodes.

| Research | Charts | Prerequisite | Unlock |
|---|---:|---|---|
| Logistics | 3 | none | Quartermasters doctrine |
| Lifeline | 3 | none | Rescuers doctrine |
| Fine Tools | 4 | none | R9, R10 relics |
| Guild Charter | 6 | Fine Tools | R11, R12 relics |
| Survey Maps | 3 | none | Expanded enemy codex shows next-wave stat breakdown (basic preview always free) |
| Crew Journal | 2 | none | Save up to 3 named favorite unit builds (local profile, read-only templates) |
| Fast Dispatch | 2 | none | Optional 150ms reel animation mode (normal skip/reduced motion always free) |
| Veteran Banner | 5 | Rust Docks Standard clear | Cosmetic alternate crew banner |

All nodes have visible functional benefit; never lock accessibility, basic save, usable baseline squad or necessary combat information behind progression. Meta unlocks are awarded with no recurring pressure.

## 8. Local achievements (12)

First Flight (finish tutorial or first battle); Clean Sweep (clear Standard run with full Hull); Salvager (dismantle 10 total crew across runs); Triple Signal (3+ lines in a dispatch); Perfect Grid (jackpot); Specialist (promote first crew); Masterwork (level 8 mastery); Full Deck (6 deployed); Relic Collector (discover all 12); Expedition Complete (all 3 Standard clears); Hazard Pilot (any Hazard win); Into the Storm (endless wave 24 cleared). Track once in profile with timestamps excluded from gameplay RNG. No rewards required. All discoveries and achievement counters are persisted transactionally.

## 9. Balance harness

Run seed batches 0–499 per region/difficulty with a deterministic heuristic: spend until target roles or 4 crew, fill available slots, prioritize frontline and ranged, fuse lowest grade duplicate/unneeded crew into carry with promotion choice, choose relics/equipment by role score, calibrate when potential line exists, reserve sufficient credits for next wave. Implement alternative sustain and splash/tempo policies. Report clear rate, failure wave histogram, average credits/misses, promoted unit timing, damage composition, sim timeout frequency, roster overflow and median battle time. Also run a deliberately poor/random legal policy to reveal agency. Use no debug cheats in actual player experience. These policies are proxies; user skill and run time require human playtests. If baseline first region is unreasonably hard/easy, adjust enemy wave scale/income/stats and record before/after; do not silently alter odds or guarantee semantics.
