---
type: concept
status: evergreen
created: 2026-12-08
updated: 2026-12-08
tags:
  - type/concept
  - topic/dwv
  - material/pvc
  - material/abs
  - material/cast-iron
  - standard/astm-d2665
  - standard/astm-a888
---

# DWV Piping Materials — PVC, ABS & No-Hub Cast Iron (ASTM D2665, D2661, A888)

Drain-Waste-Vent (DWV) material selection balances **chemical/temperature resistance**, **acoustic quietness**, **fire/plenum ratings**, **burial crush strength**, and **local code acceptance**. Every DWV pipe on a Bill of Materials uses **Iron Pipe Size (IPS)** outside diameters (with specific cast-iron OD tolerances handled by transition couplings).

## Core DWV & Underground Sewer Material Matrix

| Material | Standard | Wall / Type | Joining Method | Primary Strengths | Key Code / Field Restrictions |
| :--- | :---: | :--- | :--- | :--- | :--- |
| **Solid-Wall Sch 40 PVC DWV** | ASTM D2665 | Solid wall (white) | Purple primer (F656) + PVC cement (D2564) | Smooth bore, economical, chemical/corrosion resistant, approved for pressure water/air test | Combustible (**banned in return-air plenums** & certain fire-rated commercial buildings); noisy vertical stacks |
| **Cellular-Core PVC DWV** | ASTM F891 | Foam-core Sch 40 (white) | Purple primer + PVC cement | Lighter weight, slightly lower cost | **Restricted by many AHJs** for underground, commercial, or air-pressure testing; lower impact strength |
| **ABS DWV** | ASTM D2661 (solid) / F628 (foam) | Black thermoplastic | **ABS cement (D2235) — NO primer** | Fast one-step solvent weld; excellent cold-weather impact resistance | Higher thermal expansion; banned in some eastern US/commercial jurisdictions; never use PVC cement |
| **Hubless (No-Hub) Cast Iron** | ASTM A888 / CISPI 301 | Heavy cast iron (black bitumen coated) | Shielded stainless-steel No-Hub couplings (CISPI 310 / ASTM C1540) | **Non-combustible (plenum-safe)**, superior **acoustic quieting**, near-zero thermal expansion, durable | Heavy labor/support requirements; requires proper torque wrench (60–80 in-lb) & sway bracing |
| **Service-Weight Hub & Spigot Cast Iron** | ASTM A74 | Bell & spigot cast iron | Compression neoprene gaskets (ASTM C564) | Underground heavy-load commercial drains & risers | High weight & specialty tooling |
| **SDR-35 / SDR-26 PVC Sewer** | ASTM D3034 | Thin-wall green/white sewer pipe | Gasketed bell or sewer solvent cement | Exterior building sewer mains (past 2–5 ft outside foundation) | **Exterior burial ONLY** — thinner wall than Sch 40, never used inside buildings |

## Crucial DWV Fitting Geometry (What Must Be on the BOM)
Ordering the wrong DWV fitting fails inspection immediately—even when the pipe material is right:
- **Sanitary Tee (San-T):** Permitted **ONLY** on horizontal-to-vertical drain transitions (e.g., trap arm entering a vertical stack) or inverted on vents above flood-level rim. **NEVER on its back or on its side for horizontal drainage.**
- **Wye (45°) + 1/8 Bend (Combo Wye):** Required for **vertical-to-horizontal** transitions and **horizontal-to-horizontal** drain junctions.
- **Long-Sweep 90° vs Short-Turn (Vent) 90°:** Vertical-to-horizontal and horizontal-to-horizontal turns require **long-sweep 90s** (or two 45s). Tight **vent 90s** are only allowed on dry vents above the flood-level rim (or horizontal-to-vertical drain drops).
- **Cleanouts (CO):** Schedule full-size cleanout tees with **countersunk brass or raised-head ABS/PVC plugs** at the base of every stack, every 100 ft of horizontal run, and cumulative direction changes > 135°.

```mermaid
flowchart TD
    A["DWV Material Selection"] --> B{"Commercial Plenum or<br/>Non-Combustible Construction?"}
    B -->|"Yes"| C["No-Hub Cast Iron (ASTM A888)<br/>+ Heavy-Duty 4-Band Shielded Couplings"]
    B -->|"No"| D{"Acoustic Sensitivity<br/>(Multi-Story Vertical Stacks)?"}
    D -->|"Yes"| C
    D -->|"No"| E{"Local Regional Standard?"}
    E -->|"PVC Region"| F["Solid-Wall Sch 40 PVC (ASTM D2665)<br/>+ Purple Primer & PVC Cement"]
    E -->|"ABS Region"| G["Sch 40 ABS (ASTM D2661)<br/>+ Black/Yellow ABS Cement (No Primer)"]
```

> [!danger] Critical DWV Material Traps
> 1. **Unshielded Rubber Couplings Aboveground:** Plain rubber Fernco couplings without a full 300-series stainless steel shear band are **prohibited aboveground** by IPC/UPC—always specify **shielded transition couplings** (e.g., Proflex, Mission, Husky SD 4000).
> 2. **PVC-to-ABS Solvent Gluing:** Most jurisdictions prohibit gluing PVC to ABS with "transition cement" inside buildings (especially UPC); use a **shielded mechanical transition coupling** instead.
> 3. **Cast Iron Torque:** Always specify a **calibrated 60 in-lb (standard 2-band) or 80 in-lb (heavy-duty 4-band) no-hub T-handle torque wrench** on the job tool list.

---

## Active Recall Self-Check

> [!question]- Q1: Why is No-Hub Cast Iron (ASTM A888) specified on commercial risers and return-air plenums instead of Schedule 40 PVC?
> Cast iron is **non-combustible** (meets flame-spread/smoke-developed plenum ratings where PVC/ABS are prohibited), provides dramatically better **sound attenuation**, and has minimal thermal expansion.

> [!question]- Q2: When is a **Sanitary Tee** prohibited in a DWV layout, and what fitting replaces it on the BOM?
> A Sanitary Tee is prohibited on **vertical-to-horizontal** and **horizontal-to-horizontal** drainage connections. Replace it with a **Wye + 45° (Combo Wye)**.

> [!question]- Q3: What distinguishes a standard aboveground DWV transition coupling from an unshielded underground rubber coupling?
> An aboveground coupling must have a **full-wrap stainless steel shear shield** (e.g., ASTM C1460 / C1540) to prevent joint sag and misalignment; unshielded rubber couplings are only permitted buried underground with full soil bedding support.

---

## Related
- [[DWV & Underground Piping Materials MOC]]
- [[Pipe Joining Systems, Fittings & Transitions (Solder, Press, Expansion, Solvent)]]
- [[Plumbing Consumables - Solder, Flux, Primers, Cements & Sealants]]
- [[Master Plumbing Materials Selection Cheat Sheet]]
- [[Lab 02 - Residential Bathroom Group Material Takeoff (MTO) & BOM Build]]
