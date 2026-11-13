# ASUS TUF A15 (FA507UV) – dead after touchpad cleaning: diagnosis summary

Handoff of a long troubleshooting chat with Claude. Everything under "Measurements" was measured by the user with a multimeter. Everything under "Inferences" is reasoning that came from Claude and the boardview file, and is not proven.

## Device and background
- ASUS TUF Gaming A15/F15 2024 refresh, model FA507UV
- Motherboard: **DA0NJSMBAF0 rev F** (Quanta "NJS"). The user has the boardview (.cad) file.
- Battery: C41N2013-1 (4-cell, 15.4 V, 88 Wh)
- The user is experienced with SMD soldering. They have a basic 858D-type hot-air station, Kapton tape, solder paste (Sn62/Pb36/Ag0.4), 559 flux, desoldering braid, new 4.7 µF 0402 X5R 16 V capacitors, and BQ24780SRUYR chips from AliExpress (2 pcs, in tape, same marking and footprint as the original).

## What happened
1. The user opened the laptop, **disconnected and removed the battery**, disconnected the touchpad, and cleaned around the touchpad with 99% IPA and a toothbrush.
2. After reassembly the laptop is completely dead: no charge LED, no fan twitch, no response to the power button.
3. Tried without success: EC reset (battery connected and disconnected, 40 s power-button hold), reseating all ribbons and the battery connector, and a USB-C PD charger (65 W+).

## Measurements (before any rework)
- Charger and DC jack on the board: **20 V**
- Battery pack: **0 V** at the connector and at its pads. The BAT socket on the board reads 0.2 V with the charger connected.
- Input TVS diode "EE7": healthy, no short, 45 kΩ on the input side
- 2R2 chokes (charger and other rails): 0 V powered. Unpowered, resistance starts at about 20 Ω and climbs, so **no short**.
- Input MOSFET (Nikos PKCH2BB, boardview **PQ3000/PQ3001**, N-channel, 5×6 package):
  - Drain pins: **20 V**
  - Source pins: 0 V
  - **Gate: 0 V**, so the MOSFET is never switched on
- Main rail capacitors: about 3.4 V (standby or leakage)
- 2N7002K (marking K72) next to EE7: not faulty (resistances 140 kΩ, 170 kΩ and 300 Ω, no short)
- Four "355" diodes near the battery connector (boardview identifies these as the charger's supply/adapter-detect network):
  - Adapter input: 20 V
  - Charger chip VCC (measured at its capacitor): **18.9 V** (about 20 V at the diode)
  - AC-cut line: about 4 V
  - **ACDET (adapter detect) at the T4 diode: 2.2 V** initially. The expected value is about 2.7 V, and the BQ24780S needs more than 2.4 V.
  - ACDET resistance to GND, unpowered: **27 kΩ**, which is correct
  - After cleaning that side with IPA, ACDET rose to **2.55 V**. Some of the earlier drop was probably residue leakage.

## Charger IC (other side of the board)
- IC marking: **BQ24780S** (TI, WQFN-28, 4×4 mm, large GND pad underneath). The boardview lists a BQ24800RUYR for this position, but the physical chip is a BQ24780S.
- The OVP transistor ("1AM"): all legs 0 V, so it is off and not holding the gate down
- **REGN (6 V internal regulator) reads 1.23 V** with the charger connected. It should be about 6 V once VCC and ACDET are valid.
- **REGN to GND, unpowered: 71 Ω in both probe directions**, and across the REGN capacitor. A healthy value should be tens of kΩ up to about 130 kΩ. The probe was also placed on the 102 kΩ resistor PR3032 (REGN to ILIM); its ILIM-side end read **5.3 kΩ**, where about 21 kΩ was expected.
- Cleaning the chip area with IPA did not change the 71 Ω.
- Boardview components on the REGN net: PC3012 (4.7 µF 10 V X5R 0402, Darfon), PR3032 (102 kΩ), the REGN pin of PU3000.

## Inferences so far (not proven)
- The BQ24780S powers the input MOSFET gate by itself once VCC is valid and ACDET is above 2.4 V, with no EC or software involved. TI's datasheet confirms this logic.
- REGN is shorted or heavily loaded, so the chip never starts and the gate stays low. This explains everything measured.
- The REGN short is **either the capacitor PC3012 or the chip itself**. The low reading on the ILIM node, and the earlier low ACDET, were interpreted as pointing slightly toward a damaged chip, probably killed by a transient when the battery was reconnected. A cracked capacitor was the cheap alternative.
- The battery output being 0 V is probably its protection tripping. It should wake once the board charges it, but it may need replacing.

## Rework status (latest)
1. The user removed PC3012 with hot air. It was very stubborn, so they added solder paste to get it off.
2. A new 4.7 µF 0402 capacitor was fitted.
3. **Now there is continuity (beep) across both poles of the new capacitor.** The user suspects a solder bridge under it but could not lift it again to clean up, even at 500 °C with low airflow and lots of flux.
4. The flux smokes and leaves sticky residue.
5. The REGN reading before and after the capacitor was removed has not been reported in this chat.

## Open questions for you
- How do I safely remove and re-seat the 0402 capacitor when it will not melt at 500 °C? (Large ground plane? Poor flux? Wrong nozzle?)
- A beep across the capacitor is **not necessarily a solder bridge**. It may simply be the same original 71 Ω REGN short, which means the chip would be the problem. How can the user tell the difference without the capacitor on the board? Measure the empty REGN pad to GND first.
- If REGN stays low with the capacitor removed, the next step is replacing the BQ24780S with hot air. Advice on preheating, temperature, nozzle size, paste amount on the GND pad, and bridge inspection would help.
- After a successful repair, the power-on checks are: REGN about 6 V, ACDET above 2.4 V, input MOSFET gate about 6 V above its source, then power reaches the system. Then check whether the battery wakes up.

## Caveats
- Part numbers and net names came from the boardview. Positions were mapped to the user's photos by Claude and could be slightly off, so always verify against the actual board.
- Most voltage readings were taken on a powered board with a basic multimeter, so small deviations can come from poor probe contact. A few readings in the chat were corrected after re-measuring.
