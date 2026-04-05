# Troubleshooting ReShade on Linux

Common issues and fixes for ReShade running through Proton/DXVK/VKD3D.

## ReShade Doesn't Load

**Symptom:** No ReShade banner on game startup, F10 does nothing.

**Check DLL override is set:**
```bash
# Verify Steam launch options include:
WINEDLLOVERRIDES="d3dcompiler_47=n;dxgi=n,b" %command%
```

**Check DLLs are linked:**
```bash
ls -la "<game exe dir>/" | grep -E 'dxgi|d3d11|d3dcompiler|ReShade'
# Should show symlinks pointing to ~/.local/share/reshade/
```

**Wrong DLL name:** Some games need `d3d11.dll` instead of `dxgi.dll`. If the installer auto-detected `dxgi` but the game doesn't load ReShade, try re-running with manual DLL selection and choose `d3d11`.

**Anti-cheat interference:** Some multiplayer games block DLL injection. ReShade with addon support is more likely to be flagged. Check PCGamingWiki for the game's anti-cheat status.

## Overlay Key Doesn't Work

**Symptom:** Game runs with ReShade (banner visible at startup) but pressing the key does nothing.

The Home key (default) doesn't pass through Proton reliably. The skill configures F10 (keycode 121) instead. If F10 also doesn't work:

**Try other keys** by editing `~/.local/share/reshade/ReShade.ini`:
```ini
[INPUT]
KeyOverlay=<keycode>,0,0,0
```

Common keycodes: F9=120, F10=121, F11=122, F12=123, Insert=45, Delete=46, Pause=19.

**Set InputProcessing=1** (should already be configured by the skill):
```ini
InputProcessing=1
```
Value 2 (default) can cause input conflicts with Proton. Value 1 lets ReShade capture alongside the game.

## Shaders Missing from List

**Symptom:** Some shaders (especially SweetFX: SMAA, CAS, Vibrance, etc.) don't appear in the ReShade effect list.

The reshade-linux.sh script links SweetFX shaders into a `SweetFX/` subdirectory under `Merged/Shaders/`. ReShade doesn't search subdirectories by default.

**Fix:** Add the subdirectory to effect search paths in `~/.local/share/reshade/ReShade.ini`:
```ini
[GENERAL]
EffectSearchPaths=Z:\home\<user>\.local\share\reshade\ReShade_shaders\Merged\Shaders,Z:\home\<user>\.local\share\reshade\ReShade_shaders\Merged\Shaders\SweetFX
```

Then reload effects in the ReShade overlay (Home tab > Reload).

## Depth Buffer Issues

**Symptom:** GI/AO shaders (DH_UBER_RT, YASSGI, RadiantGI, MXAO) show no effect, or DisplayDepth shows all white/black/flickering.

### Diagnostic Decision Tree

1. Enable the **DisplayDepth** shader (from reshade-shaders)
2. Interpret the output:

| DisplayDepth shows | Diagnosis | Fix |
|-------------------|-----------|-----|
| Grayscale (dark near, light far) | Depth working correctly | Issue is elsewhere — check shader settings |
| All black or all white | Depth buffer not captured | Toggle `DepthCopyBeforeClears` between 0 and 1 in ReShade.ini `[DEPTH]` section |
| Flickering between working and broken | Wrong clear index | Try `DepthCopyAtClearIndex` values 0, 1, 2, 3 in sequence |
| Inverted (far objects dark, near light) | Reversed depth buffer | Enable "Reversed depth buffer" checkbox in ReShade Settings tab |
| Nothing works on DX12 | VKD3D depth buffer limitation | Switch game to DX11 if supported (graphics settings or `-dx11` launch flag) |
| Depth appears inverted under DXVK | DXVK depth quirk | Add preprocessor definitions: `RESHADE_DEPTH_INPUT_IS_REVERSED=1` and/or `RESHADE_DEPTH_INPUT_IS_UPSIDE_DOWN=1` in ReShade Settings |
| Nothing works on any API | ReShade 6.x detection issue | Pin older version: `RESHADE_VERSION="5.9.2" RESHADE_ADDON_SUPPORT=1 bash reshade-linux.sh` |

