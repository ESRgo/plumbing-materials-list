---
type: concept
status: evergreen
created: 2026-12-08
updated: 2026-12-08
tags:
  - type/concept
  - topic/valves
  - topic/trim
  - topic/backflow
---

# Plumbing Valves, Backflow Preventers & Specialty Trim Hardware

Valves and trim represent a disproportionately high share of a plumbing job's dollar cost—and an even higher share of callbacks when mis-specified. A disciplined material list explicitly states **connection type**, **port design**, **lead-free rating**, **ASSE performance standard**, and **finish**.

## Core Plumbing Valves & Required Standards

| Valve / Device | Governing Standard | Connection Types | BOM Specification Rules | Typical Location |
| :--- | :---: | :--- | :--- | :--- |
| **Full-Port Ball Valve** | NSF 61 / 372, MSS SP-110 | Sweat, Press, PEX, Threaded (FIP) | Always specify **Full-Port** (not reduced-port) & **LF**; 600 WOG rating | Main water shutoff, water heater cold inlet, branch/riser isolation |
| **Pressure Reducing Valve (PRV)** | **ASSE 1003** | Double-union, Sweat, Press, Threaded | Mandatory when static supply pressure **> 80 psi**; order with **integral strainer & thermal bypass** (plus a **thermal expansion tank**!) | Immediately downstream of main shutoff |
| **Thermostatic Mixing Valve (TMV)** | **ASSE 1017** (source) / **ASSE 1070** (point-of-use) | Union sweat / press / PEX | **1017** at water heater distribution; **1070** at tubs/whirlpools/commercial lavs for scald protection | Water heater outlet or under-sink/tub access |
| **Pressure-Balance / Thermostatic Shower Valve** | **ASSE 1016** | Sweat, PEX, IPS (universal rough-in body) | **Order Rough-In Valve Body separately from Finish Trim Kit**; verify brand/series match (Moen Posi-Temp, Delta MultiChoice, Kohler Rite-Temp) | Tub/shower rough-in wall |
| **T&P Relief Valve** | ANSI Z21.22 / CSA 4.4 | 3/4" MIP (std residential) | Rated **150 psi / 210°F**; match BTU/hr rating to water heater; include full-size 3/4" discharge pipe to safe termination | Top/side tapping of water heater |
| **Quarter-Turn Angle / Straight Stops** | ASME A112.18.1, NSF 61/372 | 1/2" Sweat, Compression, PEX F1960/F1807 × **3/8" OD Comp** | Always prefer **1/4-turn ball stops** over multi-turn washer stops; match finish (chrome, matte black, brushed nickel) | Lavatories, toilets, kitchen sinks, dishwashers |
| **Backflow Preventers (AVB, PVB, DCVA, RPZ)** | **ASSE 1001, 1011, 1020, 1015, 1013** | Threaded / Flanged / Union | Match **hazard level** (non-health vs high-hazard) and **backpressure vs backsiphonage**; include freezeproof hose bibbs (**ASSE 1019**) | Hose bibbs, irrigation, boilers, commercial domestic mains |
| **Water Hammer Arrester** | **ASSE 1010** | Tee-integrated (PEX/Sweat/Press/Comp) | Required at **fast-closing solenoid valves** (washing machine boxes, ice maker boxes, dishwashers, flushometers) | Laundry box, kitchen sink, commercial flush valves |

## Rough-In Hardware vs Finish Trim Split

```mermaid
flowchart LR
    A["Fixture Schedule"] --> B["ROUGH-IN ORDER<br/>(In-Wall / Before Drywall)"]
    A --> C["FINISH / TRIM ORDER<br/>(Post-Tile & Paint)"]
    B --> B1["Shower rough-in valve bodies<br/>Drop-ear 90s & stub-out ells<br/>Washing machine / ice maker boxes<br/>Closet flange & tub waste/overflow"]
    C --> C1["Angle stops & escutcheons<br/>Braided SS supply lines & P-traps<br/>Faucets, shower trim plates & heads<br/>Wax rings, closet bolts & caulk"]
```

### Specialty Trim Items Commonly Forgotten on BOMs
- **Deep Bell / Split Escutcheons:** Standard shallow escutcheons won't cover thick tile backsplashes or stub-outs slightly off-square—keep deep chrome/finish escutcheons on the trim list.
- **Tubular Traps & Slip-Joint Extensions:** Specify **17-gauge brass** (commercial/exposed) vs **polypropylene (PP)** (residential concealed), plus **1-1/2" × 1-1/4" reducing washers** for lavatory tailpieces and **dishwasher branch tailpieces**.
- **Closet Trim Kit per Toilet:** Wax ring (standard vs extra-thick jumbo/flanged for recessed flanges over new tile), **solid brass** closet bolts (5/16" × 2-1/4" or 3-1/2" — never steel!), bolt caps, 12" braided toilet supply line (`3/8" Comp × 7/8" Ballcock`), and silicone caulk.
- **Dielectric Water Heater Trim:** Never install a PRV or check valve without adding a **pre-charged potable thermal expansion tank (2 gal for ≤ 50 gal WH; 4.5 gal for 75–80 gal WH)** and a **wall-mount expansion tank bracket**!

> [!warning] Check Valve / PRV = Closed System
> Any time a **PRV**, **backflow preventer**, or **check valve** appears on a water supply BOM, the domestic system becomes a **closed system**. Code requires a **potable thermal expansion tank** (charged to match static water pressure) to prevent T&P relief valve weeping and fixture damage.

---

## Active Recall Self-Check

> [!question]- Q1: At what static incoming water pressure do IPC and UPC require a **Pressure Reducing Valve (ASSE 1003)**, and what companion item must immediately be added to the BOM?
> Above **80 psi** static pressure. Adding a PRV creates a closed system, so you must also add a **potable thermal expansion tank** (and mounting bracket/tee) to absorb water heater thermal expansion.

> [!question]- Q2: What is the difference between an **ASSE 1017** and an **ASSE 1070** thermostatic mixing valve?
> **ASSE 1017** is for **source/distribution** mixing at the water heater; **ASSE 1070** is for **point-of-use** scald protection (such as soaking tubs, whirlpools, or public lavatories).

> [!question]- Q3: Why should shower rough-in valve bodies be ordered separately from finish trim kits?
> Valve bodies are installed during rough-in behind drywall/tile, whereas finish trim plates, handles, and showerheads are installed weeks/months later after tile and paint—ordering trim early leads to lost, scratched, or stolen finish hardware.

---

## Related
- [[Valves, Trim, Hangers & Consumables MOC]]
- [[Material Takeoffs, BOMs & Procurement MOC]]
- [[Lead-Free Compliance, Listings & Stencil Decoding (NSF 61, NSF 372, IAPMO cUPC)]]
- [[Phase-by-Phase Plumbing Materials List (Underground, Rough-In, Top-Out & Trim)]]
- [[Lab 03 - Rough-In vs Trim Supply House Order & Receiving Dock Audit]]
