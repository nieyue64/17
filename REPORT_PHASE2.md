# Phase 2 Report: Pipeline & API Isolation

## Completion: 100%

## Changes Made

### 1. PostFX Pipeline Infrastructure (Line ~21024)
- **Added `Renderer._runPostFxPipeline()`**: Iterates an ordered array of pipeline stages after the base `applyPostFX` completes
- **Added `Renderer.registerPostFxStage(name, order, fn)`**: Registers a named stage with explicit ordering
- **Pipeline order**: Lower numbers run first: Weather Tint (200) -> Underwater Fog (300)
- **Error isolation**: Each stage runs in its own try/catch, so a crash in one stage doesn't break others
- **Called from base**: `applyPostFX` now calls `_runPostFxPipeline()` before emitting `renderer:postFX:complete`

### 2. Underwater Fog Converted to Pipeline Stage (Line ~29647)
- **Before**: Wrapping `Renderer.prototype.applyPostFX` with `prev && prev.call(this, ...)` (onion layer 4)
- **After**: Registered as pipeline stage at order 300 via `registerPostFxStage("underwaterFog", 300, fn)`
- **Registration**: Happens on `game:init:post` event when renderer instance is available
- **Effect**: Deep-depth tint + underwater water-tile blue overlay -- identical visual behavior

### 3. Canvas getContext Hijack Scoped (Line ~5401)
- **Before**: Every `HTMLCanvasElement.prototype.getContext("2d")` call was intercepted and state-tracking was applied to ALL canvases
- **After**: 
  - Created `TU.CanvasOptimizer.optimize(ctx)` -- explicit API for optimizing a specific context
  - Global hook still exists for backward compatibility but only auto-optimizes canvases with `id="game"` or `data-tu-optimize` attribute
  - All other canvases (offscreen buffers, minimap, bloom, fog noise) are left untouched, avoiding unwanted state interception
- **Impact**: Eliminates subtle bugs from state-tracking on temporary/buffer canvases

### 4. Weather Single Source of Truth (Line ~23413)
- **Added `this.weather = {...}` in Game constructor**: Proper initialization with all expected fields (type, intensity, targetIntensity, nextType, nextIntensity, lightning, acid, _lightningNextAt)
- **Registered**: `window.AppServices.register("weather", this.weather)` for global access
- **Before**: Weather object was lazily created (sometimes `undefined`), leading to defensive `|| (this.weather = {})` patterns everywhere
- **After**: Always initialized, always accessible, serves as single truth source

## Pipeline Architecture
```
applyPostFX (base: bloom, speed blur, color grading, vignette, grain)
  |
  v
_runPostFxPipeline()
  -> [order 200] Weather Tint (existing weatherPostTintOptimized)
  -> [order 300] Underwater Fog (converted from onion wrapper)
```

## Backup
- `part3_phase2_pipeline_api.html` -- snapshot after Phase 2 completion
