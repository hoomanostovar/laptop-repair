# Reviving a dead ASUS TUF A15 (FA507UV) – board-level diagnosis with an AI assistant

A laptop that died right after a touchpad cleaning, traced down to the charger IC on the motherboard using a multimeter, a boardview file and a long conversation with Claude. This repo documents the whole process: symptoms, measurements, reasoning, mistakes, parts and rework.

> **Status:** **REPAIRED & FULLY RESTORED (November 2026).** The laptop charges to 100%, runs on battery and AC, and has survived days of real-world gaming workloads without issue. See [docs/repair-summary-part2.md](docs/repair-summary-part2.md) and [docs/full-conversation-log.md](docs/full-conversation-log.md) for the complete second-half rework and revival.

---

## TL;DR

- **Laptop:** ASUS TUF Gaming A15 2024 refresh (FA507UV), board `DA0NJSMBAF0` rev F (Quanta "NJS").
- **Symptom:** completely dead after the battery was disconnected and the touchpad area cleaned with 99% IPA. No charge LED, no fan, no reaction to a charger or to USB-C PD.
- **Charger and DC jack are fine** (20 V on the board).
- **Root cause hypothesis:** the TI **BQ24780S** charger IC never starts. Its internal 6 V regulator (REGN) sits at **1.23 V**, and REGN measures **71 Ω to ground** (should be tens of kΩ). So the input MOSFET gate is never driven and the board never gets power. The battery also reads 0 V, probably because its protection tripped.
- **Suspects:** either the REGN capacitor `PC3012` (4.7 µF, 0402) or the charger IC itself. The cheap fix is replacing the capacitor, otherwise the IC.

---

## The machine

| | |
|---|---|
| Model | ASUS TUF Gaming A15 (FA507UV), 2024 refresh |
| Motherboard | DA0NJSMBAF0 rev F (Quanta "NJS"), boardview available |
| Battery | C41N2013-1, 4-cell, 15.4 V, 88 Wh |
| Charger IC | TI BQ24780S (`PU3000`), WQFN-28 |
| Input MOSFETs | Nikos PKCH2BB (`PQ3000`/`PQ3001`) |

![Battery connector and board number](images/04-board-number-bat-connector.jpg)

---

## What happened

1. Bottom cover off, **battery disconnected**, touchpad cable disconnected.
2. Touchpad sides cleaned with 99% isopropanol and a toothbrush.
3. After reassembly: dead. Nothing at all.

Tried without success: EC reset (with and without charger), reseating every ribbon and the battery connector, a 65 W+ USB-C PD charger, letting the board dry.

---

## Diagnostic path

The idea was to follow the power from the jack into the board and find where it stops.

### 1. Is the charger good?
20 V at the plug and at the DC jack on the board. Yes.

### 2. Is the battery the problem?
Battery pack reads **0 V** at its pads and its connector. The BAT socket on the board only has 0.2 V with the charger connected. A tripped protection circuit is a common cause, but a healthy board would normally wake the battery by applying charge voltage. So the board itself isn't working.

### 3. Does power pass the input stage?
- Input TVS diode `EE7` is healthy (no short).
- The 2R2 charging chokes read 0 V, and their resistance climbs from about 20 Ω as the capacitors charge, so there is **no short** on the rail.
- The first input MOSFET has **20 V on its drain and 0 V on its source and gate**. It is never switched on.

![Input MOSFET and TVS diode](images/01-input-mosfet-and-tvs.jpg)
![Measurement points on the input MOSFET](images/a1-input-mosfet-measure-points.jpg)

### 4. Why is the gate not driven?
The boardview shows the gate is driven by the BQ24780S charger IC, which switches the MOSFET on by itself once:
1. VCC is valid,
2. the adapter-detect pin (ACDET) is above about 2.4 V, and
3. no protection (AC-cut, overvoltage) holds it off.

All of these were checked on the diodes next to the battery connector.

![Adapter-detect area, overview](images/a4-adapter-detect-overview.jpg)
![Adapter-detect points, zoom](images/a5-adapter-detect-zoom-T-B-points.jpg)

| Check | Result |
|---|---|
| Adapter input | 20 V |
| Charger IC supply (VCC) | 18.9 V, OK |
| AC-cut line | about 4 V |
| ACDET | 2.2 V, later 2.55 V after cleaning that side with IPA (needs more than 2.4 V) |
| ACDET resistance to GND (unpowered) | 27 kΩ, correct |
| Overvoltage-protection transistor | off (all legs 0 V), not the cause |

So the chip has power and sees the adapter, yet it doesn't switch the MOSFET on.

### 5. The charger IC's own regulator is dead
With the board turned over, the BQ24780S and its capacitors are on the back side.

![Charger IC and measuring points](images/a6-charger-ic-vcc-regn-ovp-points.jpg)
![Charger IC close-up](images/08-charger-ic-closeup.jpg)

- **REGN reads 1.23 V** (it should be about 6 V with VCC and ACDET valid).
- **REGN to GND = 71 Ω in both probe directions**, and the same across the REGN capacitor. It should be tens of kΩ.
- The node on the other side of the 102 kΩ resistor (ILIM) reads 5.3 kΩ instead of about 21 kΩ, which also points at the chip.
- Cleaning the area with IPA didn't change anything.

The boardview lists only three things on the REGN net: the capacitor `PC3012`, a 102 kΩ resistor, and the chip's REGN pin. So it is **either the capacitor or the chip**.

---

