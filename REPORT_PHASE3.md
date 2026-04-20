# Phase 3 Report: Resilience & Worker Rebuild

## Completion: 100%

## Changes Made

### 1. StorageAdapter -- Unified LS -> IDB Fallback (Line ~5563)
- **`TU.StorageAdapter`**: New unified storage facade with three methods: `get()`, `set()`, `remove()`
- **Dual-write**: `set()` writes to BOTH localStorage and IndexedDB simultaneously
- **Fallback reads**: `get()` tries localStorage first (fast, sync-like), falls back to IDB
- **Explicit error surfacing**: 
  - QuotaExceededError is logged with key name and fires `storage:quotaExceeded` event
  - IDB open failures set `_idbFailed` flag to avoid repeated attempts
  - All write results return `{ ok, lsOk, idbOk }` so callers know which backend succeeded
- **Registered as service**: `window.AppServices.register("storageAdapter", ...)`

### 2. BlockRegistry -- Palette Mapping for Save Compatibility (Line ~5640)
- **`TU.BlockRegistry`**: Maps block names ("AIR", "STONE", etc.) to numeric IDs
- **`buildFromConstants(BLOCK)`**: Auto-populates from the existing BLOCK constant object
- **`freeze()`**: Prevents further registrations after initialization
- **`exportPalette()`**: Returns `{ version: 1, palette: { AIR: 0, STONE: 1, ... } }` for save headers
- **`importPalette(savedPalette)`**: Returns a remap function `(oldId) => newId` that resolves ID drift
  - If all IDs match, returns `null` (no remapping needed)
  - If IDs changed since the save was made, provides a lookup map for migration
- **Save integration**: `buildFullPayload()` now includes `blockPalette` in the save header
- **Impact**: Old saves that were created with different block ID ordering can now be detected and migrated

### 3. Worker Concurrent Generate Fix (Line ~31223)
- **Race condition**: If `generate()` was called while a previous `_pendingGen` existed, the old Promise would NEVER resolve/reject, causing a permanent hang
- **Fix**: 
  - Detects concurrent calls and explicitly rejects the previous pending generation
  - Logs a warning: "Concurrent generate rejected"
  - New generation proceeds normally
- **Timeout**: Added 60-second timeout on generation Promises
  - If world gen takes longer than 60s, the Promise rejects with a clear error
  - Timeout is cleared on successful completion
  - Prevents infinite hangs from worker crashes/freezes

### 4. beforeunload Cleanup
- Existing handlers are adequate; the worker health check already handles frame timeout recovery
- The timeout addition to `generate()` complements this by ensuring no orphaned Promises survive

## New Infrastructure
| Component | API | Location |
|---|---|---|
| `TU.StorageAdapter` | `.get(key)`, `.set(key, val)`, `.remove(key)` | Global |
| `TU.BlockRegistry` | `.exportPalette()`, `.importPalette()`, `.getId()`, `.getName()` | Global |
| Save palette header | `save.blockPalette` | In save payloads |

## Backup
- `part4_phase3_resilience.html` -- snapshot after Phase 3 completion
