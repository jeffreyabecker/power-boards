# Shared libraries

One set of libraries for both boards in this repository, so a part pulled in once is the same part
everywhere. Each board's `fp-lib-table` and `sym-lib-table` reach them as `${KIPRJMOD}/../libs/…`,
which resolves from either board folder; nothing is vendored twice.

These libraries came with the boards when they moved out of
[gardener-board](https://github.com/jeffreyabecker/gardener-board). Only the parts the two power
boards use live here; the pressure sensor, ESP32 and enclosure libraries the other boards need
stayed behind. `IDC-TH_10P-P2.54-V-R2-C5-S2.54` is also in gardener-board's copy of
`EasyEDA.pretty`, which its headless board uses, so a change to it should be made in both.

## EasyEDA

`EasyEDA.kicad_sym` and `EasyEDA.pretty` are converted from the EasyEDA library data with
[easyeda2kicad](https://github.com/uPesy/easyeda2kicad) 1.0.1 in one call over the parts below, then
upgraded with `kicad-cli fp upgrade`:

| LCSC | Part | Symbol | Footprint | Board |
| --- | --- | --- | --- | --- |
| C393939 | TYPE-C16PIN, Type-C socket | `TYPE-C16PIN` | `USB-C-SMD_TYPE-C16PIN` | both |
| C64658 | PH-2PVertical welding, the 1S pack header | — | `CONN-SMD_PH2.0-1X2PW` | power battery |
| C429962 | 321010SG0ABK00A01, 2.54 mm 2×5 IDC header, through-hole | — | `IDC-TH_10P-P2.54-V-R2-C5-S2.54` | both |
| C46550232 | IP5356M_LBZ_CB, power-bank SoC | `IP5356M_LBZ_CB` | `QFN-40_L6.0-W6.0-P0.50-TL-EP4.5` | power battery |
| C41348272 | SY8088A, buck | `SY8088A` | `SOT-23-5_L2.9-W1.6-P0.95-LS2.8-BL` | power battery |
| C135262 | SMNR4020-2.2UH, the buck's inductor | — | `IND-SMD_L4.0-W4.0_LQH44PN2R2MP0L` | power battery |
| C1121889 | TS-1102US-B-F, right-angle tact switch | — | `SW-SMD_TS-1102US-B-F` | power battery |
| C2885134 | TS-1102US-C-I, right-angle tact switch | — | `SW-SMD_TS-1102US-C-I` | simple power |
| C5346354 | CH32V003J4M6, microcontroller | `CH32V003J4M6_C5346354` | `SOP-8_L4.9-W3.8-P1.27-LS6.0-BL`, not vendored | simple power |

Two power-battery parts need their own symbols, because no standard KiCad library carries an IP5356M
or a SY8088A, and the socket and the microcontroller need theirs for the same reason. The headers
are wired to KiCad's own `Connector_Generic` symbols and the buck's inductor to `Device:L`, so only
their land patterns are vendored, and the anchors the PH pattern carries stay off the net: pads 3
and 4.

The generator's IC symbols arrive with every pin `unspecified` except where it guessed — the
IP5356M's QFN-40 land pattern included, whose 41st pad is the exposed pad and takes the ground net
like any other.

The TS-1102US-B-F is superseded by the TS-1102US-C-I; the power battery board still carries the
-B-F.

The generator declares every pin `unspecified`, which makes ERC report every connection it makes.
The socket's symbol pins carry their real electrical types instead: `passive`.

The names are the generator's, which spell out the geometry.

Adding a part does not mean regenerating the library. The generator merges into an existing
library rather than replacing it, so a new part comes in by running the converter over that part's
LCSC number alone: it appends the symbol and the footprint and leaves every other file as it
stands, hand-edits included. A new footprint still arrives in the legacy `(module ...)` syntax and
takes `kicad-cli fp upgrade` like the rest. Emptying `EasyEDA.kicad_sym` and `EasyEDA.pretty/` and
running the converter over the full list is the rebuild from scratch, and it is what throws away
the hand-edits above — the real pin electrical types on the socket — and puts every footprint back
in legacy syntax; reserve it for a wholesale change such as moving to a new converter version, not
for adding a part.

The footprints are stored in KiCad 10's own format: the generator writes them in the legacy
`(module ...)` syntax, so `kicad-cli fp upgrade` rewrote them once after conversion. Their model
paths point into `EasyEDA.3dshapes/` and `Espressif.3dshapes/`, neither of which is vendored, so the
3D viewer shows nothing for these parts until a model is dropped in there.
