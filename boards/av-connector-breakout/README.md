<div align="center">

<img src="docs/banner.png" alt="AV Connector Breakout" width="100%"/>

**Audio / video connector breakout board. A 2-layer, ≈ 90 × 62 mm PCB layout with 8 parts and 27 nets, placed and routed in Siemens PADS Professional.**

![layers](https://img.shields.io/badge/layers-2-a855f7?style=for-the-badge)
![parts](https://img.shields.io/badge/parts-8-3b82f6?style=for-the-badge)
![nets routed](https://img.shields.io/badge/nets%20routed-27%2F27-22c55e?style=for-the-badge)
![vias](https://img.shields.io/badge/vias-0-f97316?style=for-the-badge)
![PADS](https://img.shields.io/badge/PADS-Professional-0F4C81?style=for-the-badge)

</div>

---

<img src="docs/screenshots/all.png" alt="PADS Professional screenshot, all layers" width="100%"/>
<sub>Screenshot from PADS Professional with all layers shown.</sub>

## Highlights

- Small 2-layer connector / breakout board with no vias: everything is routed straight from pad to pad.
- 1.5 m of traces in 374 segments, from 11.8 mil at fine-pitch pins up to 11.8 mil for power.

> **About this board.** This is a layout portfolio piece, placed and routed by me in PADS Professional. The design belongs to its owner and is shared with their permission: screenshots from PADS, images drawn from the board geometry, the numbers behind them, and the full PADS project under [Design files](#design-files). It is part of the [pads-professional-pcb-layouts](https://github.com/Prateek-elec/pads-professional-pcb-layouts) collection.

## Design files

The full PADS Professional project for this board: **[`av-connector-breakout-pads-project.zip`](design-files/av-connector-breakout-pads-project.zip)** (1.0 MB).

Unzip it and open `PCB/001.pcb` in PADS Professional Layout (VX.2.12 or newer).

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
<tr><td align="center" width="50%"><img src="docs/screenshots/L1.png" alt="Top layer"/><br/><sub>Top layer</sub></td><td align="center" width="50%"><img src="docs/screenshots/bottom.png" alt="Bottom layer"/><br/><sub>Bottom layer</sub></td></tr>
</table>

## At a glance

| | |
|---|---|
| Layers | 2 |
| Size | ≈ 90 × 62 mm (measured from the copper; no final outline drawn) |
| Area | 56.2 cm² |
| Parts | 8 (8 top, 0 bottom) |
| Pins | 0 SMD, 112 through-hole |
| Nets | 27 (27 fully routed) |
| Trace length | 1.53 m in 374 segments |
| Vias | 0 |
| Density | 0.14 parts/cm², 1.99 pins/cm², 0 vias/cm² |

## Layer stackup

| Layer | Role | Traces | Main direction | Widths | Copper areas |
|---|---|---|---|---|---|
| L1 (top) | Signal | 0.17 m, 35 segments | vertical (15% H / 56% V / 29% 45°) | 11.8–11.8 mil | 3 power planes |
| L2 (bottom) | Signal | 1.36 m, 339 segments | vertical (11% H / 49% V / 40% 45°) | 11.8–11.8 mil | – |

## Routing analysis

<img src="docs/charts.png" alt="Trace width and per-layer direction charts" width="100%"/>

| Width class | Share of trace length |
|---|---|
| Fine (under 8 mil), for fine-pitch pins and escapes | 0% |
| Signal (8–20 mil) | 100% |
| Power (20 mil and up) | 0% |

The most-used width is **11.8 mil**. Both outer layers run mostly vertical. Of the 280 trace corners, **97% are 45° bends**, 8 are 90° and 0 are sharper than 90°.

## Vias

| | |
|---|---|
| Total | 0 |
| Padstacks | – |
| Spans | – |
| Density | 0 per cm² |

## Design rules

| Rule | Value |
|---|---|
| Minimum trace width | 3.9 mil |
| Typical trace width (net class) | 11.8 mil |
| Maximum trace width | 118.1 mil |
| Board keep-outs | 8 |

## Placement

<img src="docs/placement.png" alt="Placement by side" width="100%"/>

8 parts on the top side and 0 on the bottom, 0.14 parts per cm².

## Every layer (rendered from exported data)

<table>
<tr>
<td width="50%"><img src="docs/layer_L1.png" alt="Layer L1"/><br/><sub><b>L1</b> (top)</sub></td>
<td width="50%"><img src="docs/layer_L2.png" alt="Layer L2"/><br/><sub><b>L2</b> (bottom)</sub></td>
</tr>
</table>

## How the images were made

The board was opened read-only in PADS Professional through its automation interface. Traces, vias, pads, plane outlines and part outlines were exported, then drawn and measured with Python and matplotlib. Nothing was changed or saved in the board. The screenshots in this README come straight from PADS Professional; any silkscreen text that names the client's product was blacked out.

## Applications

- Audio/video connector breakout and adapter board
- Simple 2-layer connector routing reference

## Related searches

If you were looking for any of these, you are in the right place: **AV breakout board** · **connector adapter PCB** · **2 layer breakout PCB**.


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
