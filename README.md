# Reviving two dead ASUS laptops – board-level diagnosis with an AI assistant

A dead **ASUS TUF A15 (FA507UV)** revived from a shorted charger IC and a melted multi-layer motherboard crater—followed by a bonus board-level revival of a dead **ASUS Vivobook 16 (R1605PA / X1605EA REV. 2.0)** using the spare `BQ24780S` chip from the same AliExpress order. This repo documents the whole process: symptoms, measurements, AI-annotated board diagrams, mistakes (including AI coordinate offsets), parts, rework, and full chat logs.

> **Status:** **BOTH LAPTOPS REPAIRED & REVIVED (November 2026).** On the TUF A15, replacing `BQ24780S` (`PU3000`) and `10 Ω` `PR3007` fixed the dead board, and after a 16.6 V probe-slip crater welded Layer 1 into internal Layer 2 GND, excavating the crater, rebuilding `PL3000` from internal coil ribs, reconstructing the Kelvin sense loop, and fixing battery socket `PCN5701` restored full Windows boot and charging. Using the second `BQ24780S` chip and bypassing a punctured input MOSFET then revived the dead Vivobook 16 into BIOS and Windows (just needing a new battery).

---

## TL;DR

- **Laptop:** ASUS TUF Gaming A15 2024 refresh (FA507UV), board `DA0NJSMBAF0` rev F (Quanta "NJS").
- **Symptom:** completely dead after the battery was disconnected and the touchpad area cleaned with 99% IPA. No charge LED, no fan, no reaction to a charger or to USB-C PD.
- **Charger and DC jack are fine** (20 V on the board).
- **Part 1 root cause:** the TI **BQ24780S** charger IC (`PU3000`) had an internal short on its 6 V regulator rail (**REGN = 1.23 V**, **71 Ω to ground**), and its 10 Ω VCC filter resistor (`PR3007`) had burned high-resistance (**10 kΩ**).
- **Part 2 complications & fix:** replacing `PU3000` and `PR3007` restored boot on AC, but probing the battery sense resistor caused a 16.6 V probe-slip spark that shorted `+CHG_V` to Layer 2 GND (**1.2 Ω**) and snapped `PL3000`'s rear leg. Excavating the crater, rebuilding `PL3000` from internal coil ribs, rerouting `SRN`/`SRP` Kelvin sense traces onto clean PCB copper with a calibrated copper shunt, and fixing a melted contact in battery socket `PCN5701` restored full charging and battery operation.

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
README.md                      this write-up (TUF Part 1 + Part 2 + Vivobook Part 3 + gallery)
docs/chat-log.md               Part 1 condensed log (diagnosis with Claude)
docs/chat-log-part2.md         Part 2 condensed log (rework & revival with Antigravity)
docs/chat-log-part3-vivobook.md Full Part 3 transcript (ASUS Vivobook 16 R1605PA revival)
docs/repair-summary.md         Part 1 one-page handoff summary
docs/repair-summary-part2.md   Part 2 technical summary
docs/full-conversation-log.md  unabridged Part 2 transcript
images/                        board photos, AI test-point maps, and Vivobook repair diagrams
images/gallery/                10 Swedish summary collages used in the SweClockers competition entry
```

## Notes on the files

- The full motherboard boardview (`.cad`) is **not** included. It is ASUS/Quanta intellectual property.
- The photos exclude checkout screenshots and any photo showing an SSD/drive serial number.

---

## Rework & Revival (Part 2 – Antigravity)

Where Part 1 ended with `PC3012` replaced and still reading continuity across its pads, Part 2 covers the chip swap, an accidental short circuit, multi-layer PCB excavation, and full restoration.

### 1. Replacing the BQ24780S (`PU3000`) and `PR3007` (10 Ω)
Removing `PC3012` again showed the empty REGN pad still measured **75 Ω to ground**, proving the short was inside the `PU3000` chip.
- Masked the surrounding SMD components with Kapton tape, desoldered the old BQ24780S with hot air, and soldered the replacement chip and `PC3012`.
- After reflow and IPA cleaning, **REGN to ground jumped to 55 kΩ** (short cleared).
- `PR3007` (the 10 Ω VCC filter resistor feeding Pin 28) measured **10 kΩ** out of circuit—it had burned high-resistance during the original failure. Temporarily bridging it and later fitting a `10R0` resistor brought **VCC = 19 V**, **REGN = 6.0 V**, **ACDET = 2.6 V**, and **VIN = 19 V**.

![New BQ24780S soldered in place](images/10-new-bq24780s-soldered.jpg)
![Corrected BQ24780S and REGN layout](images/d02-corrected-bq24780s-regn.png)

### 2. Standby rails (`+5V_S5` / `+3V_S5`) and first BIOS POST
Checking `PL1000` (5 V) and `PL1001` (3.3 V) confirmed both standby rails were alive, and after reseating an unseated keyboard/power-button ribbon cable, **the laptop posted into BIOS** on the AC adapter.

![First BIOS POST on AC adapter](images/11-first-bios-post-ac-only.jpg)

### 3. The charging fault and accidental probe-slip spark
Once reassembled, the laptop ran on AC but the battery stayed at 5–6% without taking a charge. While probing around current sense resistor `PR3023` (10 mΩ) at 16.6 V, the multimeter probe slipped and bridged `+CHG_V` to the adjacent GND plane at capacitor `PC3060`.
- An intense spark/flash welded Layer 1 copper into internal Layer 2 GND, creating a **1.2 Ω dead short to ground** across `BAT+` and `+CHG_V`.
- Attempting to solder a wire shunt without full crater isolation caused a second flash when reconnecting the battery, destroying the original Kelvin sense vias.

![Probe-slip burn crater at PC3060 and PR3023](images/12-probe-slip-crater-burn.jpg)
![Crater insulated with Kapton tape](images/13-crater-excavation-kapton.jpg)

### 4. Crater excavation, inductor rebuild & Kelvin trace reconstruction
Instead of condemning the board, the charging path was rebuilt step by step:
1. **Layer 2 excavation:** Desoldered `PC3060` and the remains of `PR3023`, mechanically scraped and peeled the melted copper flap away from Layer 2 GND, and insulated the crater floor with multi-layer Kapton tape. Resistance to GND climbed back to **> 2000 kΩ**.
2. **Inductor coil-rib rebuild:** The rear SMD leg of `PL3000` (2.2 µH / 8 A) snapped off flush. Donor router inductors (`4R7`, `6R8`, `100`) had the wrong inductance and ~2 A saturation ratings, so the outer coating on the original `2R2` core was scraped back to expose the internal copper winding ribs and bridged to the `24780-LX` pad with solder.
3. **Kelvin sense traces & shunt:** Cut the shorted crater sense vias, scraped solder mask off the `SRN` (left) and `SRP` (right) surface traces in undamaged blue PCB territory, and arched a calibrated 2–3 strand copper shunt wire over Kapton tape from Fuse `PF5701` (`BAT+`) to `PL3000` (`+CHG_V`).

| Check (unpowered) | Result |
|---|---|
| Fuse `PF5701` (`BAT+`) to GND | > 2000 kΩ (no beep) |
| Inductor `PL3000` (`+CHG_V`) to GND | > 2000 kΩ (no beep) |
| Top inductor pad (`24780-LX`) to GND | ~470 kΩ – 1500 kΩ (normal cap charging) |
| Across shunt (Fuse to Inductor bottom pad) | 0.0–0.1 Ω (solid beep) |

![Scratched Kelvin sense traces](images/14-scratched-kelvin-sense-traces.jpg)
![Snapped rear leg of PL3000](images/15-snapped-inductor-leg.jpg)
![Inductor repaired with jumper to internal coil ribs](images/16-inductor-repaired-jumper.jpg)
![Step-by-step final connection map](images/d03-step-by-step-final-connection.png)
![Shunt wire bridge arched over Kapton tape](images/17-shunt-wire-bridge-installed.jpg)

### 5. Solving the 14.5 V battery connector mystery
With the shunt wired, the charger output jumped between **15.5 V and 17.4 V** ("battery hunting"), BIOS showed **0%**, and the orange LED blinked identically whether the battery was plugged in or not—yet the unplugged battery cable measured a healthy **14.6 V**.
- Measuring from the **red wire terminal on the plugged-in cable** to chassis GND gave **14.5 V**, while chassis GND to the top pad of `PF5701` gave **~0 V**, and measuring directly between the **red wire terminal and `PF5701`** gave **14 V**—proving the black ground pins were seated, but an open mechanical gap existed on the positive pins.
- Inspection revealed melted plastic on the right corner of socket `PCN5701` and a ragged front lip on the white plug preventing Pins 1 & 2 (`P_MBAT`) from seating. Pressing the plug down immediately brought 14 V to `PF5701` (pulling `BAT_PRS#` low via `PQ5705`) and BIOS showed **Battery at 23%**.

