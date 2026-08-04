# Panfrost texture-transfer enablement: root cause and current status

This note documents enabling GPU-based `texture_transfer_modes` for Panfrost,
the dEQP failure cluster it exposed, the root-cause investigation (done on a
Rock 5B / Mali-G610), and the currently viable fix directions.

Important update: switching wholesale from sampled blits to compute fixed the
observed precision failures, but maintainer review pointed out that this is not
a valid general Panfrost solution because "Compute isn't the right solution. We
can't write AFBC that way." That is correct; see "AFBC constraint" below.

## Current experimental branches

Both current branches keep the prerequisite shader-image unbind fix:

```text
37ce0f3111d panfrost: clear shader image mask on trailing unbinds
```

That commit is independent of the texture-transfer direction. It fixes
`panfrost_set_shader_images()` clearing resources for
`count + unbind_num_trailing_slots` while only clearing `count` bits from
`image_mask`; without it, piglit can hit descriptor emission with a NULL image
resource whose mask bit is still set.

The two current alternatives are:

```text
panfrost-transfer-fragcoord-blit
  2f6e8a6afcc u_blitter: use fragment position for unscaled TXF blits

panfrost-transfer-targeted-fallback
  6a292503585 st/mesa: avoid blit for integer format-changing transfers
```

Both branches preserve `PIPE_TEXTURE_TRANSFER_BLIT`, so neither repeats the
rejected compute-only AFBC problem.

**Resolution (2026-07-01, on-device evidence): the fragcoord blit branch is
the selected direction.** The targeted fallback was disqualified on hardware:
its pure-integer gate misses non-integer format-changing readbacks, which
corrupt with the exact same signature (see "B1 ... disqualified" below). Two
additional probes de-risked the fragcoord design: constant varyings
interpolate bit-exactly on Mali at every magnitude tested, and large-offset
subregion readbacks are exact end-to-end (see the A1 section).

## Starting point

The branch originally advertised blit-based transfers:

```c
caps->texture_transfer_modes = PIPE_TEXTURE_TRANSFER_BLIT;
```

That made Mesa's state tracker prefer GPU blits for some texture-transfer and
readback paths instead of the CPU fallback. CI/MR feedback flagged two failure
groups; the reproducible one was:

```text
dEQP-GLES3.functional.shaders.builtin_functions.precision.*   (Fail)
```

## Symptom

The precision tests render many results into a very wide, one-row buffer and
read it back. `st_ReadPixels` instrumentation showed the key path:

```text
st_ReadPixels: xy=0,0 wh=16307x1 glfmt=GL_RGBA_INTEGER type=GL_UNSIGNED_INT
               rb=r32g32_uint src=r32g32_uint dst=r32g32b32a32_uint
               pbo=0  path: blit dst_xy=0,0
```

- Not a PBO readback.
- Renderbuffer `R32G32_UINT`, read as `GL_RGBA_INTEGER` + `GL_UNSIGNED_INT`.
- Mesa chose staging format `R32G32B32A32_UINT` and used a `u_blitter` sampled
  blit (a `TXF` fragment shader) to expand `RG32UI` -> `RGBA32UI`.

The output was spatially shifted: reported `out0[i]` frequently equalled the
value expected for a *neighboring* sample. The CPU fallback was correct; the
GPU sampled blit was wrong.

## Reproduction (standalone, no dEQP)

A minimal GBM/EGL reproducer (`.codex-tmp/repro_blit.c`) builds an
`R32G32_UINT` texture with `source[i] = {i, i}`, attaches it to an FBO, and
calls `glReadPixels(GL_RGBA_INTEGER, GL_UNSIGNED_INT)` — exactly the failing
staging-blit path. Any spatial shift shows up as `output[i].r != i`.

```text
W=16307  mismatches=15672 / 16307 (96.1%)  first_mismatch=623
i=1024   sampled=1023   shift=-1
i=8192   sampled=8185   shift=-7
i=16306  sampled=16293  shift=-13
```

The shift is **not constant** — it grows with position, and the implied scale
`sampled/i` is ~`0.9992` (`= 1 - 2^-10` at low i). So the sampled coordinate is
being multiplied by a factor slightly below 1.0, i.e. a **relative error of
~2^-10** — the signature of a reduced-precision (fp16-grade) operation.

## Root cause (empirical)

