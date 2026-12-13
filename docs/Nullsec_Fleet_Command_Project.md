Current version: v0.021

Status: v0.021 percentage repair modules at George’s k=0.35; 160 checks pass. George’s booster/repairer live-fire playtest is final acceptance.

# Nullsec Fleet Command

George asked to “reconceptualize this as an eve online style rts game for me to play” from his original `Armada Lite RTS.html`. Nullsec Fleet Command is his desktop browser RTS for commanding ships, testing fits and combat, mining and hauling ore, and exploring a connected map. George dropped phone support as a requirement.

Open [Nullsec_Fleet_Command_v0.021.html](../Nullsec_Fleet_Command_v0.021.html) in a desktop browser. [Nullsec_Fleet_Command_v0.021_Bundle.zip](../Nullsec_Fleet_Command_v0.021_Bundle.zip) contains that HTML and the five release documents.

Universe is the game. Sandbox is the test range. The friendly frigate spawn fix from v0.002 remains in place.

## Current percentage repair modules · v0.021

George selected **k=0.35** from the Prompt 40 measurement curve. The fitted Shield Booster restores `0.35*36/323.4` of the ship’s current maximum shield per cycle (about **3.90%**); the Armor Repairer restores `0.35*24/201` of current maximum armor (about **4.18%**). A stock Vulture therefore gets **126 shield / 84 armor**, with the existing **24/18 GJ costs and four-second cycles**. The HUD tooltip shows each selected ship’s actual amount. Current maxima include standing modifiers and fitting; the definition stores a fraction, not a flat restore value.

George’s standing rule: “Moving forward the items that affect shield, armor, or hull need to be percentage based so they do not have to be adjusted every time I do a hitpoint balance.” Items affecting shield/armor/hull are percentage-defined; hitpoint balances never require item adjustments. Extenders, plates, bulkheads, their salvaged variants, the recharge relay and command boosts already used multipliers and remain unchanged. No separate salvaged/Tech II active repair item definitions exist; Tech II is a hull status. No new variants were invented. All 797 stock/fitted final-pool rows remain identical to v0.020; there are **zero item×hull fitted-final deltas**.

Capacitor, cycle timing, damage, prices, pools and non-item repair rates (logistics, station service, carrier/craft routines) remain unchanged. This completes the previously stopped percentage conversion as v0.021; no flat v0.021 release shipped. Save format remains **1**, including v0.020 compatibility. Mid-cycle current and v0.020 saves preserve written damage, running flags and deadlines, then use the new percentage on the next eligible cycle. Pre-v0.020 written current pools still load unrescaled against current maxima, as documented for v0.020.

160 checks pass. S20 dies on all ten seeds at the measured k=0.35 setting; a future change near these modules must check S20 first. George’s live-fire booster/repairer playtest is final acceptance for v0.021 and the resumed v0.020 tenfold-HP acceptance. Historical sections below describe their own releases.


## Current pacing and dockside service · v0.020

All final hull, armor and shield maxima are exactly ten times their pre-v0.020 values in Universe and Sandbox. This includes faction ships, structures, NPCs, carried craft, size/tier modifiers, fittings, siege and starbase levels. Fractional pools remain fractional. Damage, weapon timing, speeds, capacitor and fixed repair amounts/rates are unchanged. Percentage regeneration follows its original formula against the larger maximum.

Dockside Repair remains instant for **150 ISK**, restoring hull and armor. In Universe, eligible live friendly player ships in service range and stored friendly ships now receive free hull and armor repair, **each at 20 HP/s**; shields are untouched. Live eligibility reuses the existing 420-unit service range and more-than-15-second quiet requirement, ownership and non-craft restrictions. Friendly completed starbases, Assembly Arrays and the Universe Ore Silo use the existing service predicate. Stored ships keep hull service and gain armor service, without a second live tick. Missing or unavailable storage stations do not repair. Paid eligibility and fees remain unchanged; insufficient ISK blocks only the paid action. Sandbox repair policy is unchanged.

