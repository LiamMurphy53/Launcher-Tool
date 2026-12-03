# CUSS launcher design notes

Findings from the Claude Code session of late Oct to Dec 2026. All numbers are model results or spec values, not test data, unless stated otherwise.

## Cord data check
- Calculator `CORD_SPECS` matches MIL-C-5651D Table III exactly for Type I ¼, ⅜, ½ and ⅝ in at 75% and 100% elongation (low/high are the spec limits; "mid" is their midpoint, not a measured typical value).
- Table III also gives 50% elongation loads, which the calculator does not use. For ¼ in mid, the power-law fit gives ~7.4 lbf at 50% vs. a spec range of 8–12 lbf.
- Table III Type I breaking strength (min): ¼ in 120 lbf, ⅜ in 300 lbf, ½ in 400 lbf, ⅝ in 500 lbf. Min ultimate elongation 140%.

## CUSS1 15FT QUAD results (calculator, mid case)
| Case | Release speed | Release point | Peak launch g | Start pull per main cord |
|---|---|---|---|---|
| low | 15.8 m/s | 139.2 in | 4.8 | 29 lbf |
| mid | 18.13 m/s | 138.85 in | 6.34 | 39 lbf |
| high | 20.2 m/s | 138.6 in | 7.9 | 49 lbf |

Problems:
- Main cords start at 144% stretch, above the 140% minimum ultimate elongation and outside the force data.
- Brake cords (4 × ¼ in, 16 in, engage 122 in) reach ~255% at the first stop (162.9 in); force there is extrapolated, ~96 lbf per cord mid case. They would likely fail.
- ~1 in of rail is left at the stop.

## Brake options within 100% stretch (screen, same model)
Criteria: mid release ≥ 18 m/s, stop ≥ 4 in before rail end in low/mid/high, brake stretch ≤ 100%. No ¼ in option passed.

| Brakes | Engage | Length each | Max stretch | Peak per cord (high) | Peak carriage braking |
|---|---|---|---|---|---|
| 4 × ⅜ in | 122 in | 38 in | 99% | 128 lbf | 65 g |
| 5 × ⅜ in | 122 in | 42 in | 89% | 106 lbf | 66 g |
| 6 × ⅜ in | 122 in | 46 in | 81% | 89 lbf | 67 g |

Braking is harsh (~65 g on the 2.5 kg carriage) because only ~20 in of rail remains after release. Main cords are still at 144% in these cases.

## Push-bar (aircraft pusher) load
- Free body on the aircraft alone: F_push = m_plane · (a + g · sin θ) + drag − thrust.
- 9 kg at 6.5 g: 574 N. Engine off with 8° incline: ~586 N.
- CUSS1 (9.5 kg, 91 N thrust): 513 N mid; up to ~673 N high with engine off.
- Peak is at holdback release. Sudden release can overshoot the static load by up to ~2×; design load ~1.2 kN (~260 lbf) before material factor. Also check bending and mount reactions from push-point offset.
- With thrust, push force reaches zero before combined acceleration does, so the aircraft can leave the bar earlier than the calculator's release point.

## Fastener edge distance (rules of thumb)
- Aluminum: edge ≥ 2D from hole center (2.5D in the load direction toward an edge), spacing 3–4D.
- ¼-20: edge ≥ 0.50 in, spacing 0.75–1.0 in. M8: edge ≥ 16 mm, spacing 24–32 mm.
- Tapped aluminum: thread engagement 1.5–2D. Check bearing stress (load ÷ D·t) in thin plate. T-slot joints are governed by slot lip and T-nut ratings.

## Cord model limits
Fine for sizing, not for design closure:
1. Two spec limits are not a force curve; real cord stiffens sharply as the braid locks (~100–140%), which a power law does not capture.
2. Launch is unloading; rubber returns less force than loading (often 10–30%). Unloading factor is 100% (none).
3. Force drops while held cocked (stress relaxation); spec allows 20% drift and 10% set for Type I. Temperature, age and rate also matter.
4. Cord moving mass adds ~3% effective mass; pulley friction and the 1:1 routing are unmodeled/unverified.

## Test plan to close the cord model
1. Sample the actual purchased cord with real end fittings.
2. Pull through a load cell (thrust-stand hardware) with the winch; record force vs. stretch loading and unloading to working stretch, for several cycles.
3. Hold at working stretch for the planned cocked time; record force decay.
4. Repeat for brake cord to its actual max stretch.
5. Replace the power-law fit with the measured table (separate load/unload curves).
6. Carriage-only low-power shot; measure speed with slow-motion video against rail marks; calibrate the model.

## Calculator
- Math panel added: live step-by-step equations and a sampled step table (force → acceleration → speed). CUSS1 unchanged: 18.1 m/s @ 138.8 in, 6.34 g, stop 162.9 in.
- Live copy updated to match (version 4): https://claude.ai/artifact/2UZhethwie3g8Roi6qgTU5

## Still open
Physical rail length vs. 164 in stroke; actual 720 in routing; acceptable launch and braking g; pulley model and sheave diameter; release mechanism; CAD/FEA files; main-cord redesign to stay within data.