![Fuse PF5701 Pin 1 vs Pin 2 test map](images/d05-fuse-pf5701-test.png)
![Charred corner of battery socket PCN5701](images/18-charred-battery-socket-pins.jpg)
![Melted front lip on white battery plug](images/19-battery-cable-plug-damage.jpg)

### 6. Final verification, cleanup & shielding
After repairing the plug seating and securing the harness with Kapton tape, the laptop **powered on with and without the AC charger and actively charged the battery**. Both sides of the motherboard were scrubbed with 99% IPA and inspected for stray copper hairs, full Kapton shields were applied (with screw-hole ground donuts cleared), and the laptop has been running stably under daily use.

![BIOS showing battery at 23% and actively charging](images/20-success-bios-charging-23pct.jpg)
![TUF A15 booted into Windows and actively charging at 42%](images/27-tuf-running-windows-42pct.jpg)
![Light shining through the excavated motherboard crater](images/26-tuf-crater-light-through-board.jpg)
![Cleaned motherboard back side](images/23-cleaned-board-back.jpg)
![Final Kapton insulation shield](images/24-final-kapton-insulation-bottom.jpg)

### Additional TUF AI diagnostic & repair blueprints
- [Solder-bridge inspection (`PU3000` vs factory)](images/d15-pu3000-solder-bridge-inspection.png)
- [Standby rails (`PL1000` +5 V, `PL1001` +3.3 V) & `PR3000`](images/d13-power-rails-standby-coils.png)
- [DDR5 & standby rails + `DOOR_OPER_CUT#` sensor check](images/d17-ram-standby-rails.png)
- [Topside live charging test map (`PL3000`, `PR3023`, `PF5701`)](images/d14-topside-live-charging-test-map.png)
- [Super-zoom crater short autopsy](images/d11-superzoom-short-locations.png)
- [Kapton wiring & Kelvin trace blueprint](images/d12-kapton-wiring-blueprint.png)

