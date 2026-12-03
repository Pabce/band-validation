# BAND neutron selection and hit status

The selector follows `BANDReco::storeHits` and `goodNeutronEvent` in
`bandsoft_tools` commit `1749c49d5165a8b66e949607eb3b3176427ed04b`. The C++
source governs discrepancies with Note 2022-003.

## Configuration and processing order

Set engine options within `configuration.services.BAND` in the service YAML
passed to `recon-util -y`. In the standard data AI chain this is
[coatjava/etc/services/data-ai.yaml](https://github.com/Pabce/coatjava/blob/41b4982801d3d71aa608e8529f5e3fcb6d3c0ff4/etc/services/data-ai.yaml).
Add to the existing `services` mapping under `configuration`. For example,
use the following for a separate reprocessing configuration for cooked data:

```yaml
configuration:
  services:
    BAND:
      bandReconstruction: "cpp"
      bandNeutronSelection: "true"
      bandLaserMinHits: "20"
```

Each setting is independent. `bandNeutronSelection` defaults to `false`.
Selection requires `cpp` reconstruction and its [v2 calibration
tables](https://github.com/Pabce/coatjava/blob/41b4982801d3d71aa608e8529f5e3fcb6d3c0ff4/reconstruction/band/src/main/java/org/jlab/rec/band/constants/BandCalibration.java). To enable only the laser override in an
ordinary reconstruction config, add just `bandLaserMinHits`.

The enabled selector runs on events with ordinary reconstructed BAND hits.
It requires one `REC::Event` row with finite `startTime`, as well as the raw
banks and `RUN::config` needed to reconstruct the hits. The numerical
compatibility behavior still accepts the finite `-1000` timing sentinel.
A production policy for unavailable timing remains separate. Laser events,
run-zero metadata and events with no reconstructed hits carry no decision
in `BAND::hits`.

The validated use of the combined engine is cooked-file reprocessing.
In the standard raw-data chain BAND runs before event building. Keep
selection disabled there. The proposed production integration would run
a selection-only pass after EBTB. Rerunning the full BAND engine after EBTB
can replace hit rows already referenced by REC banks. See
[CHAIN_PLACEMENT_PROPOSAL.md](CHAIN_PLACEMENT_PROPOSAL.md).

## Laser classification

Set `bandLaserMinHits: 20` in the BAND engine options to classify events
with **at least 20 reconstructed bar hits** as laser events. This is an
occupancy heuristic. The count includes reconstructed veto hits and is taken
before neutron eligibility and blocking. The option works in both `legacy`
and `cpp` modes. Omit it or set it to `0` to use the existing calibration
threshold (`count > laserCut`). Negative and noninteger values are invalid.

The classification is copied to every reconstructed row. A laser event has
status `1` and its rows go to `BAND::laser`. Other events use `BAND::hits`
with status `0` below the ordinary multiplicity cut, `2` at or above it, or
`3` if a veto hit is present. Laser classification takes precedence over veto.
Laser events skip neutron selection.

## Selection contract

`BandNeutronSelector.select(List<BandHit>, double startTime)` receives the
unrounded calibrated hits. It returns an immutable result and per-hit
diagnostics without mutating or reordering the supplied list.

1. Retain main bars with energy **>= 2 MeVee** and veto bars with energy
   **>= (2.0 / 7.2) * 2.0 MeVee**. Apply these comparisons to doubles, not
   the float `BAND::hits.energy` values. The veto threshold is about 0.556,
   not the rounded 0.5 in the reference comment.
2. Visit eligible hits in increasing `100*sector + 10*layer + component`
   order, reproducing the C++ map. A veto can block but cannot survive as a
   neutron. All eligible hits can block, including hits that are blocked.
3. A normal blocker is at layer +1 with `abs(dy) <= 8 cm`,
   `abs(dx) <= 15 cm`, and `abs(dTOF) <= 3 ns`. The blocker need not be in
   the same sector. A veto blocker ignores x and uses `abs(dTOF) <= 15 ns`.
4. From layer 4 in sector 5, or component 6 of sectors 3 and 4, adjacency
   is layer +2 instead of +1, accounting for the missing fifth layer.
5. Reject zero or more than two surviving main hits. Accept a single
   survivor. Two survivors must be in the same layer and satisfy the same
   8 cm / 15 cm / 3 ns bounds; select the earlier TOF. On an exact tie,
   select the second in detector order. Do not sum their energies.

TOF is computed as double `meanTimeTDC - startTime` before timing
comparisons, matching the C++ operation order. Vertex z does not enter this
helper's decision. No electron PID, neutron beta, fiducial, or final skim
selection is added. Invalid/duplicate physical channels, missing calibrated
energy, and nonfinite quantities are rejected explicitly; undefined C++
behavior for malformed inputs is not a compatibility target.

## HIPO4 encoding

Selection is stored in the existing signed-short `BAND::hits.status`.
When selection is evaluated, the stored value is
`100 + 10 * classification + digit`. The digit is written per hit:

| Digit | Meaning |
| --- | --- |
| 0 | This row was evaluated and not selected |
| 1 | This row is the selected single survivor |
| 2 | This row is the selected member of an accepted pair |

For example, a status-zero event with an accepted pair uses `102` on the
chosen row and `100` on every other row. A rejected event with hits has
digit zero on every row. At most one row has a nonzero selection digit.
An event without a `BAND::hits` row has no place to store an explicit result.

Use `BandHitStatus.classification(status)` for the original classification
and `BandHitStatus.selection(status)` for the selection digit. The latter
returns `-1` for an original, unevaluated status. The prefix distinguishes a
packed code such as `102` from the original status `2`. The event builder's
BAND reader decodes the classification and passes it on to REC responses.
External consumers reading `BAND::hits` directly should decode the
classification before comparing it with an original value.

The bank retains the original hit row order, IDs and PMT links. The hit
energy and timing used for selection remain doubles inside the selector.
The provisional `BAND::neutrons` and `BAND::neutronHits` schemas were
removed. Existing full-diagnostic reference and campaign harnesses are
historical and should be reproduced at their pinned revisions. The new
packed-status harness compares the same frozen data and fixture decisions
with the new representation.

See [BAND status review follow-up](../handover/BAND_STATUS_REVIEW.md) for
the review and validation summary.

The packed-status checks ran in the service-task workspace against retained
run-6363 and data/MC reference streams. See the [review notes](../handover/BAND_STATUS_REVIEW.md)
for the results. The [standalone validation harness](../README.md#pinned-implementations)
in this repository stays on its original coatjava pin for reproduction of
the earlier comparison.
