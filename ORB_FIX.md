# Orb Fix + Ship Tight Corridor (2.2091, Geode)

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

## Files changed
- src/main.cpp - Buffer ship fields/horizon/intercept/maxDelay + orb checks
- mod.json - v3.2.2-ship-tight, ship-* defaults, new ship-horizon

## Compatibility
GD 2.2091, Geode 6.x. No breaking change.
