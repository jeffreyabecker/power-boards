# Power battery — a power-abstraction board

One small two-layer board that takes USB-C in, charges a 1S LiPo, and puts out a 5 V rail, a 3.3 V
rail bucked from it, the USB data pair and one LED line, on one link to the headless board plus one
cable for the pack. It knows nothing about the rest of Gardener: no pump, no panel, no headless
inlet.

Everything but the 3.3 V buck is one part, the **IP5356M** — PD sink, charger, power path and
boost. All numbers below are from `IP5356M-datasheet-en-V1.00.pdf`, which sits beside this file.

## The contract

| Connector | Part | LCSC | Pins |
| --- | --- | --- | --- |
| Link, to headless | IDC 1×10, 2.54 mm, `EasyEDA:IDC-TH_10P-P2.54-V-R2-C5-S2.54` | C429962 | 1 +5V, 2 +3V3, 3–4 GND, 5 LED, 6 BTN, 7 SDA, 8 D−, 9 SCL, 10 D+ |
| Battery | PH-2PVertical welding, 1×2, 2.0 mm | C64658 | 1 BAT+, 2 GND |

**5 V is 1.25 A, and the link is what sets it.** VOUT1 will give 3.1 A (§10, p. 13); the link and
its two ground contacts are the return, so the budget is the link's. The socket carries 3 A.

**3V3 is 500 mA and dies with 5 V**, because the buck is fed from it. There is no third state.

**The pack may supply 1 A of 5 V.** PH is rated 2 A per contact, and 1.25 A of 5 V from a flat
3.0 V cell is ~2.3 A at the pack, so the pack-sourced budget is 1 A (~1.85 A from the pack). On
USB the full 1.25 A is available because VBUS feeds the load.

**PH and not XH**, because bought 1S packs with a PCM arrive on PH and a pack that plugs in beats a
pack that has to be re-crimped.

## The power tree

```
USB-C J1 ──VBUS──┐
                 ├──► IP5356M ──LX── L1 2.2µH ──VSYS──┐
Pack ──J4── Q1 ──┴──BAT                       22µF ×2 │
                                                      ▼
                                    VOUT1 ── 5V ──┬──► J2 pin 1 ──► headless
                                                  └──► SY8088A ── 3V3 ──► J2 pin 2
```

One switch node serves both directions: charging bucks VBUS into BAT, discharging boosts BAT to
VOUT1. That is why a single inductor does both jobs.

## Pin assignment

| Pin | Name | Net | Note |
| --- | --- | --- | --- |
| 1 | LED2 | SDA | I²C SDA → J2 pin 7, with R3 3.3 kΩ to +3V3 |
| 2 | LED3 | — | open: VSET = **4.2 V** cell; also the INT output, unused |
| 3–7 | LX | LX | L1, and C6 100 nF bootstrap |
| 8 | BST | BST | C6's other end |
| 9 | LED4 | — | open |
| 10 | LED5 | — | open (this is the FCAP capacity pin; gauge unused) |
| 11 | LED6 | — | open |
| 12, 13, 38, 39 | VSYS | VSYS | C1, C2 22 µF, L1 |
| 14, 15 | VBUS | VBUS | J1 VBUS, C3 2.2 µF, C8 100 nF |
| 16, 17 | VIN | — | open: no second input port |
| 18 | BAT | VBAT | Q1 drain |
| 19 | AGND | GND | |
| 20 | VCC | VCC | 3.3 V LDO, 50 mA; C5 2.2 µF. Not a rail |
| 21 | KEY | KEY | SW1 shorts `BTN` to GND and reaches KEY through R6 10 kΩ; `BTN` is J2 pin 6 |
| 22 | NTC | NTC | R1 10 kΩ to GND, C7 100 nF |
| 23, 24 | DPB, DMB | — | open |
| 25, 26 | DPC, DMC | — | open: the socket's pair goes to J2 pins 8 and 10; PD is on CC |
| 27, 28 | CC2, CC1 | CC2, CC1 | J1 B5 and A5; internal 5.1 kΩ Rd |
| 29 | CL | — | open (lightning input) |
| 30–33 | DPA1, DMA1, DPA2, DMA2 | — | open |
| 34, 35 | VOUT2 | — | open |
| 36, 37 | VOUT1 | +5V | J2 pin 1, C4 2.2 µF, C9 100 nF, U2 IN and EN, D2 and D3 K2 |
| 41 | EP | GND | exposed pad |

The rest of the parts:

