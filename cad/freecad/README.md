# FreeCAD source files

There is one .FCStd file for each part, with names matching the STL files in ../stl/.

The models use the same coordinate system as the STL files:
- Elbow axis: X, through the origin.
- +X: outer side of the right arm.
- +Z: towards the shoulder.
- +Y: forwards.
- Units: millimetres.

## Editing the parts

The files are built from editable Part workbench features, such as boxes, cylinders, spheres, polygons, revolutions, offsets, unions, cuts and intersections.

To change a measurement, select the feature that controls it in the model tree and edit its properties. For example, change a box's dimensions or a cylinder's radius. Press Recompute to update the dependent features.

The final solid is the top object in the tree, named after the part (for example, LinkPlate).

Some of the rounded blocks are made from a box or convex hull with a Part::Offset feature on top. The offset's Value controls the corner radius.

## STEP exports

The step/ folder contains STEP exports of the parts.

These were exported from the FreeCAD models, so they retain proper cylindrical and planar faces. This is different from the older files in ../old_steps/, which were converted from STL meshes and have triangular faces.

The newer STEP files should import more cleanly into Onshape, Fusion and other CAD tools, and are easier to measure or edit.

## Comparison with the STL files

The FreeCAD models were checked against the STL exports. Their volumes differ by less than 0.3% for most parts. The chest plate differs by 0.7%, and the chest yoke arch by 1.5%. Those differences come from the STL files approximating large curves with flat facets.

The servo mounting details are still placeholders. I haven't confirmed the DS51150 ear-hole pattern, horn pattern or lead exit side. Measure the actual servo before printing the final parts.
