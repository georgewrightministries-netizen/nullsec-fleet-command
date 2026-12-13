Current version: v0.021

# Nullsec Fleet Command Engineering

## Percentage repair modules at k=0.35 · v0.021

George selected **k=0.35** from the Prompt 40 measurement curve. The fitted Shield Booster restores `0.35*36/323.4` of the ship’s current maximum shield per cycle (about **3.90%**); the Armor Repairer restores `0.35*24/201` of current maximum armor (about **4.18%**). A stock Vulture therefore gets **126 shield / 84 armor**, with the existing **24/18 GJ costs and four-second cycles**. The HUD tooltip shows each selected ship’s actual amount. Current maxima include standing modifiers and fitting; the definition stores a fraction, not a flat restore value.

George’s standing rule: “Moving forward the items that affect shield, armor, or hull need to be percentage based so they do not have to be adjusted every time I do a hitpoint balance.” Items affecting shield/armor/hull are percentage-defined; hitpoint balances never require item adjustments. Extenders, plates, bulkheads, their salvaged variants, the recharge relay and command boosts already used multipliers and remain unchanged. No separate salvaged/Tech II active repair item definitions exist; Tech II is a hull status. No new variants were invented. All 797 stock/fitted final-pool rows remain identical to v0.020; there are **zero item×hull fitted-final deltas**.

Capacitor, cycle timing, damage, prices, pools and non-item repair rates (logistics, station service, carrier/craft routines) remain unchanged. This completes the previously stopped percentage conversion as v0.021; no flat v0.021 release shipped. Save format remains **1**, including v0.020 compatibility. Mid-cycle current and v0.020 saves preserve written damage, running flags and deadlines, then use the new percentage on the next eligible cycle. Pre-v0.020 written current pools still load unrescaled against current maxima, as documented for v0.020.

| Definition site | Full-precision fraction | Stock reference and derivation | Current restore | Cost / cycle |
|---|---|---|---:|---|
| ship-hud.js HUD_REPAIR_MODULES.Shield.restoreFraction | `0.35*36/323.4` | Vulture max shield 3234; `3234*(0.35*36/323.4)` | 126 | 24 GJ / 4s |
| ship-hud.js HUD_REPAIR_MODULES.Armor.restoreFraction | `0.35*24/201` | Vulture max armor 2010; `2010*(0.35*24/201)` | 84 | 18 GJ / 4s |

The expressions remain unrounded. Normal floating-point tolerance applies (armor may internally read 83.99999999999999); there is no new HP rounding. The k=1 candidate already introduced the fraction definitions, `hudRepairAmount(ship,module)`, use of that helper in the existing cycle loop, and dynamic percent/HP tooltips. This build changes only k in those definitions. Whole-HTML scope proof permits only those two expressions plus current/displayed version metadata and v0.020 save-version whitelist entries. Everything else matches the k=1 candidate byte-for-byte. The original v0.020 capacitor/activation loop also matches after normalizing its single restore expression. No AI, combat or pool tuning occurred.

The former flat-amount repair pins now assert the exact ship-specific fractions and clamping. H4 keeps its zero-capacitor arming, actual combat damage, four-second cooldown, two-cycle cadence and 58/16 GJ checks; a larger armor deficit permits two complete new cycles. Cross-version H4 comparisons normalize only the authorized restore size, with P1/P2 separately pinning absolute values and formulas. X2 excludes only the now-authorized restore fields/function from its old-byte pin; R2 compares the normalized complete repair function and unchanged full-to-empty cycle counts. The seven-check logistics module was rerun after its last 36/24 expectation was rebased; raw full-run and rerun logs remain available, and the consolidated final set counts each check once.

Prompt 40’s measured bracket is **k=0.35 passes S20 death / k=0.5 fails**: S20 survival inverts between those tested points. George selected 0.35, the largest tested passing value. A future balance change near these modules must re-check S20 first. This release reproduces all 50 k=0.35 sizing rows, per seed, within 1e-6; bands are medians ±20%. The asymmetric protected binaries remain hard. The duel must resolve per seed, while winner and survivor HP remain reported under the existing rule. No bands hide a deviation from sizing.

| Scenario | v0.020 median time | v0.021 median time | New time band | Hull / armor / shield: old → new medians | Player/enemy points: old → new | Protected facts |
|---|---:|---:|---|---|---|---|
| direct | 108.3s | 108.3s | 86.64–129.96s | 5750 → 5750; 1637.3 → 2010; 363.7 → 1524.5 | 100/0 → 100/0 | Win + survival, 10/10 |
| orbit | 109.25s | 109.25s | 87.4–131.1s | 5750 → 5750; 2010 → 2010; 424.2 → 1946.6 | 100/0 → 100/0 | Win + survival, 10/10 |
| duel | 106.7s | 121.6s | 97.28–145.92s | 442.7475 → 584.3975; 0 → 0; 2.4 → 1.2 | 100/100 → 80/80 | Resolves, 10/10; survivor reported |
| 50 points | 164.3s | 164.3s | 131.44–197.16s | 4677.1 → 5750; 9 → 1180.1; 0 → 0 | 30/0 → 30/0 | Win + survival, 10/10 |
| 20 points | 157.55s | 209.7s | 167.76–251.64s | -6 → -6; 0 → 0; 0 → 0 | 0/30 → 0/20 | Lead dies, 10/10 |

The new S20 death median is 209.7s [208.1–211], with 20 defender points on every seed. S50 ends at 5750 hull on every seed, armor median 1180.1. Duel first death median is 121.6s and surviving hull median 584.3974991. Direct/Orbit keep their 108.3/109.25s medians and full hull/armor. Percentage healing changes the end layers and escort attrition, without changing protected outcomes.

