# VoltKit Conversion Kit — Product Specification
### Document Reference: VK-SPEC-001 | Revision: 1.0 | Date: May 2026
### Prepared by: VoltKit Ltd | Confidential — Supplier Use Only

---

## Document Control

| Field | Detail |
|---|---|
| Product Name | VoltKit E-Bike Conversion Kit |
| SKUs | VK-GO-001, VK-PRO-001, VK-MAX-001 |
| Target Market | United Kingdom |
| Compliance Target | UKCA, EN 15194:2017, IEC 62133, UN38.3 |
| Language | English |
| Units | SI (metric) unless stated |

---

## 1. Product Overview

VoltKit is a front-wheel hub motor e-bike conversion kit designed for tool-free installation by a non-technical end user in under 10 minutes. The system comprises:

- A pre-built motorised front wheel (hub motor laced into a rim with tyre fitted and inflated)
- A removable lithium-ion battery pack that clips onto the handlebar stem via a magnetic bracket
- A motor controller integrated into the hub axle housing
- A pedal assist sensor (cadence-based, Go/Pro) or torque sensor (Max)
- A wiring harness with pre-terminated connectors
- A handlebar-mounted LED display with power button
- A Bluetooth module (Pro and Max only)

The battery must be removable by the rider in under 5 seconds without tools. The motor wheel must install using the existing quick-release or thru-axle mechanism of the host bicycle — no additional tools, drilling, or permanent modification to the host bike.

---

## 2. SKU Summary

| Parameter | VK-GO-001 (Go) | VK-PRO-001 (Pro) | VK-MAX-001 (Max) |
|---|---|---|---|
| Motor | 250W BLDC hub | 250W BLDC hub | 250W torque-sensing BLDC hub |
| Battery | 36V 8.8Ah (316Wh) | 36V 10.4Ah (374Wh) | 36V 14Ah (504Wh) |
| Approx. range (mixed assist) | ~25 miles | ~40 miles | ~60 miles |
| PAS type | Cadence (5-magnet) | Cadence (12-magnet) | Bottom bracket torque sensor |
| Assist levels | 3 | 5 | 5 |
| Thumb throttle | No | Yes | Yes |
| Display | 3-LED bar | LCD (speed, battery, mode) | LCD colour (speed, range, mode, GPS) |
| Bluetooth | No | BLE 5.0 | BLE 5.0 + GPS |
| IP rating | IP65 | IP65 | IP67 |
| Warranty target | 1 year | 2 years | 2 years |
| Approx. total kit weight | ≤ 2.8 kg | ≤ 3.2 kg | ≤ 4.0 kg |

---

## 3. System Architecture

```
[Battery Pack]
      |
      | (XT60 + magnetic latch, 4-pin signal cable)
      |
[Motor Controller] ←── [PAS Sensor / Torque Sensor]
      |                ←── [Throttle] (Pro/Max only)
      |                ←── [Display / Power Button]
      |                ←── [Bluetooth Module] (Pro/Max only)
      |
[Hub Motor] (3-phase BLDC with Hall sensors)
```

All sub-assemblies must use waterproof connectors with positive locking. No bare crimps or exposed terminals accessible to the user.

---

## 4. Motor Hub Specifications

### 4.1 General
| Parameter | Specification |
|---|---|
| Motor type | Brushless DC (BLDC), gearless direct-drive hub motor |
| Mounting | Front fork hub (replaces front wheel) |
| Rated continuous power | 250W |
| Peak power (30-second burst) | ≤ 500W |
| Nominal voltage | 36V DC |
| Rated current | ≤ 10A continuous |
| No-load speed | ~420 RPM at 36V (±5%) |
| Efficiency at rated power | ≥ 80% |
| Motor poles | 16 (or equivalent for target RPM) |
| Hall sensors | 3 sensors, 120° spacing, 5V supply |
| Phase wires | 3 × 14AWG silicone, colour-coded (A=yellow, B=green, C=blue) |
| Hall sensor cable | 5-wire, 0.5mm², 26AWG, pre-terminated with JST-SM 5-pin female |
| Operating temperature | -10°C to +45°C |
| Storage temperature | -20°C to +60°C |