Save format remains **1**. A pre-v0.020 save loads its **current hp, shield and armor values exactly as written, unrescaled**. Maximum pools derive from current definitions and fitting rules, so an old save can resume well below its new maxima. No ×10 migration of saved current values occurs. Derived passive-service eligibility resumes after loading; no service-mode fields were added.

153 scripted checks pass. See Process v0.020 for the complete inventory, retained-check rebases and old/new screen measurements. The mirrored duel resolves on every seed; its winner is reported under Amendment 3. George’s hands-on fight-pacing playtest remains final acceptance. Historical version sections below describe their own releases.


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


## Escort logistics · v0.016

Prompt 28 proved that rear-slot logistics neither reached the flagship nor serviced damaged escorts. Prompt 29 and its range amendment authorize this player-Universe escort fix only.

George's governing rule: "Whatever happens the logistics should be in range." His clarification: "I don't mean like all the way across a map, but in fleet combat they should not get out of range."

Logistics now services the flagship and its living same-sector assisting ships, including other logistics, through the unchanged faction predicate. Self-repair stays forbidden. A valid patient persists until full or ineligible; free selection prefers an unserviced patient, then the flagship, otherwise the lowest serviced-layer fraction (Minmatar uses its most damaged serviced layer; IDs break ties). Runtime WeakMap reservations prevent unnecessary stacking and are recomputed after loading.

Patient approach overrides the rear formation slot and stops at 72% of the existing service radius. Idle formed logistics re-anchor on compact flanks at 65% of flagship service radius, with a 12-unit stopping tolerance. Non-logistics formation slots stay unchanged. A 600-unit local formation envelope bounds both source and patient relative to the flagship; this is not a repair-range increase. Gate/route travel and dispersed fleets retain ordinary follow behavior. The rule does not impose map-wide pursuit.

Repair rates, faction layers, command boost, predicate, Escort Screen, Sandbox, stationed/home/manual repairs, AI, prices, dispatch/update order and wing launch conditions are unchanged. Assisting ships still reject independent manual orders. Rival escorts have the parallel leader-only branch; it is deliberately unchanged and reported as a future issue. Format 1 gains no fields; v0.015 saves load without repeating their earlier defense migration.

Verification: 118 checks pass (107 prior plus 11 new); every new check fails against actual v0.015. George explicitly authorized only two old measured-outcome bands to change after healing changed those results: orbit armor 129.6–194.4 → 104.88–157.32; 50-point fleet hull 122.4–183.6 → 142.56–213.84. His reply to that specific question was "Go ahead and run". No screen or repair tuning and no other gameplay assertion changed. These remain ±20% bands around newly measured medians 131.1 and 178.2. All ten seeds in each scenario still win.

George's hands-on Caldari belt fleet test with damaged escorts remains final acceptance for v0.016 and closes the withheld v0.015 acceptance. Scripted VM checks do not claim a visible-browser playtest.


## Escort Screen · v0.015

In Universe, half of hostile damage reaching a lead command ship is spread evenly across its living, same-sector assisting escort ships. The command ship takes the other half. Each portion uses the recipient's ordinary shield, armor and hull layers. The last recipient in ID order receives the rounding remainder; overkill is lost, never redistributed. Carried craft can cause screened damage but cannot receive a portion. Rival leads use the identical rule. Garrison fleets, unassigned Home Defense, NPCs and remote escorts grant no protection.

The screen is automatic, free and derived from assignments. No fitting, button, toggle or save field is added. Operations shows one standing line while the player's lead has a local screen. Sandbox is unchanged. George selected 50% on 2026-11-13 following Prompt 26 and its flip investigation; that investigation's update-order and launch findings remain unchanged game behavior.

## Modes

