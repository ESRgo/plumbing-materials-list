---
type: workflow
created: 2026-12-08
updated: 2026-12-08
tags:
  - type/workflow
  - learning/method
---

# Learning Workflow

This vault follows a five-stage loop engineered for field-ready plumbing materials, specification, and takeoff mastery: **Capture → Distill → Takeoff & Audit → Link → Recall**.

## 1. Capture (`01_INBOX/`)
- Every new note lands in `01_INBOX/` automatically.
- Do not polish during capture—dump an unfamiliar ASTM/NSF stencil, a forgotten trim-out item, a supply-house part number, or an inspector's material rejection into [[_Inbox]] or a quick note.

## 2. Distill (`03_CONCEPTS/`)
- Turn raw captures into **one atomic idea per note** using `07_TEMPLATES/Concept Note`.
- Apply the **Feynman Technique**: if you cannot explain *why* Type M copper is prohibited underground, *why* F1960 expansion PEX rings require PEX-a, *why* PVC and ABS cannot be joined with standard solvent cement, or *why* dielectric isolation matters between copper and galvanized steel without checking a chart, you have found a gap.
- Track maturity in YAML frontmatter:
  - `status: seedling` — rough first draft
  - `status: budding` — verified against IPC / UPC / ASTM / NSF / manufacturer cut sheets, linked to a MOC
  - `status: evergreen` — explained cleanly, verified through real takeoffs/inspections and active recall

## 3. Takeoff & Audit (`05_FIELD_LABS/`)
- Material lists cannot be mastered by reading catalogs alone.
- Pair every concept note with physical inspection or a real Bill of Materials drill using `07_TEMPLATES/Field Lab`, document manufacturer cut sheets with `07_TEMPLATES/Material Spec Sheet`, and build phase-based job lists with `07_TEMPLATES/Materials Takeoff & BOM`.

## 4. Link (`02_MOCS/`)
- Connect every new note to:
  - At least **one** Map of Content (`02_MOCS/`).
  - At least **two** related concept, reference, or field lab notes.
- Open **Graph View** weekly to catch orphan notes and strengthen cross-links between piping, fittings, valves, consumables, and takeoffs.

## 5. Active Recall & Spaced Repetition
- Every concept note ends with an **Active Recall Self-Check** inside collapsed callouts (`> [!question]-`).
- Test yourself at expanding intervals: **Day 1 → Day 3 → Day 7 → Day 21 → Day 60**.
- Track weak spots and missed BOM items in `06_DAILY/` and `07_TEMPLATES/Weekly Review`.

---

## Related
- [[Home]]
- [[Learning Queue MOC]]
