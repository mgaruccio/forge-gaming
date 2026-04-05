# Shader Catalog

Complete reference for all shader packs installed by the enhancing-game-visuals skill.

## Installed Shader Repositories

| Repository | Source | Contents |
|-----------|--------|----------|
| SweetFX | [CeeJayDK/SweetFX](https://github.com/CeeJayDK/SweetFX) | AA, sharpening, color correction, basic effects |
| qUINT | [martymcmodding/qUINT](https://github.com/martymcmodding/qUINT) | MXAO, lightroom, bloom, sharpening, SSR |
| AstrayFX | [BlueSkyDefender/AstrayFX](https://github.com/BlueSkyDefender/AstrayFX) | RadiantGI, Smart_Sharp, BloomingHDR, Clarity, DLAA |
| prod80 | [prod80/prod80-ReShade-Repository](https://github.com/prod80/prod80-ReShade-Repository) | Advanced color grading, LUTs, film grain |
| reshade-shaders | [crosire/reshade-shaders](https://github.com/crosire/reshade-shaders) | Core ReShade effects (Deband, LUT, DisplayDepth) |
| DH Shaders | [AlucardDH/dh-reshade-shaders](https://github.com/AlucardDH/dh-reshade-shaders) | DH_UBER_RT (GI+AO+SSR), undither, ambient remove |
| YASSGI | [Pentalimbed/YASSGI](https://github.com/Pentalimbed/YASSGI) | Screen-space global illumination |

## Effects by Category

### Anti-Aliasing

| Effect | Source | Performance | Notes |
|--------|--------|-------------|-------|
| **SMAA** | SweetFX | Very low | Best general-purpose AA. Edge detection threshold ~0.1. Pair with sharpening. |
| **FXAA** | SweetFX | Very low | Simpler than SMAA, slightly blurrier. Use SMAA instead unless SMAA causes artifacts. |
| **DLAA_Plus** | AstrayFX | Low | Directionally Localized AA. Good alternative to SMAA for some games. |
| **NFAA** | AstrayFX | Very low | Normal Filter AA. Lightweight option. |

### Sharpening

| Effect | Source | Performance | Notes |
|--------|--------|-------------|-------|
| **CAS** | SweetFX | Very low | Contrast Adaptive Sharpening. Strength 0.4-0.6. Best general-purpose sharpener. |
| **LumaSharpen** | SweetFX | Very low | Luma-based sharpening. Good for stylized games. Can complement CAS. |
| **Smart_Sharp** | AstrayFX | Low | More advanced sharpening with depth awareness. |
| **qUINT_sharp** | qUINT | Very low | Simple but effective. |
| **PD80_05_Sharpening** | prod80 | Very low | Prod80's sharpening implementation. |

### Color Correction

| Effect | Source | Performance | Notes |
|--------|--------|-------------|-------|
| **Vibrance** | SweetFX | Negligible | Intelligent saturation boost — won't clip already-saturated colors. Strength ~0.3. |
| **Curves** | SweetFX | Negligible | S-curve for contrast. Darken shadows, brighten highlights. |
| **LiftGammaGain** | SweetFX | Negligible | Per-range brightness/color control. Fine-tune shadows/mids/highlights. |
| **Levels** | SweetFX | Negligible | Black/white point adjustment. |
| **Tonemap** | SweetFX | Negligible | HDR tonemapping. Useful for games with blown-out highlights. |
| **Colourfulness** | SweetFX | Negligible | Alternative to Vibrance with different algorithm. |
| **DPX** | SweetFX | Negligible | Cinematic color grading (film print emulation). |
| **PD80_04_Contrast_Brightness_Saturation** | prod80 | Negligible | All-in-one CBS adjustment. |
| **PD80_04_Color_Temperature** | prod80 | Negligible | Warm/cool white balance shift. |
| **PD80_04_Color_Balance** | prod80 | Negligible | Per-range color balance (shadows/mids/highlights). |
| **PD80_03_Curved_Levels** | prod80 | Negligible | Advanced levels with curves. |
| **PD80_01A_RT_Correct_Contrast** | prod80 | Low | Auto-contrast correction using scene analysis. |
| **PD80_01B_RT_Correct_Color** | prod80 | Low | Auto-color correction using scene analysis. |
| **qUINT_lightroom** | qUINT | Very low | Comprehensive color grading (like Adobe Lightroom). |

### Global Illumination / Ambient Occlusion

**Pick ONE — do not stack these.**

| Effect | Source | Performance | GI | AO | SSR | Notes |
|--------|--------|-------------|----|----|-----|-------|
| **DH_UBER_RT** | DH Shaders | Medium-High | Yes | Yes | Yes | Most configurable free option. All-in-one. Good starting point. |
| **YASSGI** | YASSGI | Medium-High | Yes | Yes | No | Best free GI quality. Uses visibility bitmask algorithm. |
| **RadiantGI** | AstrayFX | Medium | Yes | Yes | No | Simpler, already installed with base. Good if others are too heavy. |
| **qUINT_mxao** | qUINT | Low-Medium | No | Yes | No | AO only, lightest option. Use if you just want depth/shadow enhancement. |
| **GloomAO** | AstrayFX | Low-Medium | No | Yes | No | Alternative AO with atmospheric feel. |
| **Depth_Cues** | AstrayFX | Low | No | Partial | No | Subtle depth enhancement. Lightest depth-based effect. |

### Bloom & Lighting

| Effect | Source | Performance | Notes |
|--------|--------|-------------|-------|
| **BloomingHDR** | AstrayFX | Medium | HDR-aware bloom. Better than qUINT bloom for most games. |
| **qUINT_bloom** | qUINT | Medium | Standard gaussian bloom. |
| **PD80_02_Bloom** | prod80 | Medium | Prod80's bloom implementation. |
| **Flair** | AstrayFX | Low | Lens flare effect. |
| **FakeHDR** | SweetFX | Very low | Simulates HDR tonemapping. Useful for SDR games. |

### Screen Space Reflections

| Effect | Source | Performance | Notes |
|--------|--------|-------------|-------|
| **qUINT_ssr** | qUINT | Medium-High | Screen space reflections. Adds reflections to floors, water, metal. |
| **DH_UBER_RT** | DH Shaders | (included) | SSR is part of the all-in-one shader. |

### Utility / Diagnostic

| Effect | Source | Performance | Notes |
|--------|--------|-------------|-------|
| **DisplayDepth** | reshade-shaders | Negligible | Shows depth buffer visualization. Essential for debugging depth issues. |
| **Deband** | reshade-shaders | Very low | Removes color banding artifacts. |
| **qUINT_deband** | qUINT | Very low | Alternative debanding. |
| **dh_undither** | DH Shaders | Very low | Removes dithering patterns. |
| **Border** | SweetFX | Negligible | Adds letterbox/pillarbox borders. |
| **Vignette** | SweetFX | Negligible | Screen edge darkening. |

### Situational Effects

These are rarely recommended for general visual enhancement but have legitimate uses in specific contexts:

| Effect | Source | When useful |
|--------|--------|-------------|
| **FilmGrain** | SweetFX | Horror, noir, or gritty realism at very low intensity |
| **ChromaticAberration** | SweetFX | Sci-fi, cyberpunk, or intentional lens distortion aesthetic |
| **PD80_06_Chromatic_Aberration** | prod80 | Same as above, more configurable version |
| **CRT** | SweetFX | Retro games or pixel art upscaling |
| **ASCII** | SweetFX | Novelty / screenshots only |
| **Monochrome** / **Sepia** | SweetFX | Specific artistic intent only |

## Performance Impact Guide

| Rating | Typical FPS Cost | Examples |
|--------|-----------------|----------|
| Negligible | <0.5 FPS | Color correction, curves, vibrance |
| Very low | 0.5-1 FPS | SMAA, CAS, LumaSharpen, FXAA |
| Low | 1-3 FPS | Smart_Sharp, Depth_Cues, Clarity |
| Low-Medium | 3-5 FPS | MXAO, GloomAO |
| Medium | 5-8 FPS | RadiantGI, bloom effects |
| Medium-High | 8-15 FPS | DH_UBER_RT, YASSGI, SSR |
| High | 15+ FPS | Multiple stacked heavy effects |

These are rough estimates at 1440p on a mid-to-high-end GPU. Actual impact varies by game, resolution, and GPU.