## Using the boardview with an AI

The `.cad` boardview file is plain GenCAD text. Claude parsed it (components, shapes and nets) and:
- found which chip drives the input MOSFET gate and which resistors form the adapter-detect divider,
- fitted the boardview coordinates to the user's photos to mark exactly where to measure,
- looked up datasheets (TI BQ24780S, Nikos PKCH2BB) to know the expected voltages.

![Annotated measurement points](images/a2-power-rail-inductor-points.jpg)

---

## Mistakes and corrections along the way

Being honest about where the diagnosis went wrong makes this more useful:

- `EE7` was first guessed to be a fuse. It's a TVS protection diode (checked by resistance to GND).
- The ITE chips and the MPS chips on the board were wrongly considered as charger candidates. They are the USB-C/EC chip and the CPU/GPU power controllers.
- The boardview lists a **BQ24800**, but the physical chip is a **BQ24780S**. Same pinout, but the exact type matters when buying a replacement.
- A couple of readings were retaken after poor probe contact (for example a 0 V on a drain pin that should match its neighbours, and an odd "24 V" reading).
- Continuity mode was used on a powered board once. Don't: the meter injects current and gives false readings.

---

## Parts and tools bought

| Item | About |
|---|---|
| BQ24780SRUYR, 2 pcs (AliExpress, in tape, markings match) | 13 kr + shipping |
| 4.7 µF 0402 X7R/X5R 16 V capacitors | 15 kr |
| Sn62/Pb36/Ag0.4 solder paste, 15 g | 49 kr |
| 559 flux + desoldering braid | 36 kr |
| Kapton tape | 44 kr |
| Podofo 700 W hot-air station (858D type) | about 290–320 kr |

Original capacitor spec from the boardview: `MLCC 4.7UF/10V (0402) X5R, Darfon C1005X5R475KDT`.

![New chip next to the old one](images/09-old-chip-next-to-new-chip.jpg)

---

## Rework notes

1. Remove `PC3012` and measure the empty REGN pad to GND. If it jumps to tens of kΩ, the capacitor was the fault.
2. If it stays at about 71 Ω, replace the BQ24780S (pin-1 dot orientation photographed before removal).
3. Before power, check: REGN to GND in tens of kΩ, ACDET to GND about 27 kΩ, VCC not near 0 Ω, and no bridges.
4. First power test (charger only, battery out): REGN about 6 V, ACDET above 2.4 V, MOSFET gate about 6 V above its source.

What happened in practice: the capacitor was stubborn to remove (it needed paste to come off), and after fitting the new one there was **continuity across its pads**. That may be a solder bridge under the 0402, or just the original REGN short, which would point back to the chip. Flux smoked and left residue even at high temperature.

---

## Lessons learned

- Find where the voltage stops, not where it should start. A multimeter plus a boardview is enough to localise a dead-board fault.
- Check both ends of a suspected part, and always re-measure odd readings.
- Residue from IPA cleaning can pull sensitive nodes (like ACDET) down. Clean and dry before concluding a chip is dead.
- Buy parts that match the board exactly, and a decent flux before starting the hot-air work.

---

## Repo contents

```
README.md                 this write-up
docs/chat-log.md          condensed log of the whole conversation
docs/repair-summary.md    one-page handoff summary
images/                   board photos and annotated measurement points
```

## Notes on the files

- The full motherboard boardview (`.cad`) is **not** included. It is ASUS/Quanta intellectual property.
- The photos exclude the screenshots of shopping carts, and any photo showing a drive serial number.

---

## Part 2 – Rework, Excavation, Inductor Rebuild & Revival

The second half of this repair traversed several extreme hurdles and successfully brought the motherboard back to 100% operation:

1. **BQ24780S IC Replacement:** The old charger IC was desoldered with hot air, a new chip was mounted, and a VCC bridge at PR3007 was cleared, bringing REGN to **6.0 V** and restoring VIN.
2. **Layer 2 Ground Short Excavation:** A slipped probe caused a 16.6 V short that melted surface copper into the internal ground plane (1.2 Ω dead short). The burned FR4 crater around PC3060 was mechanically excavated and insulated with Kapton tape.
3. **Inductor Coil Rib Rebuild:** The main 2.2 µH buck inductor (PL3000) had its rear SMD leg snapped off. Rather than using unsuitable router donor inductors, a bridge was soldered directly into the exposed internal copper coil ribs.
4. **Kelvin Sense Trace Reconstruction:** Solder mask was scraped off the SRN and SRP surface traces in clean PCB territory to restore current sense feedback across a calibrated copper shunt wire.
5. **Battery Socket Harness Repair:** Deformed pins and melted nylon slag in battery connector PCN5701 were repaired, restoring 14.5 V to BAT+ and pulling BAT_PRS# low.

![Repaired laptop running in BIOS](images/21-workbench-laptop-running.jpg)

### Full Documentation Links
- **[docs/repair-summary.md](docs/repair-summary.md)**: Initial diagnosis and measurements leading to the BQ24780S discovery.
- **[docs/repair-summary-part2.md](docs/repair-summary-part2.md)**: Detailed technical breakdown of the rework, excavation, inductor rebuild, and charging circuit revival.
- **[docs/chat-log.md](docs/chat-log.md)**: Condensed initial chat log with Claude.
- **[docs/full-conversation-log.md](docs/full-conversation-log.md)**: Complete chronological transcript of the entire interactive repair journey with Antigravity (Google DeepMind).
