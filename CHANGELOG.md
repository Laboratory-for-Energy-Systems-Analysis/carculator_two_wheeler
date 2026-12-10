# Changelog

Notable user-facing changes to `carculator_two_wheeler`. The entry below is prepared for release;
it has not yet been published. Older entries, where present, retain their original record.

## [Unreleased]

- Require `carculator_utils>=1.3.8`, including export extras and conda. Battery
  `energy_storage["origin"]` now selects electricity throughout its upstream
  supply chain; the existing default `"CN"` changes LCA results. Select
  `"source"` to preserve the previous geographic supplies. Vehicle-use electricity
  remains independent. See the shared [battery electricity guide](https://github.com/Laboratory-for-Energy-Systems-Analysis/carculator_utils/blob/master/docs/battery_supply.rst).

- Document optional calendar-year lifecycle schedules and impacts, including
  annual bicycle/motorcycle maintenance, two-year electric-scooter maintenance,
  battery timing, charger boundaries and family-specific disposal treatment.

## [0.1.1] - 2026-10-11

### Migration to ecoinvent 3.12

- Use IEA PVPS 2026 photovoltaic production mixes through the shared background: country-specific coefficients and generation-weighted GLO/EU27 aggregates replace the fixed Swiss solar proxy. An explicit legacy option remains; exports require matching premise PV suppliers.
- Use the coordinated `carculator_utils 1.3.7` background with premise 2.5.4 and ecoinvent 3.12 cutoff. The foreground matrix, activity index and all 57 LCIA coefficient matrices were rebuilt together. Recalculate saved LCA results; results from the previous background are not directly interchangeable.
- Rename explicit battery chemistry selections and chemistry-specific custom parameter names from `NMC-523` to `NMC-532`. The new inventory uses the actual 5:3:2 Ni:Mn:Co chemistry. Existing engineering and price assumptions carry forward; this is not an alias for the former inventory.
- Inventory exports now default to ecoinvent 3.12. Match exported suppliers against the documented compatible background. Ecoinvent 3.9/3.10 remain explicit legacy targets, but suppliers without verified older links raise an error; requesting an older version does not convert the new background automatically.
- Brightpath supplies Brightway Excel, SimaPro CSV and foreground openLCA JSON-LD exports. Select one sample before export; all selected years are retained. Brightway requires background matching, and openLCA requires provider and elementary-flow mapping before calculation. SimaPro uses Latin-1 and retains unsupported noise quantities in audit comments.
- Python support remains `>=3.12,<3.13` with NumPy `>=1.26.4,<2`. Install matching family versions and rebuild saved models/arrays when applying the corrected inputs, costs or inventory accounting described below.

### Other changes

- Review the documentation against current code, explain units and assumptions
  in plain English, and add validation bar charts with sources and explicit
  limits. Correct outdated descriptions of exports, repeated runs and scientific
  accounting; preserve dated historical results as such.


- Resolve overlapping bundled parameter records into disjoint scopes while preserving every effective static value and uncertainty distribution. Archive original records in `data/overlap_resolution_provenance.json`; regenerate old seeded arrays after this record cleanup.

- Remove duplicated separate dismantling from petrol scooters and motorcycles; their exact production supplier already includes disposal. Retain mass-scaled electric dismantling and verify exports.

- Use a single dry-mass-scaled complete petrol scooter production proxy, including engine, tank, delivery and disposal. Remove duplicate component and delivery exchanges; retain electric pathways and physical vehicle sizing.

- Populate Human bicycle purchase costs from the ZIV EUR 500 gross 2025 market anchor and document a provisional 2.5% annual maintenance assumption. Keep a constant real-2025-EUR basis across native years.

- Remove import-time global warning suppression and refresh API/documentation contracts; shared sulfur-table reductions use explicit pandas axis arguments.

### Compatibility and installation

- Require Python 3.12 (`>=3.12,<3.13`); older Python environments must be recreated.
- Use NumPy `>=1.26.4,<2` through the shared runtime.
- Require the stable `carculator_utils>=1.3.7` release, including its Brightpath runtime dependency.
- Build wheels and source distributions from centralized `pyproject.toml` metadata.
- Keep core model/LCIA calculations independent of Brightway projects and imports. Export writers now come through Brightpath; `excel` remains a compatibility alias and `brightway` selects the legacy stack (`bw2io<0.9`, `bw2data<4`, `bw2calc<2`).
- Align documentation versions with the package version and provide complete documentation-build dependencies.

### Model and inventory changes

- Replace the NMC-523 option with NMC-532 for the ecoinvent 3.12 background refresh. Update explicit chemistry selections and custom parameter names; engineering priors retain their previous numerical values.
- Use the matching shared premise 2.5.4 / ecoinvent 3.12 coefficient bundle; exports default to 3.12 and reject unverified older supplier links.

- Honor explicit complete-vehicle purchase quotes without double counting component costs; qualify retail/component evidence and unresolved common-price-year assumptions.

- Make repeated `set_all()` calls rebuild from retained inputs, with stable costs/energy and retained PHEV components. Preserve explicit input edits and selected sample prices; see the shared repeat-run guide.

- Restore omitted combustion-engine production by purchasing engine and remaining mechanical powertrain masses together through the existing kilogram-based proxy. Verify the combined mass budget across all six petrol classes, retain BEV mechanical-component purchases, and check completed LCIA and Brightway/SimaPro exports. Physical model outputs are unchanged; see [engine accounting and proxy limitations](docs/validity.rst#engine-inventory-accounting).
- Match glider production, petrol maintenance and scooter/motorcycle dismantling to exact vehicle identities. Correct swapped amounts in mixed-size/powertrain inventories and exports; verify equal LCIA across individual, combined and reordered selections, including multiple years and named samples. Preserve physical model outputs and supplier/scaling assumptions; see [inventory alignment](docs/validity.rst#inventory-vehicle-alignment).
- Bill BEVs from grid electricity consumption, including charger losses. Preserve fuel-mode costs and model-specific cost units; verify costs against completed inventory purchases. See [charging cost accounting](docs/validity.rst#charging-cost-accounting).
- Make projected costs reproducible with `stochastic(n, seed=...)`, retaining factors across sample/year selections and serialization without using NumPy's global RNG. Keep deterministic static/sensitivity factors and explicit battery prices. `stochastic(1)` now also samples cost factors; regenerate old stochastic cost results.
- Correct year/sample alignment in automatic component-cost projections. Multi-year sensitivity references now match static prices and costs; sampled factors remain attached to their samples across years. Preserve existing price curves, explicit battery prices and physical/inventory outputs.
- Preserve explicit generic and selected-chemistry battery prices through cost adjustment, including scoped zero and per-sample constructor inputs. Verify completed purchase and replacement costs and unchanged default pricing; see [usage](docs/usage.rst#battery-unit-costs).
- Add native 2025 inputs and explicit component-efficiency priors with consistent temporal extensions.
- Apply corrected shared stored-energy, terminal DC and charging boundaries, and mask unavailable configurations consistently.
- Honor custom parameter dictionaries and files, preserve caller-owned arrays, and bound per-cell sizing iterations.
- Correct year-based cost annualization, zero-rate handling and discounted component replacement.
- Add input, mass-balance, labelled-sample, financial and completed model/LCIA regressions.
- Inherit scoped battery overrides, fuel blend accounting, pollutant translation and non-mutating multi-year exports from the shared release.

### Inventory export

- Inherit Brightpath (`>=1.0.0a6,<1.1`, v1 alpha API) writers for Brightway Excel, SimaPro CSV and foreground-only openLCA JSON-LD from `carculator_utils`; document examples and return values in the [export guide](docs/inventory_export.rst).
- Default to ecoinvent 3.12 cut-off; older 3.9/3.10 targets reject suppliers without verified links. Retain one selected sample per export, every selected year and unchanged source inventories/impacts. Brightway importers still require background matching and writing.
- Document the SimaPro Latin-1 layout and identifier changes, warnings for omitted custom noise flows, and openLCA provider/elementary-flow mapping required before calculation. Remove obsolete presamples and uncertainty-export claims.

### Documentation and verification

- Add current installation and executable 2025 quick-start examples, migration notes and a release checklist.
- Record calibration scope, measurement boundaries and numerical consistency separately from empirical validation.
- Verify built wheels and sdist-built wheels, packaged resource hashes, installed tests with export extras and offline core-only model/LCIA smoke runs.

### Petrol efficiency correction (2026-10-08)

- Restore the historical efficiency trajectory for five petrol moped/scooter/motorcycle classes, replacing the defective 0.5–2% inputs. Use 18% in 2020, the linear midpoint 18.3665% in 2025, and 18.7331% in 2030; retain triangular ±25% relative uncertainty. Other inputs are unchanged.
- Record all original affected records and the historical Git source. The numerical assumption in the originally cited Cox–Mutel paper remains unverified; this is a provisional engineering prior, not a new empirical calibration.
- Reduce the default 2025 11–35 kW motorcycle result from 103.69 to 5.646 L/100 km. Add six manufacturer screening observations, completed inventory/fuel/CO2 checks and annual checks. Substantial unmatched residuals remain; see [evidence and limitations](docs/petrol_efficiency.rst).

### Bicycle cost correction (2026-10-08)

- Replace the negative glider-cost intercept for the three BEV bicycle classes with a positive mass-proportional prior: EUR 500 for a reference 12 kg mechanical bicycle, divided by the existing 1.2 reference markup. The price proxy comes from ZIV's 2025 German bicycle market report; transfer to e-bike gliders remains an engineering assumption.
- Apply the coefficients across all native years, retain relative slope uncertainty and preserve other vehicle scopes. Keep motor/battery costs separate; no cost clipping is added.
- Correct the default 2025 `Bicycle <25` purchase cost from −EUR 188.98 to EUR 1,250.49 and total cost from −EUR 0.01499/km to EUR 0.09621/km. The original strict expected failure now passes as a normal regression, with additional uncertainty and discounted-cash-flow checks.
- Verify unchanged mass, energy and LCIA results in completed before/after runs. Record the remaining roughly 51% difference from the German average complete e-bike price; this is not a whole-vehicle market calibration.

### Small-vehicle cost correction (2026-10-08)

- Replace negative glider fits for BEV kick-scooters, petrol mopeds and both small-scooter powertrains with positive scoped priors. Use an Oxelo mechanical-scooter mass/price proxy and frozen reference residuals based on Mash, NIU and Piaggio prices; document source dates, excluded fees and unmatched vehicle specifications.
- Keep battery/motor costs separate, preserve relative slope uncertainty and carry the coefficients consistently across native years. These are provisional assumptions, not independent validation of ownership costs.
- Verify positive costs, discounted cash flows and component-price sensitivity. Complete 24 before/after inventory/LCIA cases and 104 annual cases; physical outputs, inventory matrices and LCIA remain unchanged.
- Keep the unexplained BEV heat-pump charge visible and exclude it from residual calibration pending a separate correction. See [small-vehicle costs](docs/small_vehicle_costs.rst).

### Heat-pump default correction (2026-10-08)

- Remove the inherited EUR 300 cabin heat-pump charge from every BEV two-wheeler default across all native years. Use deterministic zero, including stochastic input sampling; keep explicit user values in the existing purchase-cost calculation.
- Verify a EUR 300 purchase reduction without markup, correct annualization, and unchanged remaining model outputs, inventory matrices and LCIA in 54 completed before/after cases across all nine available BEV sizes and 2020/2025/2030.
- Preserve glider priors and charger assumptions. Default 2025 purchase costs now include EUR 374.26 for the kick-scooter, EUR 950.49 for Bicycle <25 and EUR 1,999.00 for Scooter <4kW. Earlier audit tables remain historical; see [heat-pump costs](docs/heat_pump_costs.rst).

### Kick-scooter charger cost correction (2026-10-08)

- Replace the shared BEV charger price only for the electric kick-scooter with a EUR 70 mode and EUR 40-100 triangular engineering range, informed by NIU replacement-retail listings. Document the undated/current-price proxy, unmatched equipment and distinction from OEM costs.
- Carry the same prior across native years, preserve explicit overrides and leave glider priors, other vehicle classes and physical charger/inventory assumptions unchanged.
- Reduce the 2025 kick-scooter purchase result from EUR 374.26 to EUR 279.91. Verify completed costs at uncertainty endpoints, cost annualization, 24 before/after inventory/LCIA cases with three control classes, and 26 annual runs. See [charger evidence and limitations](docs/kick_scooter_charger_costs.rst).

### BEV sizing correction (2026-10-08)

- Converge range-driven battery capacity, vehicle mass and energy demand together, with bounded per-cell checks. The 2025 small scooter now needs 5.594 kWh for a 200 km target, instead of the inconsistent 5.373 kWh result.
- Preserve range/capacity/mass precedence and scoped overrides. Apply consumption overrides after building the energy trace, propagate fixed curb mass through component sizing, and align labelled samples.
- Test four chemistries, 2020/2025/2030 and all available BEV sizes, including independent mass/energy balances, fresh capacity-constrained runs and completed battery/electricity inventory coefficients. Default outputs remain unchanged across all size/powertrain combinations in those three years. See [battery sizing](docs/bev_sizing.rst); this is a physical-consistency repair, not empirical recalibration.

### Battery replacement correction (2026-10-08)

- Remove the mandatory one-replacement minimum for two-wheelers. Allow zero when lifetime throughput fits within the first battery life; retain fractional allocation and the existing cap of three replacements.
- Preserve the initial battery, sizing, energy use and purchase costs. Propagate the corrected factor through replacement costs, battery supply, disposal and LCIA. All nine available BEV sizes have zero replacements with default 2020/2025/2030 inputs.
- Verify 27 paired before/after default cases and completed zero/fractional/multiple/capped replacement scenarios. The 2025 kick-scooter battery supply falls from 3.2 to 1.6 kg and total modelled cost from EUR 0.20450 to EUR 0.17331/vkm. Earlier audit tables retain their historical results. See [replacement accounting](docs/battery_replacements.rst).
- Keep the deliberate minimum-one-replacement bus assumption unchanged and documented in `carculator_bus`.

### Known limitations

- Negative glider costs in the repaired bicycle and small-vehicle scopes are resolved, but charger costs for other classes, human-only bicycle inputs, complete e-bike costs and currency-year consistency still require review. See [bicycle costs](docs/bicycle_costs.rst) and [small-vehicle costs](docs/small_vehicle_costs.rst).
- Manufacturer comparisons do not establish new empirical two-wheeler calibration.

See [validation](docs/validity.rst) and [release preparation](RELEASING.md) for scope and verification instructions.
