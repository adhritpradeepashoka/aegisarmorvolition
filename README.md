# Aegis Armor (Black Carapace + Aegis)

Hack Club **Fallen** submission by Adhrit Pradeep (Hack Club: adhrit2012).

## What is Aegis Armor?

Aegis Armor is my attempt at building a wearable EMG-controlled arm exoskeleton, inspired by the Black Carapace from Warhammer 40K.

The project has two main parts:

- **Black Carapace:** A tight, full-sleeved shirt with conductive steel-thread electrodes that pick up muscle activity. The signals are read using Upside Down Labs Muscle BioAmp Candy boards.
- **Aegis:** A servo-powered elbow exoskeleton designed to respond to those muscle signals. It uses a DS51150 high-torque servo, with a chest support to help hold the mechanism in position.

I've been interested in brain-computer and body-computer interfaces for quite a while. I've also wanted to build my own interpretation of the Black Carapace for a long time, but kept putting it off. Fallen finally gave me the push to start working on it.

This is still a design-stage project. I haven't built the full system yet, but I've been working on the CAD, electronics, wiring, firmware and simulation to get the design ready.

## Current status

The project is currently at the design stage. The small SG90 desk demonstration is a test of the printed elbow mechanism, not a working version of the full exoskeleton.

Some components and materials are already available to me, while the rest are listed in the BOM for when I can source them.

The firmware is also still a draft. It was originally written for a generic board using an INA219 sensor and has not yet been ported to my planned XIAO ESP32-S3 and INA260 setup.

## Bill of materials

The full parts list is available in [`bom.csv`](bom.csv).

I've included prices in both USD and INR, using an approximate conversion rate of ₹95 per dollar. Prices were checked on 16 November 2026, but they can change, and some listings may no longer be in stock. I've marked estimated prices where I couldn't find a reliable listing.

I've tried to keep the costs down by looking for reasonably priced parts available in India. The sourcing process has been a little difficult, particularly for the higher-torque servos, where cheaper options are often out of stock.

The notes and older sources are in [`docs/bom-notes.md`](docs/bom-notes.md).