### 4.2 Motor Housing
| Parameter | Specification |
|---|---|
| Material | Aluminium alloy (6061-T6 or equivalent) |
| Surface finish | Anodised black, uniform finish, no visible porosity |
| Axle material | Steel (chromoly 4130 or equivalent), hardened |
| Axle diameter — QR version | 9mm (standard quick-release) |
| Axle flats | 10mm flat-to-flat, 3mm deep, both sides |
| Axle diameter — thru-axle 100mm | 12mm |
| Axle diameter — thru-axle 110mm (Boost) | 12mm |
| Over-locknut dimension (OLD) — QR | 100mm ± 0.5mm |
| Over-locknut dimension — thru-axle | 100mm ± 0.5mm |
| Spoke flange PCD | To be determined at lacing stage per rim ERD |
| Spoke holes | 36H (standard) |
| Weight (motor only, no rim) | ≤ 1,500g |
| Ingress protection | IP65 (Go/Pro), IP67 (Max) — IEC 60529 |

### 4.3 Axle Variants
Three separate axle sub-assemblies must be manufactured. The motor stator and rotor are identical across variants; only the axle end-caps differ.

| Variant Code | Axle Type | Dropout Width |
|---|---|---|
| VK-AX-QR | 9mm quick-release | 100mm |
| VK-AX-TA100 | 12mm thru-axle | 100mm |
| VK-AX-TA110 | 12mm thru-axle Boost | 110mm |

Customer selects axle variant at order. All three variants must be interchangeable with the same motor body (field-swappable end-caps preferred; otherwise separate motor assemblies per variant).

### 4.4 Cable Exit
- Phase and Hall cables must exit the axle at the non-drive side (left side)
- Cable exit must be sealed to IP65/IP67 rating
- Minimum free cable length from axle exit: 400mm
- Cable must be routed through/along the fork blade with the supplied cable guide clips (3 clips included)
- Cable terminates in a single weatherproof 9-pin connector (see Section 8)

---

## 5. Wheel & Tyre Assembly

The motor must be supplied as a **complete pre-built wheel**, ready to install. The end user must not be required to lace spokes or true a wheel.

### 5.1 Rim
| Parameter | Specification |
|---|---|
| Material | Aluminium alloy double-wall |
| Surface | Anodised, silver or black (to match motor housing) |
| ERD (Effective Rim Diameter) | Per size — see table below |
| Bead seat diameter | Per size — see table below |
| Rim width (inner) | 19–21mm (compatible with 1.75"–2.4" tyres) |
| Brake surface | Rim brake compatible (machined sidewall) AND disc brake compatible (IS 6-bolt disc tab on hub) |
| Spoke count | 36H, j-bend |
| Valve hole | Schrader (American) valve, 8.5mm diameter |

| Wheel Size Code | BSD | Nominal tyre size | ERD (approx.) |
|---|---|---|---|
| VK-WHL-26 | 559mm | 26 × 1.95" | 540mm |
| VK-WHL-275 | 584mm | 27.5 × 2.0" | 565mm |
| VK-WHL-700C | 622mm | 700 × 35c | 598mm |
| VK-WHL-29 | 622mm | 29 × 2.0" | 598mm |

### 5.2 Spokes
| Parameter | Specification |
|---|---|
| Material | Stainless steel 304 |
| Gauge | 14G (2.0mm) straight or butted 14/15G |
| Nipples | Brass, nickel-plated |
| Spoke tension | Minimum 90 kgf, maximum 130 kgf, uniform across wheel |
| Wheel true tolerance | Lateral: ≤ 0.5mm; Radial: ≤ 0.5mm |
| Wheel dish | Centred ± 0.5mm |

### 5.3 Tyre & Inner Tube
| Parameter | Specification |
|---|---|
| Tyre type | Wire bead, all-road tread pattern (suitable for road and light trail) |
| Tyre compound | 60 TPI minimum, puncture protection layer |
| Tyre brand | Schwalbe, Kenda, Maxxis, or equivalent (no unbranded tyres) |
| Inner tube | Butyl rubber, Schrader valve |
| **Pre-inflation** | **Tyre MUST be inflated to 40 PSI / 2.75 bar before packaging. Customer should be able to ride immediately after installation.** |

---

## 6. Battery Pack Specifications

