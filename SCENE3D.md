# Render a device mockup

Save this as `scene.json` beside a local `plate.png`. Both surfaces default to a 16×9 panel. The smaller panel sits in front of the metal bezel. The camera moves through three positions using a cubic spline.

```json
{
  "schema_version": "hollyblood.scene3d.v1",
  "width": 1920, "height": 1080, "fps": 24, "duration_ms": 1000,
  "camera": [
    {"at_ms": 0, "eye": {"x": -1.4, "y": 0.4, "z": 2.9}},
    {"at_ms": 500, "eye": {"x": 0, "y": 0.15, "z": 2.5}},
    {"at_ms": 1000, "eye": {"x": 1.6, "y": 0.6, "z": 2.8}}
  ],
  "meshes": [
    {
      "name": "bezel",
      "scale": {"x": 1.08, "y": 1.14, "z": 1},
      "translation": {"z": -0.02},
      "color": "#6577A0", "metallic": 0.65, "roughness": 0.35
    },
    {"name": "screen", "texture": {"path": "plate.png"}}
  ]
}
```

Run these commands from the directory containing the files.

```sh
hollyblood film qa --scene --spec scene.json --samples 5
hollyblood film scene --spec scene.json --out mockup.mp4 --workers 2
hollyblood film scene --spec scene.json --measure --samples 24
```

The first command checks a small preview for contrast, motion, flashes and black frames. The second renders H.264 video without audio using one to four parallel frame ranges. Within each range the CPU draws 32×32 pixel tiles. The third times full-resolution drawing only, excluding asset loading and encoding. Use `--start 0 --end 12` to export the first 12 frames with a single worker.

## Bind your own mesh

Add `"path": "screen.glb"` to the screen mesh. Choose the zero-based `mesh` and `primitive` indices if the first triangle primitive is not your screen. The loader reads glTF 2.0 FLOAT positions and FLOAT texture coordinates from TEXCOORD_0. It accepts unsigned indices or unindexed triangles. For text glTF use a sibling `.bin` or embedded base64 buffer. Only buffer 0 is supported. Bake node transforms before export. Wavefront OBJ accepts convex faces and separate UV indices.

Mesh names must be unique. Asset paths resolve from the working directory. Supply all three axes for `scale`. Rotation uses `rotation_deg` and positive Y points up. Opaque triangles crossing the near plane are skipped. The renderer shades faces with a three-light studio rig and AgX tone mapping. An optional `"rig": {"hdri": "studio.exr"}` uses an equirectangular EXR, HDR or PFM light probe to estimate the colors of the three lights and ambient fill.

Use `"texture": {"path": "clip.mp4", "video": true, "width": 640, "height": 360}` to play a video on a UV-mapped screen. The renderer samples at scene frame rate and holds the last decoded frame. UVs clamp to the image edges. Screen colors bypass material shading. Per worker the combined decoded RGB textures are limited to 256 MiB. Mesh assets are limited to 32 MiB each, with an 8 MiB limit on OBJ text. Shorter clips or smaller textures reduce memory use.