<!-- BOM:START -->
| Item | Qty | USD each | INR each | Store | Status | Link |
|---|---:|---:|---:|---|---|---|
| DS51150 servo, 12 V, 180 deg, single shaft | 1 | 73.67 | 6,999 | Probots | in stock 16 Nov | [link](https://probots.co.in/ds51150-150kg-180-degrees-high-torque-servo-ip65.html) |
| Seeed XIAO ESP32-S3 | 1 | 0 | 0 | owned | owned | [link](https://www.seeedstudio.com/XIAO-ESP32S3-p-5627.html) |
| Muscle BioAmp Candy board | 4 | 8.41 | 799 | Upside Down Labs | in stock 16 Nov (21 listed); not at Robocraze | [link](https://store.upsidedownlabs.tech/product/muscle-bioamp-candy/) |
| Steel thread 316L 2-ply 23 m | 2 | 11.17 | 1,060.82 | ThingBits | in stock 14 Nov | [link](https://thingbits.in/products/stainless-conductive-thread) |
| Fabric paint (Fevicryl) + fusing/iron-on interfacing + plain thread | 1 | 3.16 | 300 | Amazon.in / local tailoring shop | est.; Fevicryl 10 ml listed $0.77; fusing and thread bought locally | [link](https://www.amazon.in/Fabric-Colour-Pack-10ml-Colours/dp/B07Z1X5ZT2) |
| Snap studs, salvaged ECG studs x12 | 12 | 0 | 0 | owned | owned | owned |
| Tight swim shirt / rash guard (Olaian UV 100, long sleeve) | 1 | 10.52 | 999 | Decathlon | price read from page 16 Nov; try on in store | [link](https://www.decathlon.in/p/8611954/men-surfing-uv-rash-guard-100-long-sleeved-grey) |
| Tight stretchy arm sleeve (Kiprun UV) | 1 | 3.15 | 299 | Decathlon | price read from page 16 Nov | [link](https://www.decathlon.in/p/8600763/uv-protected-arm-and-hand-sleeves-running-black) |
| 3S LiPo 11.1 V 2200 mAh 35C, XT60 | 1 | 22.52 | 2,139 | Robocraze | page price $22.52 on 16 Nov; stock listings conflict, recheck; Robodo lists it at $17.18 | [link](https://robocraze.com/products/bonka-2200mah-35c-3s1p-11-1v-lipo-battery) |
| LiPo balance charger iMax B6AC 80W | 1 | 24.75 | 2,351 | Robocraze | in stock 16 Nov | [link](https://robocraze.com/products/imax-b6ac-smart-balance-charger-80w) |
| LiPo charging bag 215x45x165 mm | 1 | 5.04 | 479 | Robu | listed 16 Nov 2026, not re-checked; price may change | [link](https://robu.in/product/lithium-battery-explosion-proof-bag-protection-3/) |
| Buck LM2596 12 V to 5 V, 3 A | 1 | 0.65 | 62 | Robocraze | in stock 16 Nov | [link](https://robocraze.com/products/lm2596-dc-dc-buck-module) |
| Schottky diode 1N5819 (DO-41) | 1 | 0.07 | 7 | Robu | in stock (seen on listing) | [link](https://robu.in/product/1n5819-mdd-40v-600mv1a-1a-do-41-schottky-diodes-rohs/) |
| INA260 current/voltage sensor, 15 A, I2C | 1 | 6.52 | 619 | Robocraze | in stock 16 Nov (1 left) | [link](https://robocraze.com/products/ina260-voltage-current-power-sensor-breakout-with-i2c-interface-7semi) |
| TVS diode P6KE15A (P6KE18A gives more headroom on a full 12.6 V pack) | 1 | 0.90 | 85.05 | element14 India | listed 16 Nov 2026, not re-checked; price may change | [link](https://in.element14.com/multicomp/p6ke15a/diode-tvs-15v-600w/dp/1578809) |
| Capacitor 1000 uF 25 V | 1 | 0.09 | 9 | Robocraze | in stock 16 Nov | [link](https://robocraze.com/products/1000uf-25v-electrolytic-capacitor-through-hole-dip) |
| Relay 12 V 30 A T90 | 1 | 0.73 | 69 | Robocraze | in stock 16 Nov | [link](https://robocraze.com/products/12v-30a-t90-relay) |
| Flyback diode 1N4007 (pack of 10) | 1 | 0.16 | 15 | Robocraze | in stock 16 Nov | [link](https://robocraze.com/products/1n4007-diode-pack-of-10) |
| E-stop 22 mm, 2-pole, twist-release (ProMax) | 1 | 9.46 | 899 | Probots | in stock, pickup in Bangalore 16 Nov; confirm 2 NC on the switch body | [link](https://probots.co.in/promax-22mm-emergency-stop-switch-mushroom-head-waterproof-metal-2-pole.html) |
| Mini blade fuse 10 A + inline holder (5 fuses + holder kit) | 1 | 2.52 | 239.20 | Flipkart / Amazon.in | listed 16 Nov 2026, not re-checked; price may change; takes mini blades | [link](https://www.flipkart.com/pbros-5-pieces-10-amp-mini-blade-fuse-1-pcs-inline-holder-waterproof-line-electrical/p/itmeb1bac62dd289) |
| XT60 connector pair | 2 | 0.31 | 29 | Robocraze | in stock 16 Nov | [link](https://robocraze.com/products/xt60-connector-pair) |
| Silicone wire 14 AWG, 1 m red + 1 m black | 1 | 1.28 | 122 | Robu | Robu per-metre prices ($0.69 + $0.59); stock not checked | [link](https://robu.in/product/high-quality-ultra-flexible-14awg-silicone-wire-red/) |
| Silicone wire 22 AWG, 5 m | 1 | 0.95 | 90 | Robu | Robu per-metre price ($0.19/m); stock not checked | [link](https://robu.in/product-category/batteries/wires-and-cables/silicone-wires/18-to-22-awg/) |
| Velcro strap 25 mm (Bonzella, 5 m) | 1 | 3.15 | 299 | Amazon.in | listed 16 Nov 2026, not re-checked; price may change | [link](https://www.amazon.in/Bonzella-Adjustable-Organizer-Reusable-Securing/dp/B0FQWHWMJW) |
| Nylon zip ties 200 mm (pack of 100) | 1 | 0.76 | 72 | Robu | listed 16 Nov 2026, not re-checked; price may change | [link](https://robu.in/product/nylon-cable-zip-ties-200-mm-white-100pcs/) |
| M4x6 brass heat-set inserts (25) | 1 | 1.19 | 113 | Robu | listed 16 Nov 2026, not re-checked; price may change | [link](https://robu.in/product/m4-x-6-mm-brass-heat-set-threaded-round-insert-nut-25-pcs/) |
| M4 steel socket screws, assorted | 1 | 1.05 | 100 | Robu (EasyMech SS304 M4x16, 25 pcs; price not captured) | est.; price not looked up | [link](https://oldwp.robu.in/product/easymech-ss304-m4-x-16-mm-socket-head-cap-allen-bolt-25-pcs/) |
| M5 bolt set 20 mm (20) | 1 | 0.76 | 72 | Robu | listed 16 Nov 2026, not re-checked; price may change | [link](https://robu.in/product/easymech-m5-x-20mm-chhd-bolt-nut-and-washer-set-20pcs/) |
| M5 nyloc nuts (25) | 1 | 0.37 | 35 | fastdep.in | listed 16 Nov 2026, not re-checked; price may change | [link](https://www.fastdep.in/product/nyloc-nut-m5/) |
| PETG filament | 1 | 0 | 0 | owned | owned | owned |
| **TOTAL (all rows)** | | **230.02** | **21,848.89** | | of which est. 4; all prices in USD at about 95 INR per USD | |
<!-- BOM:END -->

## Design and development

### The mechanical design

The exoskeleton is intended for the right arm. The main actuator is a DS51150 servo at the elbow. I've also explored an optional wrist joint, although I've left it out of the current design because it adds weight without offering much benefit for this version.

The arm is held in place using Velcro straps rather than rigid cuffs. A chest support connects the arm mechanism to a chest plate.

The CAD files are in `cad/`. I've included the editable FreeCAD source, STL exports and older STEP files. There are also assembly previews and body models to make it easier to understand how the parts fit together.

The CAD files in `cad/` were generated with AI assistance. They are not my own CAD.

### Electronics and wiring

The planned controller is a Seeed XIAO ESP32-S3. The system uses four Muscle BioAmp Candy boards to pick up EMG signals, with an INA260 to monitor current and voltage.

The wiring diagram was made in CircuitBench, an app I made. Some of the components in the diagram are generic stand-ins because the exact hardware wasn't available in its component library. I've explained those substitutions and their limitations in [`docs/wiring.md`](docs/wiring.md).

There is no custom PCB in this version. I'm using the Upside Down Labs boards and the XIAO controller.

### Firmware

The firmware in `firmware/` is an early draft of the servo controller. It includes a current limit and a kill-switch input, but it still needs to be adapted to the planned hardware.

It has not been compiled or tested on the final controller. The planned XIAO ESP32-S3 and INA260 setup will need a proper firmware port.

### Simulator

I also put together a browser-based simulator so reviewers can explore the elbow mechanism without needing the physical assembly.

The simulator was written with by an AI ( Claude ). I used it because I didn't have the expertise to implement the simulation entirely myself, and I wanted to give reviewers a way to interact with the design.

It is a work in progress. The physics, motor behaviour and other parameters are estimates, not experimentally validated results. The simulator should not be treated as proof that the physical device will behave exactly the same way.

You can open it by enabling GitHub Pages and visiting `/sim/`.

You can change the target angle, apply a load, adjust the supply voltage and torque limit, and show or hide the optional wrist and chest support. The *Kill (e-stop)* control disables the simulated motor; it is not a demonstration of a tested physical emergency-stop circuit.

## Screenshots and models

### Full 3D assembly

The full assembly shows the arm, chest support, an older wrist module and a simplified torso model.

The torso is there to help show where the chest plate and support structure would sit relative to the upper body. It is only a visual reference for positioning, not a printable or structural part of the exoskeleton.

![Full 3D assembly in the simulator](docs/images/sim-full-assembly.png)

### PCB

There is no custom PCB in this build. The electronics are based on four Upside Down Labs Muscle BioAmp Candy boards and a Seeed XIAO ESP32-S3.

### Schematic / wiring diagram

This is a conceptual wiring diagram made in CircuitBench. Some components are represented by generic stand-ins where the exact hardware wasn't available in the library. The differences are explained in [`docs/wiring.md`](docs/wiring.md).

![Wiring diagram](docs/images/wiring-circuitbench.png)

### 3D renders

A view of the individual parts, followed by the elbow assembly at 90 degrees.

![Parts only](docs/images/sim-parts-only.png)

![Elbow at 90 degrees](docs/images/sim-elbow-90deg.png)

## Build demonstration

I made a small desk demonstration using an SG90 servo and a scaled-down printed elbow mechanism.

The printed parts are approximately 0.4x the size of the full design. The servo swings the elbow mechanism using a small servo tester.

This is only a demonstration of the small mechanical assembly. It is not the full-size DS51150 arm, and nothing is worn or powered on a person. The EMG garment is not included in this demonstration.

**Video:** [`docs/media/sg90-desk-demo.mp4`](docs/media/sg90-desk-demo.mp4)

[![SG90 desk demo](docs/media/sg90-desk-demo.gif)](docs/media/sg90-desk-demo.mp4)

## Repository layout

| Folder | What it contains |
|---|---|
| `firmware/` | Draft servo controller with current-limit and kill-switch logic. Not yet ported to the XIAO ESP32-S3 / INA260 hardware. |
| `docs/` | Design notes, safety notes, wiring information and measurements. |
| `cad/freecad/` | Editable FreeCAD source files and STEP exports. |
| `cad/stl/` | STL files for individual parts and assembly previews. |
| `cad/old_steps/` | Older STEP files converted from STL meshes. These aren't editable by dimension. |
| `sim/` | Browser-based elbow simulation, including torso and limb visuals for positioning context. |
| `test-files/` | Older v12 STL files retained for CircuitBench testing. |
| `bom.csv` | Bill of materials and sourcing information. |

## Safety

This design is intended to put motor torque on a human arm, so safety is something I need to take seriously before attempting a full build or wearing it.

The design will need a physical emergency-stop switch, mechanical end stops on every joint, a software torque limit and a current limit. The emergency stop must be able to cut motor power independently of the software.

The device has not been tested on a person and should not be worn or powered on a person in its current state.

More details are in [`docs/safety.md`](docs/safety.md).

## A note on the design

Aegis Armor is still a work in progress. Some parts are more developed than others, and the simulator and CAD models are not substitutes for a finished, tested device.

I've tried to document what I've designed, what I've actually tested, and what still needs work. I'd rather be clear about those limitations than make the project sound more complete than it is.

## Commit history

On 1 Dec 2026 I rewrote old commit messages using AI-written captions. The file changes in those commits are the same.
