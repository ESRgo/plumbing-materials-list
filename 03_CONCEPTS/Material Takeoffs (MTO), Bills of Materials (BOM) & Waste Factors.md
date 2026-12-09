---
type: concept
status: evergreen
created: 2026-12-08
updated: 2026-12-08
tags:
  - type/concept
  - topic/takeoff
  - topic/bom
  - topic/procurement
---

# Material Takeoffs (MTO), Bills of Materials (BOM) & Waste Factors

A **Material Takeoff (MTO)** measures every linear foot of pipe and every fitting off the drawings; a **Bill of Materials (BOM)** translates those raw counts into **purchasable supply-house SKUs, stick lengths, waste allowances, consumables, and delivery phases**. Master estimators never order an entire job in one flat list—they split orders by construction phase so material matches the site schedule without getting damaged or stolen.

## The 5-Step Plan-to-BOM Workflow

```mermaid
flowchart LR
    A["1. Read Specs &<br/>Fixture Schedule"] --> B["2. Color-Code Plans<br/>by System & Size"]
    B --> C["3. Count Linear Pipe,<br/>Fittings & Assemblies"]
    C --> D["4. Add Hangers,<br/>Consumables & Waste %"]
    D --> E["5. Split BOM by Phase<br/>(UG / Rough / Top / Trim)"]
```

