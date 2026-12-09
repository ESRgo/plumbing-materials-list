---
type: concept
status: evergreen
created: 2026-12-08
updated: 2026-12-08
tags:
  - type/concept
  - topic/hangers
  - topic/supports
  - standard/ipc
  - standard/upc
---

# Pipe Hangers, Supports, Sleeves & Protection Hardware (IPC-UPC)

Hangers, sleeves, and nail plates rarely exceed 3–5% of a project's material cost, yet missing or incompatible hangers cause failed rough-in inspections, noisy water hammer, sagging DWV traps, and galvanic pipe leaks.

## Common Plumbing Hanger Types & Material Compatibility

| Hanger / Support Type | Best Pipe Material | Typical Size Range | Key Spec / Material Rule |
| :--- | :--- | :---: | :--- |
| **Copper-Plated / Epoxy-Coated Clevis or Split-Ring** | Copper K, L, M | 1/2" – 4" | **NEVER hang bare copper on bare galvanized steel**—galvanic corrosion eats straight through the copper/steel contact point |
| **Plastic J-Hooks / Talon Clamps / Bend Supports** | PEX, CPVC, PVC DWV | 1/2" – 4" | Allows thermal sliding without abrading polymer pipe; use rigid **bend supports** on PEX 90° turns into stubs |
| **Galvanized Clevis Hanger + 3/8" or 1/2" Threaded Rod** | Cast Iron, PVC/ABS DWV, Steel Gas | 1-1/2" – 12" | Standard commercial overhead support; add **isolation felt/plastic liner** if used with copper |
| **Riser Clamps (Floor-Level)** | Cast Iron, Copper, PVC vertical stacks | 1-1/2" – 10" | Supports vertical stack weight at each floor penetration (copper-plated for copper risers) |
| **Sway Bracing / Restraint Clamps (No-Hub)** | Cast Iron ≥ 5" (and change of direction) | 2" – 12" | CISPI/IPC requires **restraint at changes of direction and dead ends** on large hubless cast iron to prevent blow-apart under head pressure |
| **Strut Channel (Unistrut) + Cushion Clamps** | Parallel copper / PEX / gas racks | 1/2" – 4" | Clean mechanical-room runs; rubber cushion isolates metal contact and damps vibration |

## Pipe Protection, Penetration & Thermal Hardware (Do Not Forget on BOM!)

1. **Nail Plates / Stud Guards (16-gauge min steel):** Required wherever pipe passes within **1-1/2 inches** (IPC) / **1 inch** (UPC) of the framing face—order by the box (100+ count per residential house).
2. **Pipe Sleeves (Foundation / Concrete Slab / Masonry):** Any pipe penetrating concrete or masonry must pass through a **protective sleeve** (2 pipe sizes larger than the carrier pipe, e.g., Sch 40 PVC sleeve or foam wrap) to prevent lime corrosion and structural shear.
3. **Firestop Sealants & Intumescent Collars:** Required at all fire-rated floor/wall penetrations—verify **CPVC-compatible** (FBC System Compatible) firestop caulk when penetrating with CPVC!
4. **Acoustic / Isolation Inserts (Mickey Mouse / Sioux Chief Isolators):** Plastic grommets placed inside wood/metal stud holes so copper and PEX don't tick or rub during hot-water expansion.
5. **Pipe Insulation (Elastomeric / Fiberglass):** Specify exact **ID matching CTS vs IPS** and wall thickness (`1/2"` vs `1"` per IECC energy code) for hot water lines, recirculation loops, and unconditioned spaces.

## Hanger Compatibility Decision Flow

```mermaid
flowchart TD
    A["Select Pipe Support Hardware"] --> B{"Carrier Pipe Material?"}
    B -->|"Copper"| C["Copper-Plated, Epoxy-Coated,<br/>Plastic J-Hook, or Cushion Clamp<br/>(NO bare steel contact!)"]
    B -->|"PEX / CPVC"| D["Plastic J-Hooks, Talons, or<br/>Wide Smooth Clevis (Allows Expansion)<br/>Check CPVC chemical compatibility!"]
    B -->|"PVC / ABS DWV"| E["Plastic J-Hooks or Galvanized Clevis<br/>Max 4 ft Horizontal Spacing"]
    B -->|"No-Hub Cast Iron"| F["Heavy Clevis Hangers at Every Joint<br/>(Max 5 ft) + Sway Restraints"]
```

> [!danger] Critical Hanger Traps
> 1. **Galvanized Strap on Copper Pipe:** Wrapping perforated galvanized plumber's tape directly around copper creates a galvanic cell and sharp metal edge that saws into the copper as it expands. Use **copper-plated strap** or **plastic/felt-lined hangers**.
> 2. **Tightly Clamping PEX or CPVC:** Thermoplastics expand dramatically when heated (**PEX expands ~1.1 in per 100 ft per 10°F ΔT**; **CPVC ~0.4 in**). Clamps must allow axial movement—never drive metal staples tight across PEX!
> 3. **Missing Cast Iron Hangers Near Hubs:** No-hub cast iron must be supported **within 18 inches of every coupling/joint** and at every change of direction.

---

## Active Recall Self-Check

> [!question]- Q1: What is the maximum horizontal hanger spacing under IPC for **1/2"–1" copper**, **PEX**, **PVC/ABS DWV**, and **No-Hub Cast Iron**?
> - **Copper (≤ 1-1/4"):** **6 ft** (10 ft for ≥ 1-1/2")
> - **PEX:** **32 in** (horizontal)
> - **PVC / ABS DWV:** **4 ft**
> - **No-Hub Cast Iron:** **Every other joint / max 5 ft** (and within 18" of each joint/change of direction)

> [!question]- Q2: Why must bare steel or galvanized hangers never directly touch copper tubing?
> Direct contact between dissimilar metals (copper and zinc/steel) in the presence of condensation causes **galvanic corrosion** and mechanical chafing during thermal expansion. Always use **copper-plated, epoxy-coated, plastic, or rubber-cushioned** supports.

> [!question]- Q3: How large must a protective pipe sleeve be when a plumbing line penetrates a concrete foundation wall?
> Typically **two pipe sizes larger** than the pipe passing through it, sealed annularly with waterproof caulk/link-seal (never mortar directly against bare copper or plastic pipe).

---

## Related
- [[Valves, Trim, Hangers & Consumables MOC]]
- [[DWV & Underground Piping Materials MOC]]
- [[Standards, Pressure Ratings, Hanger Spacing & Consumable Quick Reference (IPC, UPC, ASTM, NSF)]]
- [[Lab 04 - Consumables, Dielectric Transition & Hanger Compatibility Inspection]]
