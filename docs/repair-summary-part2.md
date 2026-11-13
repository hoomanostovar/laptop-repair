# ASUS TUF A15 (FA507UV) Repair Summary – Part 2: Rework, Crater Excavation & Full Revival

**Motherboard:** `DA0NJSMBAF0 REV: F` (Quanta `NJS`)  
**Outcome:** **100% REPAIRED & VERIFIED.** The laptop powers on from AC adapter and battery, charges properly to 100%, and has been running stably under daily workload.

---

## 1. Executive Summary & Progression

| Stage | Finding / Action | Measurement / Result |
|---|---|---|
| **Initial Rework** | Swapped faulty TI **BQ24780S** (`PU3000`) with new replacement. Cleared Pin 28 VCC solder bridge (`PR3007` filter resistor). | REGN restored to **6.0 V**. Main 19 V system bus (`VIN`) restored. Laptop booted into BIOS on AC adapter. |
| **Accidental Probe Slip** | While measuring battery current-sense resistor `PR3023`, a probe slipped between the 16.6 V charging rail (`+CHG_V`) and GND plane at capacitor `PC3060`. | Intense flash/welding. Layer 1 copper welded into Layer 2 internal GND plane (**1.2 Ohm dead short to GND**). Snapped rear solder leg off main buck inductor `PL3000` (2.2 uH / 8A). |
| **Crater Excavation & Isolation** | Desoldered burned capacitor `PC3060`, scraped and excised melted copper slag, peeled the shorted copper flap away from Layer 2 GND, and insulated the crater floor with multi-layer Kapton tape. | Resistance to GND on `BAT+` and `+CHG_V` climbed from **1.2 Ohm back to >1.5 MOhm (Short 100% eliminated)**. |
| **Inductor Coil Rib Rebuild** | Original `PL3000` inductor (2.2 uH / 8A) had its SMD leg snapped flush against the ceramic core. Donor router inductors (4.7 uH / 6.8 uH) lacked saturation current. Solder jumper bridged directly to internal copper core ribs. | Inductor showed **0.4 Ohm across windings**, **0 Ohm continuity** to phase node (`24780-LX`), and zero ground short. |
| **Kelvin Sense Trace Reconstruction** | Burned crater destroyed original current sense vias for BQ24780S Pin 19 (`SRN`) and Pin 20 (`SRP`). Abandoned crater vias; scraped solder mask off surface traces in undamaged PCB zone below. | Scraped copper lines confirmed isolated (>1 MOhm to GND). Wired Kelvin sense lines to battery side (`SRN`) and inductor side (`SRP`) of new calibrated copper shunt wire. |
| **Battery Connector Contact Fix** | Plugged-in battery read 14.5 V at cable but 0 V at fuse `PF5701`. Discovered melted nylon slag and warped latch on right corner of battery socket `PCN5701` (Pins 1 & 2 `P_MBAT`). | Cleaned socket pin channels, repaired pin contact, and locked socket down with Kapton tape. Restored solid 14.5 V feed to motherboard. |
| **Final Validation** | Booted into BIOS. Battery recognized at **23%**, charge status icon active with lightning bolt. Voltage at fuse measured **16.6 V – 17.0 V** (active CC/CV charging). | Battery charged to 100%. Tested daily over several days: zero thermal issues, stable under gaming/load. |

---

## 2. Key Technical Discoveries & Solutions

### A. The BQ24780S Charging Circuit Architecture
- **Input & Power Path:** Adapter 20 V enters via dual input MOSFETs (`PQ3000`/`PQ3001`), driven by `ACDRV` (Pin 4) only when `ACDET` (Pin 6) is at **2.6 V** (resistor divider from DC-IN) and `REGN` (Pin 24) is at **6.0 V**.
- **Current Sensing:**
  - `PR3000` (5 mOhm, `R005`): Adapter current sense resistor on `VIN`.
  - `PR3023` (10 mOhm, `010`): Battery current sense resistor between `BAT+` (Fuse `PF5701`) and `+CHG_V` (Inductor `PL3000`).
  - Kelvin feedback pins: Pin 19 (`24780-SRN`) connects to `BAT+`, Pin 20 (`24780-SRP`) connects to `+CHG_V`.

