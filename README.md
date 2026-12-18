# Powder Dosing Terminal for a Vending Kiosk (6 kg cartridge)

A gravimetric dosing terminal for dry powders: protein, creatine, electrolytes and similar products. The powder comes in a sealed 6 kg cartridge. An auger feeds it into a small weighing chamber, and the auger stops when the chamber holds the target weight. A servo then turns the chamber over and the dose falls into the user's own cup or shaker. Each terminal works independently, and several can stand side by side in one kiosk.

![Powder dosing terminal](media/powder_dosing.gif)

Full video (24 s, 1080p): [media/powder_dosing.mp4](media/powder_dosing.mp4)

| Front | Rear |
|---|---|
| ![Front overview](images/01_overview_front.jpg) | ![Rear overview](images/02_overview_back.jpg) |

## What it is for

Dosing by volume (scoops, timed augers) is inaccurate for powders whose bulk density changes with humidity and compaction. This terminal doses **by weight**, at the point of sale, into the customer's own container. The design goals were:

- accurate doses from a few grams to a full scoop of protein;
- a sealed, tool-free swappable cartridge that cannot be fitted wrongly;
- a removable auger cassette for cleaning, while the motor and electronics stay in the unit;
- no contact of powder with electronics, no liquids, no washing inside the machine;
- a narrow footprint, so that terminals can stand side by side.

## Key parameters

| Parameter | Value |
|---|---|
| Cartridge | 6 kg of powder, Ø222 × 646 mm, ~15 L, cone outlet |
| Cartridge lock | bayonet 85° (75° screw-in with pull-down + 10° locking), limit switch confirms |
| Seal opening | stainless cross knife cuts the film over the cartridge neck on insertion |
| Anti-bridging | coin vibration motor pressed against the cone by the cartridge itself |
| Feeder | auger Ø20 mm, pitch 18 mm, in a Ø21 mm clear cassette |
| Feeder drive | 12 V N20 gearmotor 1:150 with Hall encoder, D-shaft straight into the auger, no coupling |
| Dose weighing | weighing chamber ~79 cm³ on a 100 g load beam, 24-bit ADC (HX711) |
| Discharge | MG996R servo turns the chamber over, outlet funnel with deflector |
| Typical doses | 3–50 g |
| Cup sensing | ToF distance sensor at the back of the cup niche |
| Product ID | 13.56 MHz RFID tag on the cartridge, reader at the receiver |
| Climate | SHT40 temperature / humidity sensor next to the dosing path |
| Controller | ESP32-S3 board with CAN bus, 24 V, under a clear cover |
| Frame | 20 × 20 aluminium profile, carrier deck, galvanised back plate |

## How it works

![Auger cassette](images/03_auger_cassette.jpg)

1. **Cartridge in.** The cartridge is lowered onto the receiver and turned 85°. The bayonet pulls it down onto the seal. The cross knife opens the film, and a limit switch confirms the lock. The RFID tag tells the controller what product is loaded.
2. **Cup check.** The ToF sensor confirms that a cup is in the niche before anything moves.
3. **Feeding.** The N20 gearmotor turns the auger. Powder flows from the cartridge cone through the receiver into the clear cassette, and the auger carries it to the outlet above the weighing chamber. The encoder confirms rotation and detects a jam.
4. **Weighing.** The chamber hangs on a 100 g load beam. The controller slows the auger near the target and stops it at the target weight. During weighing the vibration motor and the servo are off.
5. **Discharge.** The servo turns the chamber over, about 165°. The dose falls through the outlet funnel into the cup.
6. **Reset.** The chamber returns, the empty weight is checked (tare), and the terminal is ready for the next dose.

| Cartridge receiver and lock | Weighing chamber and servo |
|---|---|
| ![Receiver](images/04_cartridge_receiver.jpg) | ![Dose scale](images/05_dose_scale.jpg) |

| Dose in the cup | Cartridge |
|---|---|
| ![Cup](images/06_niche_cup.jpg) | ![Cartridge](images/07_cartridge.jpg) |

## Assemblies

| Assembly | Contents |
|---|---|
| Cartridge | printed PETG tank with moulded L-handles and lid, cone outlet, RFID tag |
| Receiver and lock | two-part receiver with bayonet, removable stainless cross knife on 3 × M3, D2F limit switch, vibration motor in a TPU holder |
| Auger cassette | clear cassette body, front and rear caps, auger Ø20 / pitch 18, bearings 686ZZ / 688ZZ, food-silicone O-rings, window seal, dovetail slide on the base, motor cradle with clamp |
| Drive | N20 gearmotor with Hall encoder, 6-pin cable |
| Dose scale | U-frame, servo bracket, adapters A / B, 6801ZZ bearing, load-beam carrier, 100 g load beam, chamber platform, weighing chamber, outlet funnel |
| Cup niche | drip tray with grid, ToF cup sensor |
| Electronics | ESP32-S3 controller, CAN expansion with bus connectors and terminator, DC-DC, clear cover |
| Frame | 2020 aluminium profile, carrier deck with an opening for the scale, back mounting plate |

### Service

- **Cartridge change.** Turn the empty cartridge back by 85°, lift it out, fit a full one and turn it. No tools are needed.
- **Cleaning.** The auger cassette slides out along its dovetail rail after one thumb screw is released. The motor stays in the unit, because its D-shaft simply leaves the auger tail.
- **Remaining powder.** The design provides a 10 kg load beam under the cartridge receiver, so the controller can count the doses left. It is weighed only while the auger, the vibration motor and the servo are stopped. This beam is part of the design BOM but is not shown in the renders.

## Purchased components

| Component | Specification | Qty |
|---|---|---|
| Auger gearmotor | N20, 12 V, 1:150, ~200 rpm, Hall encoder | 1 |
| Dose load beam | 47 × 12 × 6 mm, 100 g (50 g for small doses) | 1 |
| Cartridge load beam | 80 × 12.7 × 12.7 mm, 10 kg | 1 |
| Load-cell ADC | HX711 | 2 |
| Servo | MG996R, 180°, metal gears, 25T spline, aluminium horn | 1 |
| Vibration motor | coin 1027, Ø10 × 2.7 mm, 3 V | 1 |
| Limit switch | Omron D2F-01L | 1 |
| ToF sensor | VL53L0X module | 1 |
| Climate sensor | SHT40 module | 1 |
| RFID | 13.56 MHz reader + tag | 1 + 1 |
| Bearings | 686ZZ, 688ZZ, 6801ZZ | 1 each |
| O-rings | food silicone 22 × 2 (2), 8 × 1.5 (1) | 3 |
| Cross knife | stainless AISI 304, laser cut | 1 |
| Aluminium profile | 20 × 20, slot 6, brackets, T-nuts M5 | 1 set |
| Controller | ESP32-S3 module on a custom board, CAN transceiver | 1 |
| Fasteners | M3 with heat-set inserts, M2, M5 | as required |

Printed parts: cartridge tank and lid, receiver, auger and cassette, U-frame, chamber and funnel (PETG), vibration motor holder (TPU 95A).

## Status

Engineering design complete: CAD model of every assembly, motion study, travel and interference checks. The repository contains renders and animation only. CAD files are not published.

---

Mechanical engineering & product development — Oleg Gridin / GEC Engineering
