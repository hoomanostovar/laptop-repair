# Conversation log – Part 2: Rework, Crater Excavation & Revival (condensed)

This is a condensed, chronological log of the second half of the repair between the user and Antigravity (Google DeepMind), picking up directly from [Part 1](chat-log.md) where the `PC3012` capacitor had just been replaced and showed continuity across its pads. Measurements are as the user reported them.

---

## Part 9 – Removing the BQ24780S and fitting the replacement (Oct 23–24)

**User:** Removed `PC3012` again and measured the empty REGN pad to ground: still **75 Ω**.

**Antigravity:** That confirms the short is inside the `PU3000` (BQ24780S) chip itself, not the capacitor. Leave `PC3012` off for now, mask the surrounding area with Kapton tape, and desolder the BQ24780S with hot air.

![Masking PU3000 with Kapton tape](../images/10-new-bq24780s-soldered.jpg)

**User:** The chip is stubborn even after 10 minutes of heating. At what temperature does Kapton singe? *(After more preheat)* Got it off! Resoldered the new BQ24780S and `PC3012`. Now REGN to ground reads **16.7 kΩ** (no longer shorted), and after a reflow and IPA clean, **55 kΩ**!

**Antigravity:** All 28 pads came off cleanly and 55 kΩ on REGN means the short is gone. Check `PR3007` (10 Ω VCC filter resistor) next.

**User:** `PR3007` measures 1.4 MΩ to ground on both sides, 20 V on one side and 0 V on the other—removed it and it measures **10 kΩ** instead of 10 Ω. Temporarily bridged the pads with solder.

**Antigravity:** `PR3007` burned open/high-resistance during the original failure, starving Pin 28 (`24780-VCC`). Bridging it temporarily lets us test.

**User:** With the bridge in place: VCC is **19 V**, REGN is **6 V**, ACDET is **2.6 V**, and the main rail is **19 V**!

---

## Part 10 – Tracing the missing 3.3 V / 5 V standby rails & first BIOS POST (Oct 26)

**User:** Replaced the temporary solder bridge with a proper **10 Ω (`10R0`)** resistor, but still no power button response.

**Antigravity:** Check `PL1000` (+5V_S5) and `PL1001` (+3V_S5) and `24780-ACOK` (`PR3019`). Corrected the boardview overlay after the user pointed out `PL1000`/`PL1001` alignment.

![Corrected BQ24780S and REGN layout](../images/d02-corrected-bq24780s-regn.png)

**User:** `PL1000` gives **5 V**, `PL1001` gives **3.3 V** (resistance ~2 kΩ to GND), `PL900` 0.45 kΩ, `PL600` 4 kΩ. When power is connected we now get a blinking orange indicator light! Connected the battery—blinking stopped and we have a solid white light, but pressing the power button does nothing.

**Antigravity:** Check the keyboard/power-button ribbon (`KPSW1` / `PWRSW#`).

**User:** Found an unseated ribbon cable! Power button works now—**it posts into BIOS** and runs on battery too, even though two pads on the `10R0` resistor aren't installed yet (bridged).

![First BIOS POST on AC adapter](../images/11-first-bios-post-ac-only.jpg)

---

## Part 11 – The charging mystery & accidental probe slip (Oct 27)

**User:** Installed the `10R0` resistor and reassembled. The laptop works, but **the battery doesn't charge**—it sits at 6% (later 5% overnight), even though Windows says *"Plugged in, smart charging"*.

**Antigravity:** Measured `BAT+` at fuse `PF5701`: **14.7 V** with no change when the charger is plugged in. Suspected either SMBus (`P_CLK`/`P_DATA`), `PR3020` (3.3 Ω bootstrap), or current sense resistor `PR3023` (0.010 Ω).

**User:** `PR3032` / sense resistor is measuring **16.6 V** now! *(Immediately after)* **I accidentally caused a spark when measuring the sense resistor and it started burning bright for a second.** Now I get continuity beeps to ground everywhere (`PR3027`, `PR3028`, both sense vias, `PR3023` reads **1.2 Ω** to chassis). Did I ruin the motherboard?

![Probe slip burn crater at PC3060 and PR3023](../images/12-probe-slip-crater-burn.jpg)

**Antigravity:** Don't give up yet. The probe slipped between the 16.6 V `+CHG_V` rail and the adjacent GND plane at capacitor `PC3060`, welding Layer 1 copper into internal Layer 2 GND.

---

## Part 12 – Excavating the crater & clearing the Layer 2 short (Oct 27–28)

**User:** Lifted the lower pad of the coil `PL3000`, removed the remains of `PC3060` and `PR3023`, and peeled back the melted copper flap inside the crater.

**Antigravity:** Keep scraping any charred FR4 and copper slag out of the crater until the resistance to ground climbs into the kΩ/MΩ range.

**User:** After peeling and cleaning: inductor lower pad (`+CHG_V`) is **>2000 kΩ** to ground, and the fuse (`BAT+`) is **>2000 kΩ** to ground! Put the inductor back: **0.4 Ω** across it, **470 kΩ** to ground (no beep).

*(Later, after soldering a 3-strand copper wire shunt and plugging the battery in)* **When I connected the battery there was a flash!** Now both sense vias beep to ground, though the fuse and inductor lower pad do not.

![Crater insulated with Kapton tape after flash](../images/13-crater-excavation-kapton.jpg)

**Antigravity:** The bare shunt wire touched the exposed crater edge or the damaged `BAT+` pad. Abandon the crater's damaged vias completely: cut the two sense traces (`24780-SRN` and `24780-SRP`) just below the crater and scrape the blue solder mask off the clean traces further down on the board.

