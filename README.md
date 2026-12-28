# OHQS Home Electrification, HVAC & Water Heater Upgrade Planner

[![Validate Planner](https://github.com/instabids/ohqs-home-energy-upgrade-planner/actions/workflows/ci.yml/badge.svg)](https://github.com/instabids/ohqs-home-energy-upgrade-planner/actions/workflows/ci.yml)
[![Deploy GitHub Pages](https://github.com/instabids/ohqs-home-energy-upgrade-planner/actions/workflows/pages.yml/badge.svg)](https://instabids.github.io/ohqs-home-energy-upgrade-planner/)

> **Live Planner:** [instabids.github.io/ohqs-home-energy-upgrade-planner](https://instabids.github.io/ohqs-home-energy-upgrade-planner/)

A zero-dependency, zero-cookie, 100% client-side **Home Electrification, HVAC & Water Heater Scope + Permit Readiness Planner** pairing deterministic pure-math residential load sizing with **Open Home Quote Standard (OHQS) `v1.17.0`**.

## What It Combines

1. **Deterministic Pure-Math Residential Sizing (Zero Invented Prices or Rebate Dollars):**
   - **Heat Pump / HVAC Load:** Preliminary BTU/hr, cooling tonnage, and next nominal half-ton equipment step (parity with InstaBids' 11-language calculator math).
   - **Water Heater / Heat-Pump Water Heater Demand:** Simultaneous peak GPM and recommended storage-tank First Hour Rating (FHR in gallons).
   - **Electrical Service Panel Load & Headroom:** General connected VA, NEC demand-factored general VA, total demand VA, estimated service amperage at 240V, and headroom comparison against existing 100A / 150A / 200A / 400A service capacity.
2. **Bundled OHQS `v1.17.0` Trade Scope & `.gov` Permit Readiness:**
   - All **95 published OHQS `v1.17.0` residential trade packs** (including **93 full 5-module packs**) with quick-select buttons for `hvac.replacement`, `water_heater.replacement`, `electrical_panel.replacement`, `residential_solar.installation`, and `insulation.replacement`.
   - All **77 published municipal `.gov` permit overlays across 45 U.S. states + Washington, D.C. (`63` cities)** with submittal checklists, technical rules, official `.gov` links, SHA-256 capture digests, and verbatim informational disclaimers.
3. **Offline Packet Exports:** Print / Save as PDF (`@media print`), download Markdown (`.md`), or download structured JSON (`.json`) directly in the browser with zero cookies, zero browser storage, and zero external requests.

## Product Boundaries & Safety

- **Zero invented prices or rebate dollars:** Computes physical heating/cooling loads, hot-water demand, electrical service amperage, written scope checklists, and `.gov` permit submittals only — never invents equipment quotes or incentive dollar estimates.
- **DOM-safe & privacy-first:** Pure vanilla HTML/CSS/JS with zero `innerHTML`, zero `localStorage`/`sessionStorage`/cookies, and zero external runtime scripts.

## Canonical References on `instabids.ai`

- **Live Calculator Directory (229 calculators):** [instabids.ai/us/calculators](https://instabids.ai/us/calculators)
- **Contractor Bid-Sheet Builder:** [instabids.ai/us/scope-checklists/contractor-bid-sheet-builder](https://instabids.ai/us/scope-checklists/contractor-bid-sheet-builder)
- **U.S. Building Permits Hub:** [instabids.ai/us/building-permits](https://instabids.ai/us/building-permits)
- **InstaBids Home:** [instabids.ai](https://instabids.ai)

> InstaBids is an AI-run marketplace for homeowners and property managers: describe a home job once, by chat or through your own AI assistant, add photos, and contractors bid in writing on the same scope, compared apples to apples, with no phone calls or home visits before you pick. Homeowners anywhere in the US can post a job; once you send it, InstaBids finds contractors to bid on it.

## Local Preview & Validation

```bash
python3 tests/validate_energy_planner.py
python3 -m http.server 8080 --directory site
```

## License

- Application code & validation tests: [MIT License](LICENSE) — © 2026 InstaBids Labs, Inc.
- Bundled OHQS `v1.17.0` public snapshots (`site/*.json`): [CC BY 4.0](DATA-LICENSE.md)