| Part | Connections |
| --- | --- |
| Q1 AO3401A | S to J4.1 (`BAT_PACK`), D to pin 18, G to GND — a reversed plug leaves it off |
| U2 SY8088A | IN and EN to +5V, GND, LX to L2 2.2 µH, FB to the R4/R5 divider |
| L1, L2 2.2 µH | L1 from `VSYS` to `LX`, the charge and boost switch node; L2 from U2's LX to `+3V3` |
| D2, D3 BAV99 | A1 to GND, K2 to +5V, COM on `USB_DP` and `USB_DN`: each line of the pair steers into one rail or the other |
| R2, R3 | 3.3 kΩ from SCL and SDA to +3V3 — this is what puts the chip in I²C mode |
| R4, R5 | 44.2 kΩ over 10 kΩ: 3.25 V from the buck's 0.6 V reference |
| D1 WS2812B | DIN from J2 pin 5 (`LED`), VDD to +5V, VSS to GND, DOUT open: C11 100 nF across it |

## What the host has to know

**The 5 V rail is a port, and the load opens it.** §11.9: "once the attachment is detected, the
boost will be turned on … so non-key solution are supported". SW1 only pulls `BTN` and KEY low, so
the headless board's own draw is still what opens the port.

**So do not sleep.** The port closes 16 s after its own current falls below ~60 mA, and the boost
closes after the total stays under ~60 mA for 32 s (§11.8, §11.9; §10, p. 14 gives 25/32/44 s). A
sleeping ESP32 draws microamps, so sleeping does not suspend the module — it loses its supply and
cold-boots later. Deep sleep needs a rail that is not a monitored port, which this board does not
have.

**A virgin board is dead until it is charged once.** §11.2: "The first time IP5356M access to the
battery, whatever the battery voltage, IC is in lock out state … only by entering charging status
can activate IP5356M's full function." Every unit gets a charge session in production.

**A flat pack cannot be started at all.** Same section: "In low battery state … IP5356M do not
support plug in detect function or key press activation function". Charging is the only way back.

**The bus is an identity line.** The 3.3 kΩ pull-ups to +3V3 make the bus idle high, which is what
tells a headless board this is the panel; the simple power board ties pin 3 to GND. The datasheet
publishes no I²C address and no register map, so nothing may key on either — the bus is a level.

**The LED is the host's.** D1's data input is the link's `LED` line, the same line the simple power
board's LED sits on, so the headless board owns the colour and this board only supplies it: +5V
here is a monitored port that closes when its load goes away, which is no way to drive a status
light on its own. The part is an XL-5050RGBC-WS2812B: a 5050 clone of the WS2812B with its pinout,
which JLCPCB assembles, in the WS2812B's own 5×5 mm land pattern with 100 nF beside it.

**The charge current is the part's.** No pin, no resistor: 2.9 A typ of input at 5 V, roughly 3 A
into the cell, tapering as the source sags or the die warms (§10, p. 12). The pack is specified to
take it, and the input loop backs off against a supply that cannot give it.

**Full load and full charge together exceed a 3 A source.** 1.25 A of 5 V plus 0.37 A for the 3.3 V
rail plus 2.9 A of charge is ~4.5 A, so the input loop lets the charge current fall to whatever is
left — about 1.7 A into the cell under a full load. Intended, not a fault.

## Parts

| Part | Part number | LCSC | Class | Qty | Unit | KiCad footprint | For |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Power-bank SoC | IP5356M_LBZ_CB | C46550232 | extended | 1 | $1.10 | `EasyEDA:QFN-40_L6.0-W6.0-P0.50-TL-EP4.5` | PD sink, charger, power path, boost |
| Buck | SY8088A | C41348272 | extended | 1 | $0.08 | `EasyEDA:SOT-23-5_L2.9-W1.6-P0.95-LS2.8-BL` | 5 V to 3.3 V, 1 A |
| Diode pair | BAV99 | — | basic | 2 | $0.01 | `Package_TO_SOT_SMD:SOT-23` | clamps D+ and D− to GND and +5V |
| P-MOSFET | AO3401A | C15127 | basic | 1 | $0.082 | `Package_TO_SOT_SMD:SOT-23` | battery reverse-polarity |
| Inductor, charge and boost | SWPA6045S2R2MT, 2.2 µH, 6×6 mm | C83455 | extended | 1 | $0.07 | `Inductor_SMD:L_Sunlord_SWPA6045S` | the switch node |
| Inductor, buck | SMNR4020-2.2UH, 2.2 µH, 4×4 mm | C135262 | extended | 1 | $0.053 | `EasyEDA:IND-SMD_L4.0-W4.0_LQH44PN2R2MP0L` | the buck's switch node |
| NTC strap | 0603WAF1002T5E, 10 kΩ | C25804 | basic | 1 | $0.002 | `Resistor_SMD:R_0603_1608Metric` | a defined temperature with no pack thermistor |
| I²C pull-ups | 0603WAF3301T5E, 3.3 kΩ | C22978 | basic | 2 | $0.002 | `Resistor_SMD:R_0603_1608Metric` | SDA, SCL, and the chip's I²C mode |
| Divider, upper | 0603WAF4422T5E, 44.2 kΩ | C23056 | extended | 1 | $0.002 | `Resistor_SMD:R_0603_1608Metric` | 3.3 V feedback |
| Divider, lower | 0603WAF1002T5E, 10 kΩ | C25804 | basic | 1 | $0.002 | `Resistor_SMD:R_0603_1608Metric` | 3.3 V feedback |
| Bulk, VSYS | 1206X5R226K160NT, 22 µF 16 V | C513771 | extended | 2 | $0.08 | `Capacitor_SMD:C_1206_3216Metric` | the converter's bulk |
| Output, 3.3 V | 1206X5R226K160NT, 22 µF 16 V | C513771 | extended | 1 | $0.08 | `Capacitor_SMD:C_1206_3216Metric` | the buck's output |
| Bypass, 2.2 µF | CL21B225KAFNNNE, 2.2 µF 25 V | C19110 | extended | 3 | $0.02 | `Capacitor_SMD:C_0805_2012Metric` | VBUS, VOUT1 and VCC |
| Bypass, 100 nF | CC0603KRX7R9BB104, 100 nF 50 V | C14663 | basic | 5 | $0.01 | `Capacitor_SMD:C_0603_1608Metric` | bootstrap, NTC, VBUS, VOUT1, the LED |
| USB-C receptacle | TYPE-C16PIN | C393939 | extended | 1 | $0.07 | `EasyEDA:USB-C-SMD_TYPE-C16PIN` | power and data in |
| Addressable LED | XL-5050RGBC-WS2812B, 5×5 mm 5050 | C2843785 | extended | 1 | $0.06 | `LED_SMD:LED_WS2812B_PLCC4_5.0x5.0mm_P3.2mm` | the link's `LED` line, in the WS2812B land pattern and pinout |
| Link header | IDC 1×10, 2.54 mm | C429962 | extended | 1 | — | `EasyEDA:IDC-TH_10P-P2.54-V-R2-C5-S2.54` | the headless link |
| Battery connector | PH-2PVertical welding, 1×2, 2.0 mm | C64658 | extended | 1 | $0.062 | `EasyEDA:CONN-SMD_PH2.0-1X2PW` | the 1S pack |

The two ICs are **$1.18** a board. The socket is the simple power board's, part for part — one
symbol and one land pattern in `libs`, nothing to keep in step.

`power_battery-bom.csv` beside this file is that table as an order: generated from the schematic
rather than typed, so its lines are what the board carries.

```
python tools/bom.py boards/power_battery/power_battery.kicad_sch --price --class
```

`--price` asks LCSC for each line's ladder and prints the price of one board's parts and the price
of the first order, every line rounded up to LCSC's minimum buy. `--class` asks JLCPCB's assembly
library whether each line is **basic** or **extended**, and puts that in the CSV: an extended part
carries a feeder fee of its own, per part and per order, so the class is a cost the price column
does not show.

## Layout

From §12, which is short and specific:

- The 2.2 µF on VBUS and on VOUT1 goes at the IC pin; a 100 nF goes at the USB connector, in
  parallel with it.
- The VSYS capacitors go as close as possible to the VSYS pins **and the exposed pad**, with wide
  copper and many vias, because that node carries both the charge and the boost current. The four
  VSYS pins are on both sides of the package and must be joined by copper no narrower than 100 mil.
- The NTC's 100 nF goes at the NTC pin (§11.14).
- Charge current is ~3 A from VBUS to BAT and the 5 V rail is 1.25 A, so those paths need width;
  the switch node needs the shortest loop from L1 through LX back to VSYS.
- **DN1 to DN2 and DP1 to DP2 are strapped on the PCB** — only one row of the socket makes contact
  for a given plug orientation. Same-net contacts are merged in the part, so each of the four GND
  and VBUS pads is two USB-C contacts. SBU1 and SBU2 stay open.
- The link's data pins carry eight milliamps of signal, so they are not a routing constraint.
- The WS2812's 100 nF goes at its own supply pins, next to the part.

## Open items

- **The link's ampacity is unread.** The 1.25 A of 5 V is a claim about the header it leaves on,
  and the 2.54 mm IDC header that replaced the two JST connectors is unread at C429962 — its two
  ground contacts are the return. Read the per-contact rating, at the current budget, before the
  figure is trusted.
- **The switch-node inductor's current ratings.** C83455 lists no Isat or Irms at JLCPCB — only
  inductance and tolerance — and that node carries the whole charge current, about 3 A, plus the
  boost's. Read both numbers, and the drop they are measured at, out of the Sunlord datasheet
  before the land pattern is trusted. The buck's inductor is settled: C135262 is 3.4 A rated, 3.4 A
  saturated, 46 mΩ, against a 1 A output.
- **The pack connector's 2 A.** PH carries the pack, so 1 A of pack-sourced 5 V is the ceiling until
  a pack is re-crimped to XH. Decide whether the budget stays at 1 A or the pack becomes the one
  cable the owner re-ends.
