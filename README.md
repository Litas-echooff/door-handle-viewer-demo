# Pull handle DH-01: interactive 3D viewer demo

Demo of a web-ready 3D product viewer for a door pull handle.

- `index.html`: configurator (Three.js). Finish, length, profile, door material, dimensions, specification.
- `embed.html`: standard one-tag embed with Google's `<model-viewer>`, including AR on supported phones.
- `assets/dh01_<length>_<profile>.glb`: the 3D files. Each one carries all six finishes as glTF material variants
  (`KHR_materials_variants`) and passes the Khronos glTF validator.

Sample product made for this demo. Studio HDRI and wood veneer textures: Poly Haven (CC0).