### 6.1 General — All Variants
| Parameter | Specification |
|---|---|
| Cell chemistry | Lithium Nickel Manganese Cobalt Oxide (NMC) |
| Cell manufacturer | Samsung SDI, LG Energy Solution, Panasonic, or CATL only. No unbranded or unlisted cells. Cell model must be declared on technical datasheet. |
| Configuration | 10S xP (10 cells in series; P = parallel count per variant) |
| Nominal voltage | 36V |
| Fully charged voltage | 42V |
| Minimum discharge voltage | 30V (BMS hard cutoff) |

### 6.2 Per-SKU Battery Parameters
| Parameter | VK-GO-001 | VK-PRO-001 | VK-MAX-001 |
|---|---|---|---|
| Configuration | 10S2P | 10S3P | 10S4P |
| Nominal capacity | 8.8Ah | 10.4Ah (using 3.5Ah cells) | 14Ah |
| Energy (nominal) | 316Wh | 374Wh | 504Wh |
| Max continuous discharge | 15A | 20A | 20A |
| Peak discharge (10s) | 20A | 30A | 30A |
| Charge input port | USB-C PD | USB-C PD | USB-C PD |
| Charge input voltage | 45V max | 45V max | 45V max |
| Max charge current | 3A (via USB-C PD) | 5A (via included GaN charger) | 5A (via included GaN charger) |
| Charge time (0–100%, included charger) | ~3.5 hours | ~2.5 hours | ~3.5 hours |
| Charge time (0–80%, included charger) | ~2 hours | ~90 minutes | ~2.5 hours |
| Cycle life (to 80% capacity) | ≥ 500 cycles | ≥ 700 cycles | ≥ 700 cycles |
| Dimensions (max) | 160 × 80 × 55mm | 190 × 80 × 55mm | 240 × 80 × 55mm |
| Weight (max) | 700g | 900g | 1,200g |

### 6.3 Battery Housing
| Parameter | Specification |
|---|---|
| Enclosure material | ABS + PC blend, UL94-V0 flame rated |
| Surface finish | Matte black texture, uniform. No sharp edges (all radii ≥ 1mm) |
| IP rating | IP65 (Go/Pro), IP67 (Max) |
| Drop test | Must survive 1.5m drop onto concrete on all 6 faces without loss of function or enclosure breach |
| Connector (power output) | XT60 female (on battery) — gold-plated contacts, positive retention |
| Connector (signal) | 4-pin JST-XH waterproof (charge level signal to display) |
| LED fuel gauge | 4 × blue LEDs on side face, visible in daylight at 1m. Activated by press of dedicated button. Auto-off after 5 seconds. |
| Lock indicator LED | 1 × red LED (Pro/Max) — illuminates solid when lock mode active via app |

### 6.4 Charging Port
| Parameter | Specification |
|---|---|
| Port type | USB-C (24-pin), rated to USB-C PD 3.0 |
| Accepted input voltages | 5V, 9V, 12V, 15V, 20V (PD negotiation) |
| Maximum input power | 65W (Pro/Max via GaN charger) / 45W (Go) |
| Port location | Recessed on end face, with integrated rubber dust/water cap (captive, not loose) |
| Charging indicator | Solid amber = charging; solid green = full; flashing red = fault |
| Protection | Reverse polarity, overcurrent, short circuit (in BMS — see Section 7) |

### 6.5 Included Charger (Pro and Max)
A GaN (Gallium Nitride) USB-C PD 3.0 charger rated at 65W minimum must be included in the Pro and Max kits:

| Parameter | Specification |
|---|---|
| Output | 20V / 3.25A (65W) over USB-C PD |
| Plug type | UK 3-pin (BS 1363) — **not** EU/US plug with adaptor |
| Cable length | ≥ 1.5m |
| Cable connector | USB-C both ends |
| Approval marks | UK plug must be UKCA / BS 1363 approved |

Go kit includes a standard 5W USB-C cable only (customer uses own charger; charge time longer).

---

## 7. Battery Management System (BMS)

The BMS must be integrated inside the battery pack. A separate external BMS is not acceptable.

| Parameter | Specification |
|---|---|
| Cell balancing | Passive balancing during charge |
| Balancing threshold | Activates when cell delta > 20mV |
| Overcharge protection | Cutoff at 4.20V ± 0.05V per cell |
| Over-discharge protection | Cutoff at 3.00V ± 0.05V per cell |
| Overcurrent protection (discharge) | Cutoff at 35A (Go), 45A (Pro/Max) |
| Short circuit protection | Cutoff within 200µs |
| Over-temperature protection (charge) | Suspend charging above 45°C cell temp |
| Over-temperature protection (discharge) | Cutoff above 60°C cell temp |
| Under-temperature protection (charge) | Suspend charging below 0°C (prevent lithium plating) |
| State of Charge (SOC) accuracy | ± 5% via coulomb counting |
| Communication | UART output to controller (SOC data for display / app) |
| Certifications | IEC 62133-2, UN38.3 (both must be provided on named cell model) |

---

## 8. Handlebar Mounting Bracket System

This is a key differentiator. The bracket must allow the battery to be attached and removed in under 5 seconds by a user with one hand, without tools, and without requiring visual alignment.

### 8.1 Bracket Design Requirements
| Parameter | Specification |
|---|---|
| Mounting method | Clamp around handlebar stem (the vertical tube below the handlebar, above the fork crown). **Not** handlebar rail mounting. |
| Clamp inner diameter — adjustable range | 25mm to 35mm (covers standard 28.6mm, 31.8mm stems) |
| Clamp material | Aluminium alloy 6061, anodised black |
| Clamp tool | Tool-free: lever-release clamp mechanism (no bolts visible to user) |
| Clamp retention force | Must withstand 50N lateral force without rotating or slipping |
| Battery interface | Magnetic alignment + mechanical latch (dual redundancy: magnets for alignment, physical latch for retention) |
| Latch type | Spring-loaded lever on battery body, receiver on bracket. One-handed release: squeeze lever and slide battery downward. |
| Battery retention force | Latch must withstand 80N downward pull without release (simulates heavy vibration + battery weight × 10G shock) |
| Electrical connection | XT60 connectors self-mate on insertion (pogo-pin or sliding contact not acceptable — too prone to corrosion) |
| Signal connection | 4-pin waterproof connector mates simultaneously with power connector on insertion |
| Blind-mate alignment | Tapered guide rails on bracket allow correct insertion even if battery approached at 15° off-axis |
| Cable management | Integrated cable clip on bracket to retain wiring harness neatly against stem |
| Finish | Anodised black aluminium. Must not mark or scratch the handlebar stem when installed. Include adhesive foam gasket on clamping faces. |

### 8.2 Compatibility
The bracket must fit the following stem configurations without adaptor:
- Round stems: 25mm – 35mm OD
- Ahead stems (threadless, standard UK bikes)
- Quill stems (older UK bikes with threaded forks): **supply an adaptor sleeve** in the box (quill collar 22.2mm → 28.6mm)

---

## 9. Motor Controller Specifications

| Parameter | Specification |
|---|---|
| Topology | Sinusoidal FOC (Field-Oriented Control) — **not** square-wave/trapezoidal (FOC required for smooth low-speed assist) |
| Input voltage | 30V – 42V DC |
| Continuous output current | 10A |
| Peak output current | 20A (30 seconds max) |
| MOSFET rating | ≥ 60V, ≥ 30A rated |
| Motor speed sensing | Hall sensor feedback (3-wire) |
| Speed cutoff | Hard cutoff at 25 km/h (15.5 mph) — not adjustable by end user. Must comply with EN 15194:2017 S4 |
| Low-speed throttle (Pro/Max) | Throttle active from 0–6 km/h as "walk assist". Above 6 km/h throttle provides assist only up to 25 km/h cut-off. |
| Regen braking | Not required for Go. Optional (configurable off by default) for Pro/Max. |
| Regenerative input | If fitted: activated by brake lever sensor (magnetic reed switch on brake lever, supplied in kit) |
| Controller location | Integrated inside motor hub axle housing. Not a separate box. |
| Thermal protection | Reduce output at 70°C, hard cutoff at 85°C junction temperature |
| Communication | UART Rx/Tx to display unit. Protocol: standard S-LCD/KT LCD protocol or custom (provide full protocol documentation) |
| Bluetooth interface | Via separate BLE module (see Section 11). UART bridge. |
| IP rating | IP65 (Go/Pro), IP67 (Max) — must be sealed inside hub |

