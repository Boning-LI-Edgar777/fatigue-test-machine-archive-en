# On-machine verification protocol

Use this protocol after assembly, component replacement or configuration changes. All physical results are pending. Copy the [blank worksheets](records.md) into the run directory and add rows as needed. Section letters correspond to worksheet IDs.

## Conditions and release sequence

Complete sheet 0 first. Record each stage authorization on J. The laboratory lead must sign off the conditions, limits and decision rules using the as-built drawings, equipment manuals, calibration certificates, risk assessment and measurement requirements. Give units, source and revision for every limit. No rated load has been established. The catalog range, 200 N conversion scale and historical 45 mm stroke are not operating permissions.

| Stage | Objective | Before proceeding |
|---|---|---|
| A | Structure, isolation, guards and signals | Mechanical and electrical sign-off for independent control checks |
| B | Startup, cancellation, limits, protections and reset with drive power isolated | Independent stop path checked, control functions verified, unloaded motion approved separately |
| C and D | Wired stops first, then travel, endpoints and counting | Controlled motion and adequate stopping clearance under the tested conditions |
| E | Timing, data and exports from C and D | Each run can be reconstructed from original records |
| F | Optional wireless loss and recovery | Wireless operation requires a separate pass |
| G | Static force calibration over a separately authorized range | Measurement requirements met and loading separately approved |
| H and I | Grip alignment, slip and independent specimens | Pass H before I. Report machine acceptance and material outcomes separately. Perform G4 after H if claiming dynamic accuracy. |

