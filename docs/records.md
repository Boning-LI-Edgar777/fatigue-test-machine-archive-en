# On-machine verification worksheets

Use with the [verification protocol](verification.md). Copy the blank master before testing. Complete 0 per batch, duplicate A–I by case and run, then summarize on J. Each start, retest or continuation gets a new run ID. Keep the same specimen ID for a physical specimen. Label each page with batch, run, date, recorder and page number.

Dashes are blanks. Record a measured zero as 0. Explain missing and inapplicable entries. State time zone and units. Separate readings from calculations. Use Pass, Fail, Indeterminate, Not performed or Not applicable for equipment checks. Record material outcomes on I.

## 0. Approval before testing

| Identification | Entry |
| --- | --- |
| Batch, machine ID, site and planned date | — |
| Purpose, changes and protocol revision or commit | — |
| As-built drawing, wiring diagram, risk assessment and emergency procedure IDs | — |
| Operator, recorder, safety observer and reviewer | — |
| Independent stopping and isolation arrangements and responsible person | — |
| Authorized unloaded range, directions, speed and end clearances | — |
| Calibration load range, independent justification and weakest load-path component | — |
| Permitted fixture and specimen conditions, intervention criteria and responsible person | — |
| Applicable and omitted cases with reasons | — |
| Approver, date, time and restrictions | — |

### Instruments

| Case | Instrument, model and ID | Range and unit | Resolution, rate or frame rate | Certificate ID and expiry | Corrections, uncertainty and scope | Pre/post checks |
| --- | --- | --- | --- | --- | --- | --- |
| — | — | — | — | — | — | — |

### Acceptance rules

Use a separate line for every quantity, direction and condition. Assign a unique limit ID. Give boundaries, inclusivity, individual or summary statistic, uncertainty rule and supporting page. Exploratory readings without limits cannot establish acceptance. Complete safety conditions and authorization before energizing.

| Limit ID and quantity | Condition, point and repetitions | Units and interval | Calculation and decision rule | Basis, revision and page | Approver and time |
| --- | --- | --- | --- | --- | --- |
| A Alignment, electrical and isolation checks | — | — | — | — | — |
| B Event order, confirmation windows and reset | — | — | — | — | — |
| C Rest band, hold duration, response time and distance | — | — | — | — | — |
| D Travel, endpoint spread, clearance and count discrepancy | — | — | — | — | — |
| E Duration, clock error, gaps and unmatched fraction | — | — | — | — | — |
| F Heartbeat timeout, stopping time and distance | — | — | — | — | — |
| G Force points, error, repeatability, hysteresis, zero return and drift | — | — | — | — | — |
| G4 Dynamic peak, trough, amplitude and timing errors if applicable | — | — | — | — | — |
| H Alignment, relative motion at both ends and residual deformation | — | — | — | — | — |
| I Primary endpoint, inspection interval, stop and exclusion criteria | — | — | — | — | — |

### Repeat this header for each run

| Batch, run and previous run | Machine, specimen or simulator | Start, end and zone | Temperature, humidity and environment | Operator and recorder | Folder and page |
| --- | --- | --- | --- | --- | --- |
| — | — | — | — | — | — |

| Channel | Instrument ID | Clock, unit and rate | Sync event and timestamp | Offset, correction and residual error | Raw file ID |
| --- | --- | --- | --- | --- | --- |
| — | — | — | — | — | — |

## A. Assembly and permission to energize

| Location | Part ID, drawing or model and batch | Requirement and unit | Observation | Photo or record ID | Decision and signature |
| --- | --- | --- | --- | --- | --- |
| Base, upright, support and fasteners | — | — | — | — | — |
| Stage, grips, cell and adapters | — | — | — | — | — |
| Travel boundaries, guards and residual load | — | — | — | — | — |
| Power, terminals, grounding and drive isolation | — | — | — | — | — |
| Independent emergency stop, isolation path and reset | — | — | — | — | — |
| Logic supply, reference, levels and polarity | — | — | — | — | — |

| Run | Board, UI, drive mode and switches | VERSION reply | Complete GET file ID | Time and discrepancies from approved configuration | Authorized stage, signature and time |
| --- | --- | --- | --- | --- | --- |
| — | — | — | — | — | — |

## B. Logic tests with drive isolated

Duplicate rows for control and challenge. Attach input traces and `maxf`, `nocycle`, `minf`, `ratio`, `breakon` and `hbtmo` readbacks. Identify the A sheet used after restoring actual wiring.

| Case | Run and starting state | Input, duration and units | Expected events and outputs | Observed events and D2, D9/D8 order | Reset state and trace ID | Decision |
| --- | --- | --- | --- | --- | --- | --- |
| Normal stop during startup | — | — | — | — | — | — |
| UI emergency stop during startup | — | — | — | — | — | — |
| Physical stop, release and power restoration | — | — | — | — | — | — |
| D5/D6 endpoints and counting | — | — | — | — | — | — |
| Overforce | — | — | — | — | — | — |
| No cycle | — | — | — | — | — | — |
| Mean-force decrease | — | — | — | — | — | — |
| Peak-window decrease | — | — | — | — | — | — |

