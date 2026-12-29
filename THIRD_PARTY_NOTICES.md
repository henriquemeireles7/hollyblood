# Third-Party Notices

This repository (`hollyblood`) selectively vendors pure-Blood core modules from `anomalyco/bloodshot` under the MIT License to provide deterministic headless 2D/3D motion primitives without pulling in UI, Metal, or wgpu-native C/ObjC build dependencies.

---

## `anomalyco/bloodshot`

- **Repository:** https://github.com/anomalyco/bloodshot
- **Vendored Commit SHA:** `5c486a90083c232ae51ba1ecb8533b0dffa3c697`
- **License:** MIT License (`Copyright (c) 2026 Anomaly`)
- **Verified Blood Toolchain:** `0.0.23`

### Vendored Modules

| Upstream File (`anomalyco/bloodshot`) | Vendored Destination (`hollyblood`) | Contents |
|---|---|---|
| `src/core/math/scalar.blood` | `packages/motion/src/vendor_bloodshot_scalar.blood` | `fract01`, `remap`, `remap_clamped` |
| `src/core/time_envelopes.blood` | `packages/motion/src/vendor_bloodshot_scalar.blood` | `ramp`, `smoother`, `ease_window`, `flash`, `secs` |
| `src/core/luma.blood` (Rec.709 subset) | `packages/motion/src/vendor_bloodshot_scalar.blood` | `luma709_f64`, `luma709_f32` |
| `src/core/ease.blood` | `packages/motion/src/vendor_bloodshot_ease.blood` | `Ease` enum (all 18 curves including `Bezier`), presets (`snap`, `whip`, `glide`, `crisp`, `exit`), closed-form value + derivative `ease_eval`, `ease_at`, `curve_window`, `snap_window`, `whip_window` |
| `src/core/color/rgb.blood` | `packages/motion/src/vendor_bloodshot_color.blood` | `Rgb`, `Transfer` (`Linear`, `Srgb`, `Rec709`, `Gamma22`, `Gamma24`, `Pq`, `Hlg`), `encode`, `decode`, `encode_rgb`, `decode_rgb` |
| `src/core/color/curve.blood` | `packages/motion/src/vendor_bloodshot_color.blood` | Shape-preserving piecewise cubic Hermite `Knot`, `CurveIssue`, `CurveError`, `Curve` (`new`, `sample`, `apply`) |
| `src/core/space/transform.blood` | `packages/motion/src/vendor_bloodshot_space3d.blood` | Double-precision `Vec3`, column-major `Mat4` (including `Mat4.facing`), and Hamilton `Quat` (`euler_deg`, `matrix`) |

### Blood `0.0.23` Compatibility Audit & Minimal Shims Applied

1. **Compiler / Syntax Compatibility on Blood `0.0.23`:**
   - All vendored pure-Blood math, easing, transfer curve, Hermite spline, and 3D transform code — including `@inline`, `@budget(max_heap_allocs: 0)`, `@derive(Copy, Eq, Show)`, `fails { CurveError }`, and `std.f32`/`std.f64` calls — compiled cleanly on Blood `0.0.23` with **zero syntax or stdlib workarounds**.
2. **Namespace Consolidation:**
   - Upstream namespaces `bloodshot`, `bloodshot.color`, and `bloodshot.space3d` were unified under `namespace hollyblood.motion`.
3. **Headless Zero-UI Shim (`clamp01`):**
   - Upstream `scalar.blood`, `time_envelopes.blood`, and `ease.blood` called `ui.clamp01` from Bloodshot's external `pkg/ui`. Added a zero-allocation `pub fn clamp01(x: f32) -> f32` in `vendor_bloodshot_scalar.blood` so `hollyblood.motion` requires zero UI dependencies.
   - Omitted `mix_color`, `with_alpha`, and `color_bytes` from `luma.blood` (which depended on `ui.Color`) and omitted the `Timeline` spring-handoff test from `ease.blood` (since Bloodshot's GPU/UI timeline runtime is not vendored).
4. **Bandage Complexity & Module Hygiene Shims:**
   - Split the 6 inline `if u < 0.5` branches inside `ease_eval` into private zero-alloc helpers (`ease_inout_pair`, `ease_expo_inout`, `ease_circ_inout`) with identical arithmetic so `bandage complexity .` passes with **0 findings** (<= 25 cognitive complexity per function).
   - Prefixed `curve.blood`'s private helper functions (`curve_width`, `curve_secant`, `curve_endpoint`, `curve_tangent`, `curve_extend`) to avoid name collisions inside the shared `hollyblood.motion` namespace.
   - Added thin sRGB `u8` <-> linear `Rgb` helpers (`srgb_u8_to_linear_rgb`, `linear_to_srgb_u8`, `lerp_linear_rgb`) built directly on `Transfer.Srgb`.

### Full MIT License Text (`anomalyco/bloodshot`)

```text
MIT License

Copyright (c) 2026 Anomaly

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```
