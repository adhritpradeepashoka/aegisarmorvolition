# Firmware

The sketch is in aegis_controller/aegis_controller.ino. It's an early version of the controller for the Aegis elbow.

Current status: this was written for an earlier generic board using an INA219 current sensor. It has not been ported to the planned XIAO ESP32-S3 and INA260 setup. It hasn't been compiled or tested, either. Don't use it to power the servo until the bench tests have been completed.

## What the current sketch is meant to do

- Emergency stop: The physical e-stop must cut servo power independently. The sketch also detects the button, latches a fault and detaches the servo.
- Overcurrent: It reads the servo current through an INA219. If the current stays above CURRENT_LIMIT_A for CURRENT_TRIP_MS, it latches a fault.
- Command timeout: If no command arrives within CMD_TIMEOUT_MS, the joint holds its current commanded angle.
- Angle limits: Targets are restricted to 2°–88°, inside the intended printed stops at approximately 0° and 90°.
- Rate limit: The commanded movement is limited by MAX_RATE_DPS.
- Fault reset: A fault can only be cleared with R, and only after the e-stop is released and the current reading is normal.

## Things that still need work

The DS51150 doesn't provide position feedback. That means currentDeg is calculated from the commands sent to the servo; it isn't a measurement of the actual elbow angle. If the servo stalls, the sketch can only infer that something may be wrong from the current reading.

If the e-stop disconnects power, the arm could fall towards the extension stop. That needs to be checked with the arm supported during bench testing.

The current limit, movement rate and servo offset are placeholders. There is no EMG input yet; commands are entered over serial.

The sketch currently needs the Arduino Servo and Adafruit INA219 libraries. It hasn't been compiled.

## What needs changing for the planned hardware

The current BOM uses an INA260 instead of the INA219. The INA219 breakout's shunt is not suitable for the DS51150's stall current, so the firmware needs to use the INA260 library and its readings.

The controller also needs to be adapted for the XIAO ESP32-S3. In particular, the current e-stop pin assignment is pin 2, which should not simply be carried over to the XIAO. The planned pin assignments are in docs/power.md.

The servo output will also need an ESP32-compatible implementation, such as ESP32Servo or LEDC.

## Bench tests

These tests are for an unoccupied mechanism. Keep a person out of the arm while testing.
1. Power the controller only. Check that the status line prints and that the current sensor is detected.
2. Press the e-stop. Check that the firmware reports FAULT: e-stop pressed and, separately, that the hardware circuit actually disconnects servo power.
3. Release the e-stop, send R, then A30. Check that the servo moves smoothly.
4. Attach a light test weight and sweep between 2° and 88°. Monitor current using S.
5. Carefully check the overcurrent response without forcing the servo against a stop.
6. Check the fault latch and reset behaviour.
The limits and timing values should only be set after measurements on the actual hardware. Passing these tests would still not establish that the mechanism is safe to wear.