---

## 10. Pedal Assist Sensor (PAS)

### 10.1 VK-GO-001 and VK-PRO-001 — Cadence Sensor
| Parameter | Specification |
|---|---|
| Type | Magnetic cadence (rotational) sensor |
| Magnet ring | 5-magnet (Go), 12-magnet (Pro) — more magnets = faster response |
| Sensor type | Hall effect, unipolar |
| Mounting | Clamps to chainstay and crank arm using supplied zip ties and adhesive pad. No drilling. Must fit chainstay widths 18mm–28mm. |
| Cable length | 800mm minimum |
| Connector | JST-SM 3-pin male, weatherproof |
| Supply voltage | 5V from controller |
| Output | Digital pulse, active low |
| Response time | < 200ms from pedal start to assist engagement (Pro, 12-magnet) |

### 10.2 VK-MAX-001 — Torque Sensor
| Parameter | Specification |
|---|---|
| Type | Strain-gauge bottom bracket torque sensor |
| Mounting | Replaces standard bottom bracket. Fits BSA threaded (English, 68mm/73mm shell) and PF30/BB86 press-fit via included adaptors. |
| Measurement range | 0–100 Nm |
| Resolution | ≤ 1 Nm |
| Output | Analogue 0–5V or CAN bus (declare which, provide protocol docs) |
| Cadence input | Built-in magnet ring + sensor for cadence detection |
| Cable length | 600mm to controller connector |
| Note | Requires customer to remove existing bottom bracket. Hex key included. This is the **only** step in Max install that requires a tool (8mm hex). Manufacturer must confirm compatibility with most BSA BB shells. |

---

## 11. Wiring Harness

All cables must be pre-assembled at factory. **No field wiring by the customer.** Every connector must be unique (no two connectors that could be swapped must share the same housing type and pin count).

| Cable | Length | Gauge | Connector A (battery side) | Connector B (device side) | Colour |
|---|---|---|---|---|---|
| Main power (battery to controller) | 600mm | 12AWG | XT60 male | XT60 female (inline with motor phase exit) | Red (+), Black (−) |
| Phase A | Pre-terminated in hub | 14AWG | — | Motor winding | Yellow |
| Phase B | Pre-terminated in hub | 14AWG | — | Motor winding | Green |
| Phase C | Pre-terminated in hub | 14AWG | — | Motor winding | Blue |
| Hall sensor | 400mm from axle exit | 26AWG × 5 | JST-SM 5-pin F | Controller PCB | Red, Black, Yellow, Green, Blue |
| PAS sensor | 800mm | 26AWG × 3 | JST-SM 3-pin M | Controller UART header | Red, Black, White |
| Display cable | 1,000mm | 26AWG × 5 | Waterproof 5-pin aviation plug (GX16) M | GX16 F on display | — |
| Throttle (Pro/Max) | 900mm | 26AWG × 3 | JST-SM 3-pin M | Controller header | Red, Black, Green |
| BLE module | 150mm | 26AWG × 4 | Micro-USB or JST-SH 4-pin | BLE module | — |
| Brake sensor (Pro/Max) | 400mm each × 2 | 26AWG × 2 | 2-pin JST-SM | Controller header | Red, Black |

**Colour-coded heat-shrink sleeves** must be applied at each connector end to indicate pairing. Use: Red sleeve = power; Blue sleeve = motor hall; Green sleeve = PAS; Yellow sleeve = display. This assists the customer during installation.

**Harness routing:** All cables must be long enough to route cleanly on any bike with a fork length up to 450mm and handlebar height up to 250mm above fork crown. Provide cable with 15% length margin beyond minimum required.

---

## 12. Display Unit

### 12.1 VK-GO-001 — LED Bar Display
| Parameter | Specification |
|---|---|
| Type | 3 × blue LEDs (battery level: high/medium/low) |
| Enclosure | ABS, black, flush-mounted in handlebar clamp |
| Button | Momentary push, silicone overmould, IP65 |
| Functions | Press: power on/off. Long-press 2s: cycle assist levels (1–3, indicated by LED blink count) |
| Cable | Integrated 300mm, GX16 5-pin M |
| Mounting | Handlebar clamp, 22mm inner diameter with shim for 31.8mm bars |

