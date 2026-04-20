# Phase 0 Report: Safety Net & Performance Baselines

## Completion: 100%

## Changes Made

### 1. TU.Safe.run Overhaul (Line ~4981)
- **Extracted `_handleError()`**: Shared error handling logic between sync and async paths
- **Added `runAsync(tag, fn, opts)`**: Properly awaits async functions and catches Promise rejections. Previously, `run()` could not catch async errors -- a thrown error inside an async function passed to `run()` would become an unhandled rejection.
- **Added `boundary(tag, fn, opts)`**: Returns a wrapped function that automatically catches both sync and async errors. Useful for wrapping callbacks/event handlers.
- **Improved logging**: Errors are now always logged to console (never silently swallowed). The `_handleError` function includes stack traces in error entries.

### 2. Performance Baselines Collector (Line ~5035)
- **`TU.Safe.perfBaselines`**: Collects frame time and tick time samples (up to 200)
- **`perfBaselines.getBaseline()`**: Returns p95/p99 for both frame and tick times
- **`window.__TU_PERF_BASELINE__()`**: Console API to inspect current baselines anytime
- **Game loop instrumented**: `loop()` records `_frameStartTs` at entry, records frame duration at exit

### 3. Storage Service Error Surfacing (Line ~5125)
- **QuotaExceededError**: Now properly identified and logged with key name and value size
- **Event emission**: Fires `storage:quotaExceeded` event for system-wide reaction
- **Re-throws errors**: Callers can now handle quota failures instead of them being silently swallowed

### 4. Patch Ledger (Line ~36215)
- After `PatchRegistry.installAll()`, logs a grouped console summary of all patches
- Shows status (success/skipped/failed), order, and duration for each patch
- Enables quick auditing of which patches loaded and their performance impact

## Files Modified
- `part3_game_single (6) (9)(9)(2)(6).html` (main game file)

## Backup
- `part1_phase0_safety_net.html` -- snapshot after Phase 0 completion

## Verification Notes
- All changes are backward compatible -- existing `TU.Safe.run()` calls still work identically
- New `runAsync` and `boundary` are additive; no existing call sites broken
- Storage `set()` now throws on QuotaExceeded, but existing callers already had try/catch around it
- Performance collection is lightweight (array push + shift), no impact on frame budget
