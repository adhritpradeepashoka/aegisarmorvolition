# Elbow fit check

This script checks the elbow mechanism against a generic skeleton model. It is an indicative fit check, not a measurement of my own arm.

It loads the right humerus, ulna and radius meshes, along with the elbow joint definition, from the OpenSim Arm26 model:

https://github.com/opensim-org/opensim-models

The files used are Geometry/arm_r_*.vtp and Models/Arm26/arm26.osim. Clone the model into /tmp/osm before running the check.

The script places the model's elbow centre on the exoskeleton's elbow axis, then sweeps a rough soft-tissue envelope through the STL parts.

A few limitations:
- The skeleton is a generic adult model, not a scan or measurement of my arm.
- The soft-tissue envelope is approximate. It uses tubes based on arm circumferences, with an extra 8 mm over the distal humerus.
- The current result suggests that the straight forearm cuffs assume the forearm is aligned with the upper arm. In the OpenSim model, the forearm sits about 12° laterally because of the carrying angle.
The measurements need to be replaced with actual fit measurements before relying on this result.
