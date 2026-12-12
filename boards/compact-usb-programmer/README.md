<div align="center">

<img src="docs/banner.png" alt="Compact USB Programmer" width="100%"/>

**Compact USB in-circuit programmer, 62 × 30 mm. A 4-layer, ≈ 62 × 30 mm PCB layout with 104 parts and 97 nets, placed and routed in Siemens PADS Professional.**

![layers](https://img.shields.io/badge/layers-4-a855f7?style=for-the-badge)
![parts](https://img.shields.io/badge/parts-104-3b82f6?style=for-the-badge)
![nets routed](https://img.shields.io/badge/nets%20routed-97%2F97-22c55e?style=for-the-badge)
![vias](https://img.shields.io/badge/vias-198-f97316?style=for-the-badge)
![PADS](https://img.shields.io/badge/PADS-Professional-0F4C81?style=for-the-badge)

</div>

---

<img src="docs/screenshots/all.png" alt="PADS Professional screenshot, all layers" width="100%"/>
<sub>Screenshot from PADS Professional with all layers shown.</sub>

## Highlights

- Compact 4-layer board: 104 parts on 62 × 30 mm.
- 1.4 m of traces in 1,390 segments, from 3.9 mil at fine-pitch pins up to 19.7 mil for power.

> **About this board.** This is a layout portfolio piece, placed and routed by me in PADS Professional. The design belongs to its owner and is shared with their permission: screenshots from PADS, images drawn from the board geometry, the numbers behind them, and the full PADS project under [Design files](#design-files). It is part of the [pads-professional-pcb-layouts](https://github.com/Prateek-elec/pads-professional-pcb-layouts) collection.

## Design files

The full PADS Professional project for this board: **[`compact-usb-programmer-pads-project.zip`](design-files/compact-usb-programmer-pads-project.zip)** (2.2 MB).

Unzip it and open `PCB/007.pcb` in PADS Professional Layout (VX.2.12 or newer).

| Folder | What it holds |
|---|---|
| `PCB/Layout/` | Layout database: placement, traces, vias, planes, padstacks, cells |
| `PCB/Logic/` | Netlist and logic database |
| `PCB/Config/` | Design rules, DRC and plane settings |
| `CES/` | Constraint Editor data: net classes and clearances |
| `PCB/Work/` | PADS working copy, needed for the project to open |
| `*.prj` | Project file |

Log files were removed, and machine-specific user and computer names were replaced with neutral ones. The project was test-opened in PADS after cleaning.

Shared with the permission of the design's owner, who keeps all rights to it. You may open and study it, but do not manufacture or sell this board without the owner's permission.

## Screenshots from PADS Professional

These are screenshots of the finished layout, taken in PADS Professional. The image at the top shows all layers together.

<table>
<tr><td align="center" width="50%"><img src="docs/screenshots/L1.png" alt="Top layer"/><br/><sub>Top layer</sub></td><td align="center" width="50%"><img src="docs/screenshots/L2.png" alt="Layer 2"/><br/><sub>Layer 2</sub></td></tr>
<tr><td align="center" width="50%"><img src="docs/screenshots/L3.png" alt="Layer 3"/><br/><sub>Layer 3</sub></td><td align="center" width="50%"><img src="docs/screenshots/bottom.png" alt="Bottom layer"/><br/><sub>Bottom layer</sub></td></tr>
</table>

## At a glance

| | |
|---|---|
| Layers | 4 |
| Size | ≈ 62 × 30 mm (measured from the copper; no final outline drawn) |
| Area | 18.8 cm² |
| Parts | 104 (103 top, 1 bottom) |
| Pins | 381 SMD, 15 through-hole |
| Nets | 97 (97 fully routed) |
| Trace length | 1.45 m in 1,390 segments |
| Vias | 198 |
| Density | 5.52 parts/cm², 21.01 pins/cm², 10.51 vias/cm² |

## Layer stackup

| Layer | Role | Traces | Main direction | Widths | Copper areas |
|---|---|---|---|---|---|
| L1 (top) | Signal | 0.67 m, 1,057 segments | horizontal (38% H / 32% V / 30% 45°) | 3.9–19.7 mil | 1 ground plane, 1 power pour |
| L2 (inner) | Signal | 0.21 m, 67 segments | 45° (27% H / 16% V / 57% 45°) | 19.7–19.7 mil | 1 ground plane |
| L3 (inner) | Signal | 0.12 m, 61 segments | 45° (30% H / 20% V / 51% 45°) | 3.9–19.7 mil | 1 power plane |
| L4 (bottom) | Signal | 0.44 m, 205 segments | horizontal (46% H / 16% V / 38% 45°) | 3.9–19.7 mil | 1 ground plane |

## Routing analysis

<img src="docs/charts.png" alt="Trace width and per-layer direction charts" width="100%"/>

| Width class | Share of trace length |
|---|---|
| Fine (under 8 mil), for fine-pitch pins and escapes | 14% |
| Signal (8–20 mil) | 86% |
| Power (20 mil and up) | 0% |

The most-used width is **19.7 mil**. Both outer layers run mostly horizontal. Of the 935 trace corners, **76% are 45° bends**, 207 are 90° and 10 are sharper than 90°.

## Vias

| | |
|---|---|
| Total | 198 |
| Padstacks | `V0.5/0.3` × 198 |
| Spans | L1–L4 × 198 |
| Density | 10.51 per cm² |

## Design rules

| Rule | Value |
|---|---|
| Minimum trace width | 3.9 mil |
| Typical trace width (net class) | 19.7 mil |
| Maximum trace width | 118.1 mil |
| Board keep-outs | 13 |

## Placement

<img src="docs/placement.png" alt="Placement by side" width="100%"/>

103 parts on the top side and 1 on the bottom, 5.52 parts per cm².

## Every layer (rendered from exported data)

<table>
<tr>
<td width="50%"><img src="docs/layer_L1.png" alt="Layer L1"/><br/><sub><b>L1</b> (top)</sub></td>
<td width="50%"><img src="docs/layer_L2.png" alt="Layer L2"/><br/><sub><b>L2</b> (inner)</sub></td>
</tr>
<tr>
<td width="50%"><img src="docs/layer_L3.png" alt="Layer L3"/><br/><sub><b>L3</b> (inner)</sub></td>
<td width="50%"><img src="docs/layer_L4.png" alt="Layer L4"/><br/><sub><b>L4</b> (bottom)</sub></td>
</tr>
</table>

## How the images were made

The board was opened read-only in PADS Professional through its automation interface. Traces, vias, pads, plane outlines and part outlines were exported, then drawn and measured with Python and matplotlib. Nothing was changed or saved in the board. The screenshots in this README come straight from PADS Professional; any silkscreen text that names the client's product was blacked out.

## Applications

- Pocket USB in-circuit programmer
- Dense 4-layer layout in 62 x 30 mm

## Related searches

If you were looking for any of these, you are in the right place: **compact USB programmer PCB** · **SWD programmer board** · **4 layer small PCB**.


## More layouts

<table>
<tr>
<td width="33%" align="center"><a href="https://github.com/Prateek-elec/pads-professional-pcb-layouts"><img src="https://raw.githubusercontent.com/Prateek-elec/pads-professional-pcb-layouts/main/docs/banner.png" alt="All PADS layouts"/></a><br/><sub><b><a href="https://github.com/Prateek-elec/pads-professional-pcb-layouts">All 17 PADS layouts</a></b></sub></td>
<td width="33%" align="center"><a href="https://github.com/Prateek-elec/fpga-ddr2-sodimm-board"><img src="https://raw.githubusercontent.com/Prateek-elec/fpga-ddr2-sodimm-board/main/docs/banner.png" alt="FPGA + dual DDR2 board"/></a><br/><sub><b><a href="https://github.com/Prateek-elec/fpga-ddr2-sodimm-board">14-layer FPGA + DDR2 board</a></b></sub></td>
<td width="33%" align="center"><a href="https://github.com/Prateek-elec/pcbly-toolkit"><img src="https://raw.githubusercontent.com/Prateek-elec/pcbly-toolkit/main/docs/banner.png" alt="PCBly PCB calculator"/></a><br/><sub><b><a href="https://github.com/Prateek-elec/pcbly-toolkit">PCBly PCB calculator</a></b></sub></td>
</tr>
</table>

---

<div align="center">

**If this layout helped you, drop a ⭐.**

[![Follow](https://img.shields.io/badge/follow-@Prateek--elec-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Prateek-elec)

</div>
