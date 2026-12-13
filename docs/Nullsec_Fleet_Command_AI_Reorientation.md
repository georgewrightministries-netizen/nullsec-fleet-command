Current version: v0.021

# Nullsec Fleet Command AI Reorientation

George plays this standalone space RTS in a desktop browser. The [Project document](Nullsec_Fleet_Command_Project.md) records what he asked for and what is playable. The [Manifest](Nullsec_Fleet_Command_Manifest_v0.021.md) identifies the exact artifacts, and the [Process document](Nullsec_Fleet_Command_Process_v0.021.md) records the damage hook, 50% screen, measured-scenario acceptance checks, preserved behavior and release verification.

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


## Where things live

- Workspace root is `C:\Users\George\OneDrive\Documents\Obsidian_Second_Brain\Teleprompter`. It also contains other projects.
- The playable `Nullsec_Fleet_Command_v0.019.html` and its release bundle `Nullsec_Fleet_Command_v0.019_Bundle.zip` are in that root.
- Current sources and verifier are in `x0001`. Its directory name is intentional. Documentation is in `Nullsec_Fleet_Command_Docs` next to the playable files.
- The frozen base is `versions/frozen-pre-x0.001/Nullsec-RTS-Frozen.html`. Its SHA-256 is `a331b84158b4bbc1f35bfc238551d15aa4dad34399431247ea26232abf8c19d5`. The archive and predecessor aliases are listed in the Manifest.
- The former `Nullsec-x0.001.html` and `Nullsec-x0.001.zip` are historical rollback copies.

From the root, run `python -B x0001/build.py` to assemble the HTML and `node x0001/verify.cjs` to verify. Use the build command when assembling a new release or reproducing it in an isolated checkout. The script writes its configured HTML in the checkout where it runs.

## Source and state

The current build combines the frozen HTML with the fragments in `x0001`. It inserts markup, CSS, and JavaScript and applies text replacements that expect exact snippets in the frozen input. See [Engineering](Nullsec_Fleet_Command_Engineering.md) for the current source map. The generated HTML is the browser artifact. Change the build inputs when working on a future release.

Active state is in browser memory. Universe persists format-1 autosave and protected manual checkpoints in localStorage and supports JSON export/import. Sandbox writes neither slot. The distribution ZIP contains the game and documentation, not player state.

## Invariants and traps

- Preserve the frozen predecessor and verify its hash. The legacy root patch scripts are NOT how the current game is built. `build_nullsec.py` replays the historical Armada conversion. `Nullsec Fleet Command - AI Handoff Prompt.md` describes the legacy game, not this one.
- An exact-match failure is a signal to check the baseline or replacement context. The root `verify_balance.cjs` also provides scaffolding used by the current test. The current test checks the frozen predecessor against the historical `Nullsec Fleet Command.html`.
- Preserve desktop single-file operation. Universe is the game and Sandbox is the test range. A friendly ship is required for tactical sector view. Unvisited sectors stay hidden. Concord Exchange remains neutral, and saleable ore or loot must arrive there before sale.
- Selecting an escort preserves its assignment. Universe uses racial command battlecruisers as leads. Player production frigates stay stock. Unassigned frigates show their normal HUD and accept local move, attack, and orbit orders at home. They defend home when idle. Gate requests explain the Follow me requirement. Released escorts abroad route home automatically and regain direct controls on arrival. Command bonuses reach assisting ships only, plus the lead itself. Logistics has separate repair orders and escort behavior. Industrial ships retain their existing roles.
- The old label was reused, and the older download aliases have identical HTML payloads. Identify an old build by its hash where available. A verifier PASS is separate from George's playtest, which is pending for v0.014.

## Sandbox fix and release sequence

In v0.001, Sandbox **Spawn Friendly** selected a fresh frigate before fitting initialization. The propulsion control read the uninitialized fitting and aborted command-panel rendering. In v0.002 the propulsion control treats an absent fitting as an empty propulsion slot, so the panel completes and normal initialization runs.

v0.003 removes PvE, Frigate Arena, Sansha Incursion, Sector Conquest, and Five Fronts / Last Faction Standing. The pruning pass in `x0001/prune_modes.py` runs during assembly. Sandbox retains its testing catalog and the v0.002 spawn guard. For future removals, retain any system reachable from a kept mode, strip only retired branches from shared functions, and preserve and identify genuinely ambiguous paths until reachability is established.

## Command battlecruisers

Universe starts each empire with a racial command battlecruiser, the Vulture, Claymore, Damnation, or Eos. These retain their recovered cruiser battery, signature, speed, and drone wing. The nine-slot general fit adds stock armor and permits active shield and armor repair modules. A separate paid command module boosts the lead and its same-sector Follow me escorts. Sandbox retains the legacy command ships and numbered-fleet boosts.

The campaign ends for an empire when its lead is lost. Command ship replacement was withdrawn. Starbase-based defeat and Universe carrier or dreadnought access are parked for a later win-conditions discussion.

## Commissioning and stationed fleets

