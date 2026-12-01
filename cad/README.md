# Full-size Aegis parts, v15

This folder contains the CAD files for the full-size arm mechanism.

## Where to start

| Folder | Contents |
|---|---|
| `freecad/` | Editable FreeCAD source files (.FCStd) and STEP exports with curved faces. Start here if you want to edit the parts. See `freecad/README.md`. |
| `old_steps/` | Older STEP files converted from STL meshes. They are solid models, but their faces are triangulated rather than editable design features. |
| `stl/` | STL files for individual parts, along with assembly previews and body visuals. |

## Assembly previews and body models

The files 00, 00B, 13, 13B and 19 in stl/ are assembly previews. They put several parts together in the assembly coordinate system so their relative positions and orientations can be checked.

Files 17 and 18 are the torso and arm visuals. They help show where the mechanism sits in relation to a body. They are only visual models, not structural parts or parts to print.

## Things that still need checking

The DS51150 mounting-ear hole pattern, horn pattern and cable exit direction have not been confirmed from a reliable drawing. The cradle and mounting geometry may need changes once I can measure the actual servo.

The older v12 print set is in `../test-files/`. It is not the current design.

## Wrist parts

I dropped the wrist servo from the current design because of the extra weight and limited benefit. Files 04, 09, 10, 11, 12, 13 and 13B are from the earlier wrist version. They remain in the folder, but they are not part of the current build.
