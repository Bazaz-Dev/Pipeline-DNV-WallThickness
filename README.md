<div align="center">
  <img src="brand.svg" width="76" alt="Mahdi Bazaz - personal brand" />
</div>

<h1 align="center">Pipeline-DNV-WallThickness</h1>

<p align="center"><em>Submarine pipeline wall-thickness calculation sheets based on DNV-ST-F101 (2021)</em></p>

---

Four interactive Excel calculation sheets for submarine pipeline wall-thickness design, built on
**DNV-ST-F101 (2021)** - *Submarine Pipeline Systems*. Each folder contains one self-contained HTML
page with its workbook **embedded live from Microsoft OneDrive**: the sheets open and calculate
directly in the browser, so **no Excel installation is needed** - only an internet connection.

## What is in the folders

| Folder | Design check | Workbook | HTML page |
| --- | --- | --- | --- |
| `section 5.4.2 Burst Pressure` | Pressure containment (burst) - wall thickness vs. internal pressure | Rev 1.1 &middot; 2026-12-29 | `dnv-st-f101-5.4.2-burst-pressure.html` |
| `section 5.4.4 system collapse` | Collapse under external pressure (deep water / evacuated line) | Rev 1.2 &middot; 2026-12-26 | `dnv-st-f101-5.4.4-system-collapse.html` |
| `section 5.4.5 Propagation buckling` | Whether a local buckle would run along the pipeline (arrestor need) | Rev 1.1 &middot; 2026-12-30 | `dnv-st-f101-5.4.5-propagation-buckling.html` |
| `section 5.4.6 combined loading` | Combined pressure, axial force and bending (load control) | Rev 1.5 &middot; 2026-12-30 | `dnv-st-f101-5.4.6-combined-loading.html` |

## About the code

DNV-ST-F101 *Submarine Pipeline Systems* is DNV's standard for the design, construction and
testing of submarine oil &amp; gas pipelines (successor to DNV-OS-F101). It is a limit-state code
in LRFD format: characteristic pipe resistances are compared with design loads through partial
safety factors accounting for material, load type and safety class. The sheets in this project
implement selected wall-thickness checks from **Section 5.4** of the 2021 edition. The exact
DNV-ST-F101 formula applied at each step is written inside every workbook, next to the
calculation it drives.

## Using the sheets

- Open the HTML page of the check you need - the workbook opens inside the page (internet required).
- **Yellow cells are the only inputs**; every other cell is calculated - do not edit them.
- **SI units only** - all inputs and all results.
- The Excel files are not stored in this repository; they are served embedded via OneDrive.
  None of the workbooks uses macros or VBA.

## Repository structure

```
Pipeline-DNV-WallThickness/
├── README.md
├── brand.svg
├── prompt.md                        (internal - generation prompt, optional to publish)
├── section 5.4.2 Burst Pressure/
│   └── dnv-st-f101-5.4.2-burst-pressure.html
├── section 5.4.4 system collapse/
│   └── dnv-st-f101-5.4.4-system-collapse.html
├── section 5.4.5 Propagation buckling/
│   └── dnv-st-f101-5.4.5-propagation-buckling.html
└── section 5.4.6 combined loading/
    └── dnv-st-f101-5.4.6-combined-loading.html
```

## Disclaimer

> **Educational use only - not for industrial use.** These calculation sheets are personal study
> material, provided as-is. Care has been taken in their preparation, but no warranty of any kind
> is given and **Mahdi Bazaz accepts no responsibility for any error** that may exist in the
> sheets, or for any use made of their results. For real projects, use the official DNV-ST-F101
> standard and a qualified design engineer.

## Contact

Mahdi Bazaz - [bazaz.dev@gmail.com](mailto:bazaz.dev@gmail.com)

Independent study aid based on DNV-ST-F101 (2021) - not affiliated with or endorsed by DNV.
