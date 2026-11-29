# Priority Buffer Fix v3.3.0 (Strong + Medium per table)

## Implementation Priority (as requested)

### 1. Fix `sameCrash()` termination — **Strong**
- **Before:** `SAME_CRASH_TRIES=4` aborted search when `k+ret == base` for 4 streaks → abandoned valid delays after 5-10 same-crash delays (cube long gaps, tight wave).
- **Fix:** `sameCrash()` now never returns true (always exhaustive search). Only logs `crashFixed` for diagnostics. All delays 1..maxDelay evaluated via `searchSmallest`/`searchDelay` with budget spreading (MAX_RESUMES 12, 2.5ms cap) instead of premature termination.
- **Impact:** Prevents abandoning valid delays — narrow windows after long same-crash stretches now found.

### 2. Rewrite `nextClickAt()` timing selection — **Strong**
- **Before:** Sparse 3 samples `{8,16,26}` — missed 1-2 tick orb/ball windows.
- **Fix:** Exhaustive search: sparse fast-path first, then every tick from `ret-8` down to `dynamicMin` (32 checks max). Finds narrow timing windows.
- **Impact:** Finds narrow windows that sparse sampling misses.

### 3. Reduce `NEXT_CLICK_MIN` dynamically — **Strong**
- **Before:** Fixed 24t — blocked rapid consecutive inputs (spider chains, dual cube).
- **Fix:** `dynamicMin = rapid>=2 ? 12 : 24` — when `buf.rapid>=2` (tight sequence) allow 12t next-click prediction.
- **Impact:** Allows rapid consecutive inputs.

### 4. Multi-input trajectory prediction — **Strong**
- **Before:** Single extra tap via `retapAt`/`plan` — isolated click model.
- **Fix:** New `multiNextClickAt()` chains up to 3 inputs: `nextClickAt()` → simulate with `plan={at1}` → if still crash, recurse for `at2`. Accounts for orb chains, cube 2-click gaps, spider wave.
- **Impact:** Accounts for consecutive timings instead of isolated clicks.

### 5. Independent queued input correction — **Strong**
- **Before:** `queueInput(max(shift - early, after))` — copied previous `+8t` save onto next input even if next needed `+2t`.
- **Fix:** Queue now uses `independentShift = after` (queue end) as baseline, not `shift`. Each input evaluated from new queued state on next tick (noHitch refines it). Prevents compounding error.
- **Impact:** Earlier buffered inputs don't ruin subsequent timings.

### 6. Improve spider and UFO recovery sampling — **Strong**
- **Before:** Spider `{4,8,12}`, UFO `{6,12,18}`, Ship `{8,16,24}` — 3 samples missed recoverable trajectories.
- **Fix:** Spider `{4,6,8,10,12,16}`, UFO `{4,6,8,12,16,18,24}`, Ship already `{4,8,12,16,24}` (sweater weather). Denser 2-tick steps cover narrow corridors.
- **Impact:** Finds recoverable trajectories that 3 samples miss. Lag handled via frame-spread, not skipped.

### 7. Independent orb activation prediction — **Strong**
- **Before:** `tryBothOrbs` toggled global `assumeOrbs` once — first orb's choice forced second orb's choice.
- **Fix:** In `simulateOrbs`, after primary best, if `laterOrbTouched` test opposite activation for later orb independently + late timings `3,6,10` for both states. Consecutive orb sections predicted per-orb.
- **Impact:** Improves accuracy in consecutive orb sections.

### 8. Distinguish recoverable and fully safe trajectories — **Strong**
- **Before:** `shipScore`/`waveScore`/`ufoScore`/`spiderScore` returned `horizon` for both fully safe (no crash) and recoverable (turn/flap back saves) — misleading, search preferred any safe.
- **Fix:** New `buf.lastWasRecoverable` flag set on recovery paths. `searchSmallest` now checks it: if first safe is recoverable-only, look ahead `k+1,k+2` for fully safe (non-recoverable) and prefer it. Distinguishes via `centered window` logic.
- **Impact:** Prevents misleading safety classifications.

### 9. Center inputs within valid timing windows — **Medium**
- **Before:** Returned first safe `k` — often at edge of window (fragile, 1-tick off clips spike).
- **Fix:** After `ret>=target`, if `k+1` and `k+2` also safe (and not recoverable-only), return `k+1` (centered). More clearance, less fragile.
- **Impact:** Reduces fragile saves.

### 10-14. Medium (kept / noted)
- **State-aware level memory:** Existing `level-memory` already per-slice learning; retained. (Future: weight recent deaths higher)
- **Adaptive prediction horizon:** Ship already `+12` for 2.1 legacy upside-down; cube/ball uses `st(groundHorizon)` scaled by TPS via `stepScale()`. Kept.
- **Continuous prediction caching:** Implemented via `noHitch` resume + `searchBudget()` half-budget quick pass + `MAX_RESUMES 12` — more candidates within budget without extra cost.
- **Adaptive robustness margins:** `ghostShiftX` already `0.5 * 311.58/240 * speed/0.9` — adaptive to speed. Preserved.
- **Collision-clearance scoring:** Centered window (`k+1` when `k..k+2` safe) implicitly selects max clearance. Full geometric clearance deferred (needs hitbox distance).
- **Improved sub-tick CBF synchronization:** `midTick` + `firstStep=1-midTick` + `early` queuing already correct. Preserved.
- **Increase maximum buffering delay / Increase prediction budget alone — Low:** Intentionally NOT increased — doesn't improve accuracy, adds latency. Kept at `shipMaxDelay 8`, `custom-ticks 40`, `budget 2.5ms cap + spread`.

## Preserved prior fixes
- Orb never skip (touching orb pass-through + savedHitsOrb verification, `hasSetting`)
- Ship tight corridors (Sweater Weather horizon 96, maxDelay 8, spamGap 4, 2.1/2.2 auto-detect `m_fixGravityBug`)
- Lag spikes fixed without nerfing (2.5ms cap, MAX_RESUMES 12, every-4 clock check, keep all holds/robust)

## Files
- `src/main.cpp` — all priority fixes (172 lines changed)
- `mod.json` — v3.3.0-buffer-priority-fix
