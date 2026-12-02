# Aegis Armor (Black Carapace + Aegis)

### the short stuff ( read first, and if you like, please go to the below part )
Hack Club Fallen submission by Adhrit Pradeep (Hack Club: adhrit2012).

## What is Aegis Armor?

Aegis Armor is a project I've wanted to try for a long time. It's a wearable, EMG-controlled arm exoskeleton inspired by the Black Carapace from Warhammer 40K.

It has two main parts:

- Black Carapace: A close-fitting, full-sleeved shirt with conductive steel-thread electrodes to pick up muscle activity. The signals are read using Upside Down Labs Muscle BioAmp Candy boards.
- Aegis: A servo-driven elbow mechanism that is intended to respond to those signals. The current design uses a DS51150 high-torque servo, with a chest support to help hold the mechanism in place.
- 
I've been interested in brain-computer and body-computer interfaces for a while, and the Black Carapace idea has been on my project list for ages n ages. I kept putting it off and Fallen gave me a reason to finally start working on it.

The full system hasn't been built yet. Most of the work so far has gone into the CAD, electronics, wiring, firmware and a simulator for the elbow mechanism.

## Current status

This is still at the design stage. The only physical demonstration so far is a small desk model, which is a scaled-down printed elbow moved by an SG90 servo(given below somewhere). It lets me check the basic mechanism, but it isn't a working version of the full exoskeleton.

I already have some of the parts and materials. The rest are in the BOM, along with the suppliers and prices I've found so far.

The firmware is also unfinished. The first draft was written for a generic board with an INA219 sensor but my planned hardware is a Seeeed XIAO ESP32-S3 and an INA260, so the code still needs to be ported.

## Bill of materials

The full parts list is in [bom.csv](bom.csv). I put it together with prices in both USD and INR, using roughly ₹95 to the dollar. I checked the prices on 16 November 2026, so treat them as a snapshot rather than guaranteed current prices. Stock can change, and I've marked estimates where I couldn't find a dependable listing.

I tried to find parts from Indian suppliers where possible and keep the cost reasonable. Sourcing the high-torque servo is gonna be one of the harder parts; some of the cheaper options I found were already out of stock. A lot of the amazon stuff is also the only way I can get some materials.

I've kept the extra sourcing notes and older links in [bom-notes.md](docs/bom-notes.md).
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

The current design is for my right arm, with a DS51150 servo at the elbow. I also modelled an optional wrist joint, but left it out of this version. It added weight without giving me enough extra movement support to justify keeping it.

Velcro straps hold my arm in place against the exoskeleton, and a chest support connects the mechanism to a chest plate ( to take load off my shoulder )

The CAD files are in cad/. You'll find the editable FreeCAD files, STL exports and some older STEP files there, along with assembly previews and body models to show how everything is meant to fit together.

### Electronics and wiring

My plan is to use a Seeed XIAO ESP32-S3 as the controller, four Muscle BioAmp Candy boards for the EMG signals, and an INA260 to monitor current and voltage.

I drew the wiring diagram in CircuitBench, an app I'm making. The exact boards weren't all available in its component library, so a few parts in the diagram are generic stand-ins. I've listed what I substituted and why in [wiring.md](docs/wiring.md). 
## can i speak with one of y'all about Circuitbench? I need a initial userbase and hack club users are like the perfect userbase for this stuff

There isn't a custom PCB in this version of my project, since its not applicable. The design uses the BioAmp boards and the XIAO as separate modules.

### Firmware

The code in firmware/ is an early draft of my servo controller code. It has a current limit and a kill-switch input, but it was written around a generic board and an INA219 sensor. It hasn't been compiled or tested on the planned XIAO ESP32-S3 and INA260 hardware, so it still needs a proper port to the actual hardware!

### Simulator

Since the full mechanism hasn't been built, I wanted to give people a way to try out the elbow design anyway. I made a browser-based simulator for that. I used Claude to generate the simulator code because I don't yet have the experience to build that kind of advanced simulation entirely on my own.
The simulator's  still a work in progress. The physics and motor behaviour are estimates, not results from testing the real mechanism, so my simulator shouldn't be taken as proof that the physical build will behave the same way.

To try it, enable GitHub Pages for the repository and open /sim/. ( i think, idk how it works really )

The controls let you change the target angle, apply a load, adjust the supply voltage and torque limit, and show or hide the optional wrist and chest support. The Kill (e-stop) control only disables the simulated motor. It is not a tested physical emergency stop that may work on the actual model.

### long stuff ( boring, repeats what i already typed )
## Screenshots and models

### Full 3D assembly

The assembly view includes the arm, chest support, an older wrist module and a simplified torso. I added the torso to make it easier to see where the chest plate and support would sit. It is just a positioning reference, not a part of the actual build, though it is how my build will look.

![Full 3D assembly in the simulator](docs/images/sim-full-assembly.png)


### Schematic / wiring diagram

This is the wiring plan I drew in CircuitBench, and it is only a tested wiring assembly and schematic of how I aim to do it. A few components are generic stand-ins because the exact parts weren't in the library; I've noted the differences in [wiring.md](docs/wiring.md). i'm working on adding them, 

![Wiring diagram](docs/images/wiring-circuitbench.png)

### 3D renders

The individual parts are shown first, followed by the elbow assembled at 90 degrees.

![Parts only](docs/images/sim-parts-only.png)

![Elbow at 90 degrees](docs/images/sim-elbow-90deg.png)

## Build demonstration

I printed a scaled-down version of the elbow mechanism for a desk demo. The parts are about 0.4x the size of the full design, and an SG90 servo moves the joint using a small servo tester.

This let me see the printed mechanism move, but that's all it demonstrates. It isn't the full-size DS51150 arm, the EMG shirt isn't part of it, and nothing in this demo is worn or powered on a person.

Video: [sg90-desk-demo.mp4](docs/media/sg90-desk-demo.mp4)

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

## Safety (serious!)

This mechanism is meant to put servo torque on an arm, so there are a few things that need to be in place before I even consider a full-size test. The design needs a physical emergency-stop switch, mechanical end stops at every joint, and software torque and current limits. The emergency stop must cut motor power independently of the software.

The full device has not been tested on anyone (yet, mueuuhehehe ). It should not be worn or powered on a person in its current state.

I've written up the safety considerations in [safety.md](docs/safety.md).

## Where things stand

Aegis Armor is unfinished. The CAD is further along than the electronics and firmware, and the SG90 desk demo only checks a small version of the elbow mechanism. There's still a lot to build and test before this could become a wearable device.
