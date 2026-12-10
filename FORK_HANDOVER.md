# Rickvdt/OpenQuatt fork: handover

Written 2026-12-10 for the agent who takes over the work on this fork. It covers the installation the fork
runs on, how the fork is built and deployed, what each fork commit does and why, what we learned about the
Power House dispatcher, the V1/V1.5 performance map, the ODU defrost and the oil return, and what is still
open.

Read it together with the repo's own `AGENTS.md` (authoritative for code, tests and PR conventions) and the
git-excluded `CLAUDE.md` in the local clone (Windows toolchain details).

---

## 0. Status snapshot (2026-12-10)

| Item | State |
|---|---|
| Working branch | `personal-063` = upstream `v0.63.0` + 14 fork commits, head `18437a8d` (pushed) |
| Last fix | `18437a8d` oil-return hold. Pushed 2026-12-04 ~11:45. **Not yet confirmed on the device.** The first build the user installed was still `12a38da` because the commit had not been pushed. Check that the device version string ends in `+18437a8` or the hash of a later `personal-063` commit (this handover commit, for example). |
| Upstream | `v0.64.0` released, `upstream/dev` 9 commits past it. Fork not yet rebased onto 0.64. A test merge of `personal-063` into `v0.64.0` is conflict-free; `oq_power_house_dispatch_logic.h` is untouched by 0.64. |
| Upstream oil-hold line | Still the old `heat_ok && (topology_change \|\| owner_swap) && ...` on `upstream/main` and `upstream/dev` (line 636). Our fix is an upstream candidate. |
| Next data milestone | Winter refit of the V1/V1.5 25/30 °C map rows on a new fleet export, planned from about 2026-12-18 to 2027-01-01. |

---

## 1. Working agreements with the user

These are hard rules. They come from explicit instructions over several months.

- **Upstream: draft only.** Never file an issue, PR or comment upstream until the user confirms the text.
  The user shares findings upstream; they do not want to own Power House logic there.
- **No temporary code.** For example, no monotonicity clamps or frost-only guards "until the winter data
  arrives". Upstream docs carry a disclaimer that cold-weather data is missing and will be re-evaluated in
  6–8 weeks. Fixes that are data plus a fit rule (table rows fitted under a constraint) are fine.
- **Commit and push only when asked.** Never force-push without asking. `main` and `dev` in the fork are
  ff-only mirrors of upstream: never commit there. The upstream push URL is disabled on purpose.
- **The user installs firmware and changes ODU settings themselves.** You only build branches and explain.
- **Fleet data stays local.** `performance_data*.csv` exports are not ours to publish. Only aggregate
  numbers may leave the machine (commit messages, issue drafts).
- **Home Assistant: read-only.** The HA token lives in the local Claude config. Never print it. No SSH into
  HA without permission.
- **Language.** The user writes to you in English. Since v0.58 commit messages, code comments in the fork
  commits and upstream texts are in **Dutch**, following upstream convention. Keep that.
- **Evidence first.** The user sends debug recordings and expects a precise, timestamped explanation
  (which reason code, which unit, which number tipped it) before any change.

---

## 2. The installation

| Aspect | Value |
|---|---|
| Heat pump | Quatt **Duo V1.5** (two outdoor units, HP1 upstream of HP2 in series), hybrid without boiler heating |
| Controller | Heatpump Controller Q (HCQ), hardware 1.2 (batch 1), WiFi, firmware topology `duo` |
| Emission | Floor heating, water 22–28 °C, max water 38 °C |
| Flow | Fixed flow setpoint 800 L/h since 2026-11-05 (ΔT mode halved flow in Duo, costing ~3 %) |
| Sources | Room temperature and setpoint from **CIC**; supply water temperature from CIC (PT1000 moved back to the CiC on 2026-11-08); outside temperature from the outdoor unit |
| Strategy | Power House, run extension on (stop margin 0.3, restart cooldown 0.2), min runtime 1800 s, current limit 20 A |
| DHW | Intuis Edel Eau 270 boiler with PV ECO / PV MAX dry contacts driven by the fork (see §5) |
| ODU defrost mode | HP1 mode 0 (adaptive), HP2 mode 4 (Ta−Tevap) since 2026-11-26 |
| v0.63 "Warmte inhalen na ontdooien" | Off, by the user's choice |

