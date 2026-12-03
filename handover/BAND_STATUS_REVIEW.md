# BAND reconstruction follow-up

26 November 2026 · Review notes for Florian

## The existing hit bank carries the neutron decision

Following your suggestion, we store the neutron choice in the last digit of
`BAND::hits.status`. For an evaluated event, the stored short is
`100 + 10 * originalStatus + digit`. Use digit `1` on the selected single
survivor, `2` on the selected member of an accepted pair, and `0` on every
other hit. For example, a pair with original status zero gives `102` on the
selected row and `100` on the other. A rejected event with hits has all zero
digits.

The hundreds marker distinguishes evaluated rows from the original values
`0–3`. Existing files and unevaluated events retain those original values.
`BandHitStatus` decodes both forms. The event builder uses the original
classification for neutral creation and REC. Direct readers of
`BAND::hits.status` should also decode it before applying a classification cut.

We removed the two provisional schemas, `BAND::neutrons` and
`BAND::neutronHits`. The hit rows, numbers and PMT links are preserved. An
empty event has no row for a decision. The selector still uses doubles and
the same blocking algorithm. The combined engine is intended for cooked
input with `REC::Event.startTime`. It retains the finite `-1000` compatibility
behavior. A selection-only pass after EBTB remains the production proposal.

## Laser events and code cleanup

In the YAML passed to `recon-util -y`, add the following under the existing
`configuration.services` block. For the standard data AI chain, start with
a copy of `coatjava/etc/services/data-ai.yaml`.

```yaml
configuration:
  services:
    BAND:
      bandLaserMinHits: "20"
```

This classifies events with at least 20 reconstructed bars, including veto
hits, as laser events in either reconstruction mode. The rows go to
`BAND::laser` with status `1` and skip neutron selection. Omit the option
to use the calibration threshold.

The branch also includes the earlier review refactor. `BandIdentifiers`
centralizes the detector keys, and `BandHitFinder` now contains both the legacy
and calibrated reconstruction entry points. The added comments explain
detector ordering and PMT links, the layer-5 geometry exception, and how the
selector breaks exact timing ties.

## Validation on JLab ifarm

Both Maven modules built successfully on ifarm. All 21 reconstruction
contracts passed. The packing tests covered single survivors, accepted and
rejected pairs, the timing guard, old status codes, and reading the codes
back through HIPO and the event-builder response reader. The laser checks
covered 19, 20 and 21 hits and the default 100/101 boundary.

The 10,000-record run-6363 replay matched every saved decision for the 286
events with ordinary hit rows (206 accepted). The 46 data and MC boundary
records also matched. The replays checked original classification, hit
values, row order and PMT links. The raw-to-REC production chain was outside
this validation.

Implementation details are in [the BAND interface notes](../docs/NEUTRON_INTERFACE.md).
Coatjava commit [41b498280](https://github.com/Pabce/coatjava/commit/41b4982801d3d71aa608e8529f5e3fcb6d3c0ff4) on `band-cpp-reconstruction-v2`.
