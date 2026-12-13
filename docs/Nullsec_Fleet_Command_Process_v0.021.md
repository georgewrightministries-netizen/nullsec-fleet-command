Current version: v0.021

# Nullsec Fleet Command Process v0.021

2026-11-14. Prompt 39 + Amendment 1, Prompt 40 measurement, and George's Prompt 41 selection of k=0.35. This completes the existing stopped candidate; no flat v0.021 release shipped and the conversion was not restarted.

## Anchors before editing

| Artifact | Bytes | SHA-256 |
|---|---:|---|
| Shipped v0.020 HTML | 566888 | `a2442b543916bef72b70fb2e7f30c13dd19bc60c7937f0d17a93aa8d859b9b87` |
| Shipped v0.020 bundle | 222039 | `022648fc8a9383f9a825d1c7a22b44a3da81036f34026265bcba322cf3f6033a` |
| Unshipped k=1 candidate | 567103 | `89b3ed5f5d72e30c62e4f49564180e8a79c410969f2b7ed9c2aa1c4e111069ec` |

All supplied anchors verified before edits. v0.020 remains the rollback, save format 1 and its recorded 153 checks. The exact k=1 HTML is preserved as `.tmp/percentage-v0021-build/k1-candidate.html` for negative controls. Source hashes before this build are in candidate-source-hashes.json; the Prompt 40 untouched snapshot and raw sizing measurements remain preserved.

## Full fitted HP-item inventory

| Item / variant | Classification | Shipped v0.020 effect | v0.021 disposition |
|---|---|---|---|
| Shield Booster | Restore | Flat 36 shield / 24 GJ / 4s | Exact fraction `0.35*36/323.4` of current max shield |
| Armor Repairer | Restore | Flat 24 armor / 18 GJ / 4s | Exact fraction `0.35*24/201` of current max armor |
| Shield Extender | Existing percentage pool multiplier | +65% base shield before established rounding/modifiers | Unchanged |
| Salvaged Shield Extender | Existing percentage pool multiplier | .65 × quality1.2 = +78% | Unchanged |
| Armor Plate | Existing percentage pool multiplier | +70% armor before established rounding | Unchanged |
| Salvaged Armor Plate | Existing percentage pool multiplier | .7 × quality1.2 = +84% | Unchanged |
| Reinforced Bulkheads | Existing percentage pool multiplier | +50% hull before established rounding | Unchanged |
| Salvaged Reinforced Bulkheads | Existing percentage pool multiplier | .5 × quality1.2 = +60% | Unchanged |
| Shield Recharge Relay | Existing regeneration multiplier | +50% | Unchanged |
| Salvaged Shield Recharge Relay | Existing regeneration multiplier | .5 × quality1.2 = +60% | Unchanged |
| Command module | Existing multiplier | +25% selected effect, including hull/repair strength | Unchanged |
| Tech II hull status | Existing multiplier | Existing 1.25 defense multiplier and rounding | Unchanged |

The active repair definitions are added after the salvaged-item generation loop; separate salvaged/Tech II repair items do not exist. Tech II pool items likewise have no separate registered item variants; Tech II is a hull status. No variants are invented or omitted from the real registry. No fitted resistance item exists. Percentage bonuses stack additively through fittedBonuses before their existing base multiplication. There are no flat pool-add definitions to convert. All 797 fitted/stock final rows are identical, so the item×hull fitted-final-delta table is empty (zero deltas). Cargo-space adds are not HP and are unchanged. Logistics, station, carrier and craft repair are non-item services, deliberately unchanged. Capacitor is not HP and remains unchanged.

The two converted definition sites are `HUD_REPAIR_MODULES.Shield.restoreFraction` and `.Armor.restoreFraction` in ship-hud.js. `hudRepairAmount` multiplies the selected ship's current maximum by the stored fraction; the existing cycle loop and tooltip call that helper. These sites were already in the stopped k=1 candidate. This build changes their common k only, with normal release version and old-version acceptance metadata updates.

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


## Re-baseline details and negative controls

| Scenario | Metric | v0.020 median | v0.021 median | New ±20% band | v0.020 in band? |
|---|---|---:|---:|---|---|
| direct | time | 108.3 | 108.3 | 86.64–129.96 | Yes; regression pin |
| direct | hull | 5750 | 5750 | 4600–6900 | Yes; regression pin |
| direct | armor | 1637.3 | 2010 | 1608–2412 | Yes; regression pin |
| direct | shield | 363.7 | 1524.5 | 1219.6–1829.4 | No; distinguishing control |
| direct | attackerPoints | 100 | 100 | 80–120 | Yes; regression pin |
| direct | defenderPoints | 0 | 0 | 0–0 | Yes; regression pin |
| orbit | time | 109.25 | 109.25 | 87.4–131.1 | Yes; regression pin |
| orbit | hull | 5750 | 5750 | 4600–6900 | Yes; regression pin |
| orbit | armor | 2010 | 2010 | 1608–2412 | Yes; regression pin |
| orbit | shield | 424.2 | 1946.6 | 1557.28–2335.92 | No; distinguishing control |
| orbit | attackerPoints | 100 | 100 | 80–120 | Yes; regression pin |
| orbit | defenderPoints | 0 | 0 | 0–0 | Yes; regression pin |
| duel | time | 106.7 | 121.6 | 97.28–145.92 | Yes; regression pin |
| duel | hull | 442.7475 | 584.3975 | Report only | Report only |
| duel | armor | 0 | 0 | Report only | Report only |
| duel | shield | 2.4 | 1.2 | Report only | Report only |
| duel | attackerPoints | 100 | 80 | 64–96 | No; distinguishing control |
| duel | defenderPoints | 100 | 80 | 64–96 | No; distinguishing control |
| 50 points | time | 164.3 | 164.3 | 131.44–197.16 | Yes; regression pin |
| 50 points | hull | 4677.1 | 5750 | 4600–6900 | Yes; regression pin |
| 50 points | armor | 9 | 1180.1 | 944.08–1416.12 | No; distinguishing control |
| 50 points | shield | 0 | 0 | 0–0 | Yes; regression pin |
| 50 points | attackerPoints | 30 | 30 | 24–36 | Yes; regression pin |
| 50 points | defenderPoints | 0 | 0 | 0–0 | Yes; regression pin |
| 20 points | time | 157.55 | 209.7 | 167.76–251.64 | No; distinguishing control |
| 20 points | hull | -6 | -6 | -7.2–-4.8 | Yes; regression pin |
| 20 points | armor | 0 | 0 | 0–0 | Yes; regression pin |
| 20 points | shield | 0 | 0 | 0–0 | Yes; regression pin |
| 20 points | attackerPoints | 0 | 0 | 0–0 | Yes; regression pin |
| 20 points | defenderPoints | 30 | 20 | 16–24 | No; distinguishing control |