---

## Mistakes and lessons from Part 2

- **Gemini 3.8 Flash coordinate offset on board close-ups:** While Gemini 3.8 Flash (`High`) reasoned well in text during Oct 23–27, its visual bounding boxes and probe arrows on zoomed motherboard photos repeatedly suffered from large coordinate offsets—pointing at blank PCB traces, mislabeling `PL1000`, pointing out a transistor as `PR3000`, and missing pads around `PR3020` (`3R3`) until manually corrected and switched to a stronger model ([see offset example](images/d16-pr3020-offset-example.png)). Always cross-check AI photo overlays against silkscreen/boardview before soldering or probing!
- **Don't probe live 16 V high-current nodes without an insulated probe tip:** A 1 mm slip across `PR3023` and `PC3060` welded copper into Layer 2 GND and nearly totaled the board.
- **Account for multimeter lead offset:** Cheap meters can show ~4.9 Ω with probes shorted together; subtracting lead offset prevents misreading healthy mΩ paths.
- **Measuring voltage from a plugged-in cable's red wire to chassis GND only proves the ground side is connected:** It does not prove positive voltage is crossing into the board—always measure across the connector interface (`red wire` $\rightarrow$ `fuse`) to catch an open pin contact.
- **Clear Kapton tape off copper screw-hole rings:** Those copper donuts are chassis ground points; covering them insulates the motherboard from chassis ground and risks tearing the tape when driving screws.