| Run and event ID | Reference cycle or window boundaries | Peak, mean and reference (N) | Threshold and last valid update | First branch to act and evidence | Restoration sheet A |
| --- | --- | --- | --- | --- | --- |
| — | — | — | — | — | — |

## C. Stop and reset

Use distinct rows for ordinary stop, UI emergency stop, physical stop, home, far end, target and link loss. Use synchronized relative milliseconds. Record ordinary reversal separately with rest marked not applicable.

Speed window ____   Displacement change ____ mm   Initial position ____ mm   Rest band and hold ____   End of observation ____.

| Event and run IDs | Trigger, direction, speed (mm/s) | Definition and t0 (ms) | Drive change t1 (ms) | Rest t2 or reversal (ms) | x0 and extreme (mm) | Trace and image IDs |
| --- | --- | --- | --- | --- | --- | --- |
| — | — | — | — | — | — | — |

| Event ID | Response (ms) | Total stop time (ms) | Forward excursion (mm) | Remaining clearance (mm) | Isolation and reset state | Limit ID and decision |
| --- | --- | --- | --- | --- | --- | --- |
| — | — | — | — | — | — | — |

## D. Travel, endpoints and counts

Origin and positive direction ____   Left boundary ____ mm   Right boundary ____ mm   Instrument ____   Condition ____.

| Run and trip | xH (mm) | xF (mm) | xmin (mm) | xmax (mm) | Trigger span (mm) | Actual travel (mm) | Home and far margins (mm) |
| --- | --- | --- | --- | --- | --- | --- | --- |
| — | — | — | — | — | — | — | — |

| Run and interval | Initial home, departure, far and return times | Initial and final board counts | Observed full trips | Difference | Partial trips, jumps, final position and evidence | Decision |
| --- | --- | --- | --- | --- | --- | --- |
| — | — | — | — | — | — | — |

For matched conditions record home spread ____ mm, far spread ____ mm, minimum clearance ____ mm, largest absolute count difference ____, limit ID and decision ____.

## E. Data integrity

| Run, segment and row range | Time field and endpoints (s) | Valid and metadata rows | Configured and observed Hz | Largest gap and row | Reversals, jumps and overlaps | File ID |
| --- | --- | --- | --- | --- | --- | --- |
| — | — | — | — | — | — | — |

Cycle rows ____   Metadata cycle fields and values ____   Independent count record ____   Overlap intervals and treatment ____.

| Segment and events | Device and reference durations (s) | Error (s) | Sent M, matched m and duplicates | Unmatched fraction | Sample, cycle-peak and last-group maxima (N) | Affected interval and decision |
| --- | --- | --- | --- | --- | --- | --- |
| — | — | — | — | — | — | — |

## F. Radio interruption and recovery

Modules and settings ____   Distance and obstructions ____   Wired comparison ____   Wireless comparison ____   Independent stop check ____.

| Run and C event | State and hbtmo (ms) | Last heartbeat (ms) | Interruption (ms) | Local event (ms) | Rest (ms) | Heartbeat to event and interruption to rest (ms) |
| --- | --- | --- | --- | --- | --- | --- |
| — | — | — | — | — | — | — |

Maximum excursion ____ mm   Recovery time and state ____   Automatic restart observed ____   New readback and E sheet ____   Evidence and decision ____.

## G. Static force calibration

Reference and certificate ____   Fixture and direction ____   Correction method ____   Warm-up and zero ____   Points and sequence ____   Stability criterion, reading window and delay after unloading ____   Observation time ____.

### G1. Paired readings

One pair per row. For continuous records, identify channels, file and first and last row of each window. Explain unavailable ADC readings.

| Run, round, point | Direction, time and temperature | Target (N) | Reference reading and correction (N) | Indication (N) | ADC or reason unavailable | File and rows |
| --- | --- | --- | --- | --- | --- | --- |
| — | — | — | — | — | — | — |

### G2. Window results

| Run, round, point, direction | Stable window and pair count | Corrected reference mean (N) | Indication mean (N) | Error e (N) | Uncertainty and method ID | Decision |
| --- | --- | --- | --- | --- | --- | --- |
| — | — | — | — | — | — | — |

| Reference point (N) | Round and pairing rule | Loading error (N) | Unloading error (N) | Difference (N) | Across-round ranges for each direction (N) | Decision |
| --- | --- | --- | --- | --- | --- | --- |
| — | — | — | — | — | — | — |

### G3. Zero return and drift

| Run and round | Time and temperature | Observation type | Starting zero (N) | Current zero (N) | Return error or drift (N) | Clipping and limitations | Decision |
| --- | --- | --- | --- | --- | --- | --- | --- |
| — | — | — | — | — | — | — | — |

| Direction and interval | Max absolute error and point | Max repeatability range and absolute loading difference | Max absolute zero return and drift | Uncertainty file and coverage factor | Adjustment and independent retest ID | Reviewer and decision |
| --- | --- | --- | --- | --- | --- | --- |
| — | — | — | — | — | — | — |