Validation: **160 PASS / 0 unresolved failures**, 153 retained checks with authorized restore/band rebases plus P1–P4 and R2–R4. P1 fails on both v0.020 (36/24) and k=1 (360/240). P2 checks three non-reference command hulls plus three Sandbox frigate hulls per module. P3 doubles the hypothetical final pools of the player command class in the harness only, leaves an unrelated frigate class and both item registries untouched, and obtains doubled restores. It does not change production definitions or their existing rounding. P4 audits the actual registered item definitions. R2 retains four shield cycles or five armor cycles from 100 GJ; R3 compares every one of the 797 pool rows and the entire fitted-item registry; R4 covers current and v0.020 mid-cycle checkpoints. Negative controls and exact bands are in Process. George’s hands-on playtest—booster and repairer under real fire—is final acceptance for v0.021 and resumed acceptance for v0.020’s tenfold HP change. No visible-browser playtest is claimed.


## Tenfold final pools and free dockside service · v0.020

All final hull, armor and shield maxima are exactly ten times their pre-v0.020 values in Universe and Sandbox. This includes faction ships, structures, NPCs, carried craft, size/tier modifiers, fittings, siege and starbase levels. Fractional pools remain fractional. Damage, weapon timing, speeds, capacitor and fixed repair amounts/rates are unchanged. Percentage regeneration follows its original formula against the larger maximum.

Dockside Repair remains instant for **150 ISK**, restoring hull and armor. In Universe, eligible live friendly player ships in service range and stored friendly ships now receive free hull and armor repair, **each at 20 HP/s**; shields are untouched. Live eligibility reuses the existing 420-unit service range and more-than-15-second quiet requirement, ownership and non-craft restrictions. Friendly completed starbases, Assembly Arrays and the Universe Ore Silo use the existing service predicate. Stored ships keep hull service and gain armor service, without a second live tick. Missing or unavailable storage stations do not repair. Paid eligibility and fees remain unchanged; insufficient ISK blocks only the paid action. Sandbox repair policy is unchanged.

Save format remains **1**. A pre-v0.020 save loads its **current hp, shield and armor values exactly as written, unrescaled**. Maximum pools derive from current definitions and fitting rules, so an old save can resume well below its new maxima. No ×10 migration of saved current values occurs. Derived passive-service eligibility resumes after loading; no service-mode fields were added.

The v0.019 standalone (565,525 bytes, SHA-256 3a1c09d84ebf7c32de98c0fe7bc231330c31cd5b8927312297d5e99548636a4e), bundle and all 42 manifest source entries verified before changes. The completed 797-row inventory is in Process v0.020. There are now 44 source files, adding hitpoints.js and verify_hitpoints.cjs.

Canonical templates retain logical v0.019 units. The normal freshDefs factory scales final hp and explicit shieldCapacity once; the separate Sansha factory is also covered. Existing fighter cruiser-fraction and command hull computations run before this scale. Fitted defenses normalize their inputs to logical units, run the original rounding and faction/Tech II formulas, then multiply each final pool by ten. Parent-drone size, Tech II and command hull rounding similarly round in logical units; loader counterparts follow the same rule. Caldari's modifier is unchanged and normalized before its original tenth-point rounding. This deliberately preserves Merlin 810 armor/1300 shield and Vulture 2010 armor/3234 shield instead of the naive 805/1293.8 and 2012/3234.4. No new integer rounding is applied to fractional values.

Hardcoded exceptions: Universe utility armor 32/123/60/300; hauler defense fighter definition and spawn hull 40; faction NPC profile hull 120/175/218.75 and the legacy pirate 120/175 spawn; Sandbox Fortress 10000 and guard override 1500. These pool values scale explicitly. Lazy shields, starbase 5× hull/10× shield, level multipliers, siege and percentage regeneration derive from corrected bases. Fixed 20 HP/s station service, 5 HP/s structure service, logistics 24/30 and fitted repair cycles 36/24 are not pool definitions and do not scale. Process contains the complete source-authority table.

The original paid action already matched the requested instant behavior and its function is unchanged. Free stored service was hull-only; it now covers armor and uses the shared eligible-station predicate, including Assembly Arrays. Live service reuses paid-service eligibility. Stored entities reside outside live units and cannot receive both ticks. The full save checks exposed old legacy fitting/shield conversion paths that rewrote written current values; restoration now preserves those present current fields across definition/fitting reconstruction. Missing values still derive normally. This is the explicit save contract, not a rescale or save-format change.

Prompt 38 Amendment 2 allows points/HP/time to be measured from candidate medians, with ±20% bands; it keeps hard victory/flagship-survival guards. Amendment 3 corrects the mirrored duel to resolution on every seed and the measured timing band, reporting the survivor rather than asserting its HP or winner. Direct, Orbit, 50-point and 20-point scenarios keep the hard asymmetric guards, with no flips across all 40 cases. All ten duels resolve. No AI, weapon, damage, repair-rate or screen tuning forced these results.

A guard may only protect quantities the baseline itself holds invariant; the mirror race's winner is baseline noise (seed-dependent, sub-cycle margins), while its lethality and timing are the fixture's real content.

The duel win split is v0.019 9 wins/1 loss and v0.020 10 wins/0 losses. Seed 1002 changes from the player lead dying at −2.435 HP to a win with 708.2937491 hull. At seed 1001 the fight grows from 14.9 to 106.4 seconds (7.14094×), rather than the naive 149 seconds. At 1×, 20 escort points have already been lost at first-lead-death; at 10× both screens still have 100. That changed order of escort attrition changes accumulated focus fire and healing exposure, while fixed repair cycles and percentage regeneration keep their established rules. Uniform pools do not make the complete nonlinear fight a simple time-scaled copy.