A second probe (`.codex-tmp/probe_interp.c`) isolates interpolation from the
blit machinery: it renders a `W x 1` quad with a varying that runs `0..W`
(exactly like u_blitter's TXF coordinate) and writes the interpolated value
bit-exactly via `floatBitsToUint`.

```text
mode=SMOOTH (perspective)   floor(interp)!=i : 15672/16307   (reproduces the bug)
  i=256    interp=256.32    err=-0.18
  i=16306  interp=16293.28  err=-13.22
mode=FRAGCOORD.x            floor!=i         : 0/16307        (bit-exact)
  i=16306  interp=16306.50  err=+0.0000
```

So the corruption is in the **perspective interpolation of the coordinate
varying**, not in TXF/`f2i`:

- For wide **non-power-of-two** extents on the G610, the smooth varying path
  behaves as if the coordinate is scaled slightly below 1.0; the measured
  relative error is about the same order as 2^-10. Power-of-two extents
  tested so far are exact, so this should not be described as "every varying
  always has 2^-10 error." The more precise empirical statement is:
  non-pow2 plane setup/interpolation for this large coordinate shape is
  lossy enough that a coordinate near 16000 lands about 13 texels low. The
  truncating `f2i` then drops to a previous texel.
- The Valhall disassembly of the blitter FS is a single
  `LD_VAR_IMM.slot0.v4.f32.center` (already the f32 varying-load form); the
  perspective divide/plane evaluation is internal to the varying load
  message, and there is no compiler-emitted reciprocal whose precision could
  be raised. If the hardware contract says this path should be better than
  the measurement, this tiny repro points at the Panfrost/Mali varying setup
  or `LD_VAR` path, not at u_blitter texture sampling.
- `gl_FragCoord` is produced by the rasterizer, bypasses the varying unit, and
  is bit-exact.

The important practical point is that Mali has **no exact screen-linear varying
interpolation path available to the shader**. `noperspective` is *emulated*
through the same perspective path (multiply by `gl_FragCoord.w`), which is why
forcing `prefer_persp = false` also failed.

## Tiny varying-only repro (2026-07-06)

The checked-in reduced repro is
`~/Code/rock-5b-ysp/video-libraries/mesa/reproducers/tiny_interp_probe.c`. It
reduces the issue below dEQP, below `u_blitter`, and below texture sampling.
It draws a one-pixel-high rectangle and asks the GPU to fill in one float
varying that should act like a ruler from `0` at the left edge to `W` at the
right edge. The fragment shader writes the raw float bits to an `R32UI` render
target, and the CPU reads those exact bits back. There is no texture, no
`TXF`, no filtering, no nearest-sample tie-breaker, and no format-changing
staging blit.

For a non-graphics mental model: every vertex gives the GPU a number, like
"left edge = 0" and "right edge = 16307". The interpolator is the hardware that
fills in the numbers between those endpoints. Pixel `x` should see `x + 0.5`,
because fragments are evaluated at pixel centers. If the value is even a little
below `x`, a later blit shader that truncates it to an integer would fetch the
previous texel. This probe checks exactly that by counting
`floor(value) != x`.

Build and run on the board:

```bash
cd ~/Code/rock-5b-ysp/video-libraries/mesa/reproducers
cc -O2 -Wall -Wextra -o tiny_interp_probe tiny_interp_probe.c \
   -lEGL -lGLESv2 -lgbm -lm

./tiny_interp_probe 16307 varying
./tiny_interp_probe 16384 varying
./tiny_interp_probe 16307 fragcoord
./tiny_interp_probe 16307 varying single
```

Observed on the ROCK 5B / Mali-G610 system Mesa 26.0.3:

```text
16307 varying:
  floor(value)!=x: 15672 / 16307 first_bad=623 max_abs_err=13.233398
  scale-error tail x>=4076: fit=0.999189547 1-fit=8.104527870e-04
  log2(1-fit)=-10.27, i.e. 0.830 * 2^-10
  x=16306 value=16293.283203 ideal=16306.5 err=-13.216797

16384 varying:
  floor(value)!=x: 0 / 16384
  scale-error: 0

16307 fragcoord:
  floor(value)!=x: 0 / 16307
  scale-error: 0

16307 varying single-triangle:
  floor(value)!=x: 15672 / 16307
  scale-error tail log2=-10.27
```

This answers the power-of-two question directly: **yes, the measured repro has
no error at power-of-two width 16384**. The ~2^-10 behavior is the
non-power-of-two case (`16307`, also `8193`, `5000`, etc.).

The single-triangle result rules out the diagonal split / two-triangle quad as
the cause. The `fragcoord` result shows the rasterizer's pixel position is
exact. Because the varying test itself already uses pixel centers (`ideal =
x + 0.5`) and never performs a texture sample, centered nearest-filter samples
or texture tie-breakers cannot explain this reduced failure.

Low-level shader dump captured with the local debug Mesa build:

```bash
env LD_LIBRARY_PATH=.codex-tmp/build-g610-debug/src/gallium/targets/dri:.codex-tmp/build-g610-debug/src/gbm:.codex-tmp/build-g610-debug/src/egl \
    LIBGL_DRIVERS_PATH=.codex-tmp/build-g610-debug/src/gallium/targets/dri \
    GBM_BACKENDS_PATH=.codex-tmp/build-g610-debug/src/gbm/backends/dri \
    MESA_LOADER_DRIVER_OVERRIDE=panfrost \
    EGL_PLATFORM=surfaceless \
    MESA_SHADER_CACHE_DISABLE=true \
    BIFROST_MESA_DEBUG=shaders,verbose \
    ~/Code/rock-5b-ysp/video-libraries/mesa/reproducers/tiny_interp_probe 16307 varying
```

The relevant fragment shader is just:

```asm
r0 = LD_VAR_BUF_IMM.f32.f32.f32.center.store r61, index:0
r1 = MOV.i32 u256
r2 = MOV.i32 u256
r3 = MOV.i32 u256
r48 = BLEND.u32 r0:r1:r2:r3, r60, blend_descriptor_0, ...

7d 00 00 02 02 80 5c 68    LD_VAR_BUF_IMM.f32.slot0.src_f32.center.store.discard @r0, r61^, index:0x0
f0 00 3c 76 08 40 7f 78    BLEND.slot1.v4.u32.end @r0:r1:r2:r3, blend_descriptor_0.w0, r60, target:0x0
```

The vertex side loads the `tc` vertex attribute as f32 and stores it as the
single varying:

```asm
7c 7d 11 02 02 80 66 00    LD_ATTR_IMM.f32.slot0 @r0, r60^, r61^, index:0x1, table:0x1
7b 0d 00 40 04 82 5e 18    LEA_BUF_IMM.slot1.wait01 @r2:r3, r59^, table:0xD, index:0x0
42 00 00 9a 02 40 61 78    STORE.i32.estream.slot2.end @r0, [r2^:r3^], offset:0
```

So the tiny failing path is: f32 vertex attribute -> f32 smooth varying ->
`LD_VAR_BUF_IMM ... f32 ... center` -> raw bit write. That is the exact
low-level GL/driver path to investigate if the documented hardware precision
should make this result impossible.

## Why the coordinate can't just be interpolated precisely

The obvious question is "why not interpolate in the shader at full precision?"
On Mali you can't: the hardware exposes only two ways to read a varying, and
neither is precise-and-interpolated.

- Perspective `LD_VAR` / `LD_VAR_BUF` / `LD_VAR_IMM` — the fixed-function
  interpolate, with the ~2^-10 perspective reciprocal baked in.
- `LD_VAR_FLAT` — provoking-vertex value, exact but constant across the
  primitive (no interpolation).

Three things close off an ALU-interpolation route:

1. **No coefficient access.** Mali has no equivalent of AGX's
   `load_coefficients_agx`; the shader cannot see the plane-equation
   coefficients or raw per-vertex data, so it cannot interpolate itself.
2. **No exact-linear mode.** Per the compiler's own note, "Mali only provides
   instructions to fetch varyings with either flat or perspective-correct
   interpolation" (`pan_nir_lower_noperspective.c`); `noperspective` is
   emulated through the same lossy perspective path.
3. **`gl_FragCoord` is the only exact per-pixel screen-space value, and it is
   not an `LD_VAR`** — Panfrost computes it from the exact integer pixel index
   (`fs_coord_pixel_center_integer`, `nir_load_pixel_coord + 0.5`).

So every exact option routes *around* interpolation: use `gl_FragCoord`, or use
a compute invocation ID. Both need the affine source/destination mapping
(`scale` and `offset`), which is why the fix has to live where that information
is.

For a blit, the exact source coordinate is:

```text
src_x = gl_FragCoord.x * scale_x + offset_x
src_y = gl_FragCoord.y * scale_y + offset_y

scale_x  = (src_x2 - src_x1) / (dst_x2 - dst_x1)
offset_x = src_x1 - scale_x * dst_x1
```

Those values come from the specific blit request: source box, destination box,
offsets, flips, and clipping. `u_blitter` still has that information when it
sets up the draw. The Panfrost compiler does not. By the time Panfrost compiles
the generated blitter shader, it sees only a generic fragment shader:

```text
coord = load_input GENERIC[0]
coord_i = f2i(coord)
color = txf(texture, coord_i)
```

There is no shader semantic saying "GENERIC[0] is the source texel coordinate
for this particular blit from src box A to dst box B", and the actual
`scale/offset` values have been erased into vertex data/draw state. A compiler
pass therefore cannot safely rewrite the shader to use
`gl_FragCoord * scale + offset` unless some higher layer explicitly plumbs that
affine into the shader. This is why `u_blitter` is the lowest practical layer
for the `gl_FragCoord` fix.

### Why Asahi does not have this bug

Asahi (AGX) uses the same `u_blitter` TXF path (it also advertises
`PIPE_TEXTURE_TRANSFER_BLIT`, `agx_pipe.c`), but its hardware interpolates
differently and precisely, so it is not affected:

- It evaluates the varying's plane equation in f32 ALU
  (`agx_nir_lower_interpolation.c`: `ffma` on `load_coefficients_agx`, with an
  explicit f32 `fdiv` for the perspective divide) — ~2^-23, not ~2^-10.
- It interpolates **tile-locally** (`pixel_coord % 32`): the variable term is a
  small tile offset (0..31) and the large magnitude lives in the exact per-tile
  constant coefficient, so a ~16000 coordinate never flows through a
  low-precision step.

That is the "keep the interpolated value small, add back a large exact
constant" trick, done in hardware. Mali has no tile-local re-basing and no
coefficient access, so it interpolates the full-magnitude value and loses
relative precision. Consequently the general `u_blitter` fix (below) only helps
Mali-class hardware; no other in-tree driver is known to trip this.

## Hypotheses ruled out (with evidence)

- **fp16 lowering / `PAN_MESA_DEBUG=nofp16`**: no effect. NIR/asm confirm the
  coordinate, `frag_w`, and the multiply are all `f32`; `nofp16` only affects
  user-shader mediump ALU, not the fixed-function interpolator.
- **`fmul coord, frag_w` (perspective/noperspective correction)**: red herring.
  The default (`prefer_persp = true`) path has *no* explicit multiply at all —
  the perspective divide is entirely inside `LD_VAR` — yet it still fails.
- **Integer pixel-center convention (varying sampled at corner `px`, not
  `px+0.5`)**: refuted by the probe data. The error is multiplicative and
  *grows* with the coordinate (−0.18 at 256 → −13.2 at 16306); a pixel-center
  mismatch would be a constant −0.5. And `gl_FragCoord` (which does get the
  +0.5) is exact.
- **AFBC / modifier layout (`PAN_MESA_DEBUG=linear`), missing fence
  (`=sync`), readpixels cache (`ST_DEBUG=noreadpixcache`), diagonal split
  (`use_single_triangle`), TXF selection (`util_blitter_blit_with_txf`)**: all
  still failed.

## Options considered

There are only two ways to get an exact per-pixel coordinate on Mali (a compute
invocation ID, or `gl_FragCoord`), plus the CPU fallback. Combined with "how
much of the sampled blit you avoid," every option is a point in this grid:

|                      | avoid blit for ALL transfers    | avoid blit for the risky case only | fix the blit itself   |
| -------------------- | ------------------------------- | ---------------------------------- | --------------------- |
| exact via compute    | B3 COMPUTE-only *(rejected: AFBC)* | B2 `BLIT\|COMPUTE` + route       | —                     |
| exact via gl_FragCoord | —                             | —                                  | A1 / A2 u_blitter fix |
| exact via CPU        | (that is `modes = 0`, status quo) | B1 st fallback -> CPU            | —                     |

"the risky case" = a pure-integer, format-changing readback/transfer (e.g.
`R32G32_UINT` -> `RGBA32_UINT`), where exact texel values matter and a sampled
blit is the wrong tool.

### B3 — COMPUTE-only (rejected: AFBC)

`caps = COMPUTE`. `prefer_blit` is false, so `st_ReadPixels` / `st_GetTexImage`
skip the sampled blit for *all* transfers and use the compute copy (large) or
CPU (small), both exact. Fully Panfrost-local (only `pan_screen.c`); fixes every
transfer path uniformly; no shared-code change and no state-tracker
special-case.

This was the first MR direction after confirming the precision bug and timing
the compute path. It is no longer considered correct, because it makes the
state tracker prefer compute for texture transfers globally and compute cannot
write AFBC resources. Panfrost's AFBC handling requires render/blit hardware to
encode/write AFBC; storage-image writes cannot target AFBC directly.

## AFBC constraint: why COMPUTE-only is not correct

Maintainer comment:

```text
Compute isn't the right solution. We can't write AFBC that way.
```

This is correct for Panfrost. AFBC is not just a linear pixel layout. The
driver can calculate AFBC header/body sizes, but it does not know the internal
payload encoding well enough to write arbitrary pixels into it from a shader.
The AFBC encode/decode path is provided by the Mali texture/render hardware.
For CPU-visible transfers, Panfrost explicitly creates a linear staging
resource and uses GPU blits for `AFBC<--->linear`.

Relevant source facts:

- `src/panfrost/lib/pan_afbc.h` says Panfrost does not and cannot know the
  format of the AFBC header/body payload, and uses GPU blits for
  `AFBC<--->linear`.
- `pipe_to_pan_bind_flags()` maps `PIPE_BIND_SHADER_IMAGE` to
  `PAN_BIND_STORAGE_IMAGE`.
- `pan_mod.c` rejects AFBC when `PAN_BIND_STORAGE_IMAGE` is present:
  "No image store."
- `pan_texture.c` asserts that AFBC and AFRC cannot be used in storage
  operations.
- `panfrost_set_shader_images()` converts AFBC/AFRC resources away from AFBC
  before binding them as shader images, because images require pixel-level
  granularity.

So compute can be safe for cases where it reads an AFBC texture and writes a
linear buffer, but it is not safe as a broad texture-transfer replacement when
the destination may need to remain AFBC. A compute-only transfer mode would
either fail to write AFBC or force/degrade the resource out of AFBC, which is
not acceptable for scanout/shared/render-target resources.

Implication for the MR: the final fix should preserve the render/blit path for
AFBC-capable writes. The remaining viable options are:

- Fix the sampled blit coordinate generation itself, most likely by using
  `gl_FragCoord` plus the blit affine offset/scale in `u_blitter`.
- Or keep BLIT enabled and add a narrowly targeted state-tracker route for the
  precision-sensitive integer format-changing readback/download cases, while
  preserving the existing render/blit path for AFBC-capable destinations.

### B2 — `BLIT | COMPUTE` + route the risky case to compute (not current branch)

`caps = BLIT | COMPUTE`, plus a small `st_cb_readpixels` (and, for symmetry,
`st_cb_texture`) condition: for a pure-integer format-changing transfer,
`goto fallback`, which now lands on the exact compute path instead of CPU. Keeps
the blit fast path for the common cases and only detours the integer case.
This remains possible for readback/download paths where the destination is known
linear, but it is not the branch currently built. The AFBC rule means this
cannot become "prefer compute for every risky transfer" unless the routing is
explicitly layout/destination-aware.

The upside is performance: compute was locally competitive with, and sometimes
faster than, the sampled blit on the measured readback/download cases. The
downside is upstream shape: once compute is involved, the state tracker has to
prove that the compute path will not write or force-convert an AFBC resource.

### B1 — Panfrost-targeted non-blit fallback (disqualified 2026-07-01)

**Disqualified on hardware.** The 2^-10 coordinate drift affects every wide
sampled TXF blit regardless of format; pure-integer transfers were merely the
only case dEQP could detect bit-exactly. A new reproducer
(`repro_blit_float.c`, session scratch + rock-5b-ysp reproducers) renders an
`RG32F` FBO with `source[i] = {i, i}` and reads it back as
`GL_RGBA` + `GL_FLOAT` — a format-changing (`RG32F -> RGBA32F` staging),
non-pure-integer readback that B1's gate does not catch. On the B1 branch
build (`git-6a29250358`):

```text
W=16307  mismatches=15672 / 16307  (96.1%)  first_mismatch=623
```

— the exact original bug signature. The integer control on the same build is
exact (0/16307), so the gate works as written; it is simply under-inclusive.
Widening it to "any format change" would effectively disable the transfer
blit and forfeit the perf win that motivated the MR. B1 is therefore not
salvageable as a narrow workaround. The fragcoord branch handles the same
float case bit-exactly (0/16307 on `git-2f6e8a6afc`).

Original description follows for the record.

Current branch:

```text
panfrost-transfer-targeted-fallback
  6a292503585 st/mesa: avoid blit for integer format-changing transfers
```

This branch keeps:

```c
caps->texture_transfer_modes = PIPE_TEXTURE_TRANSFER_BLIT;
```

and adds a new driver opt-in:

```c
caps->texture_transfer_avoid_blit_integer_format_change = true;
```

`st_ReadPixels` and `st_GetTexSubImage` then skip the sampled blit when:

- `src_format != dst_format`
- both formats are pure integer
- the driver sets the new cap

This is the conservative workaround. It preserves normal BLIT behavior,
including AFBC-capable render/blit transfers, and only avoids the case where
sampled integer format conversion has to be bit-exact. It also makes the
Panfrost intent explicit instead of changing behavior for every Gallium driver.

Cost/risk:

- It adds shared state-tracker code and a shared `pipe_caps` bit for a
  Panfrost-specific hardware quirk.
- It avoids the known bad sampled blit path; it does not fix that path.
- It has to be broad enough to catch all affected integer readback/download
  cases, but narrow enough not to pessimize unrelated transfers.
- No other in-tree driver is currently known to need this interpolation-drift
  workaround. That weakens the argument for a shared cap.

This is easier to justify as a low-risk MR if upstream accepts a driver opt-in
quirk. It is harder to justify as a general Mesa improvement.

### A1 / A2 — fix the sampled blit with gl_FragCoord

Current branch:

```text
panfrost-transfer-fragcoord-blit
  2f6e8a6afcc u_blitter: use fragment position for unscaled TXF blits
```

This is the real fix for the bad sampled blit coordinate. For unscaled TXF
blits, `u_blitter` still knows the source box, destination box, flips, and
offsets, so it can provide the affine:

```text
src = gl_FragCoord * scale + offset
```

The branch adds a `use_txf_fragcoord` opt-in to `u_blitter`. Panfrost enables it
when `fs_position_is_sysval` is true. For TXF blits to 1D/2D/RECT targets,
`u_blitter` puts `scale.xy` and `offset.xy` in the generated coordinate
attribute, and the fragment shader reconstructs the TXF coordinate from
`TGSI_SEMANTIC_POSITION` instead of interpolating `GENERIC[0]`.

The key detail is that the generated TGSI declares position as a system value:

```c
ureg_DECL_system_value(ureg, TGSI_SEMANTIC_POSITION, 0)
```

Using a normal FS input for position hit the Panfrost TGSI-to-NIR path's
`fs_position_is_sysval` expectation. The system-value form matches how
Panfrost wants fragment position represented.

New validation (2026-07-01, Rock 5B / Mali-G610, build `git-2f6e8a6afc`):

- **Constant varyings are bit-exact.** The design risk was that `scale.xy` /
  `offset.zw` travel through the same smooth-interpolated attribute that is
  lossy for varying values. A dedicated probe (`probe_const.c`) interpolated a
  constant (all-vertices-equal) smooth varying across a 16307x1 quad at
  magnitudes 1.0, 100.5, 1000.25, 10000.25, 16000.25, 16306.5: **0/16307 bit
  mismatches at every magnitude**. Only varyings that actually vary accumulate
  the ~2^-10 relative error, so passing per-draw constants through the
  attribute is safe even for huge offsets — no flat-interpolation rework
  needed. (With exact constants, the FS `MAD` is exact f32 ALU on an exact
  `gl_FragCoord`, so exactness of the whole path follows.)
- **Large source offsets are exact end-to-end.** A subregion-readback variant
  of the repro (`repro_blit_off.c`, `glReadPixels(X0, 0, W-X0, 1, ...)` on the
  RG32UI texture) exercises `offset_x = src_x1` at X0 = 1, 623, 8000, 16000:
  **0 mismatches at every offset**.
- **The float format-change case is exact** (`repro_blit_float.c`,
  `RG32F -> RGBA32F`): 0/16307 — the same case that corrupts 96.1% on the B1
  branch.
- **Internal precedent:** Panfrost's own FB preload shaders already derive
  coordinates from the exact pixel index (`nir_load_pixel_coord`,
  `pan_fb_nir.c:724`) instead of varyings. The fragcoord blit fix makes
  u_blitter do what Panfrost's internal blit machinery already does.
- **Fixes existing corruption in shipped drivers** (correcting an earlier
  narrower conclusion): the AFBC CPU-map staging-blit path (`repro_afbc.c`,
  wide RGBA8 FBO readback, incl. `PAN_MESA_DEBUG=forcepack`) is clean on
  unfixed drivers, but *direct* wide non-pow2 unscaled blits are not —
  plain `glBlitFramebuffer` of a 16307x2 RG32UI texture on shipped Mesa
  26.0.3 returns 29498/32614 wrong texels (first at x=1539, fetched 1538),
  in all four orientations (`repro_blit_flip.c`). So the series is a
  bugfix for a real, already-reachable path, plus the BLIT-transfer
  enablement. Real-world exposure is narrow (onset between 3000 and 5000
  px of primitive extent; pow2 extents exact), which is why it went
  unnoticed.

Pros:

- Preserves `PIPE_TEXTURE_TRANSFER_BLIT`, so it keeps the AFBC-compatible path.
- Fixes the actual bad coordinate, rather than routing around it.
- Keeps normal sampled blit performance characteristics.
- Is the lowest practical shared layer, because `u_blitter` still has the
  affine mapping that the Panfrost compiler no longer sees.

Cost/risk:

- It changes shared `u_blitter` / `u_simple_shaders` code for a bug currently
  known only on Mali/Panfrost.
- The current branch gates the behavior to 1D/2D/RECT TXF blits; arrays, 3D,
  cube, and MSAA remain on the old path. That is intentional, but it needs
  tests proving the unaffected paths stay unaffected. Known latent gap to
  disclose in the MR: wide (>~1250 px) TXF blits of *array* textures stay on
  the lossy path — CI is green only because no test reads array layers that
  wide. Since constants interpolate exactly (probe above) and unscaled TXF
  scale is exactly +-1 (freeing attribute channels for the layer), extending
  to 1D/2D arrays is a feasible follow-up.
- Coordinate math is subtle: pixel centers, top-left origin, negative scale
  from y flips, non-zero offsets, clipping, and scissors all need coverage.
  (Non-zero offsets now covered by `repro_blit_off.c`; y flips and scissor
  still need explicit tests.)
- It adds another generated-shader variant and another blitter flag.

This is technically the cleanest fix if upstream accepts the shared blitter
plumbing and the test coverage is strong enough. It is also the branch most
likely to draw review pressure because it changes common helper code.

### Ruled out — self-contained FS reconstruction

A relative error needs an absolute reference the fragment shader does not have.
Both zero-plumbing candidates were disproven on hardware
(`.codex-tmp/probe_wcorr.c`):

- `gl_FragCoord.w` is exactly `1.0` — it does **not** carry the interpolation
  error, so `interp / w` fails identically (15672/16307).
- `dFdx`-based reconstruction is **worse** (16187/16307): Mali's derivatives are
  themselves coarse/quantized.

### Ruled out — Panfrost NIR pass / AGX-style re-base

- A NIR pass cannot recover the exact coordinate without the src/dst offset,
  which only `u_blitter` has; doing it anyway needs draw-time blit detection, a
  shader variant, and a sysval carrying the offset — fragile.
- The AGX-style re-base (`LD_VAR_FLAT` the provoking-vertex coordinate as an
  exact per-primitive base, `LD_VAR` a small delta, add them) is precise but
  requires splitting the blit into small primitives and emitting both a flat
  base and a small delta from the VS — strictly more plumbing than the
  `gl_FragCoord` approach with no upside. (One big quad does not help: the
  vertex values are still ~16000, so the interpolated magnitude, and the error,
  stays large regardless of triangle size.)

### Performance note — BLIT vs. COMPUTE

The compute-only candidate fixed the precision issue and did not show a local
transfer-performance regression on Rock 5B / Mali-G610 MC4. Median timings with
`ST_DEBUG=noreadpixcache` were:

```text
16307x1    BLIT 0.559-0.565 ms   COMPUTE 0.433-0.450 ms
16000x1    BLIT 0.707 ms         COMPUTE 0.633 ms
16384x1    BLIT 0.559 ms         COMPUTE 0.419 ms
1024x1024  BLIT 15.53 ms         COMPUTE 14.81 ms
4096x256   BLIT 15.68 ms         COMPUTE 14.81 ms
```

So compute is useful evidence: it avoids varying interpolation and is fast
enough for the measured readback/download cases. But this result does **not**
override the AFBC constraint. A final compute route would have to be
destination/layout-aware; a blanket `PIPE_TEXTURE_TRANSFER_COMPUTE` replacement
is wrong for Panfrost.

For the two current experimental branches, the local repro/bench smoke results
were:

```text
panfrost-transfer-fragcoord-blit
  repro_blit 16307:                  0 / 16307 mismatches
  bench_transfer 16307x1 median:     0.1794 ms, 0 mismatches
  bench_transfer 4096x1024 median:  49.9171 ms, 0 mismatches

panfrost-transfer-targeted-fallback
  repro_blit 16307:                  0 / 16307 mismatches
  bench_transfer 16307x1 median:     0.1668 ms, 0 mismatches
  bench_transfer 4096x1024 median:  47.6324 ms, 0 mismatches
```

Those branch numbers are correctness/performance smoke tests, not a complete
apples-to-apples proof that the targeted fallback is globally faster than the
fragcoord blit. They do show that both current approaches eliminate the
observed integer-readback corruption without a glaring local regression in the
standalone transfer benchmark.

2026-07-01 probe matrix (Rock 5B / Mali-G610; new probes in session scratch,
archived in `rock-5b-ysp/mesa-panfrost-g610/reproducers/`):

```text
probe_const (constant smooth varying, K=1.0..16306.5)
  fragcoord build git-2f6e8a6afc:      0/16307 bit mismatches at every K

repro_blit_off (RG32UI subregion readback, X0=1/623/8000/16000)
  fragcoord build git-2f6e8a6afc:      0 mismatches at every offset

repro_blit_float (RG32F -> RGBA32F via GL_RGBA+GL_FLOAT, W=16307)
  fragcoord build git-2f6e8a6afc:      0/16307
  fallback  build git-6a29250358:      15672/16307 (96.1%), first at 623

repro_blit (RG32UI integer control, W=16307)
  fallback  build git-6a29250358:      0/16307 (gate works; just too narrow)

repro_afbc (wide RGBA8 FBO readback, AFBC CPU-map staging path,
            also with PAN_MESA_DEBUG=forcepack)
  system driver Mesa 26.0.3 (unfixed): 0 mismatches — no evidence of
  pre-existing corruption in shipped drivers; do not pitch the fix as a
  stable-branch repair.
```

## Validation of the current experimental branches

Both current branch diffs passed `git diff --check`.

The standalone repro confirmed the active driver build by checking `GL_VERSION`
against the expected branch hash. This matters: if `LIBGL_DRIVERS_PATH` points
at the wrong directory, the loader can silently use an installed or stale Mesa
driver. During testing, an incorrect path loaded an older `git-a3bfc03341`
driver instead of the branch build.

Known-good local runtime shape:

```text
LIBGL_DRIVERS_PATH=build-codex-main/src/gallium/targets/dril
LD_LIBRARY_PATH=build-codex-main/src/egl:build-codex-main/src/gbm:build-codex-main/src/gallium/targets/dri:build-codex-main/src/gallium/targets/dril
GBM_BACKENDS_PATH=build-codex-main/src/gbm/backends/dri
MESA_LOADER_DRIVER_OVERRIDE=panfrost
REPRO_NODE=/dev/dri/renderD128
```

Build target used for branch smoke:

```text
ninja -C build-codex-main \
  src/gallium/targets/dri/libgallium-26.2.0-devel.so \
  src/gallium/targets/dril/libdril_dri.so
```

Local CTS/piglit binaries were not available in the final branch-testing
environment (`piglit`, `deqp-runner`, `deqp-gles3`, `deqp-gles31`, and `glcts`
were searched on PATH/usual locations). The standalone repro and benchmark are
therefore the confirmed local checks for the two branches; the CTS/piglit
matrix below still needs to be run when those tools are available.

## MR branch updated to the fragcoord series (2026-07-01, local only)

Local branch `panfrost-transfer-blit-update` (the source of MR !42563,
remote branch `yding:panfrost-transfer-blit`) was rebuilt as the fragcoord
series (2026-07-01: messages finalized — patch 3 documents the
shipped-driver glBlitFramebuffer corruption, Co-Authored-By trailers
removed, first patch keeps only its original Codex trailer since it is
already reviewed — and the fragcoord mechanism GENERALIZED to all
single-sample TXF targets after two more bugs were found during testing,
see below), **PUSHED 2026-07-01 as a three-MR stack**, then **REVISED
2026-07-02 after a structured self-review** (see the review section
below):

- !42563 (existing MR, reduced + retitled): the unbind fix only
  (`833101f35ed`, branch `yding:panfrost-transfer-blit`)
- !42613: u_blitter fragcoord fix + panfrost opt-in + Joshua Watt's BLIT
  enablement (tip `486b6f7002f`, branch `yding:panfrost-blit-transfers`)
- !42614: glsl_type singleton + the u_tests case (tip `e9125bd526f`,
  branch `yding:panfrost-blit-transfers-test`)

Full series (2026-07-02 revision):

```text
e9125bd526f u_tests: add a wide unscaled format-changing blit test
4eea4d26791 panfrost: hold a glsl_type singleton reference for the screen
486b6f7002f panfrost: Enable hardware texture conversion        (Joshua Watt, cherry-picked; arch>=6 gate added)
c49da53e415 panfrost: use fragment position for blitter TXF coordinates
8b3c50d3b4f u_blitter: use fragment position for unscaled TXF blits
833101f35ed panfrost: clear shader image mask on trailing unbinds
```

Final mechanism (all in the u_blitter patch): the coordinate attribute
carries `x = scale_x` (TXF blits are unscaled so scale is exactly +-1),
`y = scale_y * (layer + 0.25)` (the sign carries scale_y; truncating the
magnitude recovers the integer array layer or the half-integer 3D slice
center — the 0.25 bias survives both), `zw = biased offsets`. All are
constant per draw — constants interpolate bit-exactly — and the shader
decode is one SSG plus an abs source modifier (the 2026-07-01 revision
packed two sign bits into an integer and spent six ALU ops decoding
them; the review simplified it). The shader declares POSITION as a
sysval or FS input per `pipe_caps.fs_position_is_sysval`. Covered
targets: 1D/2D/RECT, 1D/2D arrays (single- and multi-layer), and 3D.
**MSAA is explicitly excluded** — resolve/copy shaders consume the
unmodified coordinate attribute, and the earlier branch revision
corrupted them by overriding it (dEQP-GLES3.functional.fbo.msaa.*: 62/70
Fail on the earlier revision -> 0/70 Fail, 66 Pass + 4 NotSupported
after gating on nr_samples <= 1). **ZS<->color pack shaders and
fs_override are likewise excluded** (2026-07-02 fix): they consume the
plain attribute, so util_blitter_blit_generic decides the encoding once
beside shader selection and threads it to the draw. **Midgard is
excluded entirely** (2026-07-02 fix): both `texture_transfer_modes` and
`use_txf_fragcoord` now gate on `arch >= 6`, because Midgard reads the
position input through the same lossy varying machinery, so the
fragcoord path is not known to be exact there.
The interim single-layer array-view commit was dropped as superseded.

Testing the series surfaced two new findings that are now folded into the
commits:

- **Panfrost's TGSI position system value is the integer pixel index, not
  x+0.5.** The original branch's `MAD(pos, scale, offset)` therefore broke
  *flipped* blits: with scale=+1 the missing half texel is hidden by the
  truncating f2i, with scale=-1 every fetch is one texel off and
  row/column 0 goes out of bounds (found by `repro_blit_flip.c`, all flip
  modes wrong). Final shader is convention-independent:
  `src = floor(pos) * scale + (offset + 0.5 * scale)`.
- **The drift only occurs for non-power-of-two primitive extents.**
  Unfixed-path 1-row identity blits: widths 8192 and 16384 are bit-exact;
  5000/7000/8191/8193/12000/16307 all drift (onset between 3000 and 5000;
  height irrelevant). The interpolator's plane-equation reciprocal is exact
  for powers of two. This is why common blit sizes never showed the bug —
  and why the u_tests case must use a large non-pow2 width (16307; the
  first attempt at 8192 could never fail).

The glsl_type singleton patch exists because `GALLIUM_TESTS=1` (which runs
the new u_tests case) crashed at screen-wrap time in `glsl_array_type`
before any frontend initialized the type singleton; radeonsi already holds
such a reference. Known separate pre-existing issue found while running the
suite: `util_test_constant_buffer` asserts in `panfrost_emit_const_buf`
("only user buffers use this path") — resource-backed constant buffers,
unrelated to this series.

Final validation on the series build (`git-993410a8f2`, tree-identical
to `7fedfca1204`, Rock 5B):

```text
GALLIUM_TESTS: Test(test_unscaled_blit_precision) = pass
  negative control (series minus the panfrost flag commit): = fail,
  40884 wrong texels, drift signature -> the test is sensitive
repro_blit 16307:            0/16307
repro_blit_off 623/8000/16000: 0 mismatches
repro_blit_float 16307:      0/16307
repro_blit_flip 12000x8 and 16307x2: all 4 orientations 0 mismatches
probe_const K=16306.5:       0/16307 bit errors
repro_afbc (+forcepack):     0/65536
repro_blit_flip 16307x2 on SHIPPED Mesa 26.0.3 (no series): 29498/32614
  wrong in all 4 orientations -> the series fixes existing corruption
repro_blit_array 16307 (2D-array layer readback):
  series before array support:      15672/16307 (regression vs CPU path)
  final series (native array/3D):   0/16307
fbo.msaa.* dEQP:
  earlier branch revision (no MSAA gate): 62/70 Fail
  final series:                           0/70 Fail (66 Pass, 4 NotSupported)
repro_blit_scissor 16307x8:  0 inside-scissor mismatches, 0 sentinel
  overwrites outside
bench_transfer 16307x1:      ~0.179 ms median (A/B-equal vs old branch)
bench_transfer 4096x1024:    ~71 ms median   (A/B-equal vs old branch)
```

## Self-review findings and fixes (2026-07-02)

A structured multi-angle code review of the !42613 diff surfaced ten
verified findings; all were fixed, folded into the original commits, and
force-pushed (`51cb29834d1` -> `486b6f7002f`, test branch
`628e599172c` -> `e9125bd526f`). MR notes posted on !42613 and !42614.

Correctness bugs (all confirmed by tracing the failing path):

1. **pack_color_zs / fs_override coordinate clobber.** blitter_draw_tex
   repacked the attribute whenever the (target, samples, txf) predicate
   held, but blitter_get_fs_pack_color_zs shaders (ZS<->color packing,
   used by st_cb_copyimage's Z24S8-as-R32_UINT canonicalization) and
   caller fs_override shaders are built without the fragcoord decode and
   read the attribute as raw texel coordinates -> every fragment would
   fetch texel (~0..3, layer). Fix: util_blitter_blit_generic computes
   `use_txf_fragcoord = !fs_override && blitter_use_txf_fragcoord(...)`
   once beside shader selection, sets it false in the three pack
   branches, and threads it through do_blits to blitter_draw_tex. This
   also killed the hardcoded `nr_samples=1` at the four shader-getter
   call sites (they now pass the real sample count).
2. **Midgard got BLIT transfers without the precision fix.**
   texture_transfer_modes was enabled unconditionally while
   use_txf_fragcoord was gated on fs_position_is_sysval (arch >= 6), so
   Midgard would run wide transfers on the lossy interpolated TXF path —
   the exact corruption the series fixes. Both sites now gate on
   `dev->arch >= 6` with cross-referencing comments. (Enabling the
   fragcoord path on Midgard instead is not safe: Midgard reads the
   position input through the same varying unit — "we would prefer
   varyings on Midgard" — so its gl_FragCoord is not known to be exact.)
3. **Zero-area blit -> 0/0 = NaN -> assert abort.** glCopyImageSubData
   with width==0 passes GL validation (only negative sizes are
   rejected) and util_blitter_blit_with_txf's bounds check
   (`box.x + box.width > 0` holds when box.x >= 1), so scale_x
   = 0/(float)0 = NaN fired `assert(fabsf(scale_x) == 1.0f)` on debug
   builds. Degenerate axes now substitute scale 1 (no fragments are
   rasterized, so any finite value works).

Cleanups (verified against the tree):

4. POSITION is now declared as sysval **or FS input** per
   `pipe_caps.fs_position_is_sysval` (the draw_pipe_pstipple idiom)
   inside ureg_load_tex, and the u_blitter.h flag is documented —
   previously the sysval declaration was unconditional and tgsi_to_nir
   asserts `cap_position_is_sysval` for it, an undocumented trap for the
   next driver (lima, vc4) that flips the flag.
5. ureg_load_tex declares the position register itself (ureg decls
   dedupe), removing the fragcoord parameter threading and the dummy
   `coord, coord` args at the three util_make_fs_pack_color_zs sites.
6. Encoding simplified from sign-bits+F2I/AND/AND/I2F/MAD/MAD (six
   per-fragment ALU ops, integer round-trip) to scale_x /
   scale_y*(layer+0.25) with a 2-op decode (SSG + abs modifier).
7. get_texcoords() is the else-branch of the fragcoord packing instead
   of computed-then-fully-overwritten (it writes exactly the six
   texcoord fields the fragcoord block overwrites).
8. blitter_use_txf_fragcoord uses the same CUBE/CUBE_ARRAY exclusion as
   util_blitter_blit_with_txf instead of a six-target allow-list (the
   list was exactly the complement; three copies of the same knowledge).
9. Stray whitespace-only hunk in util_blitter_blit removed.
10. (Deliberately NOT changed: the zero-fill MOV of unused coordinate
    channels looked redundant but is required — TXF reads .w as the LOD
    and coord.zw now carry large offsets; the review initially flagged
    it and the verification pass refuted it.)

Findings reviewed and rejected as non-issues: constant-varying
interpolation exactness (empirically verified, error term scales with
vertex deltas which are zero for constants); cube-map transfers
(panfrost sets sampler_view_target, so u_blitter's cube_as_2darray
converts cube sources to 2D-array views that take the exact path);
small-transfer overhead of PIPE_TEXTURE_TRANSFER_BLIT (standard st/mesa
behavior for all 13 drivers that set the cap).

Revalidation on Rock 5B / Mali-G610, build `git-e9125bd526`:

```text
repro_blit 16307:                       0/16307
repro_blit_off (X0=8000):               0 mismatches
repro_blit_float 16307:                 0/16307
repro_blit_array 16307:                 0/16307
repro_blit_scissor:                     0/32612 inside, 0 sentinel hits
repro_blit_flip 16307x8:                0/130456 in all 4 orientations
probe_const K=16000.25:                 0/16307 bit errors
repro_afbc:                             0/65536
GALLIUM_TESTS:                          Test(test_unscaled_blit_precision) = pass
bench_transfer 16307x1 (noreadpixcache): 0.578 ms median, 0 mismatches
dEQP fbo.msaa.*:                        66 Pass, 4 NotSupported, 0 Fail
dEQP precision.abs.*:                   24/24
dEQP MR-comment list:                   22 Pass + known acos QualityWarning
                                        + 2 dEQP-build artifacts (below)
```

**dEQP environment caveat (2026-07-02):** the local dEQP at
/tmp/deqp-gles-ci was rebuilt since the 2026-07-01 runs and now fails
`pbo.renderbuffer.rgba8_clears`, `pbo.renderbuffer.srgb8_alpha8_*` (26
of pbo.*) and all 34 runnable `fbo.blit.default_framebuffer.*` cases
**with a zero-pixel image difference against a negative comparison
threshold** (-9.3e-10, i.e. the comparison "0 <= -eps" fails). The same
cases fail bit-identically on the unpatched series build and on the
shipped Mesa 26.0.3 driver, so this is a test-harness artifact, not a
driver regression. The failure sets on patched and unpatched builds were
diffed and are identical.

## Second review round + full local validation incl. piglit (2026-07-03)

A second structured `/code-review` of the `panfrost-blit-transfers` branch diff
produced two further **behavior-preserving** `u_blitter` cleanups (currently in
the working tree, not yet folded into the MR commits):

- **#2 — shared `blitter_target_supports_txf()` predicate.** The TXF
  target-exclusion (`!= PIPE_BUFFER/CUBE/CUBE_ARRAY`) lived inline in both
  `util_blitter_blit_with_txf` and `blitter_use_txf_fragcoord`. Both now route
  through one predicate so the two cannot drift out of agreement. (This
  supersedes self-review finding #8's partial dedup with a named function.)
- **#3 — texfetch helpers report the chosen `use_txf_fragcoord` via out-param.**
  `util_blitter_blit_generic` previously recomputed
  `blitter_use_txf_fragcoord(...)` up front and then had to zero it again in the
  three `pack_color_zs` branches and rely on the MSAA gate matching. Now the
  four `blitter_get_fs_texfetch_{col,depth,depthstencil,stencil}` helpers each
  take a trailing `bool *out_use_txf_fragcoord` and report exactly what they
  selected (false for MSAA/override paths). This removes the up-front recompute,
  the three scattered `use_txf_fragcoord = false` resets, and the implicit
  coupling between generic and getter. Warmup and `generate_mipmap` call sites
  pass `NULL`. Verified equivalent: `fs_override` and `pack_color_zs` paths
  never enter the getters, so the flag stays default-false there exactly as
  before.

**Piglit is now built and run** (BUG.md previously recorded it as unavailable /
"subsets remain unrun" — that is now superseded). piglit is cloned at
`/home/yi/Code/piglit`; the u_blitter-relevant subset (`getteximage`, `pbo`,
`readpixels`, `texsubimage`, `copyteximage`, `fbo-blit`, `framebuffer_blit`,
`copy_image`) on the fixed build:

```text
2899 pass, 0 crash, 2 fail, 173 skip   (3074 total)
```

Both fails — `spec@!opengl 2.1@pbo` and
`spec@ext_framebuffer_blit@fbo-blit-check-limits` — are already in
`src/panfrost/ci/panfrost-g610-fails.txt` (pre-existing G610 baseline, **not**
regressions from the #2/#3 refactor). Skips are GL > 3.1 tests (Panfrost desktop
GL caps at 3.1) or unsupported extensions.

**The piglit-specific gotcha (cost real time):** piglit's GL binaries link
**glvnd** (`libGLdispatch`/`libGLX` + glvnd `libGL`/`libEGL`). Pointing them at
the surfaceless `-Dglvnd=disabled` build via `LD_LIBRARY_PATH` (the reproducer
trick) SIGSEGVs *every* test at context creation; loading the 26.2 megadriver
through the *system* glvnd libEGL (26.0.3) also crashes on loader/driver ABI
skew. Fix: a second Mesa build with `-Dglvnd=enabled` installed to a prefix
(`/home/yi/Code/mesa/install-glvnd`), selected as the glvnd EGL vendor via
`__EGL_VENDOR_LIBRARY_FILENAMES=<prefix>/share/glvnd/egl_vendor.d/50_mesa.json`
while the system glvnd libGL/libEGL stay in place. Encoded in
`rock-5b-ysp/mesa-panfrost-g610/scripts/run-piglit.sh`.

Revalidation of the reproducer/dEQP battery **with the #2/#3 cleanups applied**
(Rock 5B / Mali-G610, surfaceless build `git-7a6829f5b4` + working-tree
cleanups) — no regressions:

```text
reproducers (repro_blit/_off/_float/_flip/_scissor/_array, repro_afbc,
             probe_const):        0 mismatches on every case
negative control (system Mesa 26.0.3, repro_blit_flip): 81960/130456 wrong
                                   -> reproducers still sensitive, override works
dEQP-GLES3 MR-comment cluster:    24/25 Pass, 0 Fail (1 known acos QualityWarning)
dEQP-GLES3 fbo.msaa.*:            66 Pass, 4 NotSupported, 0 Fail
                                   (confirms #3 flag-threading kept MSAA excluded)
```

Full rebuild + test recipe and the environment gotchas (wiped-`/tmp` native
file, `mise` python shadowing, glvnd install) are written up in
`rock-5b-ysp/mesa-panfrost-g610/docs/rebuild-and-test.md` with turn-key scripts
in `.../scripts/`.

## Upstream context (retrieved 2026-07-01 via authenticated `glab api`)

The GitLab web UI is bot-blocked from the board, but the REST API works with
the existing `glab` login (`glab api "projects/176/merge_requests/<iid>/notes"`;
unauthenticated curl gets `401` on notes).

From !42563 and !38433 discussions:

- kusma (Erik Faye-Lund) rejected compute only: "Compute isn't the right
  solution. We can't write AFBC that way." In !38433 he said of BLIT
  enablement "I generally speaking think this is a good idea" and R-b'd it
  before CI surfaced these failures. The fragcoord fix is the option that
  keeps BLIT.
- itoral (Iago Toral) gave `Reviewed-by` for the shader-image unbind fix, and
  asked for the dEQP/CTS cases from the original MR to be validated too.
- kusma supplied the fixes tag for the unbind fix:
  `Fixes: 72ff66c3d73 ("gallium: add unbind_num_trailing_slots to
  set_shader_images")`.
- kusma asked that Joshua Watt's original enablement commit be cherry-picked
  for author credit rather than rewritten.
- No prior art found for the Mali varying-precision issue or a u_blitter
  fragcoord fix (web + GitLab issue search), so the MR description has to
  carry the full justification (probe data + the RG32F counter-example
  showing the state-tracker workaround alternative is insufficient).

Suggested MR shape:

1. `panfrost: clear shader image mask on trailing unbinds` — already R-b
   Iago; add kusma's `Fixes:` tag. Landable immediately.
2. `u_blitter: use fragment position for unscaled TXF blits` — the shared,
   opt-in fix, with the probe evidence in the commit message. Note the
   `blitter_context` precedent for opt-in behavior flags (`use_index_buffer`,
   `use_single_triangle`); `use_txf_fragcoord` defaults off, so the ten other
   drivers advertising `TRANSFER_BLIT` are untouched.
3. Cherry-pick Joshua Watt's `panfrost: Enable hardware texture conversion`
   (credit as requested), plus the one-liner setting `use_txf_fragcoord`.

## Test plan results (2026-07-01, series build)

dEQP rerun (local `deqp-gles3`, surfaceless pbuffer) — zero failures across
858 tests: MR-comment list 24/25 Pass + the known pre-existing
`acos.mediump_fragment.vec2` QualityWarning; `cases2.txt` 16/16;
`precision.abs.*` 24/24; `pbo.*` 54/54; `basic_teximage2d.*` 98/98;
`fbo.blit.*` 629/641 Pass + 12 NotSupported.

Scissored wide blit exact (`repro_blit_scissor.c`: 0/32612 inside, 0
sentinel overwrites outside).

**Open finding — array-layer readbacks regress with BLIT enabled**
(`repro_blit_array.c`, wide non-pow2 2D-array layer via
`glFramebufferTextureLayer` + `glReadPixels`):

```text
series build (BLIT transfers on):  15672/16307 corrupt, first at 623
system driver (transfer modes 0):      0/16307 (CPU path, exact)
```

**RESOLVED (2026-07-01):** first via a single-layer 1D/2D view commit,
then superseded the same day by generalizing the fragcoord mechanism to
arrays (single- and multi-layer) and 3D natively (sign-bits/layer/offsets
attribute encoding — see the series section above). While extending the
mechanism, a second bug was found in the earlier branch revision: the
draw-side gate did not exclude MSAA sources, so every MSAA resolve fed
scale/offset data to resolve shaders expecting texcoords —
`fbo.msaa.*` was 62/70 Fail; fixed by gating on `nr_samples <= 1`
(now 0 Fail). After the final revision: `repro_blit_array` 0/16307; the
u_tests case grew to seven checks (unflipped, flipped, single array
layer, 2x multi-layer, 2x 3D slices) and the negative control fails ALL
of them with the drift signature (40884 wrong texels each), proving
per-pass sensitivity and that 3D render targets work on panfrost. No
remaining known-lossy TXF path: cubes never take TXF, MSAA uses its own
shaders. (Piglit was subsequently built and run — 2899 pass / 0 crash /
2 baseline fails — see "Second review round + full local validation" above.)

## Test plan still needed (original list)

Run the MR #38433 / MR #42563 failure cases from `.codex-tmp/cases2.txt` on
both current branches, including:

```text
dEQP-GLES3.functional.shaders.builtin_functions.precision.abs.highp_vertex.vec2
dEQP-GLES3.functional.shaders.builtin_functions.precision.asin.highp_vertex.vec2
dEQP-GLES3.functional.shaders.builtin_functions.precision.asin.mediump_fragment.scalar
dEQP-GLES3.functional.shaders.builtin_functions.precision.atan2.lowp_fragment.scalar
dEQP-GLES3.functional.shaders.builtin_functions.precision.ceil.highp_vertex.vec2
dEQP-GLES3.functional.shaders.builtin_functions.precision.degrees.mediump_vertex.vec2
dEQP-GLES3.functional.shaders.builtin_functions.precision.exp.mediump_vertex.vec2
dEQP-GLES3.functional.shaders.builtin_functions.precision.floor.highp_fragment.vec2
dEQP-GLES3.functional.shaders.builtin_functions.precision.fract.highp_vertex.vec2
dEQP-GLES3.functional.shaders.builtin_functions.precision.inversesqrt.mediump_fragment.vec2
dEQP-GLES3.functional.shaders.builtin_functions.precision.log.highp_fragment.vec2
dEQP-GLES3.functional.pbo.renderbuffer.rg32ui_triangles
dEQP-GLES3.functional.pbo.renderbuffer.rg8ui_clears
dEQP-GLES3.functional.pbo.renderbuffer.rgba16ui_clears
dEQP-GLES3.functional.pbo.renderbuffer.rgba8_clears
dEQP-GLES3.functional.pbo.renderbuffer.srgb8_alpha8_triangles
dEQP-GLES3.functional.rbo.getimage.texture.tex2d_rgba8
```

Also rerun the full commented failure list in
`.codex-tmp/mr42563-comment-failures.txt`. Earlier compute-candidate validation
had `0 Fail/Crash`, `24/25 Pass`, and one pre-existing
`QualityWarning` on that list, but both current branches still need the same
check.

Piglit coverage:

- Re-run the shader-image trailing-unbind failure that motivated
  `37ce0f3111d`.
- If the exact piglit case is not available, run the G610 piglit image,
  getteximage, PBO, and readpixels subsets. Mesa has
  `src/panfrost/ci/deqp-panfrost-g610-piglit.toml` as the local CI reference.

AFBC coverage:

- Run transfer/readback smoke with AFBC resources and with
  `PAN_MESA_DEBUG=forcepack`.
- Confirm neither current branch routes an AFBC destination through compute.
- For the targeted fallback branch, confirm same-format and non-integer
  transfers still use BLIT, and only pure-integer format-changing transfers
  avoid the sampled blit.
- For the fragcoord branch, explicitly test non-zero offsets (done 2026-07-01:
  `repro_blit_off.c`, exact at X0 = 1/623/8000/16000), y flips/negative
  scale, RECT, depth/stencil TXF, clipping/scissor, and that arrays/3D/cube/MSAA
  remain on the old path.
- Add the `RG32F -> RGBA32F` float readback (`repro_blit_float.c`) to the MR
  as evidence: it is the case that disqualifies the integer-only
  state-tracker workaround (96.1% corrupt on B1, exact on fragcoord).

## Rejected compute-only candidate fix

`src/gallium/drivers/panfrost/pan_screen.c`:

```c
caps->texture_transfer_modes = PIPE_TEXTURE_TRANSFER_COMPUTE;   /* was _BLIT */
```

plus a screen callback:

```c
static bool
panfrost_is_compute_copy_faster(struct pipe_screen *pscreen,
                                enum pipe_format src_format,
                                enum pipe_format dst_format,
                                unsigned width, unsigned height,
                                unsigned depth, bool cpu)
{
   if (cpu)
      return (uint64_t)width * height * depth > 64 * 64;
   return false;
}
...
screen->base.is_compute_copy_faster = panfrost_is_compute_copy_faster;
```

The prerequisite "panfrost: clear shader image mask on trailing unbinds" commit
is still independently useful: compute/shader-image paths can bind and unbind
shader images, and the bug otherwise hits the same NULL image-resource
dereference.

The compute-only change above is rejected as the final solution because it does
not preserve AFBC write behavior. It remains useful evidence that compute
avoids the varying-interpolation precision bug, but not a sufficient upstream
fix.

## Validation of the rejected compute candidate

Reproducer: `mismatches = 0 / 16307` (was 96.1%); small transfers (below the
heuristic threshold, CPU path) also exact.

dEQP GLES3 (Rock 5B / Mali-G610, surfaceless pbuffer), no regressions:

```text
shaders.builtin_functions.precision.abs.*        24/24   Pass
pbo.*                                             54/54   Pass
texture.specification.basic_teximage2d.*          98/98   Pass
precision/pbo/rbo mixed batch                     16/16   Pass
precision.abs.highp_vertex.vec2 (original fail)    1/1    Pass
```

See "Options considered" above for the remaining alternatives, notably a
`gl_FragCoord`-based u_blitter fix or a `BLIT | COMPUTE` targeted route that
does not write AFBC through compute.