### G4. Dynamic comparison after H if required

Run ____   H record ____   Waveform and conditions ____   Reference dynamic capability ____   Channel sampling rates, filters and synchronization error ____   Peak extraction rule ____.

| Channel | Cycle and boundaries | Peak (N) | Trough (N) | Amplitude (N) | Peak time (ms) | File and rows |
| --- | --- | --- | --- | --- | --- | --- |
| Reference | — | — | — | — | — | — |
| Test | — | — | — | — | — | — |

| Condition and cycle | Peak error (N) | Trough error (N) | Amplitude error (N) | Peak time difference (ms) | Clipping, gaps or limits | Limit ID and decision |
| --- | --- | --- | --- | --- | --- | --- |
| — | — | — | — | — | — | — |

## H. Alignment and grip motion

Run ____   Trial strip ID, material and orientation ____   Grip version and print lot ____   Grip length and fastening ____   Initial load ____ N   Camera, scale and marker diagram ____.

Body datum diagram ____   Initial, loaded and unloaded coordinates (mm) ____   Maximum deflection ____ mm.

| End and direction | Axis datum | Jaw center (mm) | Initial offset (mm) | Final unloaded offset (mm) | Residual deformation (mm) | Alignment or damage |
| --- | --- | --- | --- | --- | --- | --- |
| Moving | — | — | — | — | — | — |
| Fixed | — | — | — | — | — | — |

| End, time and cycle | Force (N) | Specimen marker (mm) | Grip marker (mm) | Initial difference (mm) | Relative motion (mm) | Image ID and observation |
| --- | --- | --- | --- | --- | --- | --- |
| — | — | — | — | — | — | — |

Maximum absolute motion at moving and fixed ends ____ mm   Residuals ____ mm   Effect of nearby material extension ____   Rule and decision ____.

## I. Independent specimens and damage observations

### I1. Preparation and plan

| Item | Record |
| --- | --- |
| Groups, independent sample size and justification, run order | — |
| Specimen ID, material lots, mix, layup, cure and conditioning | — |
| Mold or cutting drawing, width and thickness points and readings (mm), initial notch and photo | — |
| Grip method, initial force (N), L0 (mm) and measurement method | — |
| Control variable, bounds, units, waveform, frequency, holds and tolerances | — |
| Primary endpoint, definition, threshold, basis and smallest resolvable crack | — |
| Inspection interval, cycle limit, abort criteria, pause and continuation rules | — |
| Exceptions, censoring, exclusions, analysis plan ID, approver and time | — |

### I2. Observations

Active start and end ____   Pause and reconnect intervals ____   Actual waveform, bounds and units ____   Time reference ____.

| Specimen and run | Time and independent count | Gauge length L (mm) and engineering strain | Peak and trough (N), frequency (Hz) | Damage position and crack length (mm) | Criterion met? | Image and data segment |
| --- | --- | --- | --- | --- | --- | --- |
| — | — | — | — | — | — | — |

### I3. Outcomes

| Specimen and all runs | Prior history and valid intervals | N− and N+ or exact count | Stop reason and last confirmed state | Exact, interval-censored, right-censored or exception | Include and why | Reviewer |
| --- | --- | --- | --- | --- | --- | --- |
| — | — | — | — | — | — | — |

| Group | Independent specimens | Exact events | Interval-censored | Right-censored | Other exceptions and exclusions with reasons | Analysis and scope |
| --- | --- | --- | --- | --- | --- | --- |
| — | — | — | — | — | — | — |

Assign one primary outcome to each physical specimen. Record exclusions separately without double counting. Enter “not observed” for N+ when the endpoint was not seen.

## J. Exceptions, files and authorization

| Run and time | Observation and response | Affected data | Cause, correction and version changes | Checks repeated and new run | Reviewer and date |
| --- | --- | --- | --- | --- | --- |
| — | — | — | — | — | — |

| File and run | Type, relative path, original or calculation copy | SHA-256 | Interval, zone and channel | Method, version or formula | Recorder |
| --- | --- | --- | --- | --- | --- |
| — | — | — | — | — | — |

Include one row per indicator, including failed and unperformed checks. Refer to the rule on sheet 0 and retain earlier decisions after retesting.

| Case and run | Measured range or worst case and unit | Limit ID and decision rule | Evidence | Decision, limits and follow-up | Operator, reviewer and date |
| --- | --- | --- | --- | --- | --- |
| — | — | — | — | — | — |

| Stage | Proceed or hold, authorized conditions and restrictions | Basis and record ID | Signature and time |
| --- | --- | --- | --- |
| Independent control checks | — | — | — |
| Unloaded wired operation | — | — | — |
| Unloaded wireless verification | — | — | — |
| Static calibration loads | — | — | — |
| Trial strip loading | — | — | — |
| Dynamic comparison if required | — | — | — |
| Formal specimens and authorized communication mode | — | — | — |

Overall conclusion ____   Machine, grips, revisions and measurement interval covered ____   Untested conditions ____   Retest after changes ____   Approver and date ____.