| Scenario | v0.019 median time | v0.020 median time | New time band | Old → new median hull / armor / shield | Old → new points (player/enemy) | Protected result |
|---|---:|---:|---|---|---|---|
| direct | 15.05 s | 108.3 s | 86.64–129.96 s | 575 → 5750; 120 → 1637.3; 37.6 → 363.7 | 100/0 → 100/0 | 10 player victories, lead survives |
| orbit | 15 s | 109.25 s | 87.4–131.1 s | 575 → 5750; 144.6 → 2010; 47.8 → 424.2 | 100/0 → 100/0 | 10 player victories, lead survives |
| duel | 15.1 s | 106.7 s | 85.36–128.04 s | 52.224999 → 442.7475; 0 → 0; 2.52 → 2.4 | 80/80 → 100/100 | 10 resolved, survivor reported |
| 50 points | 21.4 s | 164.3 s | 131.44–197.16 s | 250.6 → 4677.1; 0 → 9; 0 → 0 | 30/0 → 30/0 | 10 player victories, lead survives |
| 20 points | 13.7 s | 157.55 s | 126.04–189.06 s | -9.6 → -6; 0 → 0; 0 → 0 | 0/50 → 0/30 | 10 lead deaths |

Duel final hull/armor/shield are observations only. Points are pre-elimination-cleanup snapshots. The 20-point scenario still loses its lead on every seed, although enemy escort points shift from median 50 to 30; the amended points rule permits re-baselining them.

Retained assertions were rebased only where the authorized pools or longer duration made old constants inappropriate: exact stock/fitted/derived pools, old-save current-value preservation, longer full-repair windows, and the screen medians. Non-HP definitions, rates and function bodies retain comparisons. Sandbox setup tests disable weapons to isolate setup/movement and normalize pools; separate combat tests compare absolute damage deltas. Repair-only home-defense traces compare equal absolute deficits with floating tolerance. Save-during-repair checks retain a five-second post-load observation rather than scaling a non-completion window. The hauler ambush keeps old-hauler loss and new-hauler survival/delivery and checks actual fighter damage: its larger targets now survive until delivery, so a pre-delivery kill is no longer asserted. Its result is reported rather than concealed. Production checks fund their requested queue and count actual production rather than assuming a ship survives unrelated long-world combat.

Validation: 146 retained checks as re-baselined plus X1–X3 and D1–D4, **153 PASS / 0 FAIL**. X1 covers 797 actual final-pool rows in both modes; X2 compares non-pool catalogues and combat/repair/capacitor function bodies. Against v0.019, X1/X3/D2/D3/D4 fail; X2's unchanged-stat subcheck passes but its scaled-pool positive control fails. D1 intentionally passes on both. Old screen time medians fail every new time band; complete old/new medians and bands are in Process. George's hands-on playtest of the 10× fight pacing is final acceptance; scripted DOM/Canvas verification does not claim a visible-browser playtest.


## Active modules on the HUD · v0.019

Fitted propulsion and electronic warfare now appear as icon buttons in the displayed ship's HUD, as well as in its ship panel. Hover an icon for its module name and costs; the existing pressed highlight shows propulsion active or EW armed/cycling. Both surfaces are live and use one activation system. The HUD still follows any single selected friendly ship, with the existing escort/stationed control restrictions.

The fitted row has propulsion, EW 1 and EW 2 entries only when those slots contain active modules; it hides entirely when empty. Afterburner, Microwarpdrive and all six EW families include their salvaged variants. The row uses the established 32-pixel SVG buttons, colors and pressed-state styling, with tooltip state rather than a new cycle-progress display. Fitting/removal and changing selection update it without reloading. Existing weapons, repairs, drone controls and Follow Me remain in their original row. Sandbox's built-in repair controls remain separate from fitted entries.

Clicks call the existing `toggleFrigatePropulsion` and `toggleElectronicWarfareSlot` paths used by panel controls. No new activation, cycle, capacitor, effect, fitting or AI logic. Propulsion refuses immediately when capacitor is insufficient, using the panel's feedback; EW arms and waits, then cycles when a valid target and capacitor are available. Repairs remain HUD-only; no panel repair controls were added. Their zero-capacitor arming and 36 shield/24 GJ or 24 armor/18 GJ cycles every four seconds are unchanged.

Universe running flags, cooldown deadlines and EW effects persist exactly as in v0.018. Save format stays 1, no new fields; v0.018 saves remain compatible. Sandbox has no campaign save. Universe fitting remains flagship-only; Sandbox retains its existing general fitting permissions.

Verification: **146 PASS, 0 FAIL** (139 retained checks plus seven HUD checks). The six new-surface checks fail against v0.018; the repair regression pin passes on both versions. Afterburner movement is 47 → 75.2 → 47 units per half-second; HUD web changes target movement from 53 to 26.5 units per half-second. All five screen scenario records are identical to v0.018, including duel 14.7–15.3 seconds and 50-point median hull 250.6. No visible-browser playtest is claimed. George's hands-on playtest—firing the afterburner from the HUD in a live fight—is final acceptance.


## Rival escort logistics parity · v0.018

The rival flagship escort path now uses the existing v0.016 fleet-logistics helper. In `escort-logistics.js`, `updateEscortFleetLogistics` no longer rejects a source because `ship.side !== playerSide`; Universe mode, a valid Universe leader, the 600-unit local formation envelope, and travel/gate exclusions remain. No second repair system was introduced.

Rival logistics selects the leader and living same-sector assisting ships, including other logistics, through the unchanged faction predicate. No self-repair. It retains a valid patient until full or ineligible; when free, it prefers unserviced patients, then the leader, otherwise the lowest serviced-layer fraction (Minmatar uses the more damaged layer). Patient-follow movement and compact idle holding are identical to the player path. Reservations remain runtime-only; save format stays 1 with no new fields. v0.017 saves are accepted without reapplying older migrations.

Natural rival recruitment is **four racial frigates, one logistics, four more frigates**: eight frigates plus one logistics, 100 points. The logistics is fifth (zero-based slot 4), initially about 168.15–173.09 units from the leader versus service ranges 132.4–134.6. Industry builds twelve frigates and one logistics at saturation, leaving four frigates unassigned. This differs from the earlier six-frigates/two-logistics diagnostic. Tests use the actual industry/recruitment/captain path; mutual repair and non-stacking additionally use a marked supplemental second cruiser queued through the existing production handler, with no production-rule change.

