# Design and build history

I carried out the design, CAD modeling, procurement, assembly and operation of the tester independently. I started with the specimen and load path, selected the drive and frame hardware, then iterated the grips and upright in Fusion before integrating the controls on the bench. The CAD snapshots record the design choices. The procurement record and bench photograph document the transition to a physical machine. [Procurement record](procurement.md) · [Assembly and bench build](assembly.md)

The moving grip follows the screw stage. The fixed grip transfers load through the force transducer into the upright. Alignment of the jaws and transducer defines the load path. The controller uses end-switch signals to schedule motion and records force separately. See [interfaces](docs/interfaces.md) for the distinction between counted and observed travel.

The chronology uses [assembly references, print files and development notes](evidence.md). See the [file index](file-index.csv) for individual records.

## 1. Specimen and loading method

Slide 1 of the four-slide review (S26) asks about geometry, test method, machine subsystems and grips. Slides 2–4 discuss six of the [14 papers](evidence.md#literature). The horizontal arrangement resembles the rig described by Li et al. Split jaws hold the wider ends of a dumbbell specimen and leave the narrow gauge section clear.

| Slide and work | Design question | Application |
|---|---|---|
| 2, Zu et al. (2017) | Rubber fatigue life and specimen choice | Dumbbell mold, serrated split jaws and clearance between the clamped ends |
| 2, Wang Wentao et al. (2014) | Uniaxial tension of rubber isolators | Compare specimen geometry under axial loading |
| 2, Xie (2011) | Evaluation and prediction of isolator fatigue life | Third source in the specimen selection summary |
| 3, Li et al. (2018) | Horizontal tester with a simple grip, actuator, acquisition and control | Stage and grips apply displacement. Cell, transmitter and Uno acquire force. YF-31, firmware and PC coordinate motion. |
| 4, Wang Guibin et al. (2015) | Crank-slider reciprocation in a vertical machine | Alternative considered before selecting a screw stage |
| 4, Zhang Liwei (1989) | Compact tensile fixture | Reference for split grips, later serrations and fixed-side support |

Slide 3 discusses stretching intact specimens rather than using a starter notch, and possible endpoints including a first macroscopic crack (example ≥0.5 mm) or complete separation. These are proposals. Later notched specimens belong to a separate series.

Slide 2 associates GB/T 528 and GB/T 1688 with the three specimen references. Neither number was found in the searchable text of Zu or Wang Wentao. Parts of Xie rely on OCR. The confirmed explicit reference is GB/T 1688—2008 in Li et al. The slide alone cannot establish compliance.

## 2. Drive and frame selection

Earlier candidates included a brushed 775 motor, a 60 servo bracket, IAC11-H13-L200, two igubal joints, a GN 103 trapezoidal screw, New-grip2/3 and serrated faces. None appears as an external reference in the five later assemblies.

Pages 1–5 of S01 document a motorized screw stage, YF-31, 24 V supply, force cell, transmitter and three frame items. The project retained the 600 mm 2080 base. The eight [quoted items](procurement.md) total CNY 700. Purchase and receipt records are missing.

## 3. Early assembly

Four designs were saved from August 29 to September 1, 2026. Parts 1, 1.2 and 1.3 are under Early-parts. Part 1.1 is at the collection root. On September 1, local time UTC+8:

- At 13:00:27 the first assembly, labeled “No fixed grip”, referenced 1.1 v4, 1.2 v6 and 1.3 v22.
- At 19:08:56 these became v8, v7 and v34, with a new combined 1.3/1.1 object v1.

## 4. Frame and grip revisions

[Five assemblies](cad.md) span September 16–22. The first September 18 save changed the root only. The second changed both grips and added the 4080 reference. The grips changed again on September 21 and the upright went from v3 to v4 the next day. The cell remained v1.

In Tester4, the motor and stage sit on the left, with the lower moving grip on the carriage. A diagonal brace supports the short upright at the right, which takes the reaction through the cell. Later component changes are separate from this last assembly snapshot.

The first four gripping meshes date to September 23–24. A second set and revised brace followed on September 28. The brace and fixed lower changed on October 14–17, and a third set followed on October 30. The adjustable lower, cover, support and connectors appeared November 14–15. A pure silicone mold marked width 15 and gauge 30 followed November 30. [Prints](prints.md) lists 25 original paths and 33 supplements, 22 matching existing files.

## 5. Bringing the assembled machine into operation

Wired integration connected the motion and force chains on the same bench. The stage drove the moving grip while the fixed grip passed the tensile reaction through the sensor to the upright. The Uno read the two end switches and the transmitter signal. The console gave the operator a way to command the run and retain force and count records. [Bench and console photographs](evidence.md#images)

| Date | Versions and observations |
|---|---|
| Oct 25–27 | v4.2–v4.5 with tkinter `fatigue_console.py`. Early stepper reversals and serial force display. |
| Nov 1 | Multiple v5.0–v5.19 backups. Compare both filename and header. |
| Nov 1–6 | v5.24 defaulted motion to 3. v5.27 introduced switch counting. Backups v5.28 and v5.29 date to November 2 and 5. The fatigue_control copy stopped at v5.38 on November 6. |
| Nov 2 | [The recorded run](docs/data-review.md) stopped manually at 5,000. No contemporary board readback, calibration or acceptance record. |
| Nov 9 | v5.39 corrected `SET DWELL` and `SET CYCSRC`. Console v3 moved from tkinter to PySide6, with separate curves, control levels, records, analysis, devices, settings and help. |

S21 describes damage at the gauge edge near the transition. It recommends a larger radius, smoother cut edges, better grip alignment and revisiting the width difference. The records do not map individual proposals to particular CAD changes.

## 6. Radio link

From v5.40 two HC-12 modules could replace the PC–Uno cable. S13 describes USB-TTL or an HC-T stand at the PC, D0/D1 at the Uno, and `AT+B115200`, `AT+FU1`, `AT+C001`, `AT+P4`. The documented module supply is Uno 5 V, with a separate 5 V adapter for the board and common ground with 24 V negative. The instructions specify disconnecting module TX for programming and leaving SET open. Verify actual wiring before use.

In v5.56, `updateHeartbeat()` checks a positive timeout, a previously received heartbeat and active running. If `now - lastHbMs > hbTmoMs` the Uno calls `linkLostStop()` and reports `#EVENT linklost stop`. The supplied `hbtmo_ms=0` disables that timeout. Physical response still needs testing.

- v5.40 added radio support, HB/PING and link-loss events.
- v5.41 allowed 2–60 s timeouts in RAM.
- v5.42 fixed the trailing N in `printConfig`. v5.43 added return before target stop. v5.44 retained P-3 only. v5.45 revised departure pulses and the start interlock. v5.46 asserted stop at power-up standby.
- The v5.47 log records three automatic stop options set to off in the UI. v5.48 moved switch-based counting to home. v5.49 reset the count at start. [Firmware and saved settings](docs/interfaces.md) differ.
- v5.51–v5.56 added the light sensor and RGB branch. The archived firmware is 62,509 bytes, MD5 `8025EFB3FA1F5104CD6AF824829EB2AA`.

The 24 vendor files do not establish module purchase. S24 is one short v5.49 session ending at count 5. The November 2 connection type is unknown.

## 7. Portable console

The single-page `lite_main.py` derives from v3 and declares UI 5.50. The November 18, 23:09 package includes runtime, `_libs` and `_vendor`. All 5,614 members match local files. Saved settings include `breakon=0`, `nocycle_ms=0`, `hbtmo_ms=0`, `autosave_min=10`, `dwell_s=5` and `auto_stop_off_v1=true`.

Dependencies include PySide6 6.8.3, pyqtgraph 0.13.7, numpy and pyserial 3.5. Line 66 of the portable instructions says v5.51 while the packaged firmware reads v5.56. Preserve `VERSION` and the `#CONFIG` response to `GET`.

## 8. Final mechanical selection

On December 25 the owner selected the brace, moving grip, fixed grip and 100 mm upright plus two molds. The latter are separate specimen tools. See [CAD section 2.3](cad.md) for individual filenames, bytes and previews and [S30](evidence.md) for scope. The November 2 print batch remains unknown.

## Operating references

| Subsystem | Archived values | Source |
|---|---|---|
| Frame | 600 mm 2080 base, 100 mm 4080 cut from 500 mm listing, four 2040 plates | S01 pp. 3–5, S30 |
| Drive | 1610 stage, advertised travel 100 mm, bundled motor, YF-31 P-3, D5/D6 switches | S01 p. 1, S11 |
| Force | 0–20 kg cell, 0–5 V to A0, nominal 0–200 N scaling | S01 pp. 2–3, S11 lines 114–119 |
| Controller | Uno CH340, D9/D8 direction, D2 stop, D13 status, A2 light, D4/D7/D12 RGB, 2 s watchdog | S11 lines 1–128, S13 |
| Serial | 115200 8N1, firmware output defaults to 100 Hz (1–300 adjustable), S24 at 30 Hz | S11, S24 |

Before replication, establish the installed revisions, fastener list, drawings, tolerances, motor data and driver settings. Measure switch positions, travel, stopping distance and force errors under the [verification protocol](docs/verification.md).
