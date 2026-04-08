# Tales from the Borderlands — ReShade Preset

## Game Info

| Field | Value |
|-------|-------|
| Engine | Telltale Tool (2014) |
| Graphics API | DirectX 9 |
| Art Style | Cel-shaded / comic book (Borderlands aesthetic) |
| Steam App ID | 330830 |
| Exe | `Borderlands.exe` (64-bit) |
| ReShade DLL | `d3d9.dll` (not dxgi — DX9 game) |

## Key Findings

- The installer auto-detects `dxgi.dll` for 64-bit games, but this game uses DX9. Must manually link as `d3d9.dll` or the overlay won't load.
- Telltale engine has notably flat lighting — GI shaders make a dramatic difference.
- The cel-shaded art style benefits from color enhancement but shouldn't be fought against (no photorealistic corrections).
- Performance is a non-issue on any modern GPU — the engine is very lightweight.

## Steam Launch Options

```
WINEDLLOVERRIDES="d3dcompiler_47=n;d3d9=n,b" %command%
```

## Recommended Effects (Processing Order)

| # | Effect | Category | Settings | Reasoning |
|---|--------|----------|----------|-----------|
| 1 | Vibrance | Color | ~0.3 strength | Telltale renders colors flatter than mainline Borderlands. Moderate boost makes the comic-book palette pop. |
| 2 | Curves | Color | S-curve preset | Darker shadows, brighter highlights. Adds depth to flat Telltale lighting. |
| 3 | DPX | Color | ~0.3 strength | Film print emulation adds cinematic warmth, suits narrative adventure. |
| 4 | DH_UBER_RT | GI/AO/SSR | Defaults, tweak GI intensity | Transforms flat Telltale lighting — light bounces, proper shadow depth, reflective surfaces. All-in-one is ideal here. |
| 5 | SMAA | Anti-aliasing | Edge threshold ~0.1 | Cleans up cel-shaded outlines without blurring them. |
| 6 | CAS | Sharpening | ~0.5 strength | Crisps up comic-book outlines and text. |
| 7 | Deband | Utility | Defaults | Fixes color banding in gradients from older engine compression. |

## Optional Effects

| Effect | Use Case |
|--------|----------|
| BloomingHDR | Makes Pandora's harsh lighting more dramatic |
| LumaSharpen | Stack with CAS for even crispier outlines |
| FakeHDR | Helps with Telltale's limited dynamic range |

## Skip These

| Effect | Why |
|--------|-----|
| Film grain | Borderlands already has built-in film grain aesthetic |
| Chromatic aberration | Doesn't fit comic-book style |
| Depth of Field | Telltale handles cinematic DoF in cutscenes |
| YASSGI / RadiantGI | DH_UBER_RT is better pick — all-in-one with SSR |