All **139 checks pass**: 130 retained checks unchanged, plus nine rival checks that all fail against v0.017. The screen guard passes without any revised band: direct ten victories at 575 hull; orbit ten victories at 575 hull and 130–154.6 armor; mirrored duel resolves in 14.7–15.3 seconds; 50-point median hull 250.6 within 200.48–300.72 with every seed victorious and 30 escort points; 20-point lead deaths in 13.7–13.8 seconds.

Rival production, recruitment and raids, unassigned/home-defense logistics, repair layers/rates/ranges, command boosts, weapons/stats, Sandbox, player controls, stationed patrols and distress responses are unchanged. Only assigned rival Universe flagship logistics gains parity. Earlier release sections describe historical behavior; their report-only rival defect is resolved by v0.018.

George accepted v0.017 in hands-on play on **2026-11-14**. Its source comment describing Universe as solo PvE has been corrected during this documentation pass. For v0.018, George's hands-on playtest—rival logistics visibly healing their escorts—is final acceptance; scripted VM tests do not claim visible-browser acceptance.


## Sector defense · v0.017

Logistics base speed is now **172 u/s**, matching the fastest production frigate (Rifter); it was 115. This shared hull change applies to player and rival logistics in both modes. Every other logistics statistic and every other ship's speed is unchanged.

Player stationed fleets respond to distressed player ore haulers in their sector, including passing haulers. Each claims the nearest unclaimed hauler, using its combat scout as the fleet position. Patrol movement yields immediately; an existing active engagement finishes first. Attackers remain associated with a claim until destroyed or outside the sector, including if they retarget. After attackers are gone and ten seconds pass without hostile damage, the fleet takes the next nearest unclaimed distress or resumes patrol. Operations → Hauler distress responses records one entry per response, with fleet and sector; no popup. Miners, engineers, rival haulers, flagship escorts, Home Defense and the combat-free Exchange gain no distress behavior.

Each stationed fleet independently rotates among Perimeter, Lawnmower, Petals and Inner Circuit. The next pattern is random among the other three. Perimeter retains every legacy waypoint in sequence, including its centre waypoint and fleet-ID offset. Lawnmower has five alternating passes over the usable bounds; Petals has eight rim spokes through centre; Inner Circuit traverses four quadrant centres with central diagonal crossings, twice per round. All use the legacy 18% edge inset. Combat and distress interrupt progress; afterward the fleet rejoins its current pattern at the nearest waypoint and finishes it before rotating. Patterns supply waypoints to the existing stationed movement/formation/combat rules.

State and reservations live in a WeakMap keyed by fleet: no new saved fields, format stays 1, and load begins a fresh Perimeter round. v0.016 checkpoints remain compatible without repeating defense/NPC migrations.

Verification: **130 checks pass** (118 retained, with the authorized updates, plus 12 sector-defense checks). Each new check fails against actual v0.016. A separate paired attack starts 900 units from patrol; it departs in 0.1 seconds, fires 12 times, and preserves all 300 hauler hull. Without a patrol, the hauler ends at 168.8 hull, identical to v0.016. Repair rates, ranges, layers, defenses, capacitor, costs and build times remain unchanged. Sandbox repair/damage, stationed/manual repair, Escort Screen mechanics and all other AI remain untouched; shared logistics speed is the explicit Sandbox exception.

George accepted v0.017 in hands-on play on 2026-11-14: stationed logistics kept pace, hauler rescue and patrol rotation were accepted. The original scripted verification did not claim a visible-browser playtest.

### Authorized 50-point measurement and guard changes

George's rule sets logistics to the fastest frigate's pace:115→172. Increased repair uptime raises the screen pool's survival. Amendment 2 authorizes re-measuring only the 50-point flagship-hull expectation on 2026-11-14: ten seeds yield median250.6 and median±20% band200.48–300.72. Amendment 3 authorizes asserting that band on the ten-seed median because the faster build has real seed variance; all ten individual runs must still win and retain30escort points. Full per-seed results are in Process v0.017. Plain v0.016 has median178.2 and every hull result below the new lower bound. Screen mechanics/share and all other screen figures, bands and assertion forms are unchanged.

The stock-logistics guard pins172 exactly. The aggregate definition comparison excludes only repair.speed while independently pinning it to172 for each empire; all other definition fields remain compared to the old baseline. The patrol guard preserves stationing, commissioning and loss function pins, and replaces the old updateSectorFleets code pin with exact legacy Perimeter waypoint/sequence equality, centre included. NPC targeting, weapons, boosts and rival-decision pins remain. The player-only dispatch is the only addition to the legacy fleet updater; its former body is otherwise unchanged. See scope proof in Process.


## Escort logistics · v0.016

Prompt 28 proved that rear-slot logistics neither reached the flagship nor serviced damaged escorts. Prompt 29 and its range amendment authorize this player-Universe escort fix only.

George's governing rule: "Whatever happens the logistics should be in range." His clarification: "I don't mean like all the way across a map, but in fleet combat they should not get out of range."

Logistics now services the flagship and its living same-sector assisting ships, including other logistics, through the unchanged faction predicate. Self-repair stays forbidden. A valid patient persists until full or ineligible; free selection prefers an unserviced patient, then the flagship, otherwise the lowest serviced-layer fraction (Minmatar uses its most damaged serviced layer; IDs break ties). Runtime WeakMap reservations prevent unnecessary stacking and are recomputed after loading.

Patient approach overrides the rear formation slot and stops at 72% of the existing service radius. Idle formed logistics re-anchor on compact flanks at 65% of flagship service radius, with a 12-unit stopping tolerance. Non-logistics formation slots stay unchanged. A 600-unit local formation envelope bounds both source and patient relative to the flagship; this is not a repair-range increase. Gate/route travel and dispersed fleets retain ordinary follow behavior. The rule does not impose map-wide pursuit.