**User:** Cut the traces and scratched the copper leads in the clean blue PCB area.

![Scratched Kelvin sense traces in clean blue PCB](../images/14-scratched-kelvin-sense-traces.jpg)

---

## Part 13 – Rebuilding the snapped inductor `PL3000` (Oct 30)

**User:** The rear leg of our `2R2` inductor (`PL3000`) snapped off flush and I can't get it reattached. Can I replace it with a `4R7`, `6R8`, or `100` inductor from an old router?

![Snapped rear leg of PL3000 inductor](../images/15-snapped-inductor-leg.jpg)

**Antigravity:** No—those router inductors have the wrong inductance and much lower saturation current (~2 A vs. 8 A required). Instead, scrape the outer coating near the broken rear edge of the original `2R2` inductor to expose the internal copper coil ribs, tin them, and bridge a copper jumper to the top pad (`24780-LX`).

**User:** Rebuilt the inductor leg with a jumper and verified **no ground beep** on any of the new traces, and continuity from the right trace to the inductor.

![Inductor repaired with jumper to internal coil ribs](../images/16-inductor-repaired-jumper.jpg)

---

## Part 14 – Wiring the shunt & Kelvin sense loop (Oct 30)

**Antigravity:** Mapped out the final three connections using the user's color scheme:
- **Yellow (`BAT+` / `SRN`):** Fuse `PF5701` bottom pad $\leftrightarrow$ Left scratched trace.
- **Red (`+CHG_V` / `SRP`):** Inductor `PL3000` bottom pad $\leftrightarrow$ Right scratched trace.
- **Purple (Shunt ~10 mΩ):** 2–3 twisted copper strands bridging Yellow to Red (1 strand is too thin for 3–4 A charge current).

![Step-by-step final connection map](../images/d03-step-by-step-final-connection.png)

**User:** Wired the arched copper shunt over Kapton tape from Fuse `PF5701` to Inductor `PL3000`, with the Kelvin sense traces connected underneath. Sanity check:
1. No short to ground on fuse or inductor.
2. Top inductor pad reads ~1500 kΩ and dropping (normal cap charging).
3. Solid continuity beep across the shunt.

![Shunt wire bridge arched over Kapton tape](../images/17-shunt-wire-bridge-installed.jpg)

---

## Part 15 – First live test & the 14.5 V battery connector mystery (Oct 30)

**User:** Battery only was sub-1 V and dropping; when I connected the charger we got **16–17 V**. Orange lamp is blinking. Installed screen cable, RAM, and cooler—the laptop **posts into BIOS** with battery and charger connected, and BIOS says **Battery 0%**, while voltage jumps between **15.5 V and 17.4 V**. Weirdly, the orange blinking is the same whether the battery is connected or not!

**Antigravity:** Unplug the battery and measure directly across its unplugged cable pins.

**User:** It reads **14.6 V**! *(So the battery is NOT dead!)*

**Antigravity:** Checked the CAD schematic: `PCN5701` Pins 1 & 2 (`P_MBAT`) feed the top pad of fuse `PF5701`, and `BAT+` feeds the `PR5731`/`PR5732` $\rightarrow$ `PQ5705` voltage divider that pulls `BAT_PRS#` low. If `BAT+` is 0 V, the EC thinks no battery is connected. Test continuity across `PF5701` and voltage at its top pad.

![Fuse PF5701 Pin 1 vs Pin 2 test map](../images/d05-fuse-pf5701-test.png)

**User:** The fuse beeps, and the first two connector solder pins beep to the fuse, and screw ground to the battery red wires gives **14.5 V**—yet ground to the top pad of the fuse still gives almost 0 V! Wait—if we meter from the cable to chassis ground and get 14 V, doesn't that mean 14 V is flowing through the system?

**Antigravity:** No—measuring 14.5 V from the red wire to chassis ground only proves the **black ground wires** are seated and grounded. Measure DC volts directly between the **red wire terminal** and the **top pad of the fuse**.

**User:** **14 V!** That proves an open gap between the plug and the socket! *(Uploaded close-up photos of the socket and plug)*

![Charred corner of battery socket PCN5701](../images/18-charred-battery-socket-pins.jpg)
![Melted front lip on white battery plug](../images/19-battery-cable-plug-damage.jpg)

**User:** The second red wire beeps to the fuse when pressed—and **when putting pressure on the connector, ground to fuse measures 14 V!** Pressing the connector and entering BIOS shows **Battery at 23%**!

---

## Part 16 – Final revival, cleanup & Kapton shielding (Oct 31 – Nov 6)

**User:** Fixed the connector seating and locked it down with Kapton tape. **We did it—it works both with and without the charger, and the battery is taking charge!**

![BIOS showing battery at 23% and actively charging](../images/20-success-bios-charging-23pct.jpg)

**User:** Did a full cleanup with 99% isopropanol and a toothbrush on both sides and applied full Kapton insulation shields before closing the laptop up.

![Cleaned motherboard front and back](../images/23-cleaned-board-back.jpg)
![Final Kapton insulation shield](../images/24-final-kapton-insulation-bottom.jpg)

**Antigravity:** Inspected all 10 high-resolution cleanup photos across both sides (`PU3000` pins, VCORE MLCC arrays, DDR5 slots, eDP/SSD/FPC connectors)—spotless, with one quick trim needed around the copper screw-hole standoff ring so the chassis screw gets direct ground contact.

![Trim Kapton around screw hole for chassis ground](../images/d10-trim-screw-hole.png)

**User (Nov 6):** **Everything works btw, has been working for several days without problems!**