The player's produced frigates and logistics cruisers enter the local yard. Docked hulls live outside the simulation and retain cargo and damage. The flagship's Follow me picker lists its escorts, local stationed ships, and local docked stock. Apply escorts picks up or launches into the flagship pool, Station here transfers local escorts to a sector fleet, and the two Commission buttons launch directly into a sector fleet or Home Defense. Stand Down needs a completed local yard. Escorts and stationed hulls also require the flagship in that sector.

The flagship and each combat-enabled sector have independent 100-point pools. Home Defense shares home's pool with its stationed fleets. Each fleet patrols waypoints and shares contacts only among its members. Stationed logistics repairs its own fleet first at 24 HP/s. Losses free points immediately and appear in the 100-entry saved Operations history. Production and losses never trigger replacement commissioning.

In the v0.011 harness, the intended open-space attack advantage was not demonstrated in either trial. The garrison destroyed the fitted flagship with 30 points left in the direct attack and 20 in the orbit trial. The garrison balance question and rival garrisons remain separate work.

## Save integrity

In v0.011 and v0.012 a new logistics cruiser could enter space with current shields initialized and the maximum absent. Regeneration produced NaN, checkpoint validation rejected the candidate, and the two stored slots kept their older payloads. Creation, docking, launch, and restore now establish the shield pair without resetting damage. A pre-commit check rejects any remaining non-finite combat hull shields. Operations names the failed slot and the retained checkpoint time. A failed autosave schedules a retry separately from the last successful autosave marker.

Existing v0.011, v0.012 and v0.013 saves remain readable as format 1. George's exported checkpoint restores its recorded founders and economy. It contains no records for his missing combat hulls.

## NPC economy

Camps keep the v0.011 site locations, acquisition, leash, and respawn cadence. Racial identity uses a separate field from hostile `borg` allegiance. The nearest active home by gate hops owns the outer camp, with lexical home ID breaking ties. Frontier uses the lowest active home ID. Group size is selected once per camp from a distance-based window and the exact profile sequence persists. Legacy survivors remain raiders on their existing IDs and the new mix arrives on the next respawn.

Profile payments are 120 / 200 / 320 ISK. Operations shows active hunting (flagship in sector at kill) and unwatched stationed-fleet income. The pre-existing payments for other hostile ships are separate. Superior guns roll on 2% of weapon drops, with the existing seven-in-twenty weapon share, and use 1.20× DPS and 1.15× range. Non-weapons in that roll band become Salvaged. Equipment is identified by a `_superior` ID and keeps its tier through saves, fitting and Exchange sale.

## Stock logistics and repair

The Caldari Logistics Cruiser, Minmatar Field Tender, Amarr Augoror Logistics, and Gallente Exequror Logistics share a stock hull. In Universe it has 90 hull HP, 32 armor, 40.5 shields (50.6 for Caldari), speed 115 u/s, radius 12 u, signature class 2, the shared 100 GJ capacitor, and no weapons or drones. Completed starbases and Assembly Arrays build it in 8 seconds for 1,200 ISK. A funded rival queues one after four warships if it has no surviving logistics hull.

In Universe one link repairs shield for Caldari at 24 HP/s, armor for Amarr/Gallente at 24 HP/s, or both for Minmatar at 12 + 12 HP/s within 125 u plus 0.4 times target radius. It never repairs hull or structures. Boosted rates are 30 or 15 + 15; stationed rates stay unboosted. Home logistics seeks the first damaged eligible ally within 900 u of home. Manual repair and movement are available, and Seek Damaged Units uses the legacy distance rank with structure weighting. Follow me costs 20 points and follows the lead through gates, repairing the lead. The same-sector Logistics command module supplies the boosted rate to eligible assisting logistics. Sandbox's numbered-fleet logistics retains its existing behavior.

Universe fitting is flagship-only. Old Universe frigate fits convert to stock without refunds. Dockside hull-and-armor service costs 150 ISK and remains available to ships separately from fitting. Flagship repair modules and passive shield recovery remain. The legacy automatic escort shield and armor cycle is gone for player and rival escorts. Sandbox manual fitting and repair controls remain available.

## Right-click input

The standalone document cancels the browser context menu in the capture phase. Existing pointer and menu handlers continue to own the in-game response. The event-path test drives actual Chrome right-clicks as well as cancelable DOM contextmenu events on the canvas, HUD, and panels. In the old build a friendly-ship pointerdown could open a panel before Chrome dispatched contextmenu to it. A canvas-only test missed that path.

## Concord Exchange routes

New Universe maps have 7–24 sectors. Home sectors connect to ordinary outer sectors. The four Exchange gate pairs connect through the Frontier, so every shortest home-to-Exchange route crosses at least two ordinary sectors and takes at least three jumps. The Exchange remains safe and trade balance values are unchanged.

Old saves keep their saved galaxies. The new distances apply only to new Universes.

## Universe Save & Continue

