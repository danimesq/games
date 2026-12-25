# Redox ARMv7 games porting notes

This document tracks validation of the Redox games collection on ARMv7-A /
AArch32, initially targeting the Allwinner H3 / Cortex-A7 Orange Pi One.

## Project scope

The applications in this repository are userspace games for Redox. Their
portability depends on the libraries and services they use, especially the
Orbital graphics and input stack, rather than on the game rules themselves.

## Porting and validation checklist

- Build each game for the Redox ARMv7 target and review dependencies for
  architecture-specific code and pointer-width assumptions.
- Validate OrbClient drawing, input events, window updates, and font/resource
  lookup in an ARMv7 Orbital session.
- Exercise keyboard controls, focus changes, redraws, and application exit for
  every packaged game.
- Check memory use and responsiveness on the Cortex-A7 target, not only on a
  desktop host or a faster QEMU host configuration.
- Mark a game as available in the ARMv7 package set only after its target build
  and runtime checks pass.

## Status

**Not yet validated as an ARMv7 game collection.** A game that builds on a host
platform or uses architecture-neutral game logic is not automatically ready
for the Redox AArch32 desktop.
