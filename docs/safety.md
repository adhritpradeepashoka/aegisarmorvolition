# Safety notes

- Emergency stop: A physical 22 mm pushbutton must cut servo power independently of the software.
- Mechanical stops: The elbow needs physical end stops so a servo or software fault cannot push it beyond the intended range. The current design target is approximately 0° extension and 90° flexion. This is a deliberate restriction; a real elbow can move further.
- Current protection: The software needs both a torque limit and a current limit. The DS51150's stated stall current is 7.4–8.3 A, so the supply and fuse need to be chosen with that in mind.
- Chest support: The elbow reaction torque is intended to stay within the arm, as a force pair across the elbow. The chest link supports the mechanism's weight and helps stop it slipping; it is not intended to carry the elbow torque.
- Testing: Test the mechanism without a person first. Use a test weight, run through the intended range and check that the physical stops engage.
- Printed parts: The current printed geometry is still untested. Fit and load-test the parts before considering any use on a person.
