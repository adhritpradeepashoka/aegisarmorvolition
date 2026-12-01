# Aegis elbow simulator

This is an interactive browser simulation made with Three.js. I put it together so reviewers can explore the mechanism rather than having to rely only on the CAD renders.

## AI development disclosure

I used AI to write the browser simulator because I didn't have enough experience with the physics and programming needed to build it myself. The simulator is still a work in progress, and its results are estimates. They have not been validated against a full-size physical assembly.

## What it shows

The scene includes the elbow servo, printed stops, chest support and the gravity load on the joints. It also has an optional hinged wrist module, carried over from an earlier version of the design.

The torso, arm and hand are visual models. They show how the mechanism is positioned relative to a body; they are not structural parts of the exoskeleton.

The elbow uses a PD controller and a torque limit. The wrist uses a crank-and-rod linkage. The chest support allows shoulder flexion, abduction and upper-arm roll along a curved rail.

## Assumptions and limitations

The DS51150 stall figures are based on the servo specifications. Other values, including some servo characteristics, masses, centres of mass and stop stiffness, are assumptions.

The STL files in sim/stl/ are test geometry in the assembly coordinate system. They should not be treated as proof that the final printed parts will fit or behave as shown.

The side panel in the simulator lists the assumptions used for the calculations. The simulation is useful for exploring the design, but it is not a substitute for physical testing.

## Running it locally

Serve the repository root using a static server. For example:
```
python3 -m http.server
```
Then open sim/index.html in your browser.
