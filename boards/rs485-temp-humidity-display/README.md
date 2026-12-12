<div align="center">

<img src="docs/banner.png" alt="RS-485 Temp & Humidity Display" width="100%"/>

**RS-485 temperature and humidity display with 4-digit 7-segment readout. A 2-layer, ≈ 79 × 89 mm PCB layout with 74 parts and 61 nets, placed and routed in Siemens PADS Professional.**

![layers](https://img.shields.io/badge/layers-2-a855f7?style=for-the-badge)
![parts](https://img.shields.io/badge/parts-74-3b82f6?style=for-the-badge)
![nets routed](https://img.shields.io/badge/nets%20routed-61%2F61-22c55e?style=for-the-badge)
![vias](https://img.shields.io/badge/vias-102-f97316?style=for-the-badge)
![PADS](https://img.shields.io/badge/PADS-Professional-0F4C81?style=for-the-badge)

</div>

---

<img src="docs/screenshots/all.png" alt="PADS Professional screenshot, all layers" width="100%"/>
<sub>Screenshot from PADS Professional with all layers shown.</sub>

## Highlights

- Compact 2-layer board with parts on both sides.
- 2.1 m of traces in 944 segments, from 3.9 mil at fine-pitch pins up to 19.7 mil for power.

> **About this board.** This is a layout portfolio piece, placed and routed by me in PADS Professional. The design belongs to its owner and is shared with their permission: screenshots from PADS, images drawn from the board geometry, the numbers behind them, and the full PADS project under [Design files](#design-files). It is part of the [pads-professional-pcb-layouts](https://github.com/Prateek-elec/pads-professional-pcb-layouts) collection.

## Design files

The full PADS Professional project for this board: **[`rs485-temp-humidity-display-pads-project.zip`](design-files/rs485-temp-humidity-display-pads-project.zip)** (1.9 MB).

Unzip it and open `PCB/003.pcb` in PADS Professional Layout (VX.2.12 or newer).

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
| Size | ≈ 79 × 89 mm (measured from the copper; no final outline drawn) |
| Area | 70.2 cm² |
| Parts | 74 (69 top, 5 bottom) |
| Pins | 211 SMD, 38 through-hole |
| Nets | 61 (61 fully routed) |
| Trace length | 2.06 m in 944 segments |
| Vias | 102 |
| Density | 1.05 parts/cm², 3.55 pins/cm², 1.45 vias/cm² |

## Layer stackup

| Layer | Role | Traces | Main direction | Widths | Copper areas |
|---|---|---|---|---|---|
| L1 (top) | Signal | 1.53 m, 805 segments | horizontal (38% H / 25% V / 36% 45°) | 3.9–19.7 mil | 2 ground planes, 2 power pours |
| L2 (bottom) | Signal | 0.52 m, 139 segments | vertical (16% H / 53% V / 30% 45°) | 19.7–19.7 mil | 2 ground planes |

## Routing analysis

<img src="docs/charts.png" alt="Trace width and per-layer direction charts" width="100%"/>

| Width class | Share of trace length |
|---|---|
| Fine (under 8 mil), for fine-pitch pins and escapes | 3% |
| Signal (8–20 mil) | 97% |
| Power (20 mil and up) | 0% |

The most-used width is **19.7 mil**. On the outer layers, L1 runs mostly horizontal and L2 mostly vertical. Of the 604 trace corners, **83% are 45° bends**, 98 are 90° and 1 are sharper than 90°.

## Vias

| | |
|---|---|
| Total | 102 |
| Padstacks | `08-05` × 79, `06-03` × 23 |
| Spans | L1–L2 × 102 |
| Density | 1.45 per cm² |

## Design rules

| Rule | Value |
|---|---|
| Minimum trace width | 3.9 mil |
| Typical trace width (net class) | 19.7 mil |
| Maximum trace width | 118.1 mil |
| Board keep-outs | 94 |

## Placement

<img src="docs/placement.png" alt="Placement by side" width="100%"/>

69 parts on the top side and 5 on the bottom, 1.05 parts per cm².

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

- RS-485 / Modbus temperature and humidity display
- SHT31 sensor with 7-segment readout

## Related searches

If you were looking for any of these, you are in the right place: **RS485 temperature humidity PCB** · **SHT31 display board** · **7 segment display PCB** · **temperature humidity display**.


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