Repair rates, faction layers, command boost, predicate, Escort Screen, Sandbox, stationed/home/manual repairs, AI, prices, dispatch/update order and wing launch conditions are unchanged. Assisting ships still reject independent manual orders. Rival escorts have the parallel leader-only branch; it is deliberately unchanged and reported as a future issue. Format 1 gains no fields; v0.015 saves load without repeating their earlier defense migration.

Verification: 118 checks pass (107 prior plus 11 new); every new check fails against actual v0.015. George explicitly authorized only two old measured-outcome bands to change after healing changed those results: orbit armor 129.6–194.4 → 104.88–157.32; 50-point fleet hull 122.4–183.6 → 142.56–213.84. His reply to that specific question was "Go ahead and run". No screen or repair tuning and no other gameplay assertion changed. These remain ±20% bands around newly measured medians 131.1 and 178.2. All ten seeds in each scenario still win.

George's hands-on Caldari belt fleet test with damaged escorts remains final acceptance for v0.016 and closes the withheld v0.015 acceptance. Scripted VM checks do not claim a visible-browser playtest.


## Build and runtime

Run from the workspace root in PowerShell or another shell with Python and Node.js available.

~~~text
python -B x0001/build.py
node x0001/verify.cjs
~~~

The build script reads the frozen HTML, inserts current HTML, CSS, and JavaScript fragments, and applies exact-match text replacements to inherited code. Most replacements use a helper that asserts exactly one match. Build output is `Nullsec_Fleet_Command_v0.019.html`. The release bundle is assembled separately from the verified HTML and completed documents.

The game runs as one self-contained desktop HTML file. Canvas renders ships, effects, and the tactical map. Web Audio synthesizes sound effects. The generated HTML uses no external fetches, images, runtime libraries, or data services. Python and Node.js are build and verification tools.

## Current source directory

| File in `x0001` | Role |
|---|---|
| `build.py` | Assembles the generated HTML from the read-only frozen baseline. |
| `verify_hud_modules.cjs` | HUD button activation, live fitting/selection, capacitor parity, repair regression and saved-state checks. |
| `verify_rival_logistics.cjs` | Nine rival escort checks, natural recruitment, faction rates, save/load and baseline scope controls. |
| `sector-defense.js` | Runtime stationed patrol patterns, distress claims and Operations response history. |
| `verify_sector_defense.cjs` | Twelve sector-defense checks and baseline comparisons. |
| `escort-logistics.js` | Local player escort patient selection, reservations, approach and holding range. |
| `verify_escort_logistics.cjs` | Eleven repair checks and v0.015 negative-control fixtures. |
| `escort-screen.js` | Universe lead eligibility, assignment-derived recipient pool, 50% allocation, recursion guard and Operations visibility. |
| `verify_escort_screen.cjs` | Allocation/layer/overkill checks, recovered Prompt 26 battles through shipped damage, boundaries, save migration, Sandbox parity and negative controls. |
| `faction-logistics.js` | Universe defense initialization, layer-specific logistics, hauler wing defense/refill, and station services. |
| `verify_hauler_logistics.cjs` | Hauler ambush and wing lifecycle, faction layers, migration, station services, Sandbox/NPC parity, and negative controls. |
| `ewar.js` | Electronic warfare state, effects, targeting, and controls. |
| `fitting.css` | Styles for equipment, Operations, context menus, HUD, and related panels. |
| `fitting.html` | Markup for the equipment workspace and Operations controls. |
| `fitting.js` | Frigate loadouts, weapons, NPC camps and loot, cargo, refits, and repair service. |
| `market.js` | Equipment tabs, market catalog, filters, purchase interface, and control wiring. |
| `orbit.js` | Orbit orders, presets, range selection, and movement. |
| `player-escort.js` | Escort assignment, following, focus fire, synchronized wings, and release. |
| `prune_modes.py` | Applies checked removals of retired modes to the assembled frozen code before HTML output. |
| `propulsion.js` | Afterburner and microwarpdrive, capacitor cycles, and signature effects. |
| `README.md` | Current branch usage, mode and system notes, and documentation entry point. |
| `save-schema.js` | Save format version, field allowlists, and structural validators. |
| `save.js` | Universe snapshot, graph validation, restore, browser storage, and file controls. |
| `ship-context.js` | Hostile and gate context menus and their order handlers. |
| `ship-hud.html` | Ship status and module controls, escort picker markup. |
| `ship-hud.js` | HUD placement and refresh, module interactions, and selection integration. |
| `tracking.js` | Turret tracking and missile damage application. |
| `trade.js` | Concord Exchange, ore depots, hauling routes, and station-only sales. |
| `universe.js` | Universe setup, silos and founding, rival AI, garrisons, and escort limits. |
| `verify.cjs` | Regression harness for the generated artifact. |
| `verify_command.cjs` | Racial command hulls, combined fit and repair, assist boosts, defeat, and fitted-save tests. |
| `verify_save_slots.cjs` | Defeat recovery, repeated loading, slot isolation, new-run confirmation, and export tests. |
| `verify_trade_routes.cjs` | Seeded topology, real hauler journeys, old-save topology, and Sandbox parity. |
| `verify_contextmenu.cjs` | Chrome input checks and the `--defenders` standalone playthrough. |
| `verify_defenders.cjs` | Movement, gate refusal, escort departure and return, HUD, idle defense, and boost boundaries. |
| `garrisons.js` | Player shipyard custody, commissioning, local pools and fleets, patrol and repair, and loss reporting. |
| `npc-economy.js` | Camp faction and mix selection, NPC profiles, loot tiers, and bounty stream accounting. |
| `verify_npc_economy.cjs` | Legacy controls, camp checks, loot simulation, checkpoints, and stress sizing. |
| `verify_save_integrity.cjs` | Production and commissioning through both saved slots, finite shield invariants, failure and retry, and prior saves. |
| `verify_garrisons.cjs` | Yard and pool transactions, off-sector patrol and loss, migration, save sizing, and open-space balance. |
| `verify_logistics.cjs` | Logistics production, repair, escorts, rivals, fitting conversion, repair policy, and save slots. |
| `verify_saves.cjs` | Seeded save fixtures, continuation, refusal, import, and isolation tests. |

