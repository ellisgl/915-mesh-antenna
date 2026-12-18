# 915 MHz MeshCore antenna renderings

These visualizations show one way the antenna described by the [NEC model](../915-mesh-antenna.nec) could fit inside an enclosure.

| Assembled concept | Cutaway |
| --- | --- |
| ![A slim antenna enclosure with dark endcaps and a connector at the base](antenna-assembled.png) | ![Cutaway showing two stacked, flat copper diamond stages inside the shell and illustrative feed routing](antenna-cutaway.png) |

- [Orbit and cutaway video (MP4, 20 seconds)](915-mesh-antenna-orbit.mp4): the camera moves around the assembled enclosure, then the shell and endcap pull away to reveal the radiators and feed area.
- [Editable still scenes (Blender)](915-mesh-antenna.blend) and [editable orbit animation (Blender)](915-mesh-antenna-animated.blend): open in Blender 5.2 or later. The animation project contains the scene and its motion; the rendered MP4 includes separate on-screen captions.
- [Static cutaway model (GLB)](915-mesh-antenna-cutaway.glb): for viewing the geometry without Blender.

The copper follows the 18 radiator segments in the NEC model, including the 2 mm wire diameter. The simulated mounting offset is removed so the model can be inspected on its own. The enclosure, endcaps, internal supports, connector, and physical feed routing are illustrative. These are not photos of a prototype, manufacturing drawings, or evidence of measured RF performance.

Source geometry: [ellisgl/915-mesh-antenna](https://github.com/ellisgl/915-mesh-antenna), NEC file at commit `195aef8f1e67670fd0571d7c7d9cacc2145e73a4`. AI-assisted Blender visualization contributed by Magnus Hedemark under the repository's [CERN-OHL-S-2.0 license](../LICENSE).