### B. The Layer 2 Ground Short Excavation
When 16.6 V shorted to GND during the probe slip, high current melted the FR4 dielectric and welded the surface copper plane into internal Layer 2 Ground:
1. Removed charred capacitor `PC3060`.
2. Mechanically excavated copper slag under magnification until continuity beeper stopped.
3. Isolated exposed raw fiberglass with Kapton tape.

### C. Repairing the Snapped Inductor (`PL3000`)
Rather than risking an improper replacement (e.g. router inductors with high DC resistance and 2A saturation current), the original Cyntec `PCMC063T-2R2MN` inductor was saved by:
1. Scraping the outer encapsulation around the broken rear terminal to expose the flat copper winding ribbon.
2. Tinning the internal copper rib with high-lead solder.
3. Soldering a bridge jumper between the internal coil rib and the switching phase pad (`24780-LX`).

### D. The Battery Presence & Socket Latch Logic
- The motherboard uses a dual-transistor / resistor divider circuit (`PR5731`/`PR5732` -> `PQ5705`) connected to `BAT+`.
- When `BAT+` is at 14.5 V, `PQ5705` pulls `BAT_PRS#` LOW to notify the Embedded Controller (EC) that the battery is present.
- If the socket pins (Pins 1 & 2 `P_MBAT`) fail to make contact due to melted plastic or warped slider latches, `BAT+` sits at 0 V, `BAT_PRS#` remains pulled up to 3.3 V (`+3VPCU`), and the laptop blinks orange ("No battery detected").
- Securing the contact restored 14.5 V to `BAT+`, immediately flipping `BAT_PRS#` LOW and enabling charging.

---

## 3. High-Resolution Visual Documentation

| Image | Description |
|---|---|
| `images/10-new-bq24780s-soldered.jpg` | New BQ24780S IC soldered in place with clean fillets |
| `images/11-first-bios-post-ac-only.jpg` | First successful POST into BIOS on AC adapter |
| `images/12-probe-slip-crater-burn.jpg` | Burn crater and shorted copper at PC3060 / PR3023 after probe slip |
| `images/13-crater-excavation-kapton.jpg` | Burned copper excised and crater floor insulated with Kapton tape |
| `images/14-scratched-kelvin-sense-traces.jpg` | Scratched clean copper on SRN and SRP traces in blue PCB area |
| `images/15-snapped-inductor-leg.jpg` | PL3000 buck inductor with broken rear terminal leg |
| `images/16-inductor-repaired-jumper.jpg` | Repaired inductor with bridge soldered to internal copper coil ribs |
| `images/17-shunt-wire-bridge-installed.jpg` | Calibrated copper shunt wire arched over Kapton tape between fuse and inductor |
| `images/18-charred-battery-socket-pins.jpg` | Scorched corner and deformed pins 1 & 2 on battery socket PCN5701 |
| `images/19-battery-cable-plug-damage.jpg` | Battery cable connector plug showing melted front lip preventing full seating |
| `images/20-success-bios-charging-23pct.jpg` | BIOS display showing battery recognized at 23% and actively charging |
| `images/21-workbench-laptop-running.jpg` | Full workbench view of the running ASUS TUF laptop |
| `images/22-cleaned-board-front.jpg` | Front side of motherboard thoroughly cleaned with 99% IPA |
| `images/23-cleaned-board-back.jpg` | Back side of motherboard cleaned with zero conductive debris |
| `images/24-final-kapton-insulation-bottom.jpg` | Final Kapton shield applied over bottom charge circuitry |
| `images/25-final-kapton-insulation-top.jpg` | Final Kapton shield applied over top PU3000 circuitry |
| `images/d03-step-by-step-final-connection.png` | CAD & visual mapping of shunt and Kelvin trace connections |
| `images/d05-fuse-pf5701-test.png` | Pin 1 (P_MBAT) vs Pin 2 (BAT+) diagnostic map on fuse PF5701 |
| `images/d07-annotated-socket-inspection.png` | Close-up inspection map of battery connector slide-lock and pins |
| `images/d10-trim-screw-hole.png` | Chassis ground standoff clearance guide for Kapton tape |