The verifier reuses the VM and simulated DOM/Canvas scaffolding from root `verify_balance.cjs`. It loads and exercises the generated HTML, then compares the frozen HTML against `Nullsec Fleet Command.html`. Pass an HTML filename as the first argument to verify a different artifact. The [process record](Nullsec_Fleet_Command_Process_v0.019.md) contains the exact hashes, scripted VM results and preservation checks. George's desktop playtest is pending.

## Command battlecruiser implementation

The racial template lives in `freshDefs` in the frozen HTML and originated in `command_battlecruisers.py`. `command_ship_signature.py` set the base signature class to 1. The Universe setup in `universe.js` chooses `commandShip` for every lead at the current offset. `fitting.js` applies the standard fitting path to Universe leads. The starter battery is split across two weapon slots, each with half the recovered volley and capacitor cost at the recovered cycle and range. Hull and shield use the recovered template values. Stock armor is `round(hull * .35)`. Each budget is `ceil(frigateBudget * cruiserRadius / frigateRadius)` using the stock racial cruiser and frigate definitions. The base grid is 70 CPU and 60 power.

The Shield Booster and Armor Repairer use the existing HUD cycles at 36 HP for 24 GJ and 24 HP for 18 GJ, respectively. Each cycles every four seconds. In Universe these command-ship HUD actions require the matching fitted modules. The market and fit picker restrict those items to Universe command ships. The dedicated command slot remains independent of the general grid.

The build's `commandShipAffects` helper dispatches Universe eligibility to the lead identity and `playerEscortLeader` in the same sector. Sandbox still uses the numbered fleet. The helper drives module combat checks, combat multipliers, and the visible command signals. The fitted weapon path delegates to `fireCoreBeam`, which applies the weapon multiplier once, before tracking or missile impact resolution. Save validation allows `commandShip` for empire leads and checks their actual fitting budget. The v0.005 state schema can be read with its original unlabelled header.

## Player home defenders

`canIssueShipOrder` admits the player's stock production combat frigates in their own home sector when unassigned. The normal HUD, attack and orbit paths use that predicate. Standing local movement and attack take precedence over the idle garrison routine. Orbit is handled before garrison AI. Idle defenders retain the 1,100 u engagement radius around the home starbase or Ore Silo and patrol when clear.

Gate requests validate the destination before writing travel state and report the Follow me requirement. The gate context menu only issues direct gate orders to ships accepted by that validation. Runtime gate checks enforce the boundary for inherited navigation paths. An unassigned frigate abroad derives its return state from its assignment and the Ore Silo's sector, clears stale orders, and uses `nextGateFor` and `travelViaGate`. Its own sector unlocks the HUD and direct orders again. The 100-point escort cap and same-sector assisting-only boost checks use the existing code.

## Shipyards and sector fleets

Completed player combat hulls go into `dockedGarrisonHulls` and are removed from `units`. The live entity lookup, target search, collision loop, and drawing operate on `units`. Yard membership is derived from `yardId`. A facility destruction releases the facility reference into inactive sector storage. The hulls become available at a completed local yard. This also covers legacy home overflow when the first starbase has yet to be built.

`sectorPoolShips` counts live stationed hulls and commissioned home-active defenders. The escort pool uses the existing follow links. Stationing and commissioning validate the entire selection before moving any hulls. Fleet numbers advance per sector and are never renumbered after removal. A shared contact is valid only in the fleet's sector. The per-fleet patrol uses nine sector waypoints, with staggered routes, and stationed logistics repairs hull at the base rate. Release keeps v0.010 gate routing. Returning hulls are in transit until reaching home. Full-home arrivals go into storage instead of entering an over-capacity pool.

Format 1 saves each hull once, including docked hulls, and saves sector display numbers, local fleets and their patrol state, and the last 100 losses. On v0.010 import the saved ship order determines which home hulls fit into the active pool. Legacy escorts remain assigned. The reader checks ownership, fleet links, limits, and facility references, and rebuilds docked custody separately from simulation. The stress fixture measured 609,635 UTF-8 bytes with 23 full sector pools, a full escort, and 100 loss entries. Two equally sized slots are approximately 2.33 MiB at two bytes per character. Docked stock has no game-imposed hull limit, so the measured fixture is a full-fleet benchmark rather than a ceiling on every possible save.

## Shield initialization and checkpoint outcomes

`initializeCombatShield` establishes current and maximum shields for Universe combat hulls at creation, and is reused on dock, launch, and restore. Existing finite current shield values survive state changes. The logistics cruiser has 40.5 maximum shields from 45% of its 90 hull, increased to 50.6 for Caldari in Universe. Checkpoint commit guards the invariant before serialization, then validates the entire candidate. Failure leaves that slot's stored bytes intact. On success, the serialized slot is the source for its time and Continue label. The autosave cadence marker only advances on a successful autosave. A separate five-game-second retry timer handles a failed attempt.

The Operations panel uses a persistent manual alert and autosave status alongside the existing toast. Identical recurring autosave failures reuse the visible status instead of repeating the toast. Browser storage errors still offer Export Current Run for a validated payload. Validation errors keep the previous checkpoint and identify an invalid shield's hull and ID. Save format stays at 1; v0.014 adds optional hauler-defense fields as documented below.

## NPC camp data and rewards

`configureNpcCamps` uses a multi-source breadth-first walk over the saved gate graph. The initial home queue is sorted by stable ID. Camp identity, size, and profile sequence are computed at setup or legacy import and persisted. The four gate-depth windows are 2–4, 4–6, 6–8, and 8–10. The Frontier's faction comes from the first active home. Spawned NPCs remain hostile, and their faction determines the racial frigate, stock weapon, and loot pool. Stock weapon application and combat dispatch remain in the existing engine.

