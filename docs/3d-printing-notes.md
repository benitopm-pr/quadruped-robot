# 3D Printing Notes

Printer: Creality Ender-3 V3 SE, 0.4mm nozzle
Slicer: Creality Print

Troubleshooting log, organized by symptom. Each entry: what happened,
what caused it, what fixed it (or what's still being tested).

---

## Filament balling up at nozzle during brim/print start
**Symptom:** filament builds into a ball at the nozzle tip almost
immediately after print start, forming during the brim.
**Cause:** [not fully confirmed — several candidates tested]
**Ruled out:** Z-offset (paper-tested correct), nozzle temp (210°C,
normal), nozzle cleanliness, elephant foot compensation (was 0),
first-layer-height mismatch (fixed, issue persisted), line width vs
nozzle ratio (normal 15% convention)
**Resolution:** issue resolved after resetting to a clean system
profile and reintroducing changes one at a time — root cause not
definitively isolated

## Holes printing undersized / not round
**Symptom:** small circular holes (~5mm) print undersized and
slightly faceted/irregular
**Cause:** [investigating — likely hole compensation + resolution]
**Fix:** X-Y hole compensation set to -0.1mm (not yet fully
calibrated with a measured test)

## Stringing at shape start/end points
**Symptom:** filament hangs/strings when nozzle finishes one shape
and travels to start another
**Checked:** retraction settings (Length 1.2mm, Speed 40mm/s, Z-hop
0.2mm) — look reasonable, not the likely cause
**Testing:** lowering nozzle temp from 220°C to 205-210°C
**Status:** in progress