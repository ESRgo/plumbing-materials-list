---
type: concept
status: evergreen
created: 2026-12-08
updated: 2026-12-08
tags:
  - type/concept
  - topic/potable-water
  - material/copper
  - standard/astm-b88
---

# Copper Water Tube — Types K, L, M & DWV (ASTM B88, B306)

Copper water tube is manufactured to **Copper Tube Size (CTS)** dimensions, where the **actual Outside Diameter (OD)** is always **1/8 inch larger than the nominal size** (e.g., 1/2" CTS = 0.625" OD; 3/4" CTS = 0.875" OD; 1" CTS = 1.125" OD). Because OD stays constant across Types K, L, and M, all standard sweat and press fittings fit every type—while **wall thickness** dictates where code permits each grade.

## Copper Tube Types & Ink Color Codes

| Type | Governing Standard | Ink Stripe Color | Wall Thickness (3/4" Nom.) | Temper Forms | Permitted / Typical Application |
| :--- | :---: | :---: | :---: | :--- | :--- |
| **Type K** | ASTM B88 | **Green** | `0.065 in` (Thickest) | Hard drawn (20' sticks) & Soft annealed (60'/100' coils) | Underground water services, under-slab distribution (soft coil with zero buried joints), municipal mains, aggressive water |
| **Type L** | ASTM B88 | **Blue** | `0.045 in` (Medium) | Hard drawn (20' sticks) & Soft annealed coils | **Primary workhorse** for commercial & residential interior potable water, risers, water heater manifolds, and (where permitted) underground |
| **Type M** | ASTM B88 | **Red** | `0.032 in` (Thin) | Hard drawn (20' sticks) ONLY | Aboveground residential interior potable water and hydronic heating (where permitted by local AHJ) |
| **Type DWV** | ASTM B306 | **Yellow** | `0.042 in` (1-1/4"+) | Hard drawn (20' sticks) | Non-pressurized aboveground sanitary drain, waste, and vent ONLY (**never potable pressurized water**) |

> [!note] Remember the Color Code Mnemonic
> **K = Green** (Grass / Ground — heaviest wall for underground), **L = Blue** (Liquid — standard interior water distribution), **M = Red** (Minimum wall — aboveground residential only), **DWV = Yellow** (Drainage only).

## Selecting Copper Grade on a Material List

```mermaid
flowchart TD
    A["Specify Copper Water Tube"] --> B{"Buried Underground<br/>or Under Slab?"}
    B -->|"Yes"| C["Use Soft Annealed Type K (Green)<br/>Zero buried joints under slab"]
    B -->|"No (Aboveground)"| D{"Commercial, High Velocity,<br/>or Aggressive Water?"}
    D -->|"Yes"| E["Specify Hard-Drawn Type L (Blue)<br/>Standard commercial spec"]
    D -->|"No (Residential Interior)"| F{"Local AHJ Permits Type M?"}
    F -->|"Yes"| G["Type M (Red) Allowed<br/>(Verify press-fit compatibility!)"]
    F -->|"No"| E
```

## Key Material & BOM Rules
- **Lengths & Packaging:** Hard-drawn copper ships in **20-ft sticks** (occasionally 10-ft at retail); soft Type K/L ships in **60-ft or 100-ft coils**. Always order sticks in 20-ft increments on commercial BOMs.
- **Velocity / Erosion Corrosion:** Keep cold water velocity ≤ **8 fps** and hot water (≥ 140°F) ≤ **5 fps** (lower in aggressive/low-pH water) to prevent pinhole erosion-corrosion—especially in thin-walled Type M.
- **Reaming & Deburring:** Unreamed copper cut with a wheel cutter creates internal turbulence eddies that pit straight through Type M or L elbows within a few years.
- **Press-Fit Wall Check:** Confirm the manufacturer's press-fitting cut sheet approves **Type M** in the sizes ordered (some large-diameter press systems or specs require Type L minimum).

> [!danger] Critical Field Trap: Mixing Type M Underground or Using Type DWV on Pressurized Lines
> **Type M (Red)** is prohibited underground under both IPC and UPC, and many commercial specs ban it entirely even aboveground. **Type DWV (Yellow)** is thinner than pressure ratings require and must never appear on a domestic water supply takeoff.

---

## Active Recall Self-Check

> [!question]- Q1: What is the actual outside diameter (OD) of 3/4" nominal Copper Tube Size (CTS) pipe across Types K, L, and M?
> **0.875 inches (7/8")** — CTS outside diameter is always **nominal size + 1/8"**, and remains constant across Types K, L, and M so fittings interchange.

> [!question]- Q2: Which copper stripe colors correspond to Types K, L, M, and DWV, and which type is standard for underground water service?
> **K = Green, L = Blue, M = Red, DWV = Yellow.** **Type K (Green)**—typically soft annealed coil—is the standard choice for underground and under-slab water services.

> [!question]- Q3: Why can unreamed copper pipe fail prematurely even when the right ASTM B88 Type L tube is specified?
> Tube cutters leave an internal burr that triggers high-velocity **turbulence and erosion-corrosion** immediately downstream, causing localized pitting and pinhole leaks (especially on hot-water recirculation loops).

---

## Related
- [[Potable Water Piping & Fittings MOC]]
- [[Pipe Joining Systems, Fittings & Transitions (Solder, Press, Expansion, Solvent)]]
- [[Master Plumbing Materials Selection Cheat Sheet]]
- [[Lab 01 - Plumbing Pipe Stencil, Copper Color Code & Lead-Free Listing Audit]]
