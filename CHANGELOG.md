# ShadowMapTool Changelog

This changelog records notable ShadowMapTool releases and development changes.

## [1.3.6] - 5.12.2026

- Licensed original ShadowMapTool source code and documentation under MIT, with separate notices for bundled dependencies.
- Included the project license in CMake installations and Windows release packages. Updated version labels; shadow generation behavior is unchanged from 1.3.5.

## [1.3.5] - 22.11.2026

- Fixed ignored geoset/material alpha animations: static shadows now sample visibility at the start of Stand, excluding geometry visible only in Portrait and retaining surfaces animated visible in Stand. Thanks to HerrDave for reporting invisible portrait-background shadows and missing prop shadows.
- Restored opaque portions of Blend materials as shadow casters, with texture/opacity cutouts; additive, add-alpha, modulate and team-glow effects remain excluded.
- Fixed diffuse texture selection for modern MDX subtexture slots and added version-aware material animation parsing through MDX 1800.
- Added synthetic model/ray regressions and a focused reporter retest procedure. HerrDave's actual models/map were unavailable, so confirmation of his specific assets remains pending.

## [1.3.4] - 21.11.2026

- Fixed stock SLK/skin-profile `shadow=0` values being treated as enabled, including custom doodads inheriting False without an explicit map override. Thanks to HerrDave for finding and reporting the bug.
- Added a searchable per-map **Exclusions** list for placed doodad/destructible types. It starts empty, preserves Object Editor False settings, supports Apply/Cancel/clear, and saves beside the map without editing object data.
- Shared exclusion settings between GUI and CLI generation, preserved them with generated map copies, and kept them independent of global presets.
- Added object-data-disabled/excluded placement diagnostics; malformed object overrides now stop calculation instead of continuing with partial settings.
- Added inherited-shadow, persistence, shared-model exclusion, restoration, legacy integration, and dialog regression coverage plus a manual diagnostic procedure.

## [1.3.3] - 8.10.2026

ShadowMapTool 1.3.3 restores reliable shadow calculation for older Warcraft III maps while keeping current-map behavior automatic.

### Added

- Added structural auto-detection for ambiguous DOO v8 files by validating both classic records without skin rawcodes and modern records with skin rawcodes.
- Added **Automatic**, **Classic (1.27-)**, and **Modern** doodad-file compatibility controls to Advanced tuning, version-2 preset persistence, and the matching `--doo-layout` CLI override.
- Added GUI session-log and CLI diagnostics that report the selected DOO layout and the structural reason for the selection.

### Fixed

- Fixed classic TFT-era DOO v8 maps failing shadow calculation with misleading dropped-item count errors after their flags and item-table fields were misaligned as a modern skin rawcode.

## [1.3.2] - 3.10.2026

ShadowMapTool 1.3.2 improves model-shadow accuracy, adds reusable tuning presets and softer sun-shaped contours, and makes difficult map assets easier to identify and control.

### Added

- Added per-setting **Info** buttons to Advanced shadow tuning with behavior, range, and practical value examples.
- Added versioned `.w3sp` shadow presets that save and load the complete calculation configuration from the `Presets` folder beside the application.
- Added deterministic angular sun-disc sampling with a **Sun softness** GUI slider and `--sun-softness 0..5` CLI option, allowing sub-cell rays to form more natural projected contours without increasing the ray count.
- Added MDX material/geoset resolution so blend, additive, add-alpha, modulate, team-glow, invisible, and zero-alpha layers no longer cast opaque static shadows.
- Added BLP1/BLP2 alpha decoding and UV-aware ray tests for Warcraft III Transparent material layers; transparent texels now let shadow rays continue through the model.
- Added transformed placement-scale and caster-bounds diagnostics to GUI session logs and CLI summaries.
- Added position and World Editor placement ID details to oversized-caster warnings so problematic environment models can be located directly in the map.
- Added a maximum caster-span safety control (16,384 world units by default) to exclude giant domes, sky shells, and backdrop models that would otherwise darken a large part of the map. The GUI can disable the limit with **Unlimited**, and the CLI exposes `--max-caster-span`.

### Fixed

- Preserved regular custom-object model overrides when `war3mapSkin.w3d` overlays the same doodad rawcode, preventing stock base models from being used for imported-model doodads.
- Honored integer **Has a Shadow (SD)** overrides from modern doodad and destructible object data in addition to legacy string shadow fields.
- Restored clean release and CI configuration with CMake 4 while retaining the pinned CascLib 3.0 dependency.
- Prevented disconnected raw shadow components from merging solely because their Gaussian-filter neighborhoods overlap.
- Preserved each placed doodad/destructible's independent X/Y/Z scale through transformed caster geometry and added regression coverage for it.

### Changed

- Raised the default sun projection from `(1, 1, -1)` to `(1, 1, -2)`, halving horizontal displacement from elevated bridges, trees, and tall doodads while retaining an editable light vector.
- Model parser warnings now include the resolved asset path, and missing/unsupported alpha textures are reported explicitly before the safe opaque fallback is used.

## 2.10.2026

ShadowMapTool 1.3.1 is a shadow-quality, terrain-masking, and workflow patch release.

### Added

- Added automatic exclusion of fully transparent terrain receivers by resolving the map's W3E ground palette through `TerrainArt\\Terrain.slk` and inspecting the effective imported or installed BLP.
- Added optional experimental cliff-layer wall occluders for isolated comparison work.
- Added configurable coherent Gaussian coverage filtering for all sampling modes while preserving Warcraft III's binary `0x00`/`0xFF` SHD contract.
- Added an **Advanced shadow tuning** GUI with sliders for Gaussian radius, sub-cell coverage cutoff, terrain ray bias, minimum shadow-island size, and worker threads.
- Added GUI toggles for coherent filtering, alpha-terrain receiver exclusion (enabled by default), and experimental cliff-wall casters.
- Added CLI controls `--hard-edges`, `--cliff-walls`, `--ray-bias`, `--gaussian-radius`, `--coverage-threshold`, `--min-island-size`, and `--no-alpha-terrain-mask`.
- Added alpha-terrain, cliff-wall, and corrected W3R coordinate regression coverage.

### Fixed

- Corrected W3R rectangle field order from the erroneous `left, right, bottom, top` interpretation to `left, bottom, right, top`; `IgnoreShadow...` now clears the rectangle placed in World Editor rather than a displaced or transposed area.
- Removed visible terrain-shadow stippling caused by the initial coverage-dithering experiment; partial samples now form connected filtered contours instead of isolated dots.
- Fixed Smooth-mode terrain self-shadow acne by sampling receiver heights from the exact generated triangle surface and applying slope-aware origin bias.

### Changed

- Extended calculation logs and CLI summaries with cliff-wall triangle counts, detected transparent terrain types, and partial-coverage pixel counts.
- Disabled approximate cliff-wall occluders by default after comparison showed that they over-darkened raised terrain; they remain available through `--cliff-walls` for diagnostics.

## [1.3.0] - 1.10.2026

ShadowMapTool 1.3.0 is the first standalone public release.

### Release and repository

- Published ShadowMapTool in its dedicated public repository with its tool-specific commit history preserved.
- Established `main` as the stable branch and `dev` as the integration branch.
- Added Windows build validation for `main`, `dev`, and pull requests, plus tagged-release automation.
- Added a curated release packager that includes the GUI, CLI, `CascLib.dll`, README, changelog, and third-party notices while excluding build libraries, tests, and generated logs.
- Included the technical analysis, application branding, and World Editor comparison maps in the standalone repository.
- Added application screenshots and this dedicated changelog, which is also included in curated release packages.

### Added

- Added direct classic Warcraft III MPQ access using patch, local, expansion, and base archive priority.
- Added timestamped UTF-8 session logs for lifecycle events, selected asset backends, loaded maps, successes, warnings, and failures.
- Added a **Logs** button and an expandable **About** panel covering purpose, origin, compatibility, limitations, and credits.

### Compatibility

- Added compact DOO v7 placement parsing and validated classic assets, object databases, and MDX models against Warcraft III 1.27b.
- Retained current Warcraft III CASC support through the bundled Unicode CascLib 3.0 runtime.
- Confirmed that ShadowMapTool replaces only `war3map.shd`; it does not convert a map between Warcraft III versions.

## [1.2.0] - 30.9.2026

### Added

- Added **Fast 1x**, **Smooth 2x**, and default **Ultra 4x** edge-quality modes to the GUI and CLI.
- Added strict-majority sub-cell sampling using 1, 4, or 16 rays per Warcraft shadow cell.

### Changed

- Improved binary SHD outlines without changing Warcraft III's fixed four-shadow-cells-per-terrain-tile format.
- Kept edge quality independent from the selected terrain reconstruction mode.

## [1.1.0] - 30.9.2026

### Added

