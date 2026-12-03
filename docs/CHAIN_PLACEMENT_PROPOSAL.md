# BAND production chain placement proposal

Status: proposal for Florian, 14 October 2026. No engine, service YAML, bank
schema or default was changed during this investigation. Code references are
to coatjava `bb16902238d802e16d7113556a6990ba37347f5b`.

26 November 2026 update. The current branch writes the selection digit in
`BAND::hits.status`, as described in [the interface](NEUTRON_INTERFACE.md).
This document records the earlier placement proposal. In a future post-EBTB
implementation, only the status field would be updated in `BAND::hits`.
The proposed selection-only service remains unimplemented.

## Recommended arrangement

Keep C++-equivalent BAND hit reconstruction before event building. Add a
separate neutron-selection service immediately after the final time-based
event builder (`EBTB`), while raw BAND banks remain available. That service
must preserve the BAND and REC banks already used/produced by event building.

```text
decoded raw banks
    -> BAND hit reconstruction (cpp; neutron selection disabled)
    -> EBHB / tracking / EBTB
    -> proposed BAND neutron service (selection only)
    -> remaining services / output filtering
```

The diagram shows the proposed chain. The selection-only service is still
to be implemented. The existing opt-in engine supports cooked-file reprocessing.

## Why these positions matter

The checked-in `etc/services/data-ai.yaml` places BAND before EBHB and EBTB.
`EBEngine.java:122` reads `BAND::hits`; `EventBuilder.java:300` converts hits
with status zero into neutral particles. `ScintillatorResponse` records the
source hit index, and `DetectorData.getScintillatorResponseBank` writes it
into `REC::Scintillator.index`. The event builder uses BAND times, energies
and positions as well as row identities. Its neutral creation is not the
C++ blocking/selection algorithm.

Moving all BAND reconstruction after EBTB would remove that input from event
building. Running a second complete BAND engine after EBTB can rewrite hits
under already-built REC quantities and links. Equality of indices alone does
not prove consistency: values and classification must also agree.

The step-5 campaign reconstructed BAND on previously cooked events and used
their stored REC start times. It proves the reported C++/Java parity on those
inputs; it does not prove a complete production chain has self-consistent
new BAND and REC output. A full-chain check remains necessary.

Use the final `REC::Event` emitted by EBTB, not intermediate `RECHB::Event` or
`RECFT::Event`. The production YAML must be checked for any later service that
rewrites timing or particle associations before settling the final position.

## Preserve the numerical contract without choosing a new bank

The selector must receive calibrated `BandHit` doubles. Reading back the
float-valued `BAND::hits` is insufficient near the energy and geometric/time
thresholds; this already has regression coverage (discrepancy N012).

For a first integration, recompute the calibrated double hits inside the
post-EB service from the same raw banks and the same calibration snapshot,
without writing reconstructed BAND banks a second time:

1. Use the existing `HitReader.getCppCandidates` and the calibrated
   `BandHitFinder.findGoodHits(candidates, calibration)` path. Resolve data/MC, period, run, variation and
   timestamp exactly as in the pre-EB pass. Both instances must use a pinned
   identical calibration payload; record its digest in job provenance.
2. Before selecting, verify that detector order, hit/laser classification,
   source indices, row counts and all serialized reconstructed values match
   the retained pre-EB BAND banks at their storage precision. A mismatch is
   an integration/configuration error, not a rejected neutron event. Missing
   banks must be distinguished from a legitimately empty reconstruction.
3. Read the final start-time float once and promote it to double, as the
   reference does. Apply the unchanged double-precision selector.