| Mode | What George plays |
|---|---|
| **Universe · Empire Rivals** | Choose 0–3 AI empires and 7–24 sectors. Each empire starts with its racial command battlecruiser, miner, hauler, engineer, and Ore Silo. The engineer builds the first starbase with ore reserved at the silo. Build frigate escorts and home defenders. Losing the command ship ends the run. |
| **Sandbox · Test Range** | Unlimited ISK and manual spawning for ship, equipment, and starbase tests. |

## Design decisions

- George asked for distinct faction weapons and ships, Gallente drone doctrine, equipment fitting and loot, and hull-based DPS and range modified by fitted guns. He requested off-faction penalties, tracking and missile application, EW, adjustable orbit, and MWD signature bloom.
- George chose connected sectors with discovery history. A friendly ship must be present to open the tactical view. Regular ships use gates and capitals where available use friendly beacons.
- George asked for finite ore, automated hauling, a neutral central market with four home-sector gates, and cargo delivered to the station before sale.
- George asked for a lead ship with escorts that assist its attacks and wing orders. Selecting an escort preserves the assignment. Universe adds a bounded escort group and automatic defense when idle.
- George asked to freeze the older game, start the next line with frigate customization and solo PvE, and later add the separate Universe mode. Universe restores the Vulture, Claymore, Damnation, and Eos as the starting leads for the player and rivals. Frigates remain the combat production hulls. The restored logistics cruiser supplies repair support.
- Codex set the Exchange name, 20,000-ore hauler capacity, 5,000-ore founding reserve, and 100 escort points at 10 per frigate or 20 per logistics cruiser. The friendly Ore Silo provides flagship fitting service before the first starbase.

Combat production goes into the producing starbase or Assembly Array's shipyard. Open **Follow me** on your flagship in that sector and check docked hulls. Use **Apply escorts / Pick up**, **Commission to fleet**, or **Commission to Home Defense**. Each sector shares 100 points across its stationed fleets and, at home, its active defenders. Your flagship has a separate 100 points. Frigates cost 10 points and logistics cruisers cost 20.

Use **Station here** in the same picker to leave selected local escorts on patrol. Sector fleets patrol separately and rally to their own contacts. When you return, select stationed ships in Follow me to pick them up. **Stand Down** puts a ship in the local shipyard. Losses free points immediately and appear in **Operations → Garrison Loss History**. Replacement hulls stay docked until you commission them.

Select an active production frigate at home to move, attack, or orbit with its stock HUD controls. It resumes defending home when its order ends. Use **Follow me** on the command ship to take it through a gate and grant eligible command bonuses. Release it away from home and it takes the shortest gate route back before accepting direct orders again. If home is full when it arrives, the returned hull goes into storage.

The command battlecruiser is the only player-fittable ship in Universe. Production frigates and logistics use stock equipment. Sandbox fitting stays available. Old Universe frigate fits revert to stock on load without an ISK refund.

Build a logistics cruiser at a completed starbase or Assembly Array for 1,200 ISK in 8 seconds. It has 90 hull, 32 armor, 40.5 shields (50.6 Caldari), speed 115 u/s, radius 12 u, and signature class 2. At 125 u plus target-radius allowance, Caldari repairs shield at 24 HP/s, Amarr and Gallente repair armor at 24 HP/s, and Minmatar repairs both at 12 + 12 HP/s. The Logistics command module increases eligible assisting rates to 30 or 15 + 15. Stationed logistics uses base rates. Logistics never repairs hull or structures in Universe.

Ore haulers retain 300 hull, speed 55 u/s, 20,000 cargo, 700 ISK cost, and 8-second construction. They gain 300 armor and four automatic defense fighters. Each fighter has 40 hull, no shield or armor, speed 165, and one stock racial frigate gun's damage and range. Fighters launch on damage or a hostile within 300 u, favor the attacker, recall when clear, and remain in their hauler's sector. They cannot be selected or ordered and consume no fleet points. Losses persist until dock arrival at a pickup, drop-off, or completed friendly starbase restores four free.