The user's installation is number 32 in the fleet exports.

---

## 3. Repository, branches and deploy loop

- Clone: `%USERPROFILE%\ClaudeCode\OpenQuatt`. Remotes: `origin` = `Rickvdt/OpenQuatt` (SSH over port 443),
  `upstream` = `OpenQuatt/OpenQuatt` (fetch only).
- `main` and `dev` = mirrors of upstream. The local copies are far behind (900+ commits); fast-forward them
  before using them.
- **Personal branches** are named after the upstream base: `personal-0NN` = upstream `v0.NN.0` + the fork
  commits, rebased fresh for every upstream release. Older ones are kept for reference
  (`personal-049` … `personal-062`). The old plain `personal` branch is stale. The local `CLAUDE.md`
  still names `personal` as the working branch and ESPHome 2026.10.0: both are outdated, this document wins.
- Parked branches:
  - `personal-058-defrost` (38500d0b, local only): defrost freeze plus an asymmetric single/Duo margin and a
    "stay in Duo" rule. A review found two real bugs: the heat checks compare against the tie-band pick
    instead of the best-fitting pair of the other topology. Fix that before reviving it.
  - `fix/duo-stilstaande-unit`: upstream-form branch of the standby-unit draw (see §5, `fa377f18`).
  - `fix/v1-kaart-onder-35`: upstream PR #928 branch (merged).
- **Update channels** in the HCQ profile are split: `main` = upstream official releases, `dev` = this
  fork's `dev-latest` GitHub release (`openquatt/profiles/heatpump_controller_q.yaml`).
- **Deploy loop:**
  1. Commit to the `personal-0NN` branch and push (when asked).
  2. The user runs Actions → **Dev Build** → *Run workflow* on that branch.
  3. The user installs from the web app with the update channel set to `dev`.
  4. Check the version string in the next recording (column `projectVersionText`, e.g.
     `v0.63.0-dev.29+12a38da`). The suffix is the short commit hash that was built.

---

## 4. Local toolchain and checks (Windows work laptop)

No admin rights; everything is per user. `scripts/dev.py`, `scripts/run_tests.py host` and `npm run *` do
**not** work on this machine. Never claim their result.

| Tool | Where |
|---|---|
| C++ compiler, Node 24, clang-format | uv venv `~/.venvs/openquatt-tools` (ziglang, nodejs-wheel, clang-format pinned by `.clang-format-version`) |
| ESPHome | `uv tool install --python 3.13 esphome==2026.11.1` (pin in `.github/requirements-esphome.txt`). Not in the system Python 3.15. |
| Python | python.org 3.15 as `python` for the pure-Python scripts |

**Host test, by hand** (mirrors `tests/support/cpp.py`):

```sh
~/.venvs/openquatt-tools/Scripts/python.exe -m ziglang c++ -std=c++17 -Wall -Wextra -Werror \
  -Wno-nullability-completeness -I . -I openquatt tests/host/power_house/oq_power_house_dispatch_logic_test.cpp \
  -UNDEBUG -o x.exe && ./x.exe
```

- Add `-DESP_PLATFORM` when a header uses `oq_sources::monotonic_ms()`.
- `power_house_chain_test.cpp` needs generated `.inc` files: call
  `tests/support/firmware_runtime.write_firmware_runtime_methods` from a small script, and replace the
  backslashes in the generated `#line` paths with `/`.

**Before every push:**

```sh
CLANG_FORMAT_BIN=~/.venvs/openquatt-tools/Scripts/clang-format.exe python scripts/cpp_format.py check
python scripts/check_style_consistency.py
python scripts/check_docs_consistency.py
esphome config configs/heatpump_controller_q/duo.yaml      # and single.yaml
"$(uv tool dir)/esphome/Scripts/python.exe" scripts/check_nvs_budget.py configs/heatpump_controller_q/duo.yaml
```

- `esphome config` needs the gitignored web bundles; local placeholders exist in
  `openquatt/web/{css/openquatt-app.css,js/openquatt-app.js}`.
