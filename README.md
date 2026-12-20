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

A portfolio of layout work. Each board here was placed and routed by me in PADS Professional. The designs belong to their owners and are shared with their permission. Every board comes with screenshots from PADS, layout statistics and **the full PADS project** to download (in each board's `design-files/` folder).

My most complex layout, a [14-layer FPGA + dual DDR2 board](https://github.com/Prateek-elec/fpga-ddr2-sodimm-board), has its own repo with the stackup and every signal layer.

**Featured boards with their own repos:**

| Board | Why it stands out |
|---|---|
| [Portable Media Player + FM Radio](https://github.com/Prateek-elec/portable-media-player-fm-radio-pcb) | 6 layers, 284 parts on 109 × 60 mm, BGA |
| [Power Driver Interface](https://github.com/Prateek-elec/power-driver-interface-pcb) | 649 parts, the largest board here |
| [Pulse Acquisition Controller](https://github.com/Prateek-elec/pulse-acquisition-controller-4-layer-pcb) | 323 parts, also re-routed on 2 layers |
| [Wireless Mic Receiver + Mixer](https://github.com/Prateek-elec/wireless-mic-receiver-mixer-pcb) | 356 parts and 1,037 vias on 2 layers |
| [16-Channel Thermocouple Logger](https://github.com/Prateek-elec/16ch-thermocouple-logger-pcb) | 383 parts on a 318 mm board |

The other twelve boards have full pages in this repo, under [`boards/`](boards/).

| | |
|---|---|
| Boards | 17 |
| Layer counts | 2-layer (8), 4-layer (8), 6-layer (1) |
| Parts placed | 3,704 |
| Nets | 2,825 |
| Vias | 5,688 |
| Smallest / largest | 62 × 30 mm / ≈ 471 × 172 mm |

## Highlights

- **Same circuit, two stackups:** [Pulse Acquisition Controller (4L)](https://github.com/Prateek-elec/pulse-acquisition-controller-4-layer-pcb) is a 4-layer layout and [Pulse Acquisition Controller (2L)](https://github.com/Prateek-elec/pulse-acquisition-controller-2-layer-pcb) is the same 323-part circuit re-routed on 2 layers. Losing two layers roughly doubled the via count (336 → 657).
- **Double-sided placement:** [Portable Media Player](https://github.com/Prateek-elec/portable-media-player-fm-radio-pcb) puts 129 of its 284 parts on the bottom, and [Enclosure Controller](https://github.com/Prateek-elec/enclosure-climate-controller-pcb) has most parts on the bottom side.
- **Big boards:** [Power Driver Interface](https://github.com/Prateek-elec/power-driver-interface-pcb) has 649 parts and 406 nets; [16-Channel Thermocouple Logger](https://github.com/Prateek-elec/16ch-thermocouple-logger-pcb) has 383 parts on a 318 mm board.
- **Power routing:** traces from 3.9 mil at fine-pitch pins up to 118 mil for high-current paths, plus plane regions for split supplies and grounds.

## All boards

| Board | Layers | Size | Parts (top / bottom) | Nets routed | Vias | Trace widths |
|---|---|---|---|---|---|---|
| [Portable Media Player](https://github.com/Prateek-elec/portable-media-player-fm-radio-pcb) | 6 | 109 × 60 mm | 284 (155 / 129) | 212 / 212 | 623 | 5.9–19.7 mil |
| [Pulse Acquisition Controller (4L)](https://github.com/Prateek-elec/pulse-acquisition-controller-4-layer-pcb) | 4 | 245 × 185 mm | 323 (323 / 0) | 243 / 243 | 336 | 3.9–118.1 mil |
| [Pulse Acquisition Controller (2L)](https://github.com/Prateek-elec/pulse-acquisition-controller-2-layer-pcb) | 2 | 245 × 185 mm | 323 (323 / 0) | 241 / 243 | 657 | 11.8–118.1 mil |
| [4-Channel Precision ADC](https://github.com/Prateek-elec/4ch-precision-adc-daq-pcb) | 2 | 105 × 116 mm | 192 (192 / 0) | 141 / 141 | 351 | 7.9–78.7 mil |
| [Enclosure Controller](https://github.com/Prateek-elec/enclosure-climate-controller-pcb) | 2 | 90 × 150 mm | 105 (26 / 79) | 116 / 116 | 94 | 9.8–59.1 mil |
| [Power Driver Interface](https://github.com/Prateek-elec/power-driver-interface-pcb) | 4 | ≈ 471 × 172 mm | 649 (649 / 0) | 406 / 406 | 652 | 11.8–118.1 mil |
| [Wireless Audio Receiver](https://github.com/Prateek-elec/wireless-audio-receiver-oled-pcb) | 4 | ≈ 47 × 92 mm | 134 (108 / 26) | 92 / 92 | 80 | 3.9–39.4 mil |
| [AV Audio Mixer Amplifier](https://github.com/Prateek-elec/av-audio-mixer-amplifier-pcb) | 4 | 228 × 185 mm | 344 (340 / 4) | 232 / 232 | 363 | 3.9–39.4 mil |
| [Wireless Mic Receiver Mixer](https://github.com/Prateek-elec/wireless-mic-receiver-mixer-pcb) | 2 | 220 × 160 mm | 356 (356 / 0) | 232 / 232 | 1,037 | 3.9–50 mil |
| [AV Connector Breakout](https://github.com/Prateek-elec/av-connector-breakout-pcb) | 2 | ≈ 90 × 62 mm | 8 (8 / 0) | 27 / 27 | 0 | 11.8 mil |
| [Isolated Digital Output Module](https://github.com/Prateek-elec/isolated-digital-output-module-pcb) | 2 | ≈ 84 × 120 mm | 62 (60 / 2) | 79 / 79 | 109 | 3.9–39.4 mil |
| [RS-485 Temp & Humidity Display](https://github.com/Prateek-elec/rs485-temp-humidity-display-pcb) | 2 | ≈ 79 × 89 mm | 74 (69 / 5) | 61 / 61 | 102 | 3.9–19.7 mil |
| [Isolated Digital Input Module](https://github.com/Prateek-elec/isolated-digital-input-module-pcb) | 4 | 97 × 164 mm | 108 (106 / 2) | 118 / 118 | 201 | 3.9–39.4 mil |
| [USB MCU Programmer](https://github.com/Prateek-elec/usb-mcu-programmer-pcb) | 2 | 132 × 63 mm | 95 (94 / 1) | 78 / 79 | 152 | 7.9–39.4 mil |
| [Compact USB Programmer](https://github.com/Prateek-elec/compact-usb-programmer-pcb) | 4 | ≈ 62 × 30 mm | 104 (103 / 1) | 97 / 97 | 198 | 3.9–19.7 mil |
| [CAN Bus I/O Controller](https://github.com/Prateek-elec/can-bus-io-controller-pcb) | 4 | ≈ 90 × 114 mm | 160 (99 / 61) | 161 / 161 | 237 | 3.9–39.4 mil |
| [16-Channel Thermocouple Logger](https://github.com/Prateek-elec/16ch-thermocouple-logger-pcb) | 4 | ≈ 318 × 148 mm | 383 (373 / 10) | 286 / 286 | 496 | 3.9–39.4 mil |

Sizes marked ≈ are measured from the copper, because those boards had no final outline drawn.

## Gallery

### Portable Media Player

**[Full write-up →](https://github.com/Prateek-elec/portable-media-player-fm-radio-pcb)**

<img src="boards/portable-media-player-fm-radio/screenshot_all.png" alt="Portable Media Player all layers" width="100%"/>

6-layer, parts on both sides (155 top / 129 bottom), a fine-pitch BGA in the middle. **6 layers · 109 × 60 mm · 284 parts · 623 vias · traces 5.9–19.7 mil.**

<details><summary>Top and bottom layers</summary>

<table><tr>
<td width="50%"><img src="boards/portable-media-player-fm-radio/layout_top.png" alt="Portable Media Player top"/></td>
<td width="50%"><img src="boards/portable-media-player-fm-radio/layout_bottom.png" alt="Portable Media Player bottom"/></td>
</tr></table>

</details>

### Pulse Acquisition Controller (4L)

**[Full write-up →](https://github.com/Prateek-elec/pulse-acquisition-controller-4-layer-pcb)**

<img src="boards/pulse-acquisition-controller-4-layer/screenshot_all.png" alt="Pulse Acquisition Controller (4L) all layers" width="100%"/>

4-layer version of a large mixed-signal board; wide power pours up to 118 mil. **4 layers · 245 × 185 mm · 323 parts · 336 vias · traces 3.9–118.1 mil.**

<details><summary>Top and bottom layers</summary>

<table><tr>
<td width="50%"><img src="boards/pulse-acquisition-controller-4-layer/layout_top.png" alt="Pulse Acquisition Controller (4L) top"/></td>
<td width="50%"><img src="boards/pulse-acquisition-controller-4-layer/layout_bottom.png" alt="Pulse Acquisition Controller (4L) bottom"/></td>
</tr></table>

</details>

### Pulse Acquisition Controller (2L)

**[Full write-up →](https://github.com/Prateek-elec/pulse-acquisition-controller-2-layer-pcb)**

<img src="boards/pulse-acquisition-controller-2-layer/layout_all.png" alt="Pulse Acquisition Controller (2L) all layers" width="100%"/>

The same circuit as the 4-layer pulse-acquisition controller, re-laid out on **2 layers** (241 of 243 nets routed; the last two are ground). **2 layers · 245 × 185 mm · 323 parts · 657 vias · traces 11.8–118.1 mil.**

<details><summary>Top and bottom layers</summary>

<table><tr>
<td width="50%"><img src="boards/pulse-acquisition-controller-2-layer/layout_top.png" alt="Pulse Acquisition Controller (2L) top"/></td>
<td width="50%"><img src="boards/pulse-acquisition-controller-2-layer/layout_bottom.png" alt="Pulse Acquisition Controller (2L) bottom"/></td>
</tr></table>

</details>

### 4-Channel Precision ADC

**[Full write-up →](https://github.com/Prateek-elec/4ch-precision-adc-daq-pcb)**

<img src="boards/4ch-precision-adc-daq/screenshot_all.png" alt="4-Channel Precision ADC all layers" width="100%"/>

2-layer board with five copper-pour regions and power traces up to 78.7 mil. **2 layers · 105 × 116 mm · 192 parts · 351 vias · traces 7.9–78.7 mil.**

<details><summary>Top and bottom layers</summary>

<table><tr>
<td width="50%"><img src="boards/4ch-precision-adc-daq/layout_top.png" alt="4-Channel Precision ADC top"/></td>
<td width="50%"><img src="boards/4ch-precision-adc-daq/layout_bottom.png" alt="4-Channel Precision ADC bottom"/></td>
</tr></table>

</details>

### Enclosure Controller

**[Full write-up →](https://github.com/Prateek-elec/enclosure-climate-controller-pcb)**

<img src="boards/enclosure-climate-controller/screenshot_all.png" alt="Enclosure Controller all layers" width="100%"/>

2-layer board with most parts on the bottom side (79 of 105). **2 layers · 90 × 150 mm · 105 parts · 94 vias · traces 9.8–59.1 mil.**

<details><summary>Top and bottom layers</summary>

<table><tr>
<td width="50%"><img src="boards/enclosure-climate-controller/layout_top.png" alt="Enclosure Controller top"/></td>
<td width="50%"><img src="boards/enclosure-climate-controller/layout_bottom.png" alt="Enclosure Controller bottom"/></td>
</tr></table>

</details>

### Power Driver Interface

**[Full write-up →](https://github.com/Prateek-elec/power-driver-interface-pcb)**

<img src="boards/power-driver-interface/screenshot_all.png" alt="Power Driver Interface all layers" width="100%"/>

The biggest: 649 parts and 406 nets on 4 layers, a long board with heavy power routing. **4 layers · ≈ 471 × 172 mm · 649 parts · 652 vias · traces 11.8–118.1 mil.**

<details><summary>Top and bottom layers</summary>

<table><tr>
<td width="50%"><img src="boards/power-driver-interface/layout_top.png" alt="Power Driver Interface top"/></td>
<td width="50%"><img src="boards/power-driver-interface/layout_bottom.png" alt="Power Driver Interface bottom"/></td>
</tr></table>

</details>

### Wireless Audio Receiver

**[Full write-up →](https://github.com/Prateek-elec/wireless-audio-receiver-oled-pcb)**

<img src="boards/wireless-audio-receiver-oled/screenshot_all.png" alt="Wireless Audio Receiver all layers" width="100%"/>

4-layer board with GND planes and split power on L3; signals on the outer layers. **4 layers · ≈ 47 × 92 mm · 134 parts · 80 vias · traces 3.9–39.4 mil.**

<details><summary>Top and bottom layers</summary>

<table><tr>
<td width="50%"><img src="boards/wireless-audio-receiver-oled/layout_top.png" alt="Wireless Audio Receiver top"/></td>
<td width="50%"><img src="boards/wireless-audio-receiver-oled/layout_bottom.png" alt="Wireless Audio Receiver bottom"/></td>
</tr></table>

</details>

### AV Audio Mixer Amplifier

**[Full write-up →](https://github.com/Prateek-elec/av-audio-mixer-amplifier-pcb)**

<img src="boards/av-audio-mixer-amplifier/screenshot_all.png" alt="AV Audio Mixer Amplifier all layers" width="100%"/>

4-layer L-shaped board, 344 parts and 2,187 trace segments. **4 layers · 228 × 185 mm · 344 parts · 363 vias · traces 3.9–39.4 mil.**

<details><summary>Top and bottom layers</summary>

<table><tr>
<td width="50%"><img src="boards/av-audio-mixer-amplifier/layout_top.png" alt="AV Audio Mixer Amplifier top"/></td>
<td width="50%"><img src="boards/av-audio-mixer-amplifier/layout_bottom.png" alt="AV Audio Mixer Amplifier bottom"/></td>
</tr></table>

</details>

### Wireless Mic Receiver Mixer

**[Full write-up →](https://github.com/Prateek-elec/wireless-mic-receiver-mixer-pcb)**

<img src="boards/wireless-mic-receiver-mixer/screenshot_all.png" alt="Wireless Mic Receiver Mixer all layers" width="100%"/>

2-layer, 356 parts with 1,037 vias stitching the two layers together. **2 layers · 220 × 160 mm · 356 parts · 1,037 vias · traces 3.9–50 mil.**

<details><summary>Top and bottom layers</summary>

<table><tr>
<td width="50%"><img src="boards/wireless-mic-receiver-mixer/layout_top.png" alt="Wireless Mic Receiver Mixer top"/></td>
<td width="50%"><img src="boards/wireless-mic-receiver-mixer/layout_bottom.png" alt="Wireless Mic Receiver Mixer bottom"/></td>
</tr></table>

</details>

### AV Connector Breakout

**[Full write-up →](https://github.com/Prateek-elec/av-connector-breakout-pcb)**

<img src="boards/av-connector-breakout/screenshot_all.png" alt="AV Connector Breakout all layers" width="100%"/>

Small 2-layer connector / breakout board. **2 layers · ≈ 90 × 62 mm · 8 parts · 0 vias · traces 11.8 mil.**

<details><summary>Top and bottom layers</summary>

<table><tr>
<td width="50%"><img src="boards/av-connector-breakout/layout_top.png" alt="AV Connector Breakout top"/></td>
<td width="50%"><img src="boards/av-connector-breakout/layout_bottom.png" alt="AV Connector Breakout bottom"/></td>
</tr></table>

</details>

### Isolated Digital Output Module

**[Full write-up →](https://github.com/Prateek-elec/isolated-digital-output-module-pcb)**

<img src="boards/isolated-digital-output-module/screenshot_all.png" alt="Isolated Digital Output Module all layers" width="100%"/>

2-layer board with repeated channels. **2 layers · ≈ 84 × 120 mm · 62 parts · 109 vias · traces 3.9–39.4 mil.**

<details><summary>Top and bottom layers</summary>

<table><tr>
<td width="50%"><img src="boards/isolated-digital-output-module/layout_top.png" alt="Isolated Digital Output Module top"/></td>
<td width="50%"><img src="boards/isolated-digital-output-module/layout_bottom.png" alt="Isolated Digital Output Module bottom"/></td>
</tr></table>

</details>

### RS-485 Temp & Humidity Display

**[Full write-up →](https://github.com/Prateek-elec/rs485-temp-humidity-display-pcb)**

<img src="boards/rs485-temp-humidity-display/screenshot_all.png" alt="RS-485 Temp & Humidity Display all layers" width="100%"/>

2-layer board, routed with 102 vias. **2 layers · ≈ 79 × 89 mm · 74 parts · 102 vias · traces 3.9–19.7 mil.**

<details><summary>Top and bottom layers</summary>

<table><tr>
<td width="50%"><img src="boards/rs485-temp-humidity-display/layout_top.png" alt="RS-485 Temp & Humidity Display top"/></td>
<td width="50%"><img src="boards/rs485-temp-humidity-display/layout_bottom.png" alt="RS-485 Temp & Humidity Display bottom"/></td>
</tr></table>

</details>

### Isolated Digital Input Module

**[Full write-up →](https://github.com/Prateek-elec/isolated-digital-input-module-pcb)**

<img src="boards/isolated-digital-input-module/screenshot_all.png" alt="Isolated Digital Input Module all layers" width="100%"/>

4-layer board with repeated output channels. **4 layers · 97 × 164 mm · 108 parts · 201 vias · traces 3.9–39.4 mil.**

<details><summary>Top and bottom layers</summary>

<table><tr>
<td width="50%"><img src="boards/isolated-digital-input-module/layout_top.png" alt="Isolated Digital Input Module top"/></td>
<td width="50%"><img src="boards/isolated-digital-input-module/layout_bottom.png" alt="Isolated Digital Input Module bottom"/></td>
</tr></table>

</details>

### USB MCU Programmer

**[Full write-up →](https://github.com/Prateek-elec/usb-mcu-programmer-pcb)**

<img src="boards/usb-mcu-programmer/screenshot_all.png" alt="USB MCU Programmer all layers" width="100%"/>

Long 2-layer board, 132 × 63 mm. **2 layers · 132 × 63 mm · 95 parts · 152 vias · traces 7.9–39.4 mil.**

<details><summary>Top and bottom layers</summary>

<table><tr>
<td width="50%"><img src="boards/usb-mcu-programmer/layout_top.png" alt="USB MCU Programmer top"/></td>
<td width="50%"><img src="boards/usb-mcu-programmer/layout_bottom.png" alt="USB MCU Programmer bottom"/></td>
</tr></table>

</details>

### Compact USB Programmer

**[Full write-up →](https://github.com/Prateek-elec/compact-usb-programmer-pcb)**

<img src="boards/compact-usb-programmer/screenshot_all.png" alt="Compact USB Programmer all layers" width="100%"/>

Compact 4-layer board, 62 × 30 mm, 104 parts. **4 layers · ≈ 62 × 30 mm · 104 parts · 198 vias · traces 3.9–19.7 mil.**

<details><summary>Top and bottom layers</summary>

<table><tr>
<td width="50%"><img src="boards/compact-usb-programmer/layout_top.png" alt="Compact USB Programmer top"/></td>
<td width="50%"><img src="boards/compact-usb-programmer/layout_bottom.png" alt="Compact USB Programmer bottom"/></td>
</tr></table>

</details>

### CAN Bus I/O Controller

**[Full write-up →](https://github.com/Prateek-elec/can-bus-io-controller-pcb)**

<img src="boards/can-bus-io-controller/screenshot_all.png" alt="CAN Bus I/O Controller all layers" width="100%"/>

4-layer, parts on both sides, 8 plane regions. **4 layers · ≈ 90 × 114 mm · 160 parts · 237 vias · traces 3.9–39.4 mil.**

<details><summary>Top and bottom layers</summary>

<table><tr>
<td width="50%"><img src="boards/can-bus-io-controller/layout_top.png" alt="CAN Bus I/O Controller top"/></td>
<td width="50%"><img src="boards/can-bus-io-controller/layout_bottom.png" alt="CAN Bus I/O Controller bottom"/></td>
</tr></table>

</details>

### 16-Channel Thermocouple Logger

**[Full write-up →](https://github.com/Prateek-elec/16ch-thermocouple-logger-pcb)**

<img src="boards/16ch-thermocouple-logger/screenshot_all.png" alt="16-Channel Thermocouple Logger all layers" width="100%"/>

4-layer, 383 parts on a 318 mm long board. **4 layers · ≈ 318 × 148 mm · 383 parts · 496 vias · traces 3.9–39.4 mil.**

<details><summary>Top and bottom layers</summary>

<table><tr>
<td width="50%"><img src="boards/16ch-thermocouple-logger/layout_top.png" alt="16-Channel Thermocouple Logger top"/></td>
<td width="50%"><img src="boards/16ch-thermocouple-logger/layout_bottom.png" alt="16-Channel Thermocouple Logger bottom"/></td>
</tr></table>

</details>

## How the images were made

The main image for each board is a screenshot taken in PADS Professional, with all layers shown. Silkscreen text that names a client's product was blacked out. The top and bottom views were drawn from exported board data: each board was opened read-only through PADS's automation interface, and traces, vias, pads and outlines were exported and drawn with matplotlib. The 2-layer pulse-acquisition controller has no screenshot, so its main image is the drawn one. Nothing was changed or saved in the boards. Each board's page has screenshots of every layer.

## Applications

- Real-world PADS Professional example projects to open and study
- Seeing how layouts handle power, analog, RF and digital on 2-6 layers
- Hiring reference for PCB layout work

## FAQ

<details><summary><b>Can I open the files?</b></summary>

Yes. Each board has a design-files zip; open PCB/*.pcb in PADS Professional VX.2.12 or newer.

</details>

<details><summary><b>Can I manufacture them?</b></summary>

No. The designs belong to their owners and are shared for study only.

</details>

## Related searches

If you were looking for any of these, you are in the right place: **PADS Professional example projects** · **PADS layout examples** · **Xpedition PCB examples** · **PCB layout portfolio** · **multilayer PCB design examples** · **PADS Pro design files**.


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

---

<div align="center" id="support-this-project">

### ⭐ If this project helped you, give it a star

Stars help other engineers find it. Questions or ideas? Open an [issue](https://github.com/Prateek-elec/pads-professional-pcb-layouts/issues).

[![GitHub stars](https://img.shields.io/github/stars/Prateek-elec/pads-professional-pcb-layouts?style=social)](https://github.com/Prateek-elec/pads-professional-pcb-layouts/stargazers)
[![Share on X](https://img.shields.io/badge/Share-on%20X-000000?style=flat-square&logo=x)](https://twitter.com/intent/tweet?text=Check%20out%20pads-professional-pcb-layouts%20by%20%40Prateek-elec%20on%20GitHub%20&url=https%3A//github.com/Prateek-elec/pads-professional-pcb-layouts)
[![Share on LinkedIn](https://img.shields.io/badge/Share-on%20LinkedIn-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/sharing/share-offsite/?url=https%3A//github.com/Prateek-elec/pads-professional-pcb-layouts)

Designed by Prateek Sarkar, freelance PCB designer · [More projects](https://github.com/Prateek-elec)

</div>