4. Write the selection digit by updating only `BAND::hits.status` using the
   [current encoding](NEUTRON_INTERFACE.md#hipo4-encoding). Preserve hit row
   order, all other BAND fields and the REC banks.

Recomputation costs an extra BAND reconstruction pass; benchmark it before
production. It avoids introducing a new intermediate bank or unsafe shared
event cache simply to transport doubles. A future optimization could use a
framework-supported event-local context, but its ownership, parallel-worker
isolation and cleanup would need a separate design and test. No static map
keyed by event number is proposed.

The float comparison in step 2 checks the existing output, not the selector's
precision: selection still uses unrounded doubles. Equal rounded banks alone
cannot prove the calibration snapshots are identical, hence the explicit
payload identity requirement. Keep raw banks until this service finishes.

## Missing timing: explicit production policy

The current compatibility implementation requires one `REC::Event` row and
finite `startTime`; it accepts negative finite values. However,
`DetectorHeader.java:13` initializes start time to **-1000**, and
`EBAnalyzer.java:206–241` leaves it unset when trigger timing is unavailable.
This finite sentinel passes the current guard.

The new audit finds 3,821 such events among 29,810 inclusive comparison
records; 139 have reconstructed bars and 101 receive an accepted helper
decision. This is reproducible reference behavior, not evidence of valid
neutron time of flight. The previously excluded 190 records lacked a usable
REC row; they are a separate category. See the readiness report and N018.

Recommended production wrapper policy, subject to review:

| Input condition | Action before calling the selector |
| --- | --- |
| Run-zero metadata | No neutron decision; count metadata. |
| Missing, empty or multiple REC event rows | No evaluated neutron decision; preserve detector/REC data and count the reason. |
| Nonfinite start time | Same treatment, with a distinct diagnostic. |
| Start time exactly -1000 | Treat as unavailable timing; do not call the physics selector. |
| Other finite start time, including negative values | Use the reference operation order; do not invent a generic negative-time cut. |
| Calibration mismatch or reconstructed-bank disagreement | Fail the integration check visibly; never label this a physics rejection. |

On each event, the post-service should clear only the previous selection
marker before reevaluating. Keep the original classification for unevaluated
rows. Evaluated rejections use the hundreds marker and digit zero on all hits.

Keep the strict reference-parity harness unchanged and report production
timing exclusions separately. Do not substitute zero, RF time or FT time for
missing `REC::Event.startTime`. Laser events skip neutron selection in the current encoding.

Do not reuse the complete current `BANDEngine` as the proposed post-service:
it removes reconstructed banks before checking timing. Also,
`ReconstructionEngine.processDataEvent` ignores the boolean returned by
`processDataEventUser`, so returning `false` is not a reliable downstream
event veto. Explicit service diagnostics and integration-error handling are
required.

## Acceptance checks after the design is agreed

- Run a genuine raw-to-REC chain with matching calibrated BAND before EBTB;
  assert preservation of all BAND fields except hit status and byte preservation
  of the REC banks across the post-service.
- Check every selection source link, plus REC BAND-response indices and
  values. Selection must not filter or reorder those source rows.
- Compare selection against the C++ helper using the final start time and
  identical calibration snapshot. Exercise real MC and laser inputs as well
  as data; distinguish hit coverage from physical neutron selection coverage.
- Include missing/empty/multiple timing rows, NaN/infinity, -1000, other
  negative finite times, metadata, empty hits, and all threshold fixtures.
- Test run/data-MC/calibration transitions, deliberate snapshot mismatch,
  missing raw banks, repeated processing, disabled selection and concurrent
  workers. Report skipped, rejected and accepted counts separately.
- Benchmark the extra reconstruction cost. Confirm raw-bank retention and
  output schema configuration in the exact production YAML.

Electron PID and QADB selection remain analysis choices outside this detector
service. Neither a successful port nor a new detector service authorizes a
different QA mask.

## Questions to take to Florian

1. Is the split pre-EB reconstruction / post-EBTB selection arrangement with
   initial stateless recomputation acceptable?
2. Can production explicitly mark the -1000 start-time sentinel as
   unevaluated, while preserving reference behavior in compatibility tests?
3. How should the production chain surface the reason for unavailable timing?
4. Which CCDB assignments/snapshots should both passes share, including MC
   run 11 and standalone calibration-run translation?
