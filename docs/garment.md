# Black Carapace garment: design notes

Status: not built yet. I haven't sewn or tested the garment. The layout below is what I'm planning to try, based on research notes from 14 November 2026. Any dimensions or performance figures still need to be checked on the actual garment.

## What I'm trying to make

The idea is to put the EMG electrodes into a tight, full-sleeved garment using conductive stainless-steel thread.

I'm planning to use four Muscle BioAmp Candy boards. All the electronics will sit on the chest plate rather than being sewn into the garment. That way, I can unplug the cables at the chest and wash the garment without having to remove the boards individually.

The thread will carry the electrode signals from the arm to the chest. There will be no circuit boards or battery sewn into the shirt.

## Which garment?

I want to try two options before settling on one:
- A tight arm sleeve: This should be cheaper and quicker to prototype. I can use it to experiment with electrode positions, pad size and how tightly the fabric holds against the skin. The drawback is that it ends at the shoulder, so I'll need another way to route the thread to the chest plate.
- A full-sleeved swim shirt or rash guard: This is the more likely final option. It gives me a continuous piece of fabric from the arm across the shoulder and chest, and should help keep the electrodes in contact with the skin.
I haven't bought either one yet. I want to check how well the fabric stretches and how it feels against the skin before sewing anything. I'll also test the conductive thread on a scrap of the same fabric first.

The textile-electrode research I found suggests that the clothing should apply some pressure over the electrodes. One study gives around 10 mmHg as a useful minimum, but I need to see how that translates to an actual garment without making it uncomfortable.

## How I plan to route the signals

All four Candy boards will be mounted on the chest plate.

Each channel has an IN+ and IN- connection. The two conductive-thread runs for each channel will start at the electrode pads and travel along the arm, over the shoulder and towards the chest.

All four channels will share one reference electrode. That gives me eight signal runs and one reference run. The actual lengths will depend on the wearer, so I'll measure them before cutting the thread.

At the chest, the threads will end at small metal snap studs. The Candy cables can clip onto these studs. Unplugging the cables should leave the garment itself free of electronics.

The current plan uses 12 studs: eight for the signal connections and four for the reference connections, one for each Candy cable. I still need to check that the cable clips fit the studs properly. The salvaged ECG studs I have are around 4 mm, but I haven't tested the fit yet.

## The main concern: noise

I'm not completely sure how well long conductive-thread leads will work. They could pick up mains hum, movement artefacts and interference from the servo wiring.

A 2025 Science Advances study mentioned in the research notes reported a large difference between shielded and unshielded long leads. The figures recorded there were about 31 dB SNR for shielded wiring and at most about 3 dB for unshielded wiring. I need to find and check the original paper before relying on those numbers.

There are a few things I want to try:
- Keep each channel's IN+ and IN- threads close together, or twist them together, so that interference picked up by both leads can be rejected by the differential input.
- Keep the thread runs insulated and separated so they cannot short against each other.
- Keep the signal bundle away from the servo and buck-converter wiring.
- Keep the runs short and secure them to the garment so they don't swing around.
- Try a conductive-fabric shield around the bundle, connected to REF/GND at the chest end. I haven't sourced the fabric yet, so this is still an experiment rather than part of the confirmed build.
If the long leads are too noisy, I'll have to change the layout. One alternative is to put each Candy board on the garment near its electrodes and run power, ground and output signals back to the chest. I haven't designed a removable board mount for that arrangement yet.

## Attaching the chest studs

I have some solid metal studs salvaged from disposable ECG electrodes. They don't have an eyelet, so I need to work out a reliable way to attach the conductive thread.

The approach I want to test is:
1. Cut each stud out with a small ring of its original foam.
2. Remove the adhesive backing and clean the gel off the stud and foam.
3. Wrap the conductive thread tightly around the neck of the stud, underneath its head.
4. Sew the foam ring onto the garment using ordinary thread. A small piece of felt underneath should help spread the load.
5. Check continuity with a multimeter, then tug the stud and check that the reading stays stable.
I'll try this on scrap fabric first. If it doesn't hold, I'll use a small ring or eyelet with a flexible wire connection instead.

I don't plan to solder directly to the stainless-steel thread. Its surface makes ordinary soldering difficult, and the heat could damage the fibres.

## The shared reference electrode

The current plan is to use one reference electrode for all four channels, placed somewhere relatively electrically quiet and away from the muscles being measured. The exact position still needs to be decided on the wearer.

I haven't found documentation specifically confirming this arrangement for four Candy boards. Upside Down Labs' two-channel EXG Pill guide uses a shared reference, and its NPG Lite multichannel kit uses one REF cable, but I don't want to assume that the Candy boards will behave identically.