### Step 1: Lock the Spec & Fixture Schedule First
Before measuring a single foot of pipe, check the **Plumbing Notes & Fixture Schedule** for:
- Approved pipe materials by system (e.g., *Type L copper vs PEX-a for water; solid-wall Sch 40 PVC vs No-Hub Cast Iron for DWV*).
- Required valve standards (full-port LF ball valves, ASSE 1003 PRV, ASSE 1017/1070 TMVs).
- Owner-furnished vs contractor-furnished fixtures (don't accidentally bid or omit faucets/tubs!).

### Step 2: Color-Code Drawings by System & Pipe Diameter
Mark plans (on paper highlighters or digital takeoff software) using consistent colors—for example:
- **Blue:** Cold Water (CW) | **Red:** Hot Water (HW) | **Orange:** Hot Recirc (HWR)
- **Green:** Sanitary Drain/Waste | **Purple:** Vent | **Yellow:** Fuel Gas
- Always add **vertical risers & stub-ups** (horizontal plans hide vertical drops! Count every riser floor-to-floor + roof vent termination + trap arm stub-out).

### Step 3: Use Standard Fixture-Assembly Kits (Zero Missed Fittings)
Instead of manually counting every single 90° elbow at 15 identical bathrooms, define repeatable **Assembly Kits** and multiply by fixture count:
- **Water Closet (Toilet) Rough-In Kit:** `1× 3" closet bend (or 4×3), 1× 3" closet flange (w/ knockout or stainless ring), 1× 1/2" stub-out ell, 1× copper/PEX strap, 1× test cap`
- **Lavatory Rough-In Kit:** `1× 1-1/2" san-tee, 1× 1-1/2" trap adapter, 2× 1/2" drop-ear or stub-out ells, 2× nail plates, 2× test plugs`
- **Lavatory Trim Kit:** `2× 1/4-turn angle stops, 2× escutcheons, 2× 20" braided supply lines, 1× 1-1/4" P-trap & wall flange, 1× silicone/putty`

### Step 4: Apply Realistic Waste, Rounding & Contingency Factors

| Material Category | Standard Waste / Contingency | Ordering / Packaging Rule |
| :--- | :---: | :--- |
| **Rigid Pipe (Copper, PVC, ABS, Cast Iron)** | **10% – 15%** | Round **UP** to full stick lengths (`20 ft` for copper/PVC/ABS; `10 ft` for cast iron) |
| **Flexible Pipe (PEX coils, Soft Type K)** | **5% – 10%** | Order in `100 ft` or `300 ft` coils; include slack for sweeps & bends |
| **Common Fittings (90s, 45s, Tees, Couplings)** | **10% – 15%** | Order small fittings (`1/2"`, `3/4"`) by full bag/box counts (e.g., 25 or 50 ct) |
| **PEX Crimp/Expansion Rings** | **15% – 20%** | Cheap insurance; always order by 50/100-pack bags |
| **Hangers, J-Hooks, Stud Guards, Screws** | **15%** | Always round up to full boxes |
| **Major Valves, Fixtures, Water Heaters** | **0% (Exact Count)** | Match fixture schedule 1-to-1; verify lead times 2–4 weeks early |
| **Consumables (Glue, Primer, Solder, Flux, Tape)** | **15% – 20%** | Use burn-rate rules; never let a $12 can of primer stall a $150/hr crew |

### Step 5: Split the BOM Into 4 Delivery Phases
1. **Phase 1 — Underground / Groundwork:** Under-slab DWV, sweeping combos, cleanouts, slab sleeves, underground water service (Type K/PE), bedding gravel, DWV test balls.
2. **Phase 2 — Aboveground Rough-In / Top-Out:** DWV stacks & roof vents (plus roof flashings!), potable water mains & branches, tub/shower rough-in valve bodies, laundry/ice boxes, hangers, nail plates, test caps & pressure gauges.
3. **Phase 3 — Mechanical / Equipment:** Water heater(s), expansion tank, PRV, recirc pump, mixing valve, condensate drains, gas sediment traps & shutoffs.
4. **Phase 4 — Finish / Trim-Out:** Angle stops, escutcheons, braided supplies, P-traps, fixtures, faucets, shower trim kits, wax rings, brass closet bolts, silicone caulk.

> [!warning] The Top 3 BOM Profit Killers
> 1. **Forgetting Vertical Footage:** Measuring only the 2D floor plan misses every 9–12 ft vent stack through the roof, every vertical drop to a fixture, and every crawlspace-to-attic riser.
> 2. **Vague Descriptions on Purchase Orders:** Writing `"3/4 ball valve"` instead of `"3/4" LF Full-Port Press Ball Valve (NSF 61/372)"` guarantees wrong parts on the pallet.
> 3. **Skipping Test & Inspection Hardware:** Test caps, cleanout plugs, roof vent flashings, nail plates, and pressure gauges are mandatory to pass rough-in inspection—always give them a dedicated BOM section.

---

## Active Recall Self-Check

> [!question]- Q1: What is the difference between a **Material Takeoff (MTO)** and a **Bill of Materials (BOM)**?
> An **MTO** is the raw quantity measurement taken from plans (e.g., 142 linear feet of 3/4" copper), whereas a **BOM** converts that into purchasable supply-house order quantities with stick rounding, waste factors, specific part specs, consumables, and delivery phases (e.g., `8 × 20-ft sticks = 160 ft of 3/4" ASTM B88 Type L Hard Copper`).

> [!question]- Q2: Why do estimators group plumbing materials into **Assembly Kits** and **4 Construction Phases**?
> **Assembly Kits** prevent forgetting small repetitive items (like stub-outs, nail plates, or closet bolts) across multiple fixtures; **4 Phases** keep expensive finish trim off the muddy rough-in jobsite and align supply-house deliveries with inspection milestones.

> [!question]- Q3: Why is measuring only horizontal floor plans a major takeoff error?
> Floor plans are 2D projections that hide **vertical risers, fixture stub-ups, floor-to-floor stack heights, and roof vent penetrations**—often 25–40% of total pipe footage on multi-story builds.

---

## Related
- [[Material Takeoffs, BOMs & Procurement MOC]]
- [[Phase-by-Phase Plumbing Materials List (Underground, Rough-In, Top-Out & Trim)]]
- [[Plumbing Valves, Backflow Preventers & Specialty Trim Hardware]]
- [[Lab 02 - Residential Bathroom Group Material Takeoff (MTO) & BOM Build]]
- [[Lab 03 - Rough-In vs Trim Supply House Order & Receiving Dock Audit]]