- Added the default **Smooth sub-tile** terrain mode with a 2 x 2 bilinear sub-grid.
- Added selectable **Classic triangles** terrain geometry for version-1-compatible results and lower calculation cost.
- Added first-start Warcraft III and CascLib auto-detection, persistent per-user asset locations, and an **Assets** panel for manual selection.
- Embedded the supplied favicon in the executable, application window, taskbar, and in-app header.
- Added bounds-checked special DOO cliff-doodad parsing, inspect diagnostics, and automated World Editor/tool reference-map comparison.

### Changed

- Removed the obsolete **Full Generator** label and the internal SHD row-orientation caption from the preview.
- Documented that Smooth sub-tile reduces heightfield facet artifacts but does not reproduce Warcraft cliff-art geometry.

### Fixed

- Fixed Assets-panel descriptions overflowing at narrower window sizes and higher display scaling.

## [1.0.0] - 30.9.2026

### Added

- Added bounds-checked W3E v11/v12 terrain, DOO v7/v8/v13 placement, W3D/W3B v1-v3 object-data, W3R v5/v7 region, and MDX geometry parsing.
- Added imported-map, extracted-directory, and Warcraft installation asset resolution.
- Added transformed doodad and destructible geometry, model caching, a median-split BVH, and parallel ray casting.
- Added complete terrain, doodad, and destructible shadow calculation with independently selectable geometry categories.
- Added editable light-vector values with the World Editor-like default `(1, 1, -1)`.
- Added case-insensitive `IgnoreShadow...` region exclusion.
- Added Object Editor `dshd` and `bshd` filtering, including **Has shadow: False**.
- Added complete existing/calculated map previews and SHD, PNG, and OBJ diagnostic exports.
- Added safe map-copy output by default and explicit backed-up in-place replacement.
- Added Reforged skin-profile resolution, version-3 map object/skin overrides, W3R v7 regions, numbered model variations, and unresolved-object summaries.
- Added a diagnostic **Test mode** for deterministic SHD patterns.

### Changed

- Renamed the full-generation action to **Calculate shadows**.
- Split calculation from saving: calculation now produces a complete non-destructive in-memory preview, while **Save to map** writes only a current inspected result.
- Stopped generation before writing when a map contains placed objects but no placed-object model can be resolved.

### Validation

- Confirmed exact SHD file size and border behavior without a header, offset, or padding.
- Validated a 480 x 480 map with 50,049 shadow-casting placements and zero unresolved models.
- Added automated format, geometry, archive replacement, ignore-region, Object Editor override, terrain-only, and GUI smoke coverage.

## Pre-1.0 development - 29.9.2026

### Added

- Added the initial C++ command-line foundation for deterministic SHD patterns, map inspection, preview export, and guarded `war3map.shd` replacement.
- Added a high-DPI native Windows interface with drag-and-drop map loading, Unicode paths, keyboard navigation, live previews, and safe output controls.
- Added an in-app Help overlay and clearer validation-mode actions.

### Fixed

- Corrected Warcraft III SHD serialization after in-game validation established that `0x00` is lit, `0xFF` is shadowed, X runs left-to-right, and stored rows run bottom-to-top.
- Kept GUI and PNG previews top-down while reversing rows only at the Warcraft SHD boundary.
- Enabled UTF-8 source compilation so multiplication signs and status symbols render correctly.

### Compatibility note

- Diagnostic pattern maps created before the row-order correction are vertically inverted and should be rebuilt.

## Current limitations

- Model shadows use parsed MDX bind/default-pose geometry; animated visibility and texture animation are not reproduced.
- Transparent MDX layers are UV alpha-tested when their BLP resolves. Missing/unsupported model textures are logged and fall back to opaque geometry.
- Fully transparent alpha terrain is excluded; partially transparent/non-BLP terrain requires an `IgnoreShadow` region.
- Approximate cliff-layer walls are optional; exact decorative cliff models and World Editor shadow post-processing are not reproduced.
- World Editor and ShadowMapTool results can therefore differ even when SHD orientation and byte polarity are correct.

[1.3.3]: https://github.com/ValdemarLabs/ShadowMapTool/tree/v1.3.3
[1.3.2]: https://github.com/ValdemarLabs/ShadowMapTool/tree/v1.3.2
[1.3.1]: https://github.com/ValdemarLabs/ShadowMapTool/tree/v1.3.1
[1.3.0]: https://github.com/ValdemarLabs/ShadowMapTool/tree/v1.3.0