### 12.2 VK-PRO-001 and VK-MAX-001 — LCD Display
| Parameter | Specification |
|---|---|
| Type | Monochrome LCD (Pro), colour TFT LCD 1.8" (Max) |
| Display content | Speed (mph — **UK display must show mph not km/h**), assist level, battery % |
| Max additional (Max only) | Estimated range remaining, trip distance, GPS lock indicator |
| Backlight | Auto-off after 30 seconds. Re-activates on pedal input or button press. |
| Brightness | Readable in direct sunlight at arm's length |
| Enclosure | ABS, IP65, scratch-resistant lens (polycarbonate) |
| Buttons | Up / Down / Power — silicone overmould, tactile click |
| Handlebar clamp | 22mm inner with 31.8mm shim included |
| Cable | Integrated 300mm, GX16 5-pin M |

---

## 13. Bluetooth Module (Pro and Max only)

| Parameter | Specification |
|---|---|
| Standard | Bluetooth Low Energy (BLE) 5.0 |
| Chip | Nordic nRF52840 or equivalent |
| Range | ≥ 30m in open air |
| Antenna | PCB trace antenna, internal |
| Data transmitted | Speed, cadence, battery SOC, assist level, odometer, motor temperature |
| Data received | Assist level set, lock mode on/off, firmware OTA update |
| Power consumption (active) | ≤ 15mA at 3.3V |
| Power consumption (sleep) | ≤ 100µA |
| Operating voltage | 3.0V – 3.6V (supplied via 3.3V LDO from controller) |
| App protocol | Manufacturer to provide full BLE GATT profile documentation and iOS/Android SDK or raw characteristic UUIDs |
| OTA update | Supported (Nordic DFU or equivalent) |
| Enclosure | Sealed inside hub axle housing. Must meet IP65/IP67 of overall system. |

### 13.1 GPS Module (Max only)
| Parameter | Specification |
|---|---|
| Chipset | u-blox M8 series or equivalent |
| Antenna | External passive patch antenna mounted on handlebar bracket housing |
| Accuracy | ≤ 2.5m CEP |
| Cold start TTFF | ≤ 30 seconds |
| Power consumption | ≤ 25mA tracking mode |
| Interface to BLE module | UART at 9600 baud, NMEA 0183 sentences |

---

## 14. Thumb Throttle (Pro and Max only)

| Parameter | Specification |
|---|---|
| Type | Thumb lever, right-hand side |
| Output | Hall-effect, analogue voltage 0.8V–4.2V (idle to full) |
| Supply | 5V from controller |
| Connector | JST-SM 3-pin M |
| Cable length | 900mm |
| Enclosure | ABS black, IP54 minimum |
| Mounting | 22mm handlebar clamp with 31.8mm shim |
| Travel | 20–25mm thumb lever travel, smooth, no stiction |
| Return spring | Must return to idle position immediately on release. Spring force: 2–4N at full travel. |

---

## 15. Safety & Compliance Requirements

The following certifications **must** be obtained and physical copies of test reports provided to VoltKit before any production units are shipped.

| Certification | Scope | Mandatory For |
|---|---|---|
| EN 15194:2017 | Complete EPAC system compliance (power, speed cutoff, electrical safety) | All SKUs |
| IEC 62133-2:2017 | Battery pack safety | All SKUs |
| UN38.3 (6th Ed.) | Lithium battery transport safety (per cell model used) | All SKUs |
| EN 55014-1 | EMC emissions — electrical motors and appliances | All SKUs |
| EN 55014-2 | EMC immunity | All SKUs |
| Radio Equipment Directive / UK REG 2017 | BLE radio conformance | Pro, Max |
| IEC 60529 (IP65 or IP67) | Ingress protection rating verification | All SKUs |
| RoHS 3 (EU 2015/863) / UK SI 2012/3032 | Restriction of hazardous substances | All SKUs |
| UKCA Declaration of Conformity | UK market entry | All SKUs |

