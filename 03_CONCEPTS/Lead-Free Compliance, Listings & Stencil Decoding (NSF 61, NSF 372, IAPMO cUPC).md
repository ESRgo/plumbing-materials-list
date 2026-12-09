---
type: concept
status: evergreen
created: 2026-12-08
updated: 2026-12-08
tags:
  - type/concept
  - topic/listings
  - topic/potable-water
  - standard/nsf-61
  - standard/nsf-372
---

# Lead-Free Compliance, Listings & Stencil Decoding (NSF 61, NSF 372, IAPMO cUPC)

Installing an unlisted valve or a leaded brass fitting on a potable water line is an automatic inspection failure and a federal Safe Drinking Water Act (SDWA) violation. Reading **pipe stencils**, **cast fitting marks**, and **NSF/cUPC certifications** is mandatory during both procurement and receiving.

## Federal Lead-Free Standard (SDWA / Reduction of Lead in Drinking Water Act)

Under US federal law (effective January 4, 2014), every pipe, fitting, valve, solder, and flux contacting **potable water** must meet:
- **≤ 0.25% weighted average lead content** across all wetted surfaces of pipes, fittings, valves, and fixtures.
- **≤ 0.2% lead content** for potable **solder and flux** (standard 50/50 tin-lead solder is strictly illegal on potable water!).

## Key Third-Party Certification Marks to Verify

| Mark / Standard | Issuing Body | What It Certifies | Where You Must See It |
| :--- | :--- | :--- | :--- |
| **NSF/ANSI 61** | NSF / UL / IAPMO / CSA | **Health Effects:** Wetted materials do not leach unsafe chemicals/metals into drinking water | All potable pipe, fittings, valves, PRVs, gaskets, solder, flux, solvent cements, thread sealants |
| **NSF/ANSI 372** | NSF / UL / IAPMO / CSA | **Lead Content:** Independently verified ≤ 0.25% weighted average lead | Brass/bronze valves, PEX brass fittings, copper press fittings, angle stops, faucets, water heaters |
| **NSF-pw** | NSF International | Pipe/fitting certified for **potable water** (meets NSF 14 + NSF 61) | Stenciled along PEX, CPVC, PVC cold-water supply, and potable fittings |
| **NSF-dwv** | NSF International | Certified for **Drain-Waste-Vent** service ONLY (NOT pressurized potable water) | Stenciled along PVC Sch 40 DWV and ABS DWV pipe & fittings |
| **cUPC / UPC** | IAPMO | Complies with Uniform Plumbing Code & Canadian standards; look for **`cUPC-LF`** or **`NSF 372`** for lead-free | Valves, faucets, fixtures, traps, shower valves, couplings |
| **ASSE** | ASSE International | Performance certification for safety/control valves (e.g., **ASSE 1003** PRV, **ASSE 1013** RPZ, **ASSE 1016** shower valve, **ASSE 1017/1070** TMV) | Stamped on valve body nameplate or tag |

## Decoding Markings on the Jobsite

```mermaid
flowchart TD
    A["Inspect Potable Material"] --> B{"Pipe or Tube?"}
    B -->|"Copper"| C["Verify ASTM B88 + Type K/L/M +<br/>Color Stripe (Green/Blue/Red)"]
    B -->|"PEX / CPVC"| D["Verify ASTM F876/D2846 + NSF-pw +<br/>NSF 61 / 372 + Temp/Pressure Rating"]
    A --> E{"Brass Valve or Fitting?"}
    E -->|"Yes"| F{"Cast Mark Present:<br/>LF, NL, AB1953, NSF 372, or White Handle?"}
    F -->|"Yes"| G["Compliant for Potable Water"]
    F -->|"No"| H["STOP: Leaded Brass!<br/>Hydronic/Non-Potable ONLY — Reject"]
```

### Visual Clues for Lead-Free Brass Valves & Fittings
- **Body Stamp:** Look for **`LF`**, **`NL`** (No Lead), **`ZL`** (Zero Lead), **`AB1953`**, or **`NSF 372`** cast directly into the brass body.
- **Handle Color / Tag:** Many major valve makers (Apollo, Watts, Nibco, Webstone) use **white handles**, **blue/green-stamped sleeves**, or a dedicated **lead-free hang tag** to separate potable ball valves from standard yellow-handle leaded hydronic valves.
- **Exemptions (Know Where Leaded Brass Still Exists):** Standard leaded brass is still legally sold for **closed-loop hydronic heating**, **compressed air**, **irrigation (downstream of backflow)**, and **fire protection**—which is why supply houses carry both side-by-side and mix-ups happen constantly!

> [!danger] Critical Procurement Trap: Ordering "3/4 Brass Ball Valve" Without Specifying Lead-Free
> Never write generic descriptions like `"10x 3/4" sweat ball valve"` on a supply order. Always write `"10x 3/4" LF Full-Port Sweat Ball Valve (NSF 61/372)"`. A single leaded valve accidentally installed on a potable manifold forces a tear-out at inspection.

---

## Active Recall Self-Check

> [!question]- Q1: What is the difference between **NSF/ANSI 61** and **NSF/ANSI 372**?
> **NSF/ANSI 61** certifies overall **drinking water health effects** (leaching of all regulated contaminants), while **NSF/ANSI 372** specifically certifies **lead content compliance** (≤ 0.25% weighted average lead on wetted surfaces).

> [!question]- Q2: What is the maximum legal lead content for potable solder and flux, and why is 50/50 solder banned on domestic water?
> Potable solder and flux must contain **≤ 0.2% lead**. Traditional 50/50 solder is **50% lead** and is strictly illegal for drinking water systems (use 95/5 tin-antimony or lead-free silver-bearing solder).

> [!question]- Q3: Why can a supply house legally stock leaded brass ball valves right next to lead-free ball valves?
> Leaded brass remains legal for **non-potable** applications (such as closed-loop hydronic heating, industrial process lines, and compressed air), so plumbers must explicitly specify **LF / NSF 372** on every potable BOM and verify the body stamp at delivery.

---

## Related
- [[Potable Water Piping & Fittings MOC]]
- [[Material Takeoffs, BOMs & Procurement MOC]]
- [[Plumbing Valves, Backflow Preventers & Specialty Trim Hardware]]
- [[Lab 01 - Plumbing Pipe Stencil, Copper Color Code & Lead-Free Listing Audit]]
- [[Lab 03 - Rough-In vs Trim Supply House Order & Receiving Dock Audit]]