### Depth Buffer and Multiplayer

ReShade disables depth buffer access in multiplayer/online games by default (to prevent wallhack exploits). For single-player games mistakenly detected as online, this can be overridden in ReShade.ini but requires the addon-enabled build (which the skill installs by default).

## Shader Compilation Failures

**Symptom:** Shaders show errors in the ReShade log, effects won't enable.

**d3dcompiler_47.dll mismatch:** The reshade-linux.sh script sometimes downloads the wrong architecture version. Fix:
```bash
# Check if it's 64-bit
file ~/.local/share/reshade/d3dcompiler_47.dll.64
# Should say "PE32+ executable (DLL) (GUI) x86-64"
```

If it's wrong, manually download the correct version from a Windows SDK.

**ReShade 6.5+ d3dcompiler issue:** Versions 6.5+ broke d3dcompiler_47 loading under Wine. If shaders fail to compile on newer versions, pin to 6.4.1:
```bash
RESHADE_VERSION="6.4.1" RESHADE_ADDON_SUPPORT=1 bash reshade-linux.sh
```

**Missing shader dependencies:** Some shaders depend on header files (.fxh). Check that `ReShade.fxh`, `ReShadeUI.fxh`, and other common headers are in the Merged/Shaders directory.

**iMMERSE Launchpad crash:** If using paid iMMERSE Pro shaders, the Launchpad prepass can crash with DXVK. This is a known incompatibility. Try without Launchpad or use DH_UBER_RT as a free alternative.

## Performance Issues

**FPS drops after enabling ReShade:**

1. **Disable GI shaders first** — DH_UBER_RT, YASSGI, RadiantGI are the most expensive
2. **Reduce GI quality settings** — Lower ray count, sample count, or resolution scale within the shader's parameters
3. **Use MXAO instead** — If full GI is too heavy, MXAO provides AO-only at much lower cost
4. **Check for stacked effects** — Running multiple shaders that do similar things wastes GPU time
5. **Disable effects one at a time** — Use the GPU ms display in the ReShade overlay to identify the heaviest effect

**Stuttering/hitching:**
- Often caused by shader compilation on first use. Let shaders compile fully before judging performance.
- Disable `NoEffectCache=0` in ReShade.ini to enable the effect cache (should already be 0 by default).

## Line Ending Issue

**Symptom:** Game crashes on second launch after ReShade worked the first time.

ReShade.ini must have Unix line endings (LF). If any tool rewrites it with CRLF, the game crashes:
```bash
dos2unix ~/.local/share/reshade/ReShade.ini
```

## Game Crashes on Launch

**Immediate crash:**
- Wrong DLL override — try switching between `dxgi` and `d3d11`
- Anti-cheat blocking — check if the game has anti-cheat
- Remove ReShade and test if game launches without it

**Crash during gameplay:**
- Usually a specific shader causing issues — disable shaders one at a time
- VRAM exhaustion — GI shaders use significant VRAM. Check with `nvidia-smi` or `cat /sys/class/drm/card*/device/mem_info_vram_used`
- Known Proton bugs — check ProtonDB for the specific game

## Config File Locations

| File | Location | Purpose |
|------|----------|---------|
| Global ReShade.ini | `~/.local/share/reshade/ReShade.ini` | Shared config (linked to each game) |
| Shader repos | `~/.local/share/reshade/ReShade_shaders/` | Cloned shader repositories |
| External shaders | `~/.local/share/reshade/External_shaders/` | Manually added shader packs |
| Merged shaders | `~/.local/share/reshade/ReShade_shaders/Merged/Shaders/` | Symlinked unified shader directory |
| Merged textures | `~/.local/share/reshade/ReShade_shaders/Merged/Textures/` | Symlinked unified texture directory |
| Game-specific links | `<game exe dir>/dxgi.dll`, `ReShade.ini`, etc. | Symlinks to global ReShade install |
| ReShade log | `<game exe dir>/ReShade.log` | Per-game debug log (created on launch) |
| Preset file | `<game exe dir>/ReShadePreset.ini` | Per-game effect preset |
