<div align="center">

<img src="docs/banner.png" alt="AV Audio Mixer Amplifier" width="100%"/>

**Audio / video mixer and amplifier with microphone, line and AV inputs. A 4-layer, 228 × 185 mm PCB layout with 344 parts and 232 nets, placed and routed in Siemens PADS Professional.**

![layers](https://img.shields.io/badge/layers-4-a855f7?style=for-the-badge)
![parts](https://img.shields.io/badge/parts-344-3b82f6?style=for-the-badge)
![nets routed](https://img.shields.io/badge/nets%20routed-232%2F232-22c55e?style=for-the-badge)
![vias](https://img.shields.io/badge/vias-363-f97316?style=for-the-badge)
![PADS](https://img.shields.io/badge/PADS-Professional-0F4C81?style=for-the-badge)

</div>

---

<img src="docs/screenshots/all.png" alt="PADS Professional screenshot, all layers" width="100%"/>
<sub>Screenshot from PADS Professional with all layers shown.</sub>

## Highlights

- L-shaped 4-layer board with 344 parts and about 10 m of traces.
- Inner layers used for short 45° links between the outer-layer routing.
- 10.0 m of traces in 4,259 segments, from 3.9 mil at fine-pitch pins up to 39.4 mil for power.

> **About this board.** This is a layout portfolio piece, placed and routed by me in PADS Professional. The design belongs to its owner and is shared with their permission: screenshots from PADS, images drawn from the board geometry, the numbers behind them, and the full PADS project under [Design files](#design-files). It is part of the [pads-professional-pcb-layouts](https://github.com/Prateek-elec/pads-professional-pcb-layouts) collection.

## Design files

The full PADS Professional project for this board: **[`av-audio-mixer-amplifier-pads-project.zip`](design-files/av-audio-mixer-amplifier-pads-project.zip)** (3.6 MB).

Unzip it and open `PCB/T700.pcb` in PADS Professional Layout (VX.2.12 or newer).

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
| Size | 228 × 185 mm |
| Area | 422.2 cm² |
| Parts | 344 (340 top, 4 bottom) |
| Pins | 851 SMD, 237 through-hole |
| Nets | 232 (232 fully routed) |
| Trace length | 9.97 m in 4,259 segments |
| Vias | 363 |
| Density | 0.81 parts/cm², 2.58 pins/cm², 0.86 vias/cm² |

## Layer stackup

| Layer | Role | Traces | Main direction | Widths | Copper areas |
|---|---|---|---|---|---|
| L1 (top) | Signal | 4.95 m, 3,126 segments | horizontal (38% H / 30% V / 31% 45°) | 3.9–39.4 mil | – |
| L2 (inner) | Signal | 0.50 m, 182 segments | 45° (30% H / 16% V / 54% 45°) | 3.9–39.4 mil | – |
| L3 (inner) | Signal | 0.63 m, 199 segments | 45° (18% H / 25% V / 56% 45°) | 5.9–39.4 mil | – |
| L4 (bottom) | Signal | 3.90 m, 752 segments | horizontal (45% H / 21% V / 35% 45°) | 5.9–39.4 mil | – |

## Routing analysis

<img src="docs/charts.png" alt="Trace width and per-layer direction charts" width="100%"/>

| Width class | Share of trace length |
|---|---|
| Fine (under 8 mil), for fine-pitch pins and escapes | 3% |
| Signal (8–20 mil) | 67% |
| Power (20 mil and up) | 30% |

The most-used width is **19.7 mil**. Both outer layers run mostly horizontal. Of the 2,374 trace corners, **78% are 45° bends**, 498 are 90° and 22 are sharper than 90°.

## Vias

| | |
|---|---|
| Total | 363 |
| Padstacks | `06-03` × 363 |
| Spans | L1–L4 × 363 |
| Density | 0.86 per cm² |

## Design rules

| Rule | Value |
|---|---|
| Minimum trace width | 3.9 mil |
| Typical trace width (net class) | 19.7 mil |
| Maximum trace width | 118.1 mil |
| Board keep-outs | 40 |

## Placement

<img src="docs/placement.png" alt="Placement by side" width="100%"/>

340 parts on the top side and 4 on the bottom, 0.81 parts per cm².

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

- AV mixer-amplifier with mic, line and video inputs
- L-shaped 4-layer mixed-signal layout

## Related searches

If you were looking for any of these, you are in the right place: **audio mixer amplifier PCB** · **AV switch PCB** · **4 layer audio PCB** · **mic preamp mixer PCB**.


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