**Testing laboratory:** All tests must be performed by an accredited third-party laboratory (CNAS, A2LA, ILAC-MRA member, or equivalent). Test reports from the manufacturer's own in-house lab are not acceptable for EN 15194 and IEC 62133.

**Speed limit lock:** The 25 km/h motor cutoff must be **hardware-enforced or firmware-locked** and not adjustable by end user or via the app. This is a UK legal requirement under the EAPC Regulations. If a "service mode" exists to alter this limit, it must require physical access to internal controller connections — not accessible via the BLE interface or display buttons.

---

## 16. Mechanical Durability & Environmental Tests

Manufacturer must perform the following tests on pre-production samples (minimum 3 units per test) and provide results:

| Test | Standard / Method | Pass Criterion |
|---|---|---|
| Vibration (system assembled) | IEC 60068-2-6: 5–50 Hz, 1G, 1 hour per axis | No connector failure, no structural crack, no change in function |
| Shock | IEC 60068-2-27: 50G, 11ms half-sine, 3 shocks per axis | No connector failure, function normal |
| Battery drop test | 1.5m drop onto concrete, all 6 faces | Enclosure intact, no cell venting, function normal |
| Bracket vibration | Simulate 10,000km road vibration (custom profile or BS EN 13694) | Battery does not release from bracket unintentionally |
| Water spray (IP65) | IEC 60529 §14.2.6 (30-minute spray from all directions) | No ingress to motor, controller, or battery |
| IP67 immersion (Max) | IEC 60529 §14.2.7 (1m depth, 30 minutes) | No ingress |
| Thermal cycling | -15°C to +50°C, 10 cycles | No cracking, no connector failure, function normal |
| UV exposure (bracket) | UV exposure equivalent to 500 hours sun | No material degradation, no bracket failure |
| Brake cable pull test | 100N pull on brake lever × 500 cycles | No fatigue, sensor still functional |

---

## 17. Packaging Requirements

Packaging is customer-facing and must reflect a premium brand. The following is mandatory.

### 17.1 Outer Box
| Parameter | Specification |
|---|---|
| Material | E-flute corrugated cardboard, minimum 350gsm |
| Print | 4-colour CMYK outer print (artwork supplied by VoltKit). No plain brown box. |
| Dimensions (Go kit) | Must fit through UK standard letterbox: ≤ 330mm × 235mm × any depth. Motor wheel ships flat. |
| Dimensions (Pro/Max) | Standard rectangular box. Wheels may ship in separate box if dimensions require. |
| Drop test | ISTA 1A or ASTM D4169 — must protect contents through standard courier handling |

### 17.2 Inner Packaging
| Requirement | Detail |
|---|---|
| Motor wheel | Foam inserts, spoke protector ring, axle nut bag taped to spoke |
| Battery | Individual cardboard tray, battery at ≤ 30% SOC for shipment (UN38.3 requirement) |
| Bracket | Plastic bag, cable ties bundled |
| Cables | Each cable individually labelled with coloured heat-shrink AND a printed sticky label: "MOTOR POWER", "DISPLAY", "PAS SENSOR", etc. |
| Quick-start guide | A3 folded to A5, illustrated (no text-only instructions). **English only.** Print must be readable without magnification. |
| QR code card | Separate card with QR code linking to model-specific installation video (URL provided by VoltKit before production) |
| Charger | Go: USB-C cable in bag. Pro/Max: GaN charger in branded box |
| Tools | 1 × 5mm hex key included in all kits (for PAS sensor clamp). Max kit: 1 × 8mm hex key for torque sensor BB installation. |
| Cable clips | 5 × adhesive fork cable guides (pre-applied double-sided tape) |
| Adaptor shims | 31.8mm handlebar shim for bracket, quill stem adaptor sleeve |
| Spare tube | 1 × spare inner tube (matching wheel size), in plastic bag |

### 17.3 Labelling (Outer Box)
The following must appear on the outer box:
- VoltKit brand name and logo
- SKU code and variant name (VoltKit Go / Pro / Max)
- Wheel size (applied as a sticker at warehouse — do not print on box)
- Battery energy rating (e.g., "374Wh") — required for shipping regulations
- UN number and class label for lithium battery (UN3481)
- Country of origin: "Made in China"
- CE mark (for reference) and UKCA mark
- Importer address: VoltKit Ltd, [UK address]
- Batch/lot number and date code

