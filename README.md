# spice-simulation

Auto-generate and run SPICE (ngspice, LTspice or Xyce) simulations for subcircuits found by the KiCad analyzer: RC/LC filters, dividers, opamp stages, crystal load; pass/warn/fail report. Use on "simulate my circuit", "check my filter cutoff", "does this divider give the right voltage".

Part of [agent-skills](https://github.com/alinvarat/agent-skills). Install: copy or symlink this folder into `~/.claude/skills/spice-simulation`. The three skills kicad-analyzer, emc-precompliance and spice-simulation expect to sit side by side in the same skills folder.

Based on [aklofas/kicad-happy](https://github.com/aklofas/kicad-happy) by Andrew Klofas (MIT). See `references/NOTICE.md`.
