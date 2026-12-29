# Discrepancies and open questions

The 33 IDs match the source archive. Each row identifies an observation, the [records and their purpose](evidence.md) and the evidence needed to resolve it. An absent record leaves the underlying fact open.

## A. Procurement and materials

| ID | Finding | Source and use | Follow-up |
|---|---|---|---|
| 1 | The eight quotes total CNY 700. Page 4 gives 12.56 for four plates versus 13 on page 5, a difference of 0.44. | S01 pp. 4–5, pricing | Obtain order, date, payment, shipping, invoice and receipt. |
| 2 | One 500 mm listing includes a requested 100 mm cut. The model spans 40 × 80 × 100 mm. | S01 pp. 4–5, S07, upright | Check section, measured length, cutting record and offcut. |
| 3 | Four 2040 plates were selected for 2080 and 4080 members. | S01, frame joints | Verify slot, holes, bolt lengths and four actual locations. |
| 4 | The 1610 code and bundled motor specifications are incomplete. | S01 pp. 1, 5, drive | Record nameplate, screw diameter and lead, coupling, phases, step angle, microstepping and current. |
| 5 | The CAD browser shows 91828A241, 92855A519 and 91310A533. No bolts, nuts, washers, T-nuts or adapters appear in the quote. | S04, S01, fastening | List size, length, count, material and supplier per position. Photograph the cell's M8×1.25 interface. |
| 6 | Uno, data cable, home and far switches and physical stop are unquoted. | S11, control hardware | Verify models, quantity, contacts, location and independent stop circuit. |
| 7 | The HC-12 pack has 24 files. Two OK+B115200 replies only document a terminal session. | S25, S17, S01, radio | Identify modules, stand, order and runs using radio. |
| 8 | D4/D7/D12 common-anode RGB and A2 replace an earlier light input. Firmware checks every 200 ms with three confirmations. Instructions show a 5 V–LDR–A2–10 kΩ–ground divider. | S11 lines 83–110, S13/S16, lighting | Verify component values, supply, actual wiring and whether present November 2. |
| 9 | PLA is a planning category. The composite report identifies layers only. | S08/S21, manufacture | Obtain filament, mass, slicer project, silicone and fabric lots, mixing, cure and cutting details. |
| 10 | Wiring, terminals, power leads, protection and tools are unspecified. | S11/S17, electrical integration | Document conductor sizes, colors, protection, grounding and tool issue records. |

## B. Print revisions and use

| ID | Finding | Source and use | Follow-up |
|---|---|---|---|
| 11 | Three grip sets differ in length and lower-jaw height. Supplementary names also repeat. | S08/S32, [fit](prints.md) | Identify the November 2 set, scale, bores, fit and dated installation photos. |
| 12 | Two brace paths share 1,672 triangles, a 105 × 87 × 80 span and one digest. The third serrated plate also occurs twice. There are 21 nondependency duplicate groups. | S08/S10/S29, deduplication | Count physical parts from print logs. |
| 13 | Brace spans include 95 × 87 × 80 and 105 × 87 × 80. | S08/S02, support | Compare September 22 assembly and later meshes, measure foot spacing and identify fitted revision. |
| 14 | Body1 and Flat-mold-upper each have 1,112 faces and span 120 × 70 × 5, but hashes differ. | S08, tooling | Overlay geometry and establish role. |
| 15 | Cover1, Support1 and Connector1/2 appear November 14–15 with 384, 48, 260 and 308 triangles. No mounting instructions. | S08, accessories | Identify installation, replacement or unused status. |
| 16 | Three mold pairs have distinct hashes. November 30 width 15, gauge 30 tooling differs from November 2 composite geometry. | S09/S21/S30, specimen | Compare paired geometry and identify historical molds, measured dimensions and shrinkage. |
| 17 | Mesh units, scaling, layers, walls, infill, supports and mass are unconfirmed. | S08, fabrication | Check against a known dimension. Archive slicer project, print logs and measured mass. |
| 18 | New-grip2/3 and six early selection models are absent from assembly references. | S10, selection | Retain as candidates pending installation evidence. |

## C. CAD and provenance

| ID | Finding | Source and use | Follow-up |
|---|---|---|---|
| 19 | The first assembly shows a frame but lacks an external 4080 object. It first appears at v2. No complete toleranced drawing set. | S02, assembly | Identify root geometry separately and document holes, alignment and preload. |
| 20 | Cell, upright and six catalog models have no order or download trail. Generator names and header licenses alone cannot identify the supplier. | S06/S07/S10, provenance | Preserve original packages, links and permissions. |
| 21 | The assembly tree corresponds to September 16, not September 22. Truncated fastener names are design references. | S04/S02, figure selection | Caption by date. Use the v4 preview for the later frame and confirm actual hardware separately. |

## D. Test data

| ID | Finding | Source and use | Follow-up |
|---|---|---|---|
| 22 | S-20261102-01 appears at 19:20 and 19:34 on November 2 and 18:48 on November 5. Notes differ (90 and 45 mm). The last session has two five-count rows. | S18–S20, identity | Resolve remounting, continuation, count jumps and loading on November 5. |
| 23 | 5,000 counts over 8,514.0 s gives 35.24/min. The report gives 34.7. Peaks and origins differ by table. | S18–S21, [recalculation](docs/data-review.md) | Identify frequency and peak averaging methods. Cite field and interval. |
| 24 | Target 10,000, manual stop 5,000, exported cycles 2–4,999. Edge notch around 4,400 was observed without measurement. Nominal 75% is stroke divided by free length. | S18–S21, endpoint | Rupture life and an S–N failure point are unavailable. Measure local strain independently. |
| 25 | Two reports have identical text and tables. Grip photographs share composition at 3,072 × 4,096 and 672 × 896. | S21/S22, duplication | Count one observation. Require independent IDs, logs and photos for replication. |
| 26 | November 6 long CSV has 1,253,998 rows, 0–12,589.211 s (3 h 29 min 49 s), labels 0–1,920, maximum 6.43 N and states 0/1. Filename implies 12,300 s. | S23, duration | Establish pauses, active time and specimen. No matching results, metadata or dimensions. Keep separate from November 2. |
| 27 | Snapshot shows 3,354 rows, count 5 and 0.7 N. Metadata says 3,355 samples, six groups by label, final count 5, peak 0.67 N, last state 0, v5.49, 30 Hz, motion 3, dwell 5,000 ms and target 5. | S24/S33, data grouping | Twelve contiguous groups. The one-row difference remains unexplained. |

## E. Software records and calibration

| ID | Finding | Source and use | Follow-up |
|---|---|---|---|
| 28 | Instructions line 66 says v5.51. Portable and try_test have v5.56, fatigue_control v5.38. Three lite_main.py hashes differ. Only the first two declare UI 5.50. Backups v5.25–27 have v5.24 headers and v5.4 has v5.3. | S11–S13, traceability | Read VERSION and retain actual firmware and UI hashes per run. |
| 29 | Firmware initializes no-cycle to 20,000 ms and peak monitoring to 1. Two saved configurations set both and link timeout to zero. November 2 has a v5.28 backup and November 5 a v5.29 backup. | S11/S12/S15, protection | Use board readback. November 2 protection status is unknown. |
| 30 | Handover gives v5.26, selectable motion and a 4 s watchdog. v5.56 fixes mode 3 with a 2 s watchdog. v3 README says hold emergency stop for 0.6 s. Portable lite_main.py line 502 links clicked to ESTOP. | S11 lines 128, 455 and S13/S14, timing | Identify installed UI and measure input, output and mechanical rest separately. |
| 31 | 20 kg interpreted as 20 kgf is about 196 N, approximately 2% from the nominal 200 N software scale. This difference is not a calibration error measurement. | S01/S11/S16, force | Calibrate multiple points with traceable references. Preserve serial number, coefficients, drift and date. |
| 32 | December 24 secondary report says one procurement page, 14 slides and 1,000 cycle rows. Originals give six, four and 4,998. First assembly references only two grips and cell. | S28 against S01/S26/S20/S02, correction | Use primary files for counts and references. |
| 33 | Assembly ZIP, print 7z and portable ZIP repeat 5, 5 and 5,614 files respectively. Literature ZIP lacks Al-Raheem. | S29/S27, archive coverage | Compare hashes. Cite the full 14-paper folder rather than counting 13 packaged papers twice. |

## Before replication

Sign off the installed bill (11, 13, 15, 19), distinguish specimen and run IDs (22–24), calibrate the measurement chain (31), define crack and separation endpoints (24), complete control and material sourcing (5–10) and preserve actual version and configuration readbacks (28–30).
