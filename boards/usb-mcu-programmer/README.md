<div align="center">

<img src="docs/banner.png" alt="USB MCU Programmer" width="100%"/>

**USB microcontroller programmer with JTAG and status indicators. A 2-layer, 132 × 63 mm PCB layout with 95 parts and 79 nets, placed and routed in Siemens PADS Professional.**

![layers](https://img.shields.io/badge/layers-2-a855f7?style=for-the-badge)
![parts](https://img.shields.io/badge/parts-95-3b82f6?style=for-the-badge)
![nets routed](https://img.shields.io/badge/nets%20routed-78%2F79-22c55e?style=for-the-badge)
![vias](https://img.shields.io/badge/vias-152-f97316?style=for-the-badge)
![PADS](https://img.shields.io/badge/PADS-Professional-0F4C81?style=for-the-badge)

</div>

---

<img src="docs/screenshots/all.png" alt="PADS Professional screenshot, all layers" width="100%"/>
<sub>Screenshot from PADS Professional with all layers shown.</sub>

## Highlights

- Long and narrow 2-layer board, 132 × 63 mm.
- 2.4 m of traces in 1,303 segments, from 7.9 mil at fine-pitch pins up to 39.4 mil for power.

> **About this board.** This is a layout portfolio piece, placed and routed by me in PADS Professional. The design belongs to its owner and is shared with their permission: screenshots from PADS, images drawn from the board geometry, the numbers behind them, and the full PADS project under [Design files](#design-files). It is part of the [pads-professional-pcb-layouts](https://github.com/Prateek-elec/pads-professional-pcb-layouts) collection.

## Design files

The full PADS Professional project for this board: **[`usb-mcu-programmer-pads-project.zip`](design-files/usb-mcu-programmer-pads-project.zip)** (1.8 MB).

Unzip it and open `PCB/006.pcb` in PADS Professional Layout (VX.2.12 or newer).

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
| Size | 132 × 63 mm |
| Area | 83.6 cm² |
| Parts | 95 (94 top, 1 bottom) |
| Pins | 307 SMD, 35 through-hole |
| Nets | 79 (78 fully routed) |
| Trace length | 2.39 m in 1,303 segments |
| Vias | 152 |
| Density | 1.14 parts/cm², 4.09 pins/cm², 1.82 vias/cm² |

## Layer stackup

| Layer | Role | Traces | Main direction | Widths | Copper areas |
|---|---|---|---|---|---|
| L1 (top) | Signal | 1.47 m, 1,104 segments | horizontal (44% H / 22% V / 34% 45°) | 7.9–39.4 mil | 1 ground plane, 1 ground pour, 2 power pours |
| L2 (bottom) | Signal | 0.92 m, 199 segments | horizontal (69% H / 5% V / 26% 45°) | 7.9–39.4 mil | 1 ground pour, 1 power plane, 1 power pour |

## Routing analysis

<img src="docs/charts.png" alt="Trace width and per-layer direction charts" width="100%"/>

| Width class | Share of trace length |
|---|---|
| Fine (under 8 mil), for fine-pitch pins and escapes | 97% |
| Signal (8–20 mil) | 0% |
| Power (20 mil and up) | 3% |

The most-used width is **7.9 mil**. Both outer layers run mostly horizontal. Of the 904 trace corners, **80% are 45° bends**, 179 are 90° and 1 are sharper than 90°.

## Vias

| | |
|---|---|
| Total | 152 |
| Padstacks | `08-05` × 78, `06-03` × 74 |
| Spans | L1–L2 × 152 |
| Density | 1.82 per cm² |

## Design rules

| Rule | Value |
|---|---|
| Minimum trace width | 3.9 mil |
| Typical trace width (net class) | 7.9 mil |
| Maximum trace width | 118.1 mil |
| Board keep-outs | 14 |

## Placement

<img src="docs/placement.png" alt="Placement by side" width="100%"/>

94 parts on the top side and 1 on the bottom, 1.14 parts per cm².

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

- USB in-circuit programmer / debugger for microcontrollers
- JTAG and UART programming tool

## Related searches

If you were looking for any of these, you are in the right place: **USB MCU programmer PCB** · **JTAG programmer board** · **in-circuit programmer design**.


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