---

## Bonus Revival (Part 3 – ASUS Vivobook 16 `R1605PA` / `X1605EA REV. 2.0`)

Having bought a 2-pack of `BQ24780S` chips for ~13 kr, the spare chip went straight into reviving a second completely dead laptop—a girlfriend's **ASUS Vivobook 16 (`R1605PA-MB155W`, board `X1605EA REV. 2.0`)** with 0 V on `AC_BAT_SYS` (`R010`), a collapsed LDO (`REGN = 0.5 V`), and a punctured second input MOSFET (`1.5 Ω` Gate-Source short).

1. **Replaced charging controller (`BQ24800` $\rightarrow$ spare `BQ24780S`):** Reflowed VCC (`Pin 28`) and PGND (`Pin 22`), bringing **REGN = 6.0 V**, **ACOK = 5.0 V**, and restoring **1.2 V** DDR4 (`PL8601`).
2. **Input MOSFET bypass at DC-IN:** Removed the shorted second input MOSFET and bridged `20 V` directly across to `R010` using a heavy-duty copper jumper.
3. **Kapton insulation & BIOS revival:** Insulated both the `BQ` IC / `J6002` battery connector side and the DC-IN MOSFET bypass with Kapton tape—bringing the Vivobook straight into **ASUS BIOS** (only needing a fresh battery pack).

👉 **Full transcript:** [docs/chat-log-part3-vivobook.md](docs/chat-log-part3-vivobook.md)

![Vivobook CAD boardview annotated](images/v01-vivobook-boardview-top-annotated.png)
![Vivobook MOSFET bypass guide](images/v02-vivobook-m1-m2-bypass-guide.jpg)
![Vivobook BQ24800 test points](images/v03-vivobook-bq24800-annotated.jpg)
![Vivobook post-solder verification](images/v04-vivobook-post-solder-bq-check.jpg)
![Vivobook spark diagnostic points](images/v05-vivobook-spark-diagnostic-points.jpg)
![Vivobook Kapton insulation completed](images/v06-vivobook-kapton-insulation-completed.jpg)
![Vivobook 16 revived into ASUS BIOS](images/v07-vivobook-bios-revived.jpg)

---

## SweClockers Competition Summary Gallery (Swedish)

The 10 annotated summary collages created for the [SweClockers "Gick inte. Nu går det." entry](https://projekt.sweclockers.com/asus/bidrag/a2ba2e7d-05c0-41e3-9b10-368906067c2f) are archived in [`images/gallery/`](images/gallery):

1. [01_jag_ar_redskapet_ai_ar_hjarnan.jpg](images/gallery/01_jag_ar_redskapet_ai_ar_hjarnan.jpg)
2. [02_verktyg_och_priser.jpg](images/gallery/02_verktyg_och_priser.jpg)
3. [03_krater_och_skalpellkirurgi.jpg](images/gallery/03_krater_och_skalpellkirurgi.jpg)
4. [04_ai_diagnos_bq24780s.jpg](images/gallery/04_ai_diagnos_bq24780s.jpg)
5. [05_mikrokomponenter_pa_fingret.jpg](images/gallery/05_mikrokomponenter_pa_fingret.jpg)
6. [06_ai_matpunkter_och_sakerhetssensor.jpg](images/gallery/06_ai_matpunkter_och_sakerhetssensor.jpg)
7. [07_rekonstruktion_och_badkarssaker.jpg](images/gallery/07_rekonstruktion_och_badkarssaker.jpg)
8. [08_ai_kraterobduktion_och_kopplingsschema.jpg](images/gallery/08_ai_kraterobduktion_och_kopplingsschema.jpg)
9. [09_vivobook_ai_boardview_och_brygga.jpg](images/gallery/09_vivobook_ai_boardview_och_brygga.jpg)
10. [10_flickvans_vivobook_lever.jpg](images/gallery/10_flickvans_vivobook_lever.jpg)
