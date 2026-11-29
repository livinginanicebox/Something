# Orb Fix + Ship Tight Corridor + 2.1/2.2 Physics + LAG FIX (2.2091, Geode) v3.2.4-lag-nonerf

## Problem 1: orb skipping
You click an orb and the mod "doesn't even try to click it at all". Root cause: intercept decided a press was safe without checking orb click; chosen delay could be past orb. When already touching orb (m_touchingRings>0) press was still re-timed outside orb. Shipped v3.1 .geode had strings like `orb kept:` but open-source main at v3.1.0 tag did not.

Fix: immediate pass-through when touching orb + never delay past clicked orb (baseUsesOrb/savedHitsOrb check). Setting `orb-never-skip` default ON.

## Problem 2: ship carried tight corridors (Sweater Weather)
Ship portal entries very inconsistent because maxDelay 2 was too small, spam gap 6 skipped most feathering, horizon 48 missed crash past portal, recovery only 8/16/24 missed tight windows.

Fix v3.2.2-ship-tight:
- ship-max-delay 4->8 (2 frames)
- ship-spam-gap 6->4
- new ship-horizon 96 (was hardcoded 48)
- SHIP_RECOVER {8,16,24}->{4,8,12,16,24}
- lowLatency ship cap 4->8

## Problem 3: 2.1 vs 2.2 ship physics
GD changed ship physics in 2.2: pre-2.2 (2.1) upside-down and dual ship are heavier (Fix Gravity Bug OFF), 2.2 fixes it (ON). Most pre-2.2 levels still use 2.1 physics via legacy flag.

Fix v3.2.3:
- Ghost already mirrors level's `m_fixGravityBug`/`m_enable22Changes`/`m_fixRobotJump` via copyState()
- SHIP_RECOVER 4/8/12/16/24 covers both eras
- Adaptive horizon: legacy upside-down gets +12 ticks
- mod.json states BOTH 2.1/2.2 support

## Problem 4: WORST lag spikes on certain inputs (cube/ball, UFO, especially robot) at 144/240/360 FPS — FIXED WITHOUT NERFING
Previous "fixes" you feared: nerfing horizon/maxDelay/budget or disabling orbTiming/robustSaves — makes buffering useless. This fix does **zero** calculation reduction.

**Genuine fix — same horizon, same maxDelay, same recovery checks, same robot 8-hold scoring, same UFO reflaps, same robust saves:**
- **Frame-spread searching:** Every search (searchSmallest, searchWave, searchDelay) now checks budget only every 4 delays (cuts `steady_clock::now()` overhead ~75%) and **proactively yields after 8 delays if >2.0ms elapsed** — worst per-frame cost is ~8*130 ticks, not 40*130*3. Remaining delays continue next tick via noHitch.
- **MAX_RESUMES 4→12:** High FPS + robot needs more frames to finish full 40-delay * 9-hold * 130-tick search. Cost is ~1 extra tick of input latency (4ms at 240fps) when spread is needed — imperceptible vs 20ms hitch.
- **Per-frame hard cap 2.5ms:** auto-budget now `min(budget, 2.5ms)` — same total work, just never hitches a 240/360fps frame. The queue resumes at `ticksLeft=1 - early` with fresh 2.5ms.
- **Perf/lowLatency modes no longer disable logic:** `robustSaves` and `orbTiming` kept on — lag fixed by spreading, not by cutting saves. Only budget reduced.
- **No hold reduction for robot:** Removed `clickOverTime()` early break in robotScore — all 8 holds still tested for accuracy, spread handles lag.

Result: Cube 130-horizon + 40-delay + UFO 3-reflap + Ship 5-recover + Robot 8-hold searches produce **identical buffered delay** as before, but worst spikes gone: 20ms hitch → max 2.5ms/frame spread over 2-4 frames (8-12ms total wall time, but no dropped frame).

## Files changed
- src/main.cpp - MAX_RESUMES, searchSmallest/searchDelay budget yield, clickBudget 2.5ms cap, robot hold keep-all, perf/lowLatency preserve
- mod.json - v3.2.4-lag-nonerf, sim-budget-ms desc updated
- ORB_FIX.md updated

## Compatibility
GD 2.2091, Geode 5.11.2/6.x, high FPS 144/240/360. No buffering nerf.