The camp row owns the next spawn composition and references each current member ID. A live NPC row stores its faction and profile. Format 1 migration uses a stable hash of each camp's sector ID to select the next group size and converts the surviving hull definitions to raiders without increasing membership. The two bounty totals are saved alongside the world state. Superior modules use an explicit item ID, with 140% of standard list price at the Exchange.

The full NPC stress fixture has 24 sectors, 190 active NPCs at ten per existing camp, 570 concurrent wrecks, full deployed garrison and escort pools, and 100 loss entries. See the v0.012 Process for measured payload size. The v0.011 open-space combat results remain historical evidence. v0.012 verifies definitions and dispatch without rerunning those battles.

## Universe logistics and fitting boundaries

The frozen `repair` definition is retained, including the Sandbox 24 hull/s policy and 30 boosted rate. In Universe, `faction-logistics.js` supplies `logisticsNeedsRepair` and `applyLogisticsRepair`. Their game-mode branches preserve Sandbox hull behavior while Universe selects and completes by the serviced shield/armor layers. Call sites are `updatePlayerEscort` in `player-escort.js`, `updateUniverseGarrison` in `universe.js`, `updateStationedShip` in `garrisons.js`, and inherited manual/general repair routines patched by `build.py`. Stationed callers pass `boosted=false`. Manual Universe structure orders are refused before mutation; click-to-repair also uses the relevant layer predicate.

Caldari ship maxima use `caldariShieldMaximum` at fitted defenses, combat initialization, utility initialization, carried-drone scaling, and restoration. It rounds the Universe multiplier to one decimal, and is identity outside Universe or for other sides. Structures and NPC definitions are excluded. `initializeUniverseDefenses` adds armor only to repair=32, freighter=123, constructor=60, and hauler=300. The shared damage path consumes these pools after shields, before hull. NPC profiles remain unchanged.

Hauler defense reuses `makeParentUnit`, carried-wing reserves, launch placement, recall/docking, and slotted orbital AI. Universe haulers carry up to four 40-hull fighters, zero shield/armor, speed 165. Their weapon uses half of their faction's stock frigate volley at its native cycle/range: one of the frigate's two guns. Their marker excludes selection, command panels and fleet eligibility. Attacker/nearest threat selection is local to 300 u. Losses decrement the parent's surviving count; no in-flight replacement occurs. Pickup/drop-off arrival and completed friendly starbase arrival refill four free. The dock debounce is transient and recomputed after load. Gate travel keeps defense active while approaching, recalls near the gate, and transfers only after docking the wing. The recall latch clears on transfer; fighters do not cross independently.

`updateUniverseStationServices` runs after the game clock advances, using delta time. Only completed friendly starbase custody (`yardId` in docked hull storage) supplies 20 hull/s, clamped to maximum. Completed structures use 5 hull/s only for the portion of the tick after their 20-second damage deadline. The Operations note appears when player hull damage exists without active docked repair. Paid station-side repair and base-adjacent craft regeneration (40 hull/s) remain unchanged. All carrier repair code is untouched.

Standing carrier design note: when carriers are implemented in Universe, ships docked aboard them will receive hull repair at 20 HP/s, matching the starbase service. This release adds no carrier implementation.

Save format remains 1. Optional fields are `haulerFighters` (0–4), `haulerDefenseFighter` (boolean), and `haulerAttackerId` (ID). Armor uses the existing saved armor field; maximum armor derives from the class. Deployed defense craft restore their racial custom definition. Older compatible saves initialize missing hauler armor/fighters at 300/4 and new utility armor at full. v0.013 current hull and existing armor remain exact; Caldari shield current scales by new maximum / old maximum. Current v0.014 saves do not repeat migration or compound Tech II shield bonuses. Fleet IDs, custody, assignments, economy and saved topology retain existing semantics.

`canManageFitting` limits the Universe equipment picker and mutation entry points to the lead. The stock frigate keeps the existing combat and armor calculations with its native weapon pair and empty upgrade slots. Dockside service has a separate eligibility predicate and context action. It restores hull and armor for 150 ISK within 420 u of an eligible friendly station after more than 15 seconds out of combat. The flagship HUD's fitted repair actions remain. The shared update loop no longer schedules automatic escort cycles, including rival Universe and Sandbox escorts. Sandbox manual fitting and HUD cycles are unchanged.

Save format 1 validates existing fits before normalizing non-lead frigates to stock. The conversion preserves damage fractions, current capacitor, Tech II, carried equipment, and the saved map. It discards installed extras without refunds and clears their active effects. Both slots preserve logistics entities, health, explicit repair orders, and escort assignments. Repair beams are recreated on the next update.

## Context menu event boundary

The build replaces the canvas-only contextmenu guard with a capture-phase listener on the standalone game document. It calls preventDefault only. The canvas still decides orders on pointerdown, and the Overview still routes its own contextmenu event. Panels mounted outside the canvas and panels opened during pointerdown are covered by document capture. The separate Chrome verifier checks both actual browser mouse delivery and cancelable contextmenu dispatch on individual game elements. It also exercises left-click selection, drag-box selection, and keyboard pause.

## Exchange distance invariant

The build edits the Universe-only gate generator after mode pruning. Four home sectors and the Exchange require at least two ordinary sectors, so generation clamps to seven. Every home connects to an outer sector and none connects directly to the Frontier. The Exchange's four gate pairs terminate at the Frontier. Only Exchange gate endpoints move. Keeping parallel Exchange links preserves the gate count, and reserving the original home-side gate index preserves home-ring positions at the minimum. Branch edges, home edges, camps, belts, and starting units use their original generation.

Restoring a checkpoint rebuilds the saved sector and gate objects without invoking the route generator. The v0.015 reader accepts compatible state from v0.006 through v0.014 and the compatible unlabelled v0.005 header. The two save slots retain their existing behavior.

## Save boundaries and restoration

