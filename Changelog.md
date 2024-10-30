CNK 1.0.0

- Initial release.

CNK 1.0.1

- Minor fix: Changed supported Blender version to 3.3.

CNK 1.0.2

- Fix: Nothing happens if node is inside a group.
- Fix: Sometimes node tree is not detected.

- Removed "Translate" option. No needed at all.
- Added info along the process to detect bugs faster.

CNK 1.0.3:

- All bugs fixed: RGB and XYZ attributes now are working.

CNK 1.1.0:

- Fixed ColorRamp bug: Only first and last elements are created. (Thanks to Selah Kwon, who informed me about the bug)

CNK 1.2.0

- Added Blender 4.2 compatibility.
- Fully compatible with new Extensions feature.


CNK 1.2.1

- Fixed extension name.


CNK 1.2.2

- Fixed nodes inputs values not being copied. (Thanks to Saul to point that out).


CNK 1.3.0

- Added support to duplicate Drivers. Drivers on Vector properties (RGB, XYZ, etc.) are partially supported.
- Added support to preserve links between selected nodes.
- Added second shortcut OsKey+G. Preserve node links outside the selection (like Blender).
- Added support to fix drivers variable data path when duplicating Groups, if they contain any node with drivers (Annoying when that happens).
- Added Translate nodes. When duplicating nodes, they are attached to the mouse cursor (like Blender behaviour).
- Fixed first shortcut, where if it is on Windows or Linux you must change it in Blender Preferences - Keymap.
- Fixed bug introduced in CNK v1.2.2 where duplicating groups does not work.
- Fixed bug with RGB Curves, not creating points in the curve and not reseting the view.
- Totally re write from scratch. Code is more clean and efficient.