---

## 18. Quality Control Requirements

### 18.1 Factory QC (Before Shipment)
Manufacturer must perform the following on **100% of units** before shipment:

| Test | Method | Pass Criterion |
|---|---|---|
| Motor function | Power on, spin at 50% throttle for 30 seconds | Smooth rotation, no noise, all 3 phases active |
| Hall sensor check | Controller self-test | All 3 halls responding |
| Speed cutoff | Spin motor on test stand, verify cutoff at 25 km/h ± 0.5 km/h | Pass |
| Battery charge check | Charge to 50% SOC, verify cell voltage balance | All cells within 30mV |
| BMS protection test | Simulate overcurrent via test rig | BMS trips within 200ms |
| LED/display function | Power on, cycle through all assist modes | All indicators correct |
| Bracket latch test | Insert/remove battery 20 times | Latch engages and releases cleanly each time |
| IP spray test (sample) | 10% of units: 10-second water spray on motor and battery joins | No ingress |
| Connector mate/demate | All connectors mated and unmated 10 times | No bent pins, positive locking |
| Wheel true check | 100% units | Lateral ≤ 0.5mm, radial ≤ 0.5mm |
| Tyre pressure check | 100% units | ≥ 35 PSI before packaging |

### 18.2 Third-Party Pre-Shipment Inspection
VoltKit reserves the right to appoint a third-party inspection agency (SGS, Bureau Veritas, or equivalent) to perform a pre-shipment inspection on any production run. Manufacturer must provide 72 hours notice of production completion date and allow full access for inspection. **10% of payment will be withheld until VoltKit confirms receipt and spot-inspection of first production batch in the UK.**

### 18.3 Defect Classification
| Defect Class | Definition | Acceptable Rate |
|---|---|---|
| Critical | Safety risk (e.g., BMS failure, exposed wiring, speed cutoff not functioning) | 0.0% — batch rejected |
| Major | Functional failure (motor won't run, battery won't charge, latch won't close) | ≤ 0.5% |
| Minor | Cosmetic (minor scratch on housing, slight misalignment of label) | ≤ 2.0% |

---

## 19. Spare Parts & After-Sales

Manufacturer must be able to supply the following spare parts independently, at agreed pricing, within 6 weeks of order:

- Battery pack (all variants)
- Motor wheel (all axle variants and wheel sizes)
- Handlebar bracket assembly
- Wiring harness (complete set)
- PAS cadence sensor
- Torque sensor (Max)
- Display unit
- Throttle unit
- Tyre (per size)
- Inner tube (per size)

Spare parts must remain available for a minimum of **3 years** from end of production of each SKU.

---

## 20. Documentation Required from Manufacturer

Before the purchase order is confirmed, and before shipment of any production units, the following documents must be provided to VoltKit:

1. **Bill of Materials (BOM)** — complete, including cell manufacturer and model number
2. **Technical file** (for UKCA/CE purposes)
3. **Test reports** for all certifications listed in Section 15
4. **Declaration of Conformity** (draft, for VoltKit to review and co-sign as UK importer)
5. **BLE GATT profile documentation** (Pro/Max) — full characteristic UUIDs and data formats
6. **Controller communication protocol** — full UART command set for display and BLE integration
7. **Factory audit report** — ISO 9001 certification or equivalent quality management system evidence
8. **UN38.3 transport test report** — specific to the cell model used
9. **MSDS/SDS** for the battery cells and any chemicals used in production
10. **Exploded assembly drawings** — for warranty repair reference

---

## 21. Contact & Approval

All technical questions regarding this specification should be directed to:

**VoltKit Ltd**
Email: engineering@voltkit.co.uk

Any deviation from this specification — whether proposed by the manufacturer or required due to component availability — must be submitted in writing to VoltKit for approval before production commences. Unapproved deviations will result in rejection of the batch at manufacturer's cost.

**Specification approved by:** _________________________ Date: _________
**Manufacturer acknowledged by:** _________________________ Date: _________

---

*VoltKit Ltd — Registered in England & Wales*
*Document Reference: VK-SPEC-001 Rev 1.0 — Confidential*
