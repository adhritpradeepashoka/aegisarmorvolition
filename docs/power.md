# Power system: proposed design

This setup has not been built or tested yet. These are the parts and connections I'm currently planning to use. The values below come from datasheets and supplier research done around 14–16 November 2026. I'll need to check them against the actual components before wiring the system.

## The DS51150 servo

These are the specifications I've been using for the elbow servo, based on the ANNIMOS/DSServo listing:
- Operating voltage: 9–12.6 V. An earlier note incorrectly used 7.4 V as the lower voltage; that figure was mixed up with the stall-current data.
- Stall current: 7.4 A at 10 V, 8.0 A at 12 V and 8.3 A at 12.6 V.
- Datasheet stall torque: 150, 165 and 173 kg·cm at those voltages. Other listings give lower figures of 125, 142 and 150 kg·cm, so I'm using the lower figures when planning the mechanism.
- Control: three-wire PWM, 500–2500 µs pulses, 1500 µs neutral, 50–330 Hz.
- The servo does not provide position feedback.
Some important mechanical details aren't published clearly: the mounting-ear hole pattern, horn pattern, lead exit side and duty-cycle rating. I also haven't confirmed whether its signal input will work reliably with 3.3 V logic. I'll need to measure the actual servo before finalising the CAD.

## The battery and power layout

I'm planning to use a 3S 11.1 V, 2200 mAh, 35C LiPo pack with an XT60 connector and JST-XH balance lead.

I chose this over a 3S 18650 pack because I don't need to build a cell holder or arrange spot welding. The pack stores roughly 24 Wh, and the 35C rating is well above the servo's stated stall current. I still need to weigh the actual battery; the estimate is around 140–190 g.

A 3S LiPo has no built-in protection board like a protected battery pack might. The proposed protection is:
- A 10 A fuse in the battery positive line.
- A balance charger for charging the pack.
- A firmware low-voltage cutoff using the INA260's bus-voltage reading. The initial target is around 3.3 V per cell, or roughly 10 V total, with filtering so a brief servo voltage sag doesn't trigger it.
- A rigid enclosure for the battery on the chest plate.
I won't charge the pack while wearing the device or leave it charging unattended. A swollen or damaged pack should not be used.

## One issue with the voltage

A fully charged 3S LiPo reaches 12.6 V, which is also the DS51150's stated maximum voltage. The elbow being pushed backwards could also send voltage back onto the servo supply rail.

I'm considering two ways to deal with this:
- A TVS diode, with a suitable clamp voltage, and a 470 µF or larger low-ESR capacitor near the servo.
- Charging the battery to around 12.3 V using an adjustable charger.
The TVS choice needs more checking. The P6KE15A has very little margin between its standoff voltage and a fully charged pack. A P6KE18A gives more headroom, but its clamp behaviour still needs to be checked against the servo's voltage limit.

A 3S LiFePO4 pack is another possibility. Its full voltage is lower, which gives more headroom, but it would also reduce the available servo torque. I haven't chosen that option.

## How the power will be connected

The proposed servo supply path is:

Battery + → fuse → relay contacts → INA260 → servo V+

The INA260 goes in series with the servo's positive supply. It has a built-in 2 mΩ shunt, so I don't need a separate current-sense resistor.

The XIAO and the Candy boards will use a separate logic supply:

Battery → 12 V to 5 V buck converter → Schottky diode → XIAO 5V pin

The Candy boards and INA260 will use the XIAO's 3.3 V rail. The battery, servo, buck converter and XIAO will share a common ground.

The buck converter output must be adjusted to 5.0 V and checked with a multimeter before connecting it to the XIAO. I'll also keep it away from the EMG thread runs because switching noise could affect the readings.

## Emergency stop

The DS51150 can draw up to 8.3 A at stall. Typical 22 mm emergency-stop contacts are often rated for much less than that on DC inductive loads, so the button itself should not switch the servo current.

Instead, the plan is to use a 12 V, 30 A relay as the servo power contactor. The normally closed contacts on the emergency-stop button will be in series with the relay coil. Pressing the button should de-energise the relay and disconnect the servo supply.

The relay coil will have a flyback diode. A second normally closed contact will go to a XIAO input so the firmware can also detect when the button has been pressed.

This is not a safety-rated contactor. Its contacts could weld shut, and it doesn't report whether they have actually opened. The firmware's PWM-off path is a second layer, not a replacement for the physical power cut. I'll need to inspect the contacts after testing.

The elbow also needs physical stops. At this torque, a software angle limit alone is not enough.

## Current sensing: why I'm using the INA260

The earlier plan used an INA219, but its standard 0.1 Ω shunt saturates at around 3.2 A. That's not enough for a servo that can draw over 8 A at stall. The shunt would also dissipate a lot of heat at that current.

The current BOM uses an INA260 instead. It has a built-in 2 mΩ shunt and is rated for 15 A continuous current. At 8.3 A, the shunt's estimated dissipation is around 0.14 W.

The firmware still uses the INA219 library, so it needs to be ported to the INA260 library. The sensor will sit in the positive servo supply line, with its bus-voltage measurement connected on the servo side.

## XIAO ESP32-S3 pin plan

This is the pin plan from the research so far. I'll verify it against the Seeed pinout before wiring anything.
| Function | Planned pin |
|---|---|
| EMG inputs | A0, A1, A3, A8 |
| INA260 SDA | D4 |
| INA260 SCL | D5 |
| Servo PWM | D9 |
| E-stop input | D10 |

The current firmware uses pin 2 for the e-stop, but that needs to change for the XIAO because D2 is a strapping pin. D6 and D7 are also best avoided for these functions because they're used by UART0.

For the servo output, the ESP32 port will need to use ESP32Servo or LEDC, with a 50 Hz period and the required 500–2500 µs pulse range.

If the DS51150 doesn't reliably recognise the XIAO's 3.3 V signal, I'll add a suitable 5 V buffer.

## Tests before wearing the mechanism

Before this goes anywhere near a person, I want to check:
1. Stall current and torque at 10, 12 and 12.6 V, with the horn clamped.
2. Whether the servo reliably accepts a 3.3 V control signal across its range at 12.6 V.
3. The peak supply voltage when the elbow is pushed backwards by hand.
4. Whether the low-voltage cutoff works without tripping during normal servo startup.
5. Whether the relay drops out reliably and whether its contacts show signs of welding after stall tests.
6. The servo case temperature while holding a load. The duty-cycle rating isn't published.
7. The actual battery weight and where it can be mounted.

## Battery safety

Formal battery-safety guidance has not yet been retrieved from the CPSC or the pack manufacturer, so it needs to be checked before the first wear test.

At minimum, the battery needs a rigid, vented enclosure on the chest plate, away from direct skin contact. The fuse should be close to the battery positive terminal. The pack must not be charged while worn, and it should be charged on a non-flammable surface. A dented, swollen or re-wrapped pack should not be used.
