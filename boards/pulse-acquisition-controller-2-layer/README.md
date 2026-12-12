<div align="center">

<img src="docs/banner.png" alt="Pulse Acquisition Controller (2L)" width="100%"/>

**High-voltage pulse-acquisition controller with a 4–20 mA output, re-laid out on 2 layers. A 2-layer, 245 × 185 mm PCB layout with 323 parts and 243 nets, placed and routed in Siemens PADS Professional.**

![layers](https://img.shields.io/badge/layers-2-a855f7?style=for-the-badge)
![parts](https://img.shields.io/badge/parts-323-3b82f6?style=for-the-badge)
![nets routed](https://img.shields.io/badge/nets%20routed-241%2F243-22c55e?style=for-the-badge)
![vias](https://img.shields.io/badge/vias-657-f97316?style=for-the-badge)
![PADS](https://img.shields.io/badge/PADS-Professional-0F4C81?style=for-the-badge)

</div>

---

<img src="docs/layout_all.png" alt="All copper layers" width="100%"/>
<sub>All copper layers. Each layer has its own colour (L1 red, bottom blue), pads are gold, vias grey and part outlines white.</sub>

## Highlights

- The same 323-part circuit as the [4-layer version](https://github.com/Prateek-elec/pulse-acquisition-controller-4-layer-pcb), **re-routed on 2 layers**.
- Without inner planes, the via count roughly doubled (336 on the 4-layer version → 657 here) and the trace length went up.
- 241 of 243 nets routed as traces; the last two are ground nets that connect through copper pours.
- 16.4 m of traces in 3,313 segments, from 11.8 mil at fine-pitch pins up to 118.1 mil for power.

> **About this board.** This is a layout portfolio piece, placed and routed by me in PADS Professional. The design belongs to its owner and is shared with their permission: screenshots from PADS, images drawn from the board geometry, the numbers behind them, and the full PADS project under [Design files](#design-files). It is part of the [pads-professional-pcb-layouts](https://github.com/Prateek-elec/pads-professional-pcb-layouts) collection.

## Design files

The full PADS Professional project for this board: **[`pulse-acquisition-controller-2-layer-pads-project.zip`](design-files/pulse-acquisition-controller-2-layer-pads-project.zip)** (3.3 MB).

Unzip it and open `PCB/T2000.pcb` in PADS Professional Layout (VX.2.12 or newer).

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

## At a glance

| | |
|---|---|
| Layers | 2 |
| Size | 245 × 185 mm |
| Area | 453.2 cm² |
| Parts | 323 (323 top, 0 bottom) |
| Pins | 880 SMD, 251 through-hole |
| Nets | 243 (241 fully routed) |
| Trace length | 16.39 m in 3,313 segments |
| Vias | 657 |
| Density | 0.71 parts/cm², 2.5 pins/cm², 1.45 vias/cm² |

## Layer stackup

| Layer | Role | Traces | Main direction | Widths | Copper areas |
|---|---|---|---|---|---|
| L1 (top) | Signal | 7.16 m, 2,230 segments | horizontal (56% H / 30% V / 14% 45°) | 11.8–118.1 mil | 1 ground pour, 6 power pours |
| L2 (bottom) | Signal | 9.23 m, 1,083 segments | vertical (32% H / 52% V / 16% 45°) | 11.8–118.1 mil | 1 power pour |

## Routing analysis

<img src="docs/charts.png" alt="Trace width and per-layer direction charts" width="100%"/>

| Width class | Share of trace length |
|---|---|
| Fine (under 8 mil), for fine-pitch pins and escapes | 0% |
| Signal (8–20 mil) | 68% |
| Power (20 mil and up) | 32% |

The most-used width is **11.8 mil**. On the outer layers, L1 runs mostly horizontal and L2 mostly vertical. Of the 2,224 trace corners, **93% are 45° bends**, 122 are 90° and 16 are sharper than 90°.

## Vias

| | |
|---|---|
| Total | 657 |
| Padstacks | `08-05` × 376, `06-03` × 272, `12-08` × 9 |
| Spans | L1–L2 × 657 |
| Density | 1.45 per cm² |

## Design rules

| Rule | Value |
|---|---|
| Minimum trace width | 3.9 mil |
| Typical trace width (net class) | 19.7 mil |
| Maximum trace width | 118.1 mil |
| Board keep-outs | 26 |

## Placement

<img src="docs/placement.png" alt="Placement by side" width="100%"/>

323 parts on the top side and 0 on the bottom, 0.71 parts per cm².

## Every layer

<table>
<tr>
<td width="50%"><img src="docs/layer_L1.png" alt="Layer L1"/><br/><sub><b>L1</b> (top)</sub></td>
<td width="50%"><img src="docs/layer_L2.png" alt="Layer L2"/><br/><sub><b>L2</b> (bottom)</sub></td>
</tr>
</table>

## How the images were made

The board was opened read-only in PADS Professional through its automation interface. Traces, vias, pads, plane outlines and part outlines were exported, then drawn and measured with Python and matplotlib. Nothing was changed or saved in the board.

## Applications

- Same circuit as the 4-layer version, re-routed on 2 layers to cut cost
- Study of what you lose without inner planes

## Related searches

If you were looking for any of these, you are in the right place: **2 layer PCB layout** · **4-20mA PCB** · **pulse acquisition board** · **PADS 2 layer example**.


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
