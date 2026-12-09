---
type: concept
status: evergreen
created: 2026-12-08
updated: 2026-12-08
tags:
  - type/concept
  - topic/consumables
  - topic/joining
  - standard/astm-b813
  - standard/astm-f656
---

# Plumbing Consumables — Solder, Flux, Primers, Cements & Sealants

Consumables are the fastest way to blow a crew's labor budget if omitted from a material list—and the fastest way to trigger leaks or failed inspections if mismatched to the pipe polymer or potable-water code.

## Master Consumables Pairing Table

| Category | Standard / Spec | Exact Material Pairing | Critical Field & BOM Rules |
| :--- | :---: | :--- | :--- |
| **Lead-Free Solder** | ASTM B32, NSF 61/372 | Copper K, L, M potable | Specify **95/5 tin-antimony** or **silver-bearing (e.g., Sterling/Bridgit/Safe-Flo)** lead-free wire; **NEVER 50/50** on potable water |
| **Soldering Flux** | **ASTM B813**, NSF 61 | Copper K, L, M | Must be **water-soluble, lead-free** paste; wipe excess exterior flux after soldering to stop green verdigris corrosion |
| **Abrasive Sandcloth & Brushes** | Open-mesh 120-grit | Copper prep | Order 10-yd rolls of waterproof open-mesh sandcloth + ID fitting brushes (`1/2"`, `3/4"`, `1"`) |
| **Purple Primer** | **ASTM F656**, NSF-pw/dwv | **PVC (and two-step CPVC)** | Required by IPC/UPC so inspectors can visually verify primer application; **NEVER use on ABS** |
| **PVC Solvent Cement** | **ASTM D2564** | Schedule 40 / 80 PVC | Match viscosity to diameter: **Regular** (≤ 2"), **Medium** (≤ 6"), **Heavy-Body** (≥ 3"–12"); check expiration date on can bottom! |
| **ABS Solvent Cement** | **ASTM D2235** | Black ABS DWV | Black or yellow; **applied directly WITHOUT primer** (primer softens ABS excessively) |
| **CPVC Solvent Cement** | **ASTM F493**, NSF-pw | CTS CPVC (ASTM D2846) | **Yellow one-step** (e.g., FlowGuard Gold) or **Orange/Gold two-step**; check cure time vs water temperature before pressure testing |
| **PTFE Tape & Thread Sealant (Pipe Dope)** | UL / NSF 61 (potable) / CSA (gas) | Tapered NPT metal threads (`MIP/FIP`) | **White/Pink/Blue** PTFE for potable water; **Yellow (thick)** PTFE + gas-rated dope for natural/LP gas; confirm **plastic-safe** dope if touching PVC/CPVC/ABS |
| **Silicone Caulk & Plumber's Putty** | Stain-free / 100% RTV | Finish trim (faucets, lavs, toilets) | Use **100% silicone** (clear/white) on natural stone/marble/cultured marble—oil-based plumber's putty stains porous stone! |
| **Test Caps, Plugs & Gauges** | Knock-out / Test ball | Rough-in DWV & pressure tests | Order **DWV test caps** (glue-on knock-out caps or reusable mechanical gripper plugs), **0–100 psi / 0–200 psi water test gauge**, and **0–15 psi / 0–30 psi gas air-test gauge** |

## Consumable Burn-Rate Estimating Rules (Quick BOM Math)
Keep crews from running dry mid-week using proven field rules of thumb:
- **PVC/ABS Cement & Primer:** ~1 quart of cement + 1 quart of primer per **300–400 joints of 2" pipe** (or ~**100–150 joints of 4" pipe**). Always order **1:1 primer-to-cement** volume for PVC!
- **Lead-Free Solder:** ~1 lb spool of 1/8" wire yields roughly **100–120 joints of 3/4" copper** (or ~150–180 joints of 1/2"). Pair **1 jar (4–8 oz) ASTM B813 flux** per 2–3 lbs of solder.
- **PTFE Tape & Dope:** Minimum 1 roll high-density PTFE + 1 half-pint brush-top dope per truck/crew per week on rough-in or trim.
- **Fuel Gas Cylinders:** Stock **MAPP/Pro (propylene)** cylinders (hotter flame than standard blue propane) for 3/4"–2" copper sweating.

```mermaid
flowchart LR
    A["Plastic Pipe Joint?"] --> B{"Pipe Material?"}
    B -->|"PVC (White)"| C["Purple Primer (ASTM F656)<br/>+ PVC Cement (ASTM D2564)"]
    B -->|"ABS (Black)"| D["NO Primer!<br/>ABS Cement ONLY (ASTM D2235)"]
    B -->|"CPVC (Cream/Tan)"| E["CPVC Cement (ASTM F493)<br/>(Verify 1-step vs 2-step w/ AHJ)"]
```

> [!danger] Critical Consumable Failure Traps
> 1. **Expired / Gelled Solvent Cement:** Solvent cement evaporates its volatile ketones once opened; thick, stringy, or expired cement creates a weak "cold weld" that blows off during hydrotest. Always check the **date stamp on the bottom of the can**.
> 2. **Petroleum Pipe Dope on Plastic Threads:** Standard oil-based thread dopes chemically attack ABS, PVC, and CPVC, causing stress cracks. Always verify **"Safe for Plastic / CPVC / ABS"** and **NSF 61** on the label.
> 3. **Using "All-Purpose" Cement Where Prohibited:** Many inspectors reject universal "All-Purpose PVC/ABS/CPVC" cement on commercial or residential rough-ins—always stock dedicated **PVC**, **ABS**, and **CPVC** cans.

---

## Active Recall Self-Check

> [!question]- Q1: Why is **Purple Primer (ASTM F656)** used on PVC DWV joints, and why must it NEVER be used on ABS?
> Purple primer chemically softens the dense PVC surface for proper solvent fusion and leaves a visible stain for inspectors; ABS dissolves far faster, so primer overly softens and weakens ABS joints (**ABS cement ASTM D2235 is applied directly without primer**).

> [!question]- Q2: What two certifications must appear on soldering flux and solder ordered for domestic potable water lines?
> **ASTM B813** (water-soluble, non-aggressive flux) and **NSF/ANSI 61 & 372** (lead-free ≤ 0.2% lead content).

> [!question]- Q3: Why can traditional plumber's putty ruin a finish trim installation on a granite or marble vanity?
> Traditional oil-based plumber's putty bleeds petroleum oil into porous natural stone, leaving permanent dark grease halos. Specify **stain-free putty** or **100% neutral-cure silicone** on trim lists for stone surfaces.

---

## Related
- [[Valves, Trim, Hangers & Consumables MOC]]
- [[Pipe Joining Systems, Fittings & Transitions (Solder, Press, Expansion, Solvent)]]
- [[Standards, Pressure Ratings, Hanger Spacing & Consumable Quick Reference (IPC, UPC, ASTM, NSF)]]
- [[Lab 04 - Consumables, Dielectric Transition & Hanger Compatibility Inspection]]
