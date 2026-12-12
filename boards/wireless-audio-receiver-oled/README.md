<div align="center">

<img src="docs/banner.png" alt="Wireless Audio Receiver" width="100%"/>

**Battery-powered wireless audio receiver with OLED display and USB charging. A 4-layer, ≈ 47 × 92 mm PCB layout with 134 parts and 92 nets, placed and routed in Siemens PADS Professional.**

![layers](https://img.shields.io/badge/layers-4-a855f7?style=for-the-badge)
![parts](https://img.shields.io/badge/parts-134-3b82f6?style=for-the-badge)
![nets routed](https://img.shields.io/badge/nets%20routed-92%2F92-22c55e?style=for-the-badge)
![vias](https://img.shields.io/badge/vias-80-f97316?style=for-the-badge)
![PADS](https://img.shields.io/badge/PADS-Professional-0F4C81?style=for-the-badge)

</div>

---

<img src="docs/screenshots/all.png" alt="PADS Professional screenshot, all layers" width="100%"/>
<sub>Screenshot from PADS Professional with all layers shown.</sub>

## Highlights

- Compact 4-layer board: signals on the outer layers, a solid ground plane on L2 and split supplies on L3.
- Parts on both sides (108 top, 26 bottom).
- 2.3 m of traces in 1,138 segments, from 3.9 mil at fine-pitch pins up to 39.4 mil for power.

> **About this board.** This is a layout portfolio piece, placed and routed by me in PADS Professional. The design belongs to its owner and is shared with their permission: screenshots from PADS, images drawn from the board geometry, the numbers behind them, and the full PADS project under [Design files](#design-files). It is part of the [pads-professional-pcb-layouts](https://github.com/Prateek-elec/pads-professional-pcb-layouts) collection.

## Design files

The full PADS Professional project for this board: **[`wireless-audio-receiver-oled-pads-project.zip`](design-files/wireless-audio-receiver-oled-pads-project.zip)** (2.4 MB).

Unzip it and open `PCB/T600.pcb` in PADS Professional Layout (VX.2.12 or newer).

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
| Layers | 4 |
| Size | ≈ 47 × 92 mm (measured from the copper; no final outline drawn) |
| Area | 43.2 cm² |
| Parts | 134 (108 top, 26 bottom) |
| Pins | 443 SMD, 18 through-hole |
| Nets | 92 (92 fully routed) |
| Trace length | 2.33 m in 1,138 segments |
| Vias | 80 |
| Density | 3.1 parts/cm², 10.66 pins/cm², 1.85 vias/cm² |

## Layer stackup

| Layer | Role | Traces | Main direction | Widths | Copper areas |
|---|---|---|---|---|---|
| L1 (top) | Signal | 1.53 m, 927 segments | vertical (30% H / 40% V / 31% 45°) | 3.9–39.4 mil | 1 ground plane |
| L2 (inner) | Plane | – | – | – | 1 ground plane |
| L3 (inner) | Plane | – | – | – | 2 power planes |
| L4 (bottom) | Signal | 0.80 m, 211 segments | vertical (11% H / 59% V / 30% 45°) | 13–39.4 mil | 1 ground plane |

## Routing analysis

<img src="docs/charts.png" alt="Trace width and per-layer direction charts" width="100%"/>

| Width class | Share of trace length |
|---|---|
| Fine (under 8 mil), for fine-pitch pins and escapes | 4% |
| Signal (8–20 mil) | 90% |
| Power (20 mil and up) | 6% |

The most-used width is **13 mil**. Both outer layers run mostly vertical. Of the 750 trace corners, **79% are 45° bends**, 145 are 90° and 9 are sharper than 90°.

## Vias

| | |
|---|---|
| Total | 80 |
| Padstacks | `V0.5/0.3` × 80 |
| Spans | L1–L4 × 80 |
| Density | 1.85 per cm² |

## Design rules

| Rule | Value |
|---|---|
| Minimum trace width | 3.9 mil |
| Typical trace width (net class) | 13.0 mil |
| Maximum trace width | 118.1 mil |
| Board keep-outs | 12 |

## Placement

<img src="docs/placement.png" alt="Placement by side" width="100%"/>

108 parts on the top side and 26 on the bottom, 3.1 parts per cm².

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

- Portable wireless audio receiver / headphone receiver
- Battery product with OLED, USB charging and RF module

## Related searches

If you were looking for any of these, you are in the right place: **wireless audio receiver PCB** · **OLED audio device PCB** · **4 layer portable audio** · **RF audio module board**.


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