- The Python suite (`tests/python/`) has ~70 compiler-backed tests that error without `CXX`. Always diff the
  failure list against a clean upstream worktree with the same interpreter instead of judging the count.
- Firmware **compilation** only happens in GitHub Actions.

---

## 5. What `personal-063` contains

`git log --reverse v0.63.0..personal-063`. Every commit message explains the field evidence in detail.

| Commit | What | Why / evidence | Upstream status |
|---|---|---|---|
| `be7b61e7` | Intuis Edel Eau DHW support (`oq_intuis_dhw.yaml`: tank probe on the repurposed DS18B20, exclusive PV ECO / PV MAX dry contacts on GPIO43/44) and the **loop guard** (`oq_loop_guard*.{yaml,h}`) | The boiler is a water-source DHW unit. Its circulation could chill the floor loop; the guard runs one compressor at level 1 while it draws heat. Update channel split. | Fork only |
| `094bfe6f` | Loop guard hardening: 5 min back-off after a protection trip; ownership tested against level-1 output | A flapping limiter could restart the compressor repeatedly; the inflated ask capped real heat demand | Fork only |
| `cccc1e9b` | Loop guard 24.8-day `millis()` wrap fix, first host test | Signed compare against a zero deadline | Fork only |
| `4a57e8cf` | Loop guard adapted to Power House in watts (#921) | Demand levels were removed upstream | Fork only |
| `fa377f18` | **Standby draw of the idle Duo unit** in the efficiency comparison (`oq_energy::standby_input_power` = estimator base + the pump's own iPWM-reported power), values in `DispatchTuning::hp1/hp2_standby_w` | The idle unit's pump draws ~31/35/41 W at 600/800/1000 L/h vs ~5 W with both off; single looked cheaper than Duo. Using measured input power instead caused HP1↔HP2 ping-pong (heater terms). | Upstream issue #927 open; PR body drafted, not filed |
| `fdad848a` | **Defrost hold** while a running unit's 4-way valve is reversed (fresh observation) + 3 min tail: no level up, no start/stop, no topology change, no boost; only sheds | 10 Nov 07:21: dispatcher pushed the other unit to 79 Hz, swapped out the defrosting unit, then sat single at 79 Hz for 40 min while heat fell 4.5 → 2.0 kW | Upstream since got its own `DEFROST_HOLD` for owner swaps (PR #942 and later); ours is stricter |
| `768ad0cb` | Adapts upstream test (ce427f8b) to the fork's hold | Upstream lets the peer modulate up during defrost; ours freezes | Fork only |
| `76f0495e` | **Balanced pairs**: `DispatchTuning::balanced_pairs`, `kMaxPairSpread`=1; only when both units are the same variant | User request, like the CiC (frost). Model preferred 67+30 Hz; balanced costs ≤ ~1 % by the model | Fork only |
| `8090751a` | **Duo shortfall + single cap**: a short Duo first tries the best pair; with balanced pairs no single above `kBalancedSingleMaxLevel`=5 while a balanced pair meets the request | After balanced pairs the dispatcher fell back to single at level 8–9. Measured 26 Nov ~0 °C: 2+3 COP 3.81, 0+8 3.53, 9+0 3.31 | Fork only |
| `2471dcf3` | Compressor holds don't lift the single cap (`ignore_holds`); a held running pair stays (`hold_active`) | 28 Nov 11:38: HP1 held at 4 → HP2 alone at 90 Hz, COP 3.1 vs 3.9 | Fork only |
| `ef4a49f9` | Align with v0.62 `retain_running_topology` (2 % gate, only with water source Local — inactive here because the source is CIC); shortfall rule gated on `balanced_pairs` to satisfy upstream `test_duo_daily_demand_profile` | Rebase | Fork only |
| `2af0c27c` | v0.63 "Warmte inhalen na ontdooien" (`ph_defrost_recovery_enabled`, default off) skips `DEFROST_HOLD`, respects balanced pairs and the single cap | Rebase | Fork only |
| `12a38dab` | **Refit of the V1/V1.5 25/30 °C COP rows** on the fleet export 6 Oct – 30 Nov | See §7 | Upstream has the v0.58 rows (#928); refit not proposed yet |
| `18437a8d` | **Oil-return hold** for owner swaps regardless of `heat_ok` + `test_oil_return_holds_the_running_unit` | See §6.4 | Upstream candidate, draft after field confirmation |

Reason codes: upstream v0.63 took code 16 for `DEFROST_RECOVERY`, so the fork's `LOOP_GUARD` is 17.

---

## 6. Power House: how the dispatcher really behaves

Main files: `openquatt/includes/control/oq_power_house_dispatch_logic.h` (`decide_dispatch`, pure, host
tested), `oq_power_house_runtime.h` (feeds it), `oq_power_house_run_extension_logic.h`,
`openquatt/includes/performance/oq_water_performance.h` (`CandidateModel`), `hp_perf_map.h` (V1/V1.5 map).

### 6.1 Decision structure

- Candidates are pairs `(hp1_level, hp2_level)`, 0–10 each (frequency tables, e.g. V1.5
  `0,30,39,49,55,61,67,72,79,85,90` Hz). Each candidate gets modelled heat and electricity.
- Reasons you will see in recordings (`duoOptimizerReason` / `requestReason`): `keep_current`, `better_heat`,
  `runtime_lead`, `defrost_hold`, `oil_return_hold`, `hold_active`, `defrost_recovery`, `loop_guard`.
- `heat_ok`: the current choice meets the request within the keep margin (≤ 90 W). `owner_swap`: the running
  single unit changes. `topology_change`: single ↔ Duo.
- Holds are evaluated as tails: `kDefrostHoldMs` 3 min after the valve returns, `kOilReturnHoldMs` 120 s
  after the oil-return flag clears.

### 6.2 The model uses the measured frequency

`CandidateModel` fills `hz[hp][level] = feedback[hp].frequency(level, nominal)`. `Snapshot::frequency`
returns the **measured** `actual_hz` when the requested level equals the current command. Any time the ODU
runs its own frequency (oil return, protection), the running unit is modelled at that frequency. Example
4 Dec: HP1 at 45 Hz on a 39 Hz command looks like it over-delivers, so `heat_ok` fails.

### 6.3 Run extension

When `base_requested_w < minimum_viable_w`, the run extension raises the request to a floor
(`phRunExtensionFloorPower`). The floor is the modelled minimum of the running configuration, so it
**follows the inflated estimate too** during an oil return (4 Dec 11:14: 2.30 → 2.82 kW).

### 6.4 Oil return (the current work)

- The ODU periodically runs an oil return: failure text `Compressor oil return` in `hpXFailures`, the
  frequency jumps (30 → 44–58 Hz) for about 1.5 min.
- Upstream holds topology changes and owner swaps during the oil return + 120 s, **but only if `heat_ok`**:
  `heat_ok && (topology_change || owner_swap) && tail_active(oil_return, ...)`.
- Because of §6.2 and §6.3, `heat_ok` fails exactly during an oil return, so `better_heat` hands the load to
  the other unit and stops the oil-returning unit mid-cycle.
- Seen three times: 2 Dec 13:21 (HP2→HP1, run-extension floor 2.85 kW), 4 Dec 07:10 (HP1→HP2, measured
  45 Hz), 4 Dec 11:14 (HP2→HP1, on build `12a38da`, floor 2.30 → 2.82 kW).
- **Fix `18437a8d`:**
  ```cpp
  const bool oil_hold =
      (owner_swap || (heat_ok && topology_change)) && tail_active(state.oil_return, in.now_ms, kOilReturnHoldMs);
  ```
  Owner swaps are always held, like after a defrost. Adding a second unit for a real shortfall still needs
  `heat_ok` to be held back. The host test fails on the old line and passes with the fix.
- **Verify on the device:** a recording with an oil return should show `oil_return_hold` through the whole
  oil return + ~2 min, and the running unit's applied level must not drop to 0. Also watch whether the rising
  run-extension floor starts the second unit briefly (allowed by design; it would show as a short Duo, not a
  swap).
- **Upstream proposal (draft only):** one-line change mirroring the defrost hold, no fork dependency. The test
  needs adapting to upstream's fixtures (no balanced pairs). Mention the alternative: model the
  oil-returning unit at its commanded Hz instead of the measured Hz.

### 6.5 CIC dropout (open, not fixed)

- 2 Dec 11:17: three failed CIC polls → `feed_ok` false (`components/openquatt_cic/OpenQuattCIC.cpp`).
  CIC room temperature and setpoint go empty at once. CIC inputs get **no hold**: `select_direct` in
  `oq_input_source_logic.h` holds only `Source::HA` inputs (`oq_selected_input_stale_hold_s` = 300 s).
- Effect: Power House stops; the cold restart picks the other unit via `runtime_lead`.
- Possible fix: give CIC inputs the same 300 s hold. Not discussed with the user yet; still the same in
  v0.64.

### 6.6 Earlier dispatcher findings that shaped the fork

- 150 W topology margin and tie-band flapping: in closed-loop simulations a request wobbling ±15 W flipped
  Duo pairs inside the tie band, and Duo was left with only `keep_margin`: up to 26 topology changes per hour.
  The parked `personal-058-defrost` branch addresses this (with the known bugs).
- Upstream `dbf464e7` upshifts a single that is still settling instead of starting Duo. It ignores efficiency;
  watch it as a cause of sticky high-Hz singles.

---

## 7. V1/V1.5 performance map

### 7.1 The finding

- Quatt's map (`hp_perf_map.h`) had supply rows from 35 °C only, so every prediction for 22–28 °C water
  used 35 °C values. Heat was fine (−1…−7 %), electricity was **overestimated** 16–38 % (most at 30 Hz).
  The dispatcher therefore thought Duo cost ~100 W more than single, when Duo 30+30 was 70–80 W cheaper.
- Measured on this installation: Duo 30+30 COP 5.19–5.23 vs single 55 Hz 4.81–4.92 at 3.5 kW, 4–6 °C.
- Upstream **#928 (merged 2026-11-08, in v0.58.0)** added COP rows at 25 and 30 °C fitted on fleet data, with
  the rule COP25 ≥ COP30 ≥ COP35 per cell. ≥35 °C rows and heat are bit-identical to Quatt's map.
- `12a38dab` refits those rows on the 6 Oct – 30 Nov export (110k steady blocks below 35 °C, 69
  installations, 3,269 blocks below 0 °C). Extra rule: from 79 Hz up the COP does not rise with frequency.
  Out-of-fold cell error 1.49 → 1.38 %, worst cell 5.74 → 3.65 %, frost 85–90 Hz in firmware −5.4 → −2.2 %.

### 7.2 Findings not fixed

- At water ≥35 °C the map is 6–12 % too cheap at −3…6 °C outside. **Not humidity**: flat across KNMI De Bilt
  dew-point bins. The user said: later.
- 49–67 Hz is +4–8 % too cheap, including in the native ≥35 °C region: a base-map frequency slope issue,
  larger on V1.5.
- V2: heat and electricity both below its model at low Hz (likely ΔT sensor offsets). Goes as a report to
  the V2 model maintainer, not as a fix from us.
- The fleet export excludes defrost minutes.

### 7.3 The pipeline: `%USERPROFILE%\ClaudeCode\oq-perfmap`

Its `README.md` has the steps. In short:

- `tools/build_predictors.sh` builds the firmware predictors per git ref; `prep.py` turns a fleet CSV into
  steady 10-minute blocks (`data/blocks.pkl`); `fit.py` fits and reports.
- `row25_ctrl.py` is the controlled row refit used for `12a38dab` (prior = current rows, λ=100, μ=300, rules
  applied inside every CV fold). `tools/set_rows.py` writes the rows into `hp_perf_map.h`.
- `replay.py` + `tools/build_replay*.sh` replay the dispatcher on the user's own nights; `annual*.py` estimate
  the season effect (new map ≈ −2.7 % electricity, + standby term ≈ −3.2 %).
- `tools/fetch_ha_5min.py` pulls 5-minute HA statistics read-only (HA keeps ~10 days).
- Validation is always by whole installations (8 folds). Electricity is the target; heat (flow × ΔT) is too
  noisy at low power.
- Fleet exports: `%USERPROFILE%\ClaudeCode\performance_data*.csv` (local only).

### 7.4 Winter refit (next)

The user wants the cold cells re-evaluated with a Dec/Jan export (~2026-12-18 onward): rerun `prep.py` on the
new export, then `row25_ctrl.py`, compare out-of-fold, and only then touch the table. No temporary code in
the meantime.

---

## 8. ODU defrost knowledge

- Register P276, set per unit in the web app (Instellingen buitenunit → Ontdooien). Status:
  `GET http://<controller>/openquatt/odu-defrost/hpN/status`. V1.5 options 0 (adaptive), 1, 3 (trend), 4
  (Ta−Tevap); V2 defaults to 4.
- Mode 0 readback: start threshold −3.0 °C coil, 180 s confirmation, min runtime 300 s, exit at coil 17 °C
  (alt 25 °C), max 480 s.
- Inferred rule (24 Nov, −0.8…+2.1 °C): ~45 min compressor runtime since the last defrost, then defrost as
  soon as the coil is ≤ about −3 °C. Interval ~47.5 min while the coil stays below that.
- At ~1.5 °C outside the coil sat near −1.6 °C at 30 Hz and −2.5 °C at 39 Hz (no defrost for 3 h), but
  −3.8…−5 °C from 49 Hz up. So keeping a unit at ≤ 39 Hz around 0–3 °C avoids its defrosts.
- The ODU defrost flag comes 5–6 min before the valve flips with no heat loss. The valve phase lasts
  2–3 min and takes 400–600 kJ from the water (4–5 % of the heat).
- OpenQuatt cannot change the ODU's own defrost logic.

---

## 9. Reading debug recordings

The user exports `openquatt-debug-recording-<UTC>.oqdebug.json` from the device (10 s interval, rolling, up
to ~6 h).

- Format `device-psram-delta-json-v1`: `columns` (names, 0-based), `initial` = full first row as
  `[col, value]` pairs, `samples` = `[t_offset_s, [[col, value], ...]]` deltas. Carry values forward.
- Column 20 `timeNowHhmm` is local time; finer timestamps come from `recording.started_at_ms` + offset.

| Col | Field | Col | Field |
|---|---|---|---|
| 14 | projectVersionText (check the hash!) | 107 | requestReason |
| 26 | outsideTempSelected | 110 | strategyRequestedPower |
| 27 / 28 | roomTemp / roomSetpoint | 130 / 131 | phouseHouse / phouseReq |
| 42 / 57 | hp1 / hp2 compressor level | 134 | duoOptimizerReason |
| 43 / 58 | hp1 / hp2 Hz | 208 / 209 | hp1 requested / applied level |
| 45 / 60, 46 / 61 | hp1 / hp2 power input, heat | 211 / 212 | hp2 requested / applied level |
| 48 / 63 | hp1 / hp2 evaporator coil temp | 253 / 254 | hp1 / hp2 4-way valve |
| 54 / 69 | hp1 / hp2 defrost flag | 257–260 | run extension status / base / floor / state |
| 55 / 70 | hp1 / hp2 failures (incl. "Compressor oil return") | 297 / 298 | cicJsonFeedOk / cicLastSuccessAge |

Column indices shift between firmware versions: always look them up by name in `columns`.

Recipe for "why did it switch": find the sample where 209/212 change, read 134 and 107 a few samples before,
then 55/70 (oil return), 253/254 (valve), 259 (floor) and 297 (CIC feed).

---

## 10. Field log (chronological)

| Date | Build | Event | Outcome |
|---|---|---|---|
| 2026-11-04 | personal-057 | Map overestimates electricity below 35 °C | Rows + standby work, #928 |
| 2026-11-08/09 | personal-058 | Duo 30+30 at 3.4–3.7 kW 97–100 % of the time, COP 5.2 | Map fix confirmed |
| 2026-11-10 07:21 | v0.58 | Defrost: peer to 79 Hz, swap, 40 min single at 79 Hz | `fdad848a` defrost hold |
| 2026-11-24 | personal-058 | Defrost interval analysis | §8 |
| 2026-11-26 | personal-061 | Single at level 8–9 after balanced pairs | `8090751a` |
| 2026-11-28 11:38 | personal-061 | HP1 held at 4 → HP2 alone 90 Hz | `2471dcf3` |
| 2026-12-02 | personal-063 installed | — | — |
| 2026-12-02 11:17 | v0.62 fork | CIC dropout → stop → `runtime_lead` restart on other unit | Open (§6.5) |
| 2026-12-02 13:21 | v0.62 fork | HP2 oil return + run-extension floor → swap to HP1 | `18437a8d` |
| 2026-12-04 07:10 | `12a38da` | HP1 oil return, measured 45 Hz → swap to HP2 | `18437a8d` |
| 2026-12-04 11:14 | `12a38da` | HP2 oil return → swap to HP1 (fix not yet pushed) | Pushed `18437a8d`, awaiting confirmation |

---

## 11. Upstream relations

| Item | State |
|---|---|
| PR #895 ΔT flow control as a third flow mode | Merged 2026-10-31 |
| PR #928 V1 map rows at 25 and 30 °C | Merged 2026-11-08 (v0.58.0) |
| PR #942 compressor feedback for single/Duo (not ours; we reviewed with field data) | Merged 2026-11-18 |
| Issue #927 idle-unit pump power in single/Duo choice | Open. Branch `fix/duo-stilstaande-unit` has the upstream form |
| Oil-return hold | Candidate, after field confirmation, draft only |
| ≥35 °C map finding, V2 report, defrost telemetry request, freeze/defrost findings summary (Dutch draft) | Drafts existed in a session scratchpad, never filed. Reconstruct from §6–§8 if the user asks. |

---

## 12. Open work, in suggested order

1. **Confirm `18437a8d` on the device.** The version hash must be `18437a8` or a later `personal-063` commit. Look for an oil return in a
   recording (they happen every few hours at 5–9 °C). Then, if the user asks, draft the upstream issue/PR.
2. **Rebase onto v0.64.0** as `personal-064` when the user wants it. The merge is conflict-free, but check
   semantic overlap with upstream "Voeg enkelvoudig bedrijf toe aan Duo-installaties" (#1040, user-selectable
   single-unit Duo mode) and #968 "Houd Duo-terugregeling op één unit waar mogelijk". Run the full host
   suite, `esphome config`, the NVS budget and both consistency checks, then let the user run Dev Build.
3. **Winter refit** of the map rows (§7.4) with a new fleet export.
4. Optional, discuss first: CIC input hold (§6.5); stop the run-extension floor from following the
   oil-return estimate (§6.3); model the oil-returning unit at its commanded Hz.
5. Parked: ≥35 °C map finding, V2 report, `personal-058-defrost` margin rule (fix its two bugs first).

---

## 13. Home Assistant side

- The Intuis DHW planner, executor and boost live **only in HA** (dashboard `control-openquatt`, view
  `heatpump-boiler`). Full description: `docs/intuis-ha-control-logic.md` in this branch.
- HA is reached through the `ha-mcp` MCP server (pinned via `uv tool install`, upgrades manual). It may be
  unreachable from the work laptop; `oq-perfmap/tools/fetch_ha_5min.py` talks to the websocket directly.
- HA long-term 5-minute statistics are kept ~10 days; hourly statistics of the Quatt integration go back to
  2025-02-10 (used for the annual estimate).

---

## 14. Pitfalls we hit

- **Unpushed commit, old build.** The user built `12a38da` believing it held the fix. Always confirm
  `origin/<branch>` has the commit and check the version hash in the next recording.
- Xtensa `l32r: literal target out of range` in the Duo build on v0.62: fixed upstream in v0.63
  (`-mtext-section-literals` via the `openquatt_duo_build` component). ESPHome 2026.11 drops build flags other
  than `-D`/`-W` for ESP-IDF, so profile flags do nothing.
- `sizeof(DispatchInput) <= 560` and `sizeof(CandidateModel) <= 560` are guarded: new per-unit values go in
  `DispatchTuning`.
- The 4-way valve binary sensor keeps its last state when a unit drops off; use the fresh observation
  (`oq_defrost::duo_staging_observation`).
- Windows: generated `#line` paths with backslashes break the chain test; long paths in external component
  checkouts need `core.longpaths` (process-scoped `GIT_CONFIG_*` env vars, not global config).
- Heat readings at 30 Hz run 6–8 % low (ΔT sensor offset): compare electricity, not COP, when judging small
  differences.