**Stop conditions.** Unexpected direction or startup, failed limits or stopping, grip release, cracks, signal saturation or unusual heating require the local emergency procedure and isolation of relevant energy. Keep out of the hazard area until motion has ceased, residual tension is released and isolation is verified. Never troubleshoot under load, bypass safeguards or establish travel by hitting hard stops. Preserve the event time, state and original files. Assign a new run ID after corrective work and repeat affected checks. General references include OSHA guidance on [machine guarding](https://www.osha.gov/etools/machine-guarding/introduction/general-requirements) and [hazardous energy](https://www.osha.gov/control-hazardous-energy).

**Decision rules.** Specify points, repetitions, observation windows, smallest detectable changes and uncertainty rules in advance. Verify instrument range, resolution and synchronization. Retain individual results and worst cases. Missing limits, inadequate evidence or inadequate measurement capability give an indeterminate result and cannot authorize the next stage. Leave unsafe checks unperformed. Identify unused options as not applicable with reasons.

Apply a common observable time marker to all channels. Compare offsets at the beginning and end, including drift. For video, use actual frame timestamps and identify trigger and rest frames. Do not report a precise delay if the resolution cannot resolve event order.

## A. Assembly, isolation and versions

**Equipment.** Calipers, square, verified electrical test instruments, camera, as-built wiring diagram, nameplates and manuals. Cross-check [assembly](../assembly.md) and [final hashes](final-components.csv).

1. Isolate, de-energize and unload. Identify base, upright, support, stage, grips and cell. Check print batches, hole spacing, joints, alignment, mechanical boundaries and guards. Use approved drawings for tightening requirements.
2. Qualified personnel check supplies, protective grounding, terminal protection, isolators, independent emergency stop path and reset against the actual circuit. Verify signal levels and polarity. Record permission on J before powering controls separately. Keep drive energy isolated.
3. Record board, driver mode, microsteps, current setting and UI build. Save complete `VERSION` and `GET` responses and compare with intended settings. Stop if A0 range, signal reference or switch polarity is inconsistent.

**Decision.** Require physical evidence for critical interfaces, no visible cracking or loose load-path joints, and signed guarding, isolation and reset checks. Confirm the working range of unidentified structural parts. D2 is a control output only.

## B. Startup, stopping and protective logic

**Equipment.** Voltage-compatible isolated recorder or logic analyzer, serial monitor and approved end-switch and force simulators. Keep drive power isolated. If suitable simulation is unavailable, record “not performed”. Do not break specimens, jam the stage or disconnect a running switch to simulate faults.

1. Record standby. Synchronize start requests, D9/D8, D2, D5/D6, serial replies and simulated input. Check polarity against the [interfaces](interfaces.md).
2. For each case record a normal control first. Change one condition at a time. Verify initial state and readback before each trial, then stop retention and reset afterward. Save full pre- and post-trigger waveforms and any unexpected commands.
3. Record stimulus, prediction, observed events, output order and recovery. The following expectations apply to [S11](../evidence.md) v5.56 only. Review the actual logic for any other revision.

| Case | Procedure | Expected evidence |
|---|---|---|
| Cancel during preparation | Test ordinary stop and UI emergency stop separately, then physical stop and reset. Retain an uninterrupted startup control. | No new start pulse after cancellation takes effect. Releasing the stop, resetting and restoring power must not start motion automatically. |
| Ends and counting | Simulate home active, departure, far activation and home return. Compare sustained home activation and incomplete sequences. | Distinguish activation edges from held levels. Record any departure-based fallback separately from actual travel. |
| Overforce | Compare a simulated signal below `maxf` with one reaching it. Record filtered value and duration. | Check `overforce` and stop output after `currentForce ≥ maxf` meets `OVF_CONFIRM_MS` (10 ms). This is software confirmation time only. |
| No completed cycle | With `nocycle` enabled, compare regular updates against cessation. Record the last update and preceding period. | Check `noload` after elapsed time exceeds `max(nocycle, 3 × lastPeriodMs)`. Departure pulses can refresh `lastCycleDone`, so the last switch event alone is insufficient. |
| Mean-force drop | Establish two valid reference cycles. Compare unchanged and reduced mean waveforms. Record peaks, means, `minf` and `ratio`. | If current peak and the mean of the two prior means reach `minf`, check `breakref` and `broken` when the new mean falls below that reference times `ratio`. |
| Peak-window drop | Enable `breakon`, establish the reference, then compare normal, single low and consecutive low windows. | With at least two peak records and a positive-peak average reaching `minf`, `updateBreakMonitor` compares against that average times `ratio`. Check `breakpeak` and `broken` after two consecutive low windows. Check whether the mean branch acted first. |

S11 lines 638–639 define the peak window as 70% of the preceding period, truncated to integer milliseconds, with a 400 ms minimum and 2,000 ms when no period is available. These values explain firmware timing. They do not set acceptance limits.

**Decision.** Require no false triggers in controls and the approved cause, outputs and reset behavior in each challenge. If another branch acts first or the necessary internal reference is unknown, mark that case indeterminate. Simulation establishes logic only. Restore physical wiring under isolation and repeat A before motion.

## C. Wired unloaded stopping and reset

**Equipment.** Synchronized trigger, drive state and position recorder, or high-speed video with scale, timestamps and trigger indication. Record resolution, frame rate, clock uncertainty and scale position. Observe from outside the guarded zone.

1. Verify the independent stop before motion. In the approved lowest-risk unloaded condition, away from mechanical boundaries, confirm direction and controlled stopping before increasing travel.
2. Test normal stop, UI emergency stop, physical emergency stop, each end switch and target count separately. Cover both directions and approved speeds. Record initial position and actual speed from displacement divided by time in the specified pre-trigger window. Record the window, stop type and reset state. For a normal reversal, log the furthest position and reversal time separately from stopping.
3. Use a common timebase. Define `t0` at the selected trigger, `t1` at drive state change and `t2` at the beginning of the first interval meeting the specified stationary band for its full hold duration. Record trigger position `x0` and the furthest point along the original direction `x_extreme`. For a normal stop that completes a trip, also note acknowledgment and return home.
4. Control response is `t1 − t0`, total stopping time `t2 − t0` and forward excursion `abs(x_extreme − x0)`. Use the extreme before rest, not the rebounded final position. Report maxima by direction, speed and trigger. Check for motion after reset.

**Decision.** Compare each case against its approved time, distance and clearance. Confirm the physical interruption path independently. Serial or UI status alone leaves mechanical time and distance indeterminate.

## D. Travel, repeatability and independent counts

**Equipment.** Independent displacement sensor or calibrated image scale, synchronized switch capture and independent video or counter.

1. Fix an origin on the base. Positive runs from home toward the far end. Record permissible boundaries without striking them.
2. For each wired unloaded traversal measure trigger coordinates `xH` and `xF`, extremes `xmin` and `xmax`, event order and board counts before and after.
3. Compute trigger span `xF − xH` and actual travel `xmax − xmin`. With the lower coordinate on the left, margins are `xmin − left boundary` and `right boundary − xmax`. For the same approach direction and speed, calculate each endpoint's range as maximum minus minimum.
4. Independently count complete home departure, far arrival and home return sequences. On matched intervals subtract observed complete trips from the board count increase. Separate initially active home, incomplete trips and resets. Check final position at target.

**Decision.** Verify no interference and compare travel, endpoint ranges, minimum clearance and count discrepancy with sheet 0. Trace jumps and reversals event by event. Do not infer displacement from counts alone.

## E. Continuous recording and export

**Equipment.** Independent timer or video, isolated serial capture and storage. Use clear intervals from C and D plus an unloaded recording of the approved duration, exported as planned for the experiment.

1. Mark common start and end events on the board and reference. Record configured rate, acquisition and motion boundaries, pauses, saves, disconnects and reconnects. Check ordinary saving first. Check reconnection only with drive isolated or motion already stopped.
2. Preserve originals read-only. Select time fields according to [data review](data-review.md). Retain order, splitting at time or count decreases. Identify duplicate rows, jumps, idle intervals and file overlap. Compare rows, metadata, cycles and independent counts. Keep repeated labels in separate continuous groups.
3. On a continuous interval without pauses, calculate `(valid rows − 1) / elapsed seconds between first and last row` in Hz. Record largest gap and location. Timing error is device duration minus reference duration for the same events. Omit rates for fewer than two rows or nonpositive duration.
4. For `M > 0` independently observed transmitted frames and `m` unique matches, unmatched fraction is `(M − m) / M`. Record duplicates separately. Without reliable unique matching report only gaps and row differences. Recalculate maximum `force_N`, maximum `cycle_peak_N` and the final group's maximum separately.

**Decision.** Compare timing, completeness and counts with approved requirements. Mark unresolved overlap, missing sections and reused IDs. Configured frequency times duration does not establish missing frames.

## F. HC-12 interruption and recovery, if installed

**Equipment.** The C recorder, independent device-side serial monitor and approved means to interrupt communication. Check logic under isolation first. Require wired unloaded approval and independent stopping before an unloaded wireless trial.

1. Record module IDs, settings, distance and obstructions. Save comparable wired and uninterrupted wireless runs. Confirm a positive `hbtmo` readback, running state and valid heartbeat at the device.
2. Interrupt communication only at the designated instant. Preserve board power and independent stopping. Record the last valid heartbeat, interruption, local `#EVENT linklost stop`, drive status and actual rest. Apply the emergency procedure if the approved intervention condition is reached.
3. Restore the link after confirming rest and safety. Check for unintended restart, reread settings and reconcile logs as in E. Compute heartbeat-to-event and interruption-to-rest separately. Use C for maximum excursion.

**Decision.** Require normal operation without spurious stopping, approved loss response time and distance, and no automatic restart. A zero timeout, unconfirmed heartbeat or nonrunning state invalidates the challenge. Use local evidence because the PC may miss the event.

## G. Static force calibration, repeatability and drift

**Equipment.** In-calibration reference force instrument and readout, suitable adapters, independent controlled loading fixture, thermometer and synchronized recorder. Check direction, range, corrections and uncertainty on the certificate. Suspend loading without documented structural capacity.

1. Align the reference and test chain in series in the approved fixture. Check eccentricity, retention and guarding. Warm up and zero following instrument instructions. Preserve readings before and after zeroing, environmental conditions and stabilized initial zero `Z0`.
2. Prespecify targets, load sequence, stability rule, reading windows, repetitions and post-unload delay. Load and unload in steps. Record paired readings in identical stable windows and apply certificate corrections. Return to zero every round without re-zeroing between rounds. Start a new series after adjustment.
3. At zero load, record indication and temperature at planned times. Record raw ADC counts only if available. Never reconstruct counts from clipped force. Negative drift may be hidden. Without independent raw signals report visible indication drift only.
4. Preserve the paired readings on G. Compute arithmetic means within each window. Evaluate each point, direction and round separately in N.

| Quantity | Calculation |
|---|---|
| Indication error | `e = test mean − corrected reference mean`. Report each error and the maximum absolute error. |
| Repeatability | Range of errors across rounds at the same reference point and direction. One round is insufficient. |
| Loading/unloading difference | Within each round at matched force, `e_loading − e_unloading`. Report maximum absolute difference. Apply the predefined matching rule or leave unmatched points uncalculated. |
| Return to zero and drift | Final unloaded zero minus that round's starting zero. Drift at each observation is indication minus `Z0`. Record duration and maximum absolute change. |

**Decision.** Compare all quantities over the intended interval. Document contributions from the reference standard, resolution, repeated readings, alignment and environment. Evaluate uncertainty by the approved laboratory method and apply sheet 0. Give the coverage factor and rationale for expanded uncertainty. See [NIST TN 1297, section 5](https://www.nist.gov/pml/nist-technical-note-1297/nist-tn-1297-5-combined-standard-uncertainty). Preserve pre- and post-adjustment records and use independent verification points. Static conclusions apply only to tested directions, ranges and configurations.

### G4. Dynamic force comparison when reporting dynamic accuracy

Perform after G and H pass and separate dynamic load approval. Verify reference bandwidth, acquisition rate, calibration coverage, filters and mounting for the planned waveform. If dynamic response is unknown, report indications only.

1. Keep channels coaxial and synchronized on an approved comparison fixture. Record sampling rates, filtering, offsets and peak extraction rules for every reported load and frequency combination.
2. Use the same complete physical cycles from D for both channels. Extract maxima and minima and compute amplitude `(maximum − minimum) / 2`. Subtract reference from test for peak, trough and amplitude errors. Report peak timing differences.
3. Compare maximum absolute errors by condition against approved dynamic and timing tolerances. Preserve clipped, undersampled or unmatched cycles and state their effects. Do not extrapolate beyond tested waveforms or frequencies.

## H. Alignment, slip and deformation

**Equipment.** Dimensional instruments, independent displacement gauge or fixed calibrated camera, nondamaging markers and an approved trial strip. Record material, orientation, dimensions, grip length, fastening and print batch. Use separate grip-body markers for deflection.

1. Under isolation with no residual load install the strip. Measure jaw offset relative to the loading axis in two orthogonal directions. Pair a jaw and adjacent specimen marker at each end. Add independent gauge marks. Use a fixed camera and coplanar scale.
2. Photograph the approved initial condition. Apply the approved sequence of increments, holds or traversals and return to the same initial condition. Read from outside the guard. Record both ends, gauge length, grip deflection and image times. Stop for increasing slip, loosening, cracking or excessive deformation.
3. At each end subtract the initial specimen-minus-jaw coordinate difference from its current value. Report maximum absolute motion and residual after unloading. Nearby stretching can contribute, so call it relative motion if slip cannot be isolated. Residual grip deformation is final unloaded minus initial position at the same datum.

**Decision.** Compare both offsets, end motions and permanent deformation with approved limits and inspect for damage. Focus, visibility and resolution must support any claim of no detectable slip. Limit conclusions to the tested configuration and material.

## I. Independent specimens and failure criteria

**Equipment.** Verified rig, soft-material dimensional instruments, calibrated imaging or extensometer and environmental logger. Confirm crack resolution before using a length threshold.

1. Prespecify batches, preparation, conditioning, orientation, grouping, independent sample size and justification. Define controlled variable, bounds, waveform, frequency, holds, observation interval, maximum count, pauses and restart rules. Assign each specimen an ID. A resumed specimen gets a new run ID and retains prior history.
2. At prescribed initial load measure `L0`, width, thickness and starter notch and photograph with scale. Recheck the main endpoint on I1, such as reaching a defined crack length or complete separation. Specify handling of grip failures, slip, machine faults and manual termination separately.
3. Mount as in H. Complete G4 first for claims of dynamic accuracy. Synchronize imaging, counting and sampling. At scheduled inspections record damage location, last confirmed count below threshold `N−`, first confirmed count meeting it `N+` and image ID. Preserve the stop cause, actual count, last verified condition and files.
4. With independent gauge measurements calculate engineering strain `(L − L0) / L0`. Divide independently verified complete cycles by active duration over the same interval for frequency. Extract peaks and troughs by complete traversals. Separate partial groups, pauses and reconnects. Stage travel cannot substitute for local extension.

**Classification.** Record an exact event count when continuous observation permits. For intermittent inspections report `(N−, N+]`. For planned runout, right-censor at the last confirmed event-free count. Review accidental stops, grip failures and count anomalies separately, including possible damage dependence. Per group report independent specimens, events, censoring and exclusions with reasons. Repeated exports, continuations and manual stops are not independent rupture observations. Follow the prespecified analysis plan.

## Archiving

Complete J. Preserve raw logs, readbacks, images, measurements and calculation copies with individual SHA-256 values. Connect runs, specimens, events and paths as in [maintenance](maintenance.md). State the approved scope and any untested directions, loads, speeds or radio modes. Link unresolved questions to the [discrepancy register](../discrepancies.md).
