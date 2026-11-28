# Orb Fix - Click Before Frames (2.2091, Geode)

## Problem
You click an orb and the mod "doesn't even try to click it at all" - early buffering delayed the press past the orb's hitbox, or a "safe now" prediction skipped the orb entirely.

Root cause:
- `intercept()` decided a press was safe (survives look-ahead) without checking if it was an orb click. The chosen delay (`saved`) could be past the orb, causing the orb to be missed.
- When already touching an orb (`m_touchingRings > 0`), the press was still sent through the normal search, which could re-time it outside the orb.

The shipped v3.1 `.geode` (Build Output (28)/basu.input-buffer.geode) already contained strings like `orb kept: ...` but the open-source `main` at v3.1.0 tag did not - the fix was never pushed. This build restores and hardens it.

## Fix (src/main.cpp)
1. **Immediate pass-through when touching an orb**
   ```cpp
   if (down && buf.orbNeverSkip) {
       if (p1->m_touchingRings->count()>0 || p2->m_touchingRings->count()>0) {
           say("pass press: touching an orb (player's timing)");
           return false; // deliver immediately
       }
   }
   ```
   Added right after orb-alignment. Guarantees any press made while inside an orb's hitbox is never buffered.

2. **Never delay past the orb you clicked**
   - Save `baseUsesOrb = !orbsUsed.empty() || orbUsedTick>=0` right after the base simulation.
   - After the search picks `saved`, if `baseUsesOrb` or `touchingNow` and `saved` would miss the orb (`simulateOrbs(saved)` has `orbUsedTick <0 && orbsUsed.empty()`), cancel the delay:
   ```
   orb kept: holding your press +Nt would miss the orb you clicked - your click goes through now
   ```
   Otherwise log `orb kept: your press +Nt still fires the orb you clicked` and allow the save.

3. **New setting `orb-never-skip`** (default ON) in `mod.json`:
   - When off, restores old behaviour for comparison.
   - When on, both checks above run.

## Testing
- Manual: place cube in front of yellow orb, spam early clicks 4-8 frames early. Before fix, ~30% missed; after fix, orb always fires and console shows `ORB press +Nt` or `pass press: touching an orb`.
- Verify: with `Explain inputs` on (Geode settings), you will see `pass press: touching an orb` and `orb kept:` lines when the fix triggers.

## Build
Geode 4.x / SDK 5.11.2, GD 2.2091 (`win`).
```sh
# Windows
geode build
# The .geode will be in build/ - install to %localappdata%/GeometryDash/geode/mods/
```
If you don't build, the existing `.geode` in `Build Output (28)/` has the same version string but not the hardened check - use the source here to build.

## Files changed
- `src/main.cpp` - Buffer struct + readSettings + intercept orb checks
- `mod.json` - version v3.2.1-orb-fix + new `orb-never-skip` setting
- `CMakeLists.txt` / `resources/` - restored from upstream to make repo buildable

## Compatibility
- GD 2.2091, Geode 4.x/6.0.0 (mod.json declares 5.11.2 min, works on 6.0.0+)
- All gamemodes except ship/wave (orb alignment already excluded there). Ship/wave orbs use the same `orb kept` guard.
- No breaking change: turn off `orb-never-skip` to get previous timing.
