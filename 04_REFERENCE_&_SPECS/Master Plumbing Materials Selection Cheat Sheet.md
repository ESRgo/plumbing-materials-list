---
type: reference
status: evergreen
created: 2026-12-08
updated: 2026-12-08
tags:
  - type/reference
  - topic/piping
  - domain/materials
---

# Master Plumbing Materials Selection Cheat Sheet

Side-by-side field reference for choosing pipe materials across **potable water**, **DWV**, **underground sewer**, and **fuel gas** systems when building a Bill of Materials (BOM).

## 1. Potable Water Supply Piping Matrix

| Material | ASTM / NSF Spec | OD System | Joining Method | Max Rating (Typical) | Best Use Case | Primary Trap / Limit |
| :--- | :---: | :---: | :--- | :---: | :--- | :--- |
| **Type K Copper (Green)** | ASTM B88 | CTS | Sweat, Braze, Press, Flare | ~400+ psi (varies w/ size) | Underground water service, under-slab soft coils, commercial mains | Highest cost; acidic/high-velocity erosion |
| **Type L Copper (Blue)** | ASTM B88 | CTS | Sweat, Press | ~300+ psi | Commercial & residential interior mains, risers, WH manifolds | Requires dielectric isolation from steel; theft risk on jobsite |
| **Type M Copper (Red)** | ASTM B88 | CTS | Sweat (check press cut sheet) | ~200+ psi | Aboveground residential branches (where AHJ permits) | **Banned underground** & in many commercial specs; fastest pinhole risk |
| **PEX-a (Engel)** | ASTM F876 / F877, NSF-pw | CTS | **F1960 Expansion**, F1807/F2159 Crimp, F2098 Clamp | 160 psi @ 73°F / 100 psi @ 180°F | Residential/multifamily distribution, tight sweeps, freeze-prone areas | **UV degrades pipe**; keep ≥ 18" from gas WH flue; specify **`5306`** for recirc |
| **PEX-b (Silane)** | ASTM F876 / F877, NSF-pw | CTS | F1807/F2159 Crimp, F2098 Clamp | 160 psi @ 73°F / 100 psi @ 180°F | Value-engineered residential/commercial potable distribution | Stiffer than PEX-a; do NOT use F1960 expansion unless specifically listed |
| **CTS CPVC (SDR 11)** | ASTM D2846, NSF-pw | CTS | CPVC Solvent Cement (ASTM F493) | 400 psi @ 73°F / 100 psi @ 180°F | Rigid corrosion-proof domestic distribution | Brittle with age/cold; **severe chemical incompatibility (ESC)** with oil/foam/wire |
| **HDPE / PE Water Service** | AWWA C901 / ASTM D2737 | CTS or IPS | Compression pack-joint w/ SS insert stiffener | 200–250 psi (cold only) | Underground exterior water service (meter to foundation) | **Cold water exterior ONLY**; always include **stainless insert stiffeners** on BOM! |

---

## 2. DWV & Underground Sewer Piping Matrix

| Material | Governing Spec | OD System | Joining Method | Best Use Case | Primary Trap / Limit |
| :--- | :---: | :---: | :--- | :--- | :--- |
| **Solid-Wall Sch 40 PVC** | ASTM D2665, NSF-dwv | IPS | Purple primer (F656) + PVC cement (D2564) | Residential & light-commercial under-slab and aboveground DWV | **Combustible** (banned in return-air plenums); loud vertical drops |
| **Cellular-Core PVC** | ASTM F891 | IPS | Purple primer + PVC cement | Residential DWV *only where explicitly permitted by AHJ* | Often banned underground, commercially, or for air-pressure testing |
| **Sch 40 ABS DWV** | ASTM D2661 (solid) / F628 | IPS | **ABS cement (D2235) — NO primer** | Cold-climate & western US residential DWV | Higher thermal expansion; do NOT use PVC cement or primer |
| **No-Hub Cast Iron** | ASTM A888 / CISPI 301 | CI | Shielded SS No-Hub couplings (CISPI 310 / C1540) | Commercial buildings, return-air plenums, quiet multi-story risers | Heavy; needs 60/80 in-lb torque wrench & sway bracing on ≥ 5" |
| **SDR-35 / SDR-26 PVC** | ASTM D3034 | Sewer OD | Gasketed bell or sewer solvent cement | Exterior gravity building sewer (outside foundation) | **Exterior burial ONLY** — requires proper gravel bedding; not Sch 40 |
| **Copper Type DWV (Yellow)** | ASTM B306 | CTS | Lead-free solder / shielded CI-to-Cu couplings | Commercial specialty risers, high-temp condensate/drain lines | Non-pressurized DWV only; different OD than IPS PVC/CI |

---

## 3. Fuel Gas & Condensate Piping Quick Summary (Often Bundled in Plumbing BOMs)

| System | Common Approved Materials | Governing Standard | Key BOM Hardware & Notes |
| :--- | :--- | :---: | :--- |
| **Fuel Gas (Natural / LP)** | **Sch 40 Black Steel** (ASTM A53), **CSST** (ANSI LC 1 — yellow/black arc-resistant), **PE Gas Pipe** (ASTM D2513 underground only) | IFGC / NFPA 54 | Malleable iron 150# black fittings (NO cast-iron gas fittings!), **yellow gas PTFE + gas dope**, sediment trap (drip leg) at each appliance, CSA shutoff valve, **bonding clamp (#6 AWG)** for CSST, anodized steel risers for underground PE |
| **HVAC / Tankless Condensate** | Sch 40 PVC (3/4"), CPVC (if high-temp), neutralizer kit for condensing gas appliances | IPC / IMC | Acidic condensing flue condensate **corrodes cast iron & copper**—add a **calcite/limestone condensate neutralizer** on high-efficiency tankless/boiler BOMs! |

---

## Related
- [[Home]]
- [[Phase-by-Phase Plumbing Materials List (Underground, Rough-In, Top-Out & Trim)]]
- [[Standards, Pressure Ratings, Hanger Spacing & Consumable Quick Reference (IPC, UPC, ASTM, NSF)]]
- [[Copper Water Tube - Types K, L, M & DWV (ASTM B88, B306)]]
- [[PEX & CPVC Potable Water Piping (ASTM F876, F877, D2846)]]
- [[DWV Piping Materials - PVC, ABS & No-Hub Cast Iron (ASTM D2665, D2661, A888)]]
