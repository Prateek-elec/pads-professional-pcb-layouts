<div align="center">

<img src="docs/banner.png" alt="PADS Professional PCB layouts" width="100%"/>

**17 PCB layouts I placed and routed in Siemens PADS Professional: 2 to 6 layers, from a 62 × 30 mm module to a 470 mm controller board.**

![PADS](https://img.shields.io/badge/PADS-Professional%20VX.2.12-0F4C81?style=for-the-badge)
![Boards](https://img.shields.io/badge/boards-17-22d3ee?style=for-the-badge)
![Parts](https://img.shields.io/badge/parts%20placed-3,704-a855f7?style=for-the-badge)
![Vias](https://img.shields.io/badge/vias-5,688-f97316?style=for-the-badge)

</div>

---

## What this is

A portfolio of layout work. Each board here was placed and routed by me in PADS Professional. The circuits belong to their owners, so **this repo shows the layouts only**: images drawn from the board geometry, plus the numbers behind them. No schematics, netlists or project files are included.

My most complex layout, a [14-layer FPGA + dual DDR2 board](https://github.com/Prateek-elec/fpga-ddr2-sodimm-board), has its own repo with the stackup and every signal layer.

| | |
|---|---|
| Boards | 17 |
| Layer counts | 2-layer (8), 4-layer (8), 6-layer (1) |
| Parts placed | 3,704 |
| Nets | 2,825 |
| Vias | 5,688 |
| Smallest / largest | 62 × 30 mm / ≈ 471 × 172 mm |

## Highlights

- **Same circuit, two stackups:** [T200](#t200) is a 4-layer layout and [T2000](#t2000) is the same 323-part circuit re-routed on 2 layers. Losing two layers roughly doubled the via count (336 → 657).
- **Double-sided placement:** [T100](#t100) puts 129 of its 284 parts on the bottom, and [T400](#t400) has most parts on the bottom side.
- **Big boards:** [T500](#t500) has 649 parts and 406 nets; [W009](#w009) has 383 parts on a 318 mm board.
- **Power routing:** traces from 3.9 mil at fine-pitch pins up to 118 mil for high-current paths, plus plane regions for split supplies and grounds.

## All boards

| Board | Layers | Size | Parts (top / bottom) | Nets routed | Vias | Trace widths |
|---|---|---|---|---|---|---|
| [T100](#t100) | 6 | 109 × 60 mm | 284 (155 / 129) | 212 / 212 | 623 | 5.9–19.7 mil |
| [T200](#t200) | 4 | 245 × 185 mm | 323 (323 / 0) | 243 / 243 | 336 | 3.9–118.1 mil |
| [T2000](#t2000) | 2 | 245 × 185 mm | 323 (323 / 0) | 241 / 243 | 657 | 11.8–118.1 mil |
| [T300](#t300) | 2 | 105 × 116 mm | 192 (192 / 0) | 141 / 141 | 351 | 7.9–78.7 mil |
| [T400](#t400) | 2 | 90 × 150 mm | 105 (26 / 79) | 116 / 116 | 94 | 9.8–59.1 mil |
| [T500](#t500) | 4 | ≈ 471 × 172 mm | 649 (649 / 0) | 406 / 406 | 652 | 11.8–118.1 mil |
| [T600](#t600) | 4 | ≈ 47 × 92 mm | 134 (108 / 26) | 92 / 92 | 80 | 3.9–39.4 mil |
| [T700](#t700) | 4 | 228 × 185 mm | 344 (340 / 4) | 232 / 232 | 363 | 3.9–39.4 mil |
| [T800](#t800) | 2 | 220 × 160 mm | 356 (356 / 0) | 232 / 232 | 1,037 | 3.9–50 mil |
| [W001](#w001) | 2 | ≈ 90 × 62 mm | 8 (8 / 0) | 27 / 27 | 0 | 11.8 mil |
| [W002](#w002) | 2 | ≈ 84 × 120 mm | 62 (60 / 2) | 79 / 79 | 109 | 3.9–39.4 mil |
| [W003](#w003) | 2 | ≈ 79 × 89 mm | 74 (69 / 5) | 61 / 61 | 102 | 3.9–19.7 mil |
| [W004](#w004) | 4 | 97 × 164 mm | 108 (106 / 2) | 118 / 118 | 201 | 3.9–39.4 mil |
| [W006](#w006) | 2 | 132 × 63 mm | 95 (94 / 1) | 78 / 79 | 152 | 7.9–39.4 mil |
| [W007](#w007) | 4 | ≈ 62 × 30 mm | 104 (103 / 1) | 97 / 97 | 198 | 3.9–19.7 mil |
| [W008](#w008) | 4 | ≈ 90 × 114 mm | 160 (99 / 61) | 161 / 161 | 237 | 3.9–39.4 mil |
| [W009](#w009) | 4 | ≈ 318 × 148 mm | 383 (373 / 10) | 286 / 286 | 496 | 3.9–39.4 mil |

Sizes marked ≈ are measured from the copper, because those boards had no final outline drawn.

## Gallery

### T100

<img src="boards/T100/layout_all.png" alt="T100 all layers" width="100%"/>

6-layer, parts on both sides (155 top / 129 bottom), a fine-pitch BGA in the middle. **6 layers · 109 × 60 mm · 284 parts · 623 vias · traces 5.9–19.7 mil.**

<details><summary>Top and bottom layers</summary>

<table><tr>
<td width="50%"><img src="boards/T100/layout_top.png" alt="T100 top"/></td>
<td width="50%"><img src="boards/T100/layout_bottom.png" alt="T100 bottom"/></td>
</tr></table>

</details>

### T200

<img src="boards/T200/layout_all.png" alt="T200 all layers" width="100%"/>

4-layer version of a large mixed-signal board; wide power pours up to 118 mil. **4 layers · 245 × 185 mm · 323 parts · 336 vias · traces 3.9–118.1 mil.**

<details><summary>Top and bottom layers</summary>

<table><tr>
<td width="50%"><img src="boards/T200/layout_top.png" alt="T200 top"/></td>
<td width="50%"><img src="boards/T200/layout_bottom.png" alt="T200 bottom"/></td>
</tr></table>

</details>

### T2000

<img src="boards/T2000/layout_all.png" alt="T2000 all layers" width="100%"/>

The same circuit as T200, re-laid out on **2 layers** (241 of 243 nets routed; the last two are ground). **2 layers · 245 × 185 mm · 323 parts · 657 vias · traces 11.8–118.1 mil.**

<details><summary>Top and bottom layers</summary>

<table><tr>
<td width="50%"><img src="boards/T2000/layout_top.png" alt="T2000 top"/></td>
<td width="50%"><img src="boards/T2000/layout_bottom.png" alt="T2000 bottom"/></td>
</tr></table>

</details>

### T300

<img src="boards/T300/layout_all.png" alt="T300 all layers" width="100%"/>

2-layer board with five copper-pour regions and power traces up to 78.7 mil. **2 layers · 105 × 116 mm · 192 parts · 351 vias · traces 7.9–78.7 mil.**

<details><summary>Top and bottom layers</summary>

<table><tr>
<td width="50%"><img src="boards/T300/layout_top.png" alt="T300 top"/></td>
<td width="50%"><img src="boards/T300/layout_bottom.png" alt="T300 bottom"/></td>
</tr></table>

</details>

### T400

<img src="boards/T400/layout_all.png" alt="T400 all layers" width="100%"/>

2-layer board with most parts on the bottom side (79 of 105). **2 layers · 90 × 150 mm · 105 parts · 94 vias · traces 9.8–59.1 mil.**

<details><summary>Top and bottom layers</summary>

<table><tr>
<td width="50%"><img src="boards/T400/layout_top.png" alt="T400 top"/></td>
<td width="50%"><img src="boards/T400/layout_bottom.png" alt="T400 bottom"/></td>
</tr></table>

</details>

### T500

<img src="boards/T500/layout_all.png" alt="T500 all layers" width="100%"/>

The biggest: 649 parts and 406 nets on 4 layers, a long board with heavy power routing. **4 layers · ≈ 471 × 172 mm · 649 parts · 652 vias · traces 11.8–118.1 mil.**

<details><summary>Top and bottom layers</summary>

<table><tr>
<td width="50%"><img src="boards/T500/layout_top.png" alt="T500 top"/></td>
<td width="50%"><img src="boards/T500/layout_bottom.png" alt="T500 bottom"/></td>
</tr></table>

</details>

### T600

<img src="boards/T600/layout_all.png" alt="T600 all layers" width="100%"/>

4-layer board with GND planes and split power on L3; signals on the outer layers. **4 layers · ≈ 47 × 92 mm · 134 parts · 80 vias · traces 3.9–39.4 mil.**

<details><summary>Top and bottom layers</summary>

<table><tr>
<td width="50%"><img src="boards/T600/layout_top.png" alt="T600 top"/></td>
<td width="50%"><img src="boards/T600/layout_bottom.png" alt="T600 bottom"/></td>
</tr></table>

</details>

### T700

<img src="boards/T700/layout_all.png" alt="T700 all layers" width="100%"/>

4-layer L-shaped board, 344 parts and 2,187 trace segments. **4 layers · 228 × 185 mm · 344 parts · 363 vias · traces 3.9–39.4 mil.**

<details><summary>Top and bottom layers</summary>

<table><tr>
<td width="50%"><img src="boards/T700/layout_top.png" alt="T700 top"/></td>
<td width="50%"><img src="boards/T700/layout_bottom.png" alt="T700 bottom"/></td>
</tr></table>

</details>

### T800

<img src="boards/T800/layout_all.png" alt="T800 all layers" width="100%"/>

2-layer, 356 parts with 1,037 vias stitching the two layers together. **2 layers · 220 × 160 mm · 356 parts · 1,037 vias · traces 3.9–50 mil.**

<details><summary>Top and bottom layers</summary>

<table><tr>
<td width="50%"><img src="boards/T800/layout_top.png" alt="T800 top"/></td>
<td width="50%"><img src="boards/T800/layout_bottom.png" alt="T800 bottom"/></td>
</tr></table>

</details>

### W001

<img src="boards/W001/layout_all.png" alt="W001 all layers" width="100%"/>

Small 2-layer connector / breakout board. **2 layers · ≈ 90 × 62 mm · 8 parts · 0 vias · traces 11.8 mil.**

<details><summary>Top and bottom layers</summary>

<table><tr>
<td width="50%"><img src="boards/W001/layout_top.png" alt="W001 top"/></td>
<td width="50%"><img src="boards/W001/layout_bottom.png" alt="W001 bottom"/></td>
</tr></table>

</details>

### W002

<img src="boards/W002/layout_all.png" alt="W002 all layers" width="100%"/>

2-layer board with repeated channels. **2 layers · ≈ 84 × 120 mm · 62 parts · 109 vias · traces 3.9–39.4 mil.**

<details><summary>Top and bottom layers</summary>

<table><tr>
<td width="50%"><img src="boards/W002/layout_top.png" alt="W002 top"/></td>
<td width="50%"><img src="boards/W002/layout_bottom.png" alt="W002 bottom"/></td>
</tr></table>

</details>

### W003

<img src="boards/W003/layout_all.png" alt="W003 all layers" width="100%"/>

2-layer board, routed with 102 vias. **2 layers · ≈ 79 × 89 mm · 74 parts · 102 vias · traces 3.9–19.7 mil.**

<details><summary>Top and bottom layers</summary>

<table><tr>
<td width="50%"><img src="boards/W003/layout_top.png" alt="W003 top"/></td>
<td width="50%"><img src="boards/W003/layout_bottom.png" alt="W003 bottom"/></td>
</tr></table>

</details>

### W004

<img src="boards/W004/layout_all.png" alt="W004 all layers" width="100%"/>

4-layer board with repeated output channels. **4 layers · 97 × 164 mm · 108 parts · 201 vias · traces 3.9–39.4 mil.**

<details><summary>Top and bottom layers</summary>

<table><tr>
<td width="50%"><img src="boards/W004/layout_top.png" alt="W004 top"/></td>
<td width="50%"><img src="boards/W004/layout_bottom.png" alt="W004 bottom"/></td>
</tr></table>

</details>

### W006

<img src="boards/W006/layout_all.png" alt="W006 all layers" width="100%"/>

Long 2-layer board, 132 × 63 mm. **2 layers · 132 × 63 mm · 95 parts · 152 vias · traces 7.9–39.4 mil.**

<details><summary>Top and bottom layers</summary>

<table><tr>
<td width="50%"><img src="boards/W006/layout_top.png" alt="W006 top"/></td>
<td width="50%"><img src="boards/W006/layout_bottom.png" alt="W006 bottom"/></td>
</tr></table>

</details>

### W007

<img src="boards/W007/layout_all.png" alt="W007 all layers" width="100%"/>

Compact 4-layer board, 62 × 30 mm, 104 parts. **4 layers · ≈ 62 × 30 mm · 104 parts · 198 vias · traces 3.9–19.7 mil.**

<details><summary>Top and bottom layers</summary>

<table><tr>
<td width="50%"><img src="boards/W007/layout_top.png" alt="W007 top"/></td>
<td width="50%"><img src="boards/W007/layout_bottom.png" alt="W007 bottom"/></td>
</tr></table>

</details>

### W008

<img src="boards/W008/layout_all.png" alt="W008 all layers" width="100%"/>

4-layer, parts on both sides, 8 plane regions. **4 layers · ≈ 90 × 114 mm · 160 parts · 237 vias · traces 3.9–39.4 mil.**

<details><summary>Top and bottom layers</summary>

<table><tr>
<td width="50%"><img src="boards/W008/layout_top.png" alt="W008 top"/></td>
<td width="50%"><img src="boards/W008/layout_bottom.png" alt="W008 bottom"/></td>
</tr></table>

</details>

### W009

<img src="boards/W009/layout_all.png" alt="W009 all layers" width="100%"/>

4-layer, 383 parts on a 318 mm long board. **4 layers · ≈ 318 × 148 mm · 383 parts · 496 vias · traces 3.9–39.4 mil.**

<details><summary>Top and bottom layers</summary>

<table><tr>
<td width="50%"><img src="boards/W009/layout_top.png" alt="W009 top"/></td>
<td width="50%"><img src="boards/W009/layout_bottom.png" alt="W009 bottom"/></td>
</tr></table>

</details>

## How the images were made

Each board was opened read-only in PADS Professional through its automation interface. Traces, vias, pads, plane outlines and part outlines were exported, then drawn with matplotlib: one colour per copper layer, pads in gold, vias in grey and part outlines in white. Nothing was changed or saved in the boards.

## More projects

<table>
<tr>
<td width="33%" align="center"><a href="https://github.com/Prateek-elec/fpga-ddr2-sodimm-board"><img src="https://raw.githubusercontent.com/Prateek-elec/fpga-ddr2-sodimm-board/main/docs/banner.png" alt="FPGA + dual DDR2 board"/></a><br/><sub><b><a href="https://github.com/Prateek-elec/fpga-ddr2-sodimm-board">FPGA + dual DDR2 board</a></b></sub></td>
<td width="33%" align="center"><a href="https://github.com/Prateek-elec/usb-c-lipo-charger-pcb"><img src="https://raw.githubusercontent.com/Prateek-elec/usb-c-lipo-charger-pcb/main/docs/banner.png" alt="USB-C LiPo charger (PADS)"/></a><br/><sub><b><a href="https://github.com/Prateek-elec/usb-c-lipo-charger-pcb">USB-C LiPo charger (PADS)</a></b></sub></td>
<td width="33%" align="center"><a href="https://github.com/Prateek-elec/pcbly-toolkit"><img src="https://raw.githubusercontent.com/Prateek-elec/pcbly-toolkit/main/docs/banner.png" alt="PCBly PCB calculator"/></a><br/><sub><b><a href="https://github.com/Prateek-elec/pcbly-toolkit">PCBly PCB calculator</a></b></sub></td>
</tr>
</table>

---

<div align="center">

### Found this useful?

**Drop a ⭐ so more builders find it, and share it with someone who'd build one.**

[![Share on X](https://img.shields.io/badge/share%20on-X-000000?style=for-the-badge&logo=x&logoColor=white)](https://twitter.com/intent/tweet?text=17%20PCB%20layouts%20in%20PADS%20Professional&url=https%3A%2F%2Fgithub.com%2FPrateek-elec%2Fpads-professional-pcb-layouts)
[![Share on LinkedIn](https://img.shields.io/badge/share%20on-LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/sharing/share-offsite/?url=https%3A%2F%2Fgithub.com%2FPrateek-elec%2Fpads-professional-pcb-layouts)
[![Follow](https://img.shields.io/badge/follow-@Prateek--elec-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Prateek-elec)

</div>
