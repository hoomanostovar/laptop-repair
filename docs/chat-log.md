# Conversation log (condensed)

This is a condensed, chronological log of the whole conversation between the user and Claude. Long answers are shortened to their key points, and shopping screenshots are left out. Measurements are as the user reported them.

---

## Part 1 – Symptoms and first checks

**User:** Opened the laptop (ASUS TUF, 507), removed the bottom, disconnected and removed the battery, disconnected the touchpad, cleaned with 99% IPA and a toothbrush. Now it won't start and there's no charging light.

**Claude:** Usually something simple. Try an EC reset, let the alcohol dry, reseat the battery connector and ribbons, look for debris or a loose screw, test on charger only, and rule out the charger.

**User:** Should the battery and power be connected during the EC reset?

**Claude:** Battery connected, charger unplugged, hold power 40 s, then plug the charger in and wait.

**User:** Didn't work. The DC plug shows 20 V.

**Claude:** The charger is fine, so the problem is inside. Test on AC only (battery out), reseat the battery connector, touchpad ribbon and keyboard/power-button ribbon, and check for moisture.

## Part 2 – The battery

**User:** (photo) Should the +/- pads on the battery read battery voltage?

**Claude:** Probably, they connect to the cells. For a 4-cell pack: 14–17 V healthy, under 11 V deeply discharged, 0 V protection tripped or pads behind protection. Measure at the connector instead.

**User:** Battery reads 0 V (and 0 V on the connector too).

**Claude:** The pack output is off, probably protection. A working laptop normally wakes it. The deciding test is charger on, battery unplugged, press power.

**User:** Nothing at all on AC only.

**Claude:** The laptop isn't using power. Checked the board photo for loose cables (an empty connector next to the touchpad cable was an unused one). If everything is seated, the likely cause is a blown fuse or a shorted component on the board.

## Part 3 – Finding where the voltage stops

**User:** BAT socket on the board reads 0.2 V, barrel connector 20 V.

**Claude:** The board is fully off even with the charger connected. Measure where the 20 V stops.

**User:** 20 V on the backside of the DC connector. Measuring the 2R2 choke against the jack's center pin gave 20 V.

**Claude:** That means the choke is at 0 V (it measured the difference). Measure against ground instead.

**User:** Top capacitors 3.4 V against ground, chokes ground on both ends. Choke resistance to ground: 20 Ω and rising.

**Claude:** No short, and the main rail is dead. Power stops between the jack and the charging circuit.

**User:** (photos) Is there a fuse? EE7 reads 20 V on one side and 0 V on the other.

**Claude:** EE7 may be a TVS protection diode rather than a fuse. Check its 0 V side against ground.

**User:** EE7 shorts to ground on one side and 45 kΩ on the other.

**Claude:** Healthy protection diode, not the fault. Move on to the MOSFETs.

**User:** (asked for photos) Cyan 20 V, yellow 0 V, magenta 0 V, orange 3.8 V.

**Claude:** 20 V goes into the first input MOSFET and doesn't come out. The datasheet shows the cyan row is the drain, so the gate at 0 V means nothing drives the MOSFET. Look at what drives the gate: the charger chip.

## Part 4 – Ruling things out

- The **2N7002K (K72)** next to EE7 measured fine (140 kΩ, 170 kΩ, 300 Ω): not the fault.
- Photos of the **MPS2412/MP2845B and MP2888A** turned out to be CPU/GPU power controllers, and the **M3962M/M3966M** chips are switching MOSFETs. Not the charger controller.
- A **USB-C PD charger (65 W+)** gave no response either.
- The user supplied the **boardview** for DA0NJSMBAF0 rev F.

## Part 5 – Boardview analysis

**Claude:** Parsed the boardview. Found that the gate of PQ3000/PQ3001 is driven by the charger chip PU3000 (BQ24800/BQ24780S family), that its supply, AC-cut and adapter-detect (ACDET) signals can be measured on four small "355" diodes next to the battery connector, and produced annotated photos with measuring points (T1–T4, B1–B4).

**User:** T row 3.8 / 4.5 / 4.0 / 2.2 V, B row 4.0 / 20 / 0.3 / 20 V (B3 later re-measured as 20 V).

**Claude:** The 2.2 V on ACDET (T4) is below the 2.4 V needed and below the expected 2.7 V. Something pulls it down.

**User:** T4 resistance 27 k.

**Claude:** Exactly what the resistor network should give, so the divider is intact. The extra load appears only when powered, so suspect the charger chip.

## Part 6 – The charger chip, other side of the board

**User:** Removed the board, uploaded photos of the back.

**Claude:** The chip is a **BQ24780S**. Annotated three points: VCC (capacitor), REGN (capacitor), OVP transistor.

**User:** VCC 18.9 V, REGN 1.23 V, OVP all legs 0 V.

**Claude:** The chip has its supply but its internal 6 V regulator isn't running. The OVP transistor is off, so it isn't the cause.

**User:** REGN capacitor resistance 71 Ω (confirmed Ω, not kΩ), same with swapped probes and across the capacitor.

**Claude:** A genuine short, a thousand times lower than the roughly 100 kΩ expected. Either the REGN capacitor `PC3012` or the chip.

**User:** The resistor next to the REGN capacitor reads 5.3 kΩ on one end and 71 Ω on the other.

**Claude:** That is the 102 kΩ ILIM resistor. The ILIM node should read about 21 kΩ, so the chip is more likely at fault. Recommended replacing the BQ24780S and the capacitor.

**User:** After cleaning the backside with IPA, ACDET rose from 2.2 V to 2.55 V. ACDET resistance 27.1 kΩ.

**Claude:** Some of the earlier drop was residue leakage. The REGN short is unaffected.

## Part 7 – Planning the repair

- Parts: BQ24780SRUYR (same part, different lot code is normal), 4.7 µF 0402 capacitors (the original is X5R 10 V, so X7R or X5R at 16 V is fine), Sn62/Pb36/Ag solder paste (Type 4), gel flux, desoldering braid, Kapton tape, an 858D-type hot-air station.
- The AliExpress chip listing looked reasonable: seller reviews, carrier-tape photo, marking style matches.
- Datasheet check: with VCC valid and ACDET above 0.6 V, REGN is present, and above 2.4 V the input gate is driven automatically. This works with the laptop "off".
- Backup plan: Stockholm repair shops (about 2,500–5,000 kr including diagnosis) were researched but the user decided to do it himself.

## Part 8 – Rework (latest state)

**User:** Managed to desolder the capacitor but it was very stubborn and needed solder paste. After fitting the new one there is continuity across the capacitor's poles. Suspects a solder bridge underneath, but can't loosen it again even at 500 °C with low airflow and lots of flux. The flux smokes and leaves sticky residue.

*(Open question at the end of this recorded conversation. See the README for the plan: measure the empty REGN pad to GND, then decide between capacitor and chip swap.)*