The build installs the save scripts after pruning. Startup and end-of-tick hooks write `nullsec.universe.autosave`. Founding, eliminations, and outcome handlers mark that slot due. The full tick completes before a write. Page visibility can request an autosave between commands. Save Now writes only `nullsec.universe.manualsave`, reports the in-game clock, and refuses concluded runs. Manual loads do no writes. Import changes the header to manual and writes only the manual key after validation and any replacement confirmation. Confirmed new-run startup clears the prior manual slot after its new autosave succeeds. Sandbox writes neither key.

Both slots use format 1 with `header.slot`. The v0.014 reader treats a v0.005 header without that field as autosave and validates the same state sections. Separate localStorage writes isolate quota failures. If an in-game write fails, Operations offers the failed snapshot through Export Current Run without adding a storage key. The Phase 1 estimate of two snapshots at about 840 KB apiece remains within the approximate 5 MiB storage budget, including a conservative allowance for UTF-16 strings.

Read and validate the schema and ID graph before changing state. Rebuild live objects and fittings, then restore current hull, armor, shield, and capacitor. Rebase tracking samples and clear in-flight effects. Set a fresh animation timestamp and pause before handing control back. Encode the starbase's never-damaged deadline as JSON null and restore it as negative infinity. Keep destroyed empire role ships as dead records outside the live list. Stale IDs are tracked separately so normal next-tick cleanup can still resolve old orders without resurrecting entities.

## Sandbox spawn fix

`x0001/propulsion.js` supplies `appendPropulsionControls` to the command panel. A newly selected Sandbox frigate can reach that helper before the panel initializes its fitting. The helper now uses `ship.fitting?.propulsion`. It renders no propulsion control for an empty slot, then the panel continues through its existing fitting initialization. Existing fitted propulsion controls use the same path as before.


## Mode pruning

The build imports `x0001/prune_modes.py` and applies it to the assembled source before writing the playable HTML. It removes retired mode blocks and strips their branches out of shared handlers with checked anchors. Arena was the only consumer of `duel.js`, the Arena-only selectors, and automatic Arena propulsion activation. The source file and those helpers were removed. The Sandbox starter layout was moved into its own setup path while keeping the existing starter IDs and cooldown sequence. Universe initializes the empty belt collection before the shared sector builder, which still creates the actual belts. Seeded snapshots confirm the retained-mode behavior.

## v0.014 scope and acceptance

Prompt 25 and its scope-rulings amendment authorize Universe-only mode policy in shared repair functions. Sandbox checks are retained unchanged; additional same-fixture comparisons against v0.013 verify 24/30 hull repair, structure orders, and original haulers. NPC scout/raider/elite definitions of every empire compare byte-for-byte with v0.013. No camp, reward, weapon, trade-price, map, pool, fitting-permission, or win-condition tuning is included.

Format 1 accepts v0.013 checkpoints and preserves the four fleet states. The release verifier checks the new wing, layers, damaged fleet migration, gate travel, and an actual-damage ambush. Existing Universe assertions are updated only for the authorized defense and repair values. The long rival-sale fixture temporarily protects haulers and leads from damage while measuring physical delivery; its assertions remain, and combat survivability is tested separately without that protection. The VM uses an isolated seeded RNG. No visible-browser verification is claimed for this release. George's hands-on hauler-under-fire and Caldari shield-fleet playtest is final acceptance.

## Escort Screen · v0.015

Provenance: Prompt 26 sizing and its follow-up flip investigation, followed by George's explicit 50% ruling of 2026-11-13 in Prompt 27. Implement the measured allocation unchanged; do not interpret the dispatch-sensitive duel winner as an acceptance assertion.

`escort-screen.js` derives a pool only for a live Universe lead command ship (`isUniverseLead`), using `commandMode='follow'` / `escortTargetId` through `playerEscortLeader`. Recipients are live same-sector ships, outside yard custody and excluding drones, fighters and mining drones, sorted by ID. There is no stored screen state.

The inherited `damage` function remains the common endpoint for turrets, missiles, carried craft and direct hostile hits. The build inserts the screen after rejection guards, one signature application and starbase-shield interception, before ordinary ship shield/armor/hull consumption. No source-specific second damage implementation is introduced. A fifth transient argument, `screenAllocated`, prevents an allocated portion from splitting again. Calls for portions mark weapon application complete so signature is not applied twice.

Allocation matches the measured harness: command remainder = amount × 0.5; each escort receives (amount − remainder) / pool size. The final ID-sorted escort receives amount minus the accumulated other portions. Freeze the whole allocation before applying damage. Apply escort portions first and then the command portion, as in Prompt 26, so rival elimination cannot erase pending allocations. Normal death overkill is lost. Empty pools, friendly/source-less events and non-Universe mode do not split. A depleted starbase bubble's remainder is eligible; damage intercepted fully by the bubble never reaches the ship or screen.

Operations adds only `escortScreenNote`; `updateHUD` derives its visibility from the player's current pool. Assignment, death and sector changes apply from the next event. No cost, module, button, toggle or schema field is added. Save format stays 1; the writer advances to v0.015 and accepts v0.014 without rerunning v0.014 defense or NPC migrations.

The verifier embeds the recovered Prompt 26 fixture and mirrored-owner adapter for exact comparability, but removes the experimental damage wrapper. It calls the shipped damage path. Ten paired seeds each cover direct, 220-u orbit, duel, 50-point and 20-point cases. Duel checks lethality/time only, not winner. Source comparisons prove dispatch, wing launch, movement, cooldown/weapon, logistics and AI routines unchanged. All previous 96 checks pass without changed gameplay assertions, plus 11 new checks; every new check fails on v0.014. Boundary and Sandbox cases pair their unchanged-behavior checks with a positive Universe screen control.

The fixed geometry and sequential updates yield tightly clustered outcomes; the seeded trials are exact harness acceptance evidence, not broad statistical game-balance proof. No visible-browser pass is claimed. George's hands-on rival-lead focus and own-flagship defense playtest remains final acceptance.