Every Caldari ship has 25% more maximum shield, rounded to one decimal. Old-save damage fractions are preserved. Logistics, miners, and engineers now have 32, 123, and 60 armor respectively; frigate and command armor is unchanged. NPC profiles have no added armor and keep all previous stats.

Hull repair is a station service: ships docked in a completed friendly starbase's shipyard recover 20 hull/s free. Active ships in the same sector do not receive this service. Completed structures recover 5 hull/s after 20 seconds without damage. Paid Dockside Repair remains 150 ISK for hull and armor near an eligible station. Base-adjacent carried craft still recover 40 hull/s. Flagship shield/armor modules remain. Carriers are unchanged and unavailable in Universe; their future docked-hull service is reserved for a later build.

Sandbox retains its original 24/30 hull logistics, structure repair, and original haulers.

Right-click belongs to the game across the canvas, HUD, and in-game panels. It opens the existing commands or issues the existing order wherever one applies.

In new Universes the shortest route from each empire home to the safe Concord Exchange is at least three jumps, through at least two ordinary sectors. Loaded saves keep their original gate network.

Universe keeps an autosave in `nullsec.universe.autosave` and one protected player save in `nullsec.universe.manualsave`. **Operations → Save Now** replaces only the player save. It remains available through later autosaves and defeat. On the start screen, **Load Saved Game** returns to that point paused on the command ship. **Continue — Autosave** opens the latest automatic checkpoint or its result. Starting over requires confirmation. **Export Save File** defaults to the player save when present. Import places a file in the player slot. Sandbox leaves both slots intact.

A newly commissioned logistics cruiser now enters the simulation with both shield values initialized. A failed checkpoint write shows the retained slot's time in a toast and in **Operations**. The Operations warning remains until that slot saves successfully or a checkpoint is loaded. The saved-game labels show the stored checkpoints.

## NPC hunting

Outer camps and the Frontier spawn 2–10 hostile racial frigates. Deeper camps tend to have larger groups. Outer camp identity comes from the nearest active faction home by gate hops when the camp is assigned. Camps keep their faction and respawn their full original mix 180 game seconds after the last ship is destroyed. The Exchange and home sectors have no camps in this release.

Scouts pay 120 ISK, raiders 200, and elites 320 on player kills. **Operations → NPC bounty income** shows active hunting and unwatched stationed-fleet earnings separately. Each NPC leaves one item, and weapon drops match the NPC's faction. Superior weapons have 1.20× DPS and 1.15× range modifiers. Collect one, unload it to the hangar at fitting service, and fit it on the flagship or sell it at the Exchange. A Superior gun sells for 252 ISK.

## Release documents

- [AI Reorientation](Nullsec_Fleet_Command_AI_Reorientation.md)
- [Engineering](Nullsec_Fleet_Command_Engineering.md)
- [Process v0.019](Nullsec_Fleet_Command_Process_v0.019.md)
- [Manifest v0.019](Nullsec_Fleet_Command_Manifest_v0.019.md)

## v0.014 scope and acceptance

Prompt 25 and its scope-rulings amendment authorize Universe-only mode policy in shared repair functions. Sandbox checks are retained unchanged; additional same-fixture comparisons against v0.013 verify 24/30 hull repair, structure orders, and original haulers. NPC scout/raider/elite definitions of every empire compare byte-for-byte with v0.013. No camp, reward, weapon, trade-price, map, pool, fitting-permission, or win-condition tuning is included.

Format 1 accepts v0.013 checkpoints and preserves the four fleet states. The release verifier checks the new wing, layers, damaged fleet migration, gate travel, and an actual-damage ambush. Existing Universe assertions are updated only for the authorized defense and repair values. The long rival-sale fixture temporarily protects haulers and leads from damage while measuring physical delivery; its assertions remain, and combat survivability is tested separately without that protection. The VM uses an isolated seeded RNG. No visible-browser verification is claimed for this release. George's hands-on hauler-under-fire and Caldari shield-fleet playtest is final acceptance.