The old build remains inside some new bands (e.g. unchanged Direct/Orbit timing and full hull), so those are regression pins, not claimed distinguishing negative controls. S20's old time median 157.55 is below its new 167.76–251.64 band; its old 30 defender points are outside 16–24. Direct/Orbit shields and other shifted layers provide additional controls. Every per-seed output is also compared directly with the fixed Prompt 40 row (numeric tolerance 1e-6); broad median bands cannot conceal drift. A drift aborts verification instead of being re-baselined.

| New check | v0.020 flat control | k=1 control | v0.021 |
|---|---|---|---|
| P1 calibration + tooltip | FAIL: 36/24 | FAIL: 360/240 | PASS: 126/84 and matching tooltip |
| P2 non-reference own-max formula | FAIL | FAIL against selected k | PASS, three command and three Sandbox hulls per module |
| P3 hypothetical class pool doubling | FAIL: restores stay flat | PASS: percentage machinery already works | PASS, 126→252 and 84→168, zero item edits |
| P4 definition audit | FAIL: flat amounts | FAIL selected-fraction precision | PASS, two precise fraction sites, no flat HP item effect |
| R2 capacitor/cadence/endurance | PASS | PASS | PASS: 4 shield or 5 armor cycles, 4/10 GJ remaining |
| R3 pool finals/item registry | PASS | PASS | PASS: all 797 pool rows and FRIGATE_MODULES identical |
| R4 current/prior mid-cycle continuation | FAIL at next selected-k restore expectation | FAIL at next selected-k restore expectation | PASS, format1, current/v0.020 damage/flags/deadlines retained |

R4's negative failures distinguish the next-cycle amount; the underlying old save/cooldown mechanics are retained behavior. R2/R3 intentionally pass on the negative controls. P3 tests a hypothetical final-pool multiplier after normal reconstruction, on the player command class only; it does not edit item definitions, an unrelated frigate class, production rounding, or production stat values.

## Verification procedure and evidence

Run from project root:

```
python x0001/build.py
node x0001/verify.cjs
node .tmp/percentage-v0021-build/focused.cjs Nullsec_Fleet_Command_v0.020.html
node .tmp/percentage-v0021-build/focused.cjs .tmp/percentage-v0021-build/k1-candidate.html
```

The negative-control commands intentionally return failure. The final unique check set is **160 PASS, 0 unresolved FAIL**: 153 retained with only authorized fraction/band/version rebases plus seven new groups. The initial full run exposed one remaining old logistics 36/24 assertion. It was rebased to the selected fraction/clamping and its complete seven-check module reran cleanly. Original raw regression.log and logistics-recheck.log are retained; final-regression.log consolidates the final result of each unique check once. No gameplay source changed to resolve that fixture expectation.

Evidence in `.tmp/percentage-v0021-build/`: regression.log, logistics-recheck.log, final-regression.log, screen.json, inventory.json, checks.json, negative-v020.log/json, negative-k1.log/json, bands.json, scope.diff and scope.log. All 50 screen cases reproduce the sizing report per seed, not merely the expected medians. Scope proof compares the entire k=1 candidate HTML after only authorized k/version/compatibility edits. It therefore also pins damage, prices, capacitor pools/regen, cadence, AI, screen implementation and all non-item repair routines. No visible-browser test is claimed.

## Delivery

Rebuild reproduces the tested HTML byte-for-byte. Deliver the HTML separately and an exactly six-member flat bundle: identical HTML, Project, AI Reorientation, Engineering, this Process and Manifest. Validate member names, CRC, every member's bytes and all Manifest hashes. Manifest records the 45-file current source set, evidence and preserved rollback artifacts. Archive the prior living-document identities from the v0.020 bundle; update the living copies in place. The new bundle's own SHA-256 appears only in the release reply.

George's hands-on playtest—booster and repairer under real fire—is final acceptance for v0.021 and the resumed acceptance of v0.020's tenfold HP change. No further number is selected or balance adjustment introduced beyond George's k=0.35.

Standalone v0.021: **567,131 bytes**, SHA-256 `7164ab4f9e6a1d10f9445d15064dcbef389a3dcd5f6400d706ecde3c29058deb`.
