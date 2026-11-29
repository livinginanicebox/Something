# Orb Fix + Ship Tight Corridor + 2.1/2.2 Physics (2.2091, Geode)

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
GD changed ship physics in 2.2: pre-2.2 (2.1) upside-down and dual ship are heavier (Fix Gravity Bug OFF - bugged gravity), 2.2 fixes it to consistent gravity (Fix Gravity Bug ON). Most pre-2.2 levels still use 2.1 physics via legacy flag; new 2.2 levels use fixed physics. A mod that hardcodes one breaks the other.

Fix v3.2.3-ship-21-22:
- Ghost already mirrors level's `m_fixGravityBug` / `m_enable22Changes` / `m_fixRobotJump` via copyState() - prediction uses the exact same gravity as the real game, so both eras are simulated correctly.
- Documented SHIP_RECOVER finer steps (4/8/12/16/24) cover both: 2.1 heavier fall needs earlier turn (4t), 2.2 light float needs later turn (24t).
- Adaptive horizon: when `legacyShip = !m_fixGravityBug` and upside-down, add +12 ticks (min 240) - heavier 2.1 fall reaches the corridor ceiling/floor faster, so we need to see further past the portal.
- mod.json now explicitly states "supports BOTH 2.1 and 2.2 physics (auto-detects Fix Gravity Bug)" and all ship setting descriptions mention dual-era support.

## Files changed
- src/main.cpp - Buffer ship fields/horizon/intercept/maxDelay + orb checks + 2.1/2.2 adaptive horizon
- mod.json - v3.2.3-ship-21-22, ship-* dual-physics descriptions
- CMakeLists.txt/resources/ - build scaffold

## Compatibility
GD 2.2091, Geode 6.x. Works on both 2.1-physics levels (legacy flag off) and 2.2-physics levels (flag on). No breaking change.
