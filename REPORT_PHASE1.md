# Phase 1 Report: Native Integration & Timing Fixes

## Completion: 100%

## Changes Made

### 1. Fixed game:init:post Double-Fire (Line ~28976)
- **Root Cause**: `Game.init()` natively emits `game:init:post` at line ~23995. A monkey patch wrapped `Game.init` and emitted it AGAIN after await, causing double-fire.
- **Fix**: Removed the duplicate emit from the monkey patch. The native emit is sufficient.
- **Impact**: Eliminates first-frame stutter caused by all `game:init:post` listeners running twice (TileLogicEngine init, machine indexing, worker sync, etc.)

### 2. InputManager Safety Natively Integrated (Line ~23118)
- **What was monkey-patched**: `InputManager.prototype.bind` was wrapped to add:
  - Window `blur` -> reset all movement keys (prevents "stuck walking")
  - `visibilitychange` -> reset all keys on tab switch
  - Canvas `mouseleave` -> reset mouse buttons (prevents "stuck mining/placing")
  - Window `mouseup` -> reset mouse buttons globally
  - Canvas `wheel` -> hotbar slot switching
- **Fix**: All five handlers are now part of the native `bind()` method in the `InputManager` class
- **Old patch**: Marked as done (`__tuInputSafety = true`) so no double-binding occurs

### 3. AudioManager.enabled Natively Defined (Line ~8595)
- **Root Cause**: `updateWeatherAmbience` referenced `this.enabled` but AudioManager constructor never defined it
- **Fix**: Added `this.enabled = true` to constructor
- **Impact**: Eliminates need for `__tuAudioVisPatch` monkey patch to defensively check/set `enabled`

### 4. SaveSystem.markTile Event-Driven Consolidation (Line ~9431)
- **What was onion-patched**: Two separate patches wrapped `markTile`:
  1. `__logicMarkTilePatched`: Bumped `_tileVersion` and `_waterVersion` on the world
  2. `__machineIndexPatched`: Called `game._syncMachineAt()` for pressure plates/pumps
- **Fix**: 
  - Tile/water version bumping moved directly into native `markTile()`
  - New event `save:tileMarked` emitted from native `markTile()`
  - Machine index sync now listens to `save:tileMarked` event instead of wrapping markTile
- **Impact**: Removes two layers of onion wrapping from a frequently-called method. Both subsystems are now decoupled.

## Patches Removed/Disabled
| Patch Flag | Status | Replacement |
|---|---|---|
| `__tuGameReadyEvent` | Removed (duplicate init emit) | Native `game:init:post` emit |
| `__tuInputSafety` | Absorbed into class | Native `InputManager.bind()` |
| `__tuAudioVisPatch` (partial) | Absorbed | `this.enabled = true` in constructor |
| `__logicMarkTilePatched` | Absorbed | Native `markTile` version bumping |
| `__machineIndexPatched` | Converted to event | `save:tileMarked` listener |

## Backup
- `part2_phase1_native_timing.html` -- snapshot after Phase 1 completion