I'll test this with two boards first, comparing noise and crosstalk with a shared reference and with separate references.

## How I want to test it

Before making the final garment, I want to compare the textile electrodes against ordinary gel electrodes.

The plan is to record the same muscle using the same Candy board and cable, with the XIAO ADC sampling at a fixed rate (for example, 1 kHz).

I'll compare:
1. Gel electrodes with the official 50 cm cable, with the arm still and moving.
2. Sewn textile pads with the thread routed to the chest, without shielding.
3. The same setup with twisted pairs and a shield.
4. The setup with the servo powered and moving, and with the buck converter running.
5. Shared reference versus separate references.
6. Textile pads with and without a little electrode gel.
For each test, I'll record resting RMS noise in ADC counts, the signal during a hard contraction, SNR and the frequency spectrum. I want to pay particular attention to 50 Hz mains interference and its harmonics, as well as interference from the servo PWM.

I'd also like to repeat some of the tests after sweating and washing the garment, since those are conditions the finished garment will actually have to handle.

## Conductive thread

The current choice is 316L stainless-steel thread, 2-ply, around 0.2 mm thick.

The resistance figures I found vary considerably between sellers, roughly 14–52 ohms per metre. I'll measure the actual spool rather than rely on a listing. The thread's resistance should be small compared with the Candy's input impedance, but its resistance and mechanical behaviour still need checking.

I'm estimating nine runs of roughly 0.5–1 m each, before accounting for the thread used to embroider the pads. One 23 m reel should be a reasonable starting point for one garment.

## Electrode pads

I plan to embroider the electrode pads directly into the garment using the conductive thread.

The research I found suggests that larger textile electrodes generally give better contact. One 2020 study reported that electrodes at least 20 mm in diameter, with clothing pressure of at least 10 mmHg, performed comparably to gel Ag/AgCl electrodes under its test conditions.

I'll use that as a starting point, not as a guaranteed result. Dry textile electrodes can have higher skin impedance than gel electrodes, so I want to test the pads both dry and with a little electrode gel.

The same research also discusses covering exposed conductive traces with TPU film so that only the intended electrode surfaces contact the skin.

## Insulation and crossings

The steel thread is conductive, so two runs touching each other could short. I'll need to cover the traces with a non-conductive layer, using a suitable fabric paint or fusible film, and avoid crossing runs wherever possible.

Only the embroidered electrode pads should make electrical contact with the skin.

## Washing and sweat

The cables will be unplugged at the chest studs before washing. Stainless steel is more corrosion-resistant than many other conductive materials, but that doesn't mean the thread or its stitching will last indefinitely.

I'll check the resistance before and after washing, and again after wearing and sweating. I also want to see whether repeated clipping and unclipping damages the studs or their attachment.

## Across the shoulder

The shoulder moves a lot, so I don't want the thread pulled tight across it. I'll try a zigzag or serpentine stitch with some slack and add strain relief at both ends.

This is still an untested idea. If the thread stretches or moves against the fabric, it could change resistance or introduce movement noise.

## Measurements to take on the finished garment

Once I have a garment to test, I'll measure:
- The actual length from each pad to the chest studs.
- The resistance of every complete thread run.
- Noise and signal quality using the tests above.
- Resistance and signal quality after wearing, sweating and washing.
- Whether repeated cable connections loosen or damage the studs.
- Whether any of the four channels short together.
- Shared-reference performance compared with separate references.
- The sleeve and shirt versions for comfort, contact and signal quality.

## Sources and research

The research notes I have so far include:
- Embroidered textile EMG electrodes: https://www.ncbi.nlm.nih.gov/pmc/articles/PMC9268917/
- Contact pressure study (Sensors 2023): https://doaj.org/article/8aeccd5c47094fc19cd6f0bda2cf731d
- Embroidered traces, insulation and washing: https://www.mdpi.com/2673-4591/52/1/8
- Conductive thread washing and tension: https://www.ncbi.nlm.nih.gov/pmc/articles/PMC9656624/
- Thread specifications: https://www.adafruit.com/products/640 and https://www.fabtolab.com/components/material-science/conductive-thread-2-ply-adafruit
- Muscle BioAmp Candy documentation: https://docs.upsidedownlabs.tech/hardware/bioamp/muscle-bioamp-candy/index.html
- Upside Down Labs multichannel kit: https://docs.upsidedownlabs.tech/kits/npg-lite-kits/npg-lite-beast/index.html
- EMG noise and cable guidance: https://pmc.ncbi.nlm.nih.gov/articles/PMC7594523/table/T3
The notes also refer to a 2025 Science Advances paper by Lee et al. and a 2019 Heart and Vessels textile ECG study. There are no direct links to those papers in these notes, so they need to be located and verify them before using their findings in a submission.
