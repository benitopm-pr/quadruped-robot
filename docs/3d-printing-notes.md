# 3D Printing Notes

Printer: Creality Ender-3 V3 SE, 0.4mm nozzle
Slicer: Creality Print

Troubleshooting log, organized by symptom. Each entry: what happened,
what caused it, what fixed it (or what's still being tested).

---

## Filament balling up at nozzle during print start
**Symptom:** filament builds into a ball at the nozzle tip almost
immediately after print start.
**Cause:** [not fully confirmed — several candidates tested]
**Ruled out:** Z-offset (paper-tested correct), nozzle temp (210°C,
normal), nozzle cleanliness, first-layer-height mismatch (fixed, issue persisted).
**Resolution:** issue resolved after resetting to a clean system
profile and reintroducing changes one at a time. Bed temperature
raised from 50°C to 65°C for the first layer and 60°C for other
layers, nozzle temperature raised to 220°C, no cooling for the first
2 layers, first layer speed changed from 60mm/s to 15mm/s, and first
layer infill changed from 80mm/s to 60mm/s.

## Stringing at shape start/end points
**Symptom:** filament hangs when the nozzle finishes one shape
and travels to start another.
**Checked:** retraction settings (Length 1.2mm, Speed 40mm/s, Z-hop
0.2mm) — look reasonable, not the likely cause.
**Testing:** increasing retraction length to 1.5mm.
**Status:** in progress.