Format 1 uses an allowlist for the existing checkpoint sections and the added garrison loss history. Each hull is stored once and references use IDs. Sector fleets and stable display numbers live in the saved galaxy. Hull records identify docked custody, stationed membership, or an in-progress return. Old saves keep their gate graph, and legacy home overflow enters storage in saved ship order. The writer stamp is v0.015 and the header identifies the slot as `autosave` or `manual`. The reader expects a commandShip lead and format 1. An unlabelled v0.005 format-1 snapshot can be read as an autosave. Format version is independent of game version. A future build can accept an older save when it supports that schema or has a tested migration.

The browser layer stores two Universe snapshots. The automatic key `nullsec.universe.autosave` records startup, cadence, committed events, and the result. **Save Now** writes only `nullsec.universe.manualsave`. The manual save is a return point, not a consumable. Death and autosave cannot overwrite it. **Load Saved Game** restores the player snapshot paused on the command ship. **Continue — Autosave** opens the automatic checkpoint or its result.

The durable layer exports JSON. Operations prefers the manual snapshot, falling back to autosave. A result screen exports the result it displays. Import validates a file, confirms replacement when needed, and writes only the manual slot. Starting a new Universe confirms replacement of the slots that exist. Sandbox writes neither slot.

The save restores the situation as defined by the schema, including current damage, cooldowns, orders, production, AI state, and deployed wings. In-flight projectiles are discarded on load. RNG is left to the browser and future rolls are fresh. The verifier controls randomness to compare continuation under identical rolls.

## Delivery standard

Deliver two separate files per release. The standalone playable file is `Nullsec_Fleet_Command_vX.XXX.html`. The only ZIP for a new release is `Nullsec_Fleet_Command_vX.XXX_Bundle.zip`. It is flat and contains exactly six files, the byte-identical playable HTML plus Project, AI Reorientation, Engineering, versioned Process, and versioned Manifest.

Build and verify the HTML, finalize the documents, and compute the Manifest from those files before assembling the ZIP. Verify each member's size and SHA-256 against disk and the Manifest, with the Manifest's own hash treated as SELF. Changes after packaging make the bundle stale. Assemble a fresh bundle and verify it again. Record the bundle's own bytes and SHA-256 in the chat release report, outside the bundle. The report names and links both handovers separately and includes bytes and SHA-256 for each.

## Rules from v0.002 onward

- One label = one exact build. Any change at all bumps the
  minor version: v0.002, v0.003, and so on.
- A shipped file is never edited in place under the same
  label. The previous build and zip are kept as rollback.
- Every release ships its documentation in the same step:
  Process and Manifest are created new for that version, and
  Project, AI Reorientation, and Engineering are updated in
  place to state and match the new version.
- Every verification record names the SHA-256 of the build
  it ran against.
- v1.001 is reserved. It is used only when George declares
  the first stable release - a major milestone advances the
  major version and resets the minor to 001.
- Version numbers stay synchronized between the code file and
  its documentation, so the documents' version tells you from
  the file names alone which build they belong to.

## v0.014 scope and acceptance

Prompt 25 and its scope-rulings amendment authorize Universe-only mode policy in shared repair functions. Sandbox checks are retained unchanged; additional same-fixture comparisons against v0.013 verify 24/30 hull repair, structure orders, and original haulers. NPC scout/raider/elite definitions of every empire compare byte-for-byte with v0.013. No camp, reward, weapon, trade-price, map, pool, fitting-permission, or win-condition tuning is included.

Format 1 accepts v0.013 checkpoints and preserves the four fleet states. The release verifier checks the new wing, layers, damaged fleet migration, gate travel, and an actual-damage ambush. Existing Universe assertions are updated only for the authorized defense and repair values. The long rival-sale fixture temporarily protects haulers and leads from damage while measuring physical delivery; its assertions remain, and combat survivability is tested separately without that protection. The VM uses an isolated seeded RNG. No visible-browser verification is claimed for this release. George's hands-on hauler-under-fire and Caldari shield-fleet playtest is final acceptance.

## Current change: 50% Escort Screen

George approved the measured screen at 50% in Prompt 27, dated 2026-11-13. Universe lead command ships redirect half of hostile incoming damage evenly per living same-sector assigned escort hull, with the ID-sorted last-recipient remainder. The other half and all portions use normal defenses; overkill never spills. Craft can be hostile sources but never recipients. Rival symmetry, no controls/cost/fitting, no save fields, format 1. Operations shows one standing line while the player has a local screen.

Read `escort-screen.js` and Engineering before changing the hook in `damage`. The allocated guard prevents recursion and duplicate signature handling. The original update order and player/non-player launch condition are deliberately unchanged. The Prompt 26 follow-up explains why matching stats did not make its duel behaviorally symmetric; no acceptance check asserts the duel winner. All five recovered battle configurations match their measured 50% results across ten seeds. The prior 96 checks remain, plus 11 new checks. v0.014 saves preserve fleet and damage; Sandbox and its existing assertions remain unchanged. No changes beyond the approved screen and current release labels are authorized by this build.
