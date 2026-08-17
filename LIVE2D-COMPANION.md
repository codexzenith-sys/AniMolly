# AniMolly Live2D Companion

This build uses the supplied `miku_free` Live2D Cubism 4 runtime model as the floating companion.

- The companion is rendered to a transparent WebGL canvas, so it is not a flat image.
- Dragging moves the whole companion around the viewport.
- Clicking plays supplied Live2D Tap motions.
- Wave uses a supplied Flick motion.
- Roam moves the companion around the page.
- The existing custom cursor code is not used.
- The Live2D/Cubism runtime and Pixi renderer are loaded from their public CDNs at runtime.

The supplied model's own README/license terms are included with the original model archive; review and comply with those terms before public/commercial deployment.
