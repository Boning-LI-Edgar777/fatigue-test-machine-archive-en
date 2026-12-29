# Building and assembling the tester

The build combines standard drive, extrusion and sensing parts with custom grip and support designs. The September assembly model establishes the component layout, and the November bench photograph shows a printed jaw gripping a specimen on the physical rig. The sequence below follows the interfaces I worked through, from the frame and carriage to the grips, force path and controls. [CAD snapshots](cad.md) · [Bench photograph](assets/grip-photo.jpeg)

The stage and upright share a 600 mm 2080 base. The moving lower jaw attaches to the carriage. The fixed grip connects to the upright through the load cell. Align both jaws with the sensing axis. Bolt lengths, hole spacing, tightening torques and switch positions remain incomplete. This reconstruction awaits sign-off against the machine.

## 1. Matching parts

### Standard components and their mounting points

| Quote | Position and function | Source |
|---|---|---|
| 1 | Motorized 1610 stage at left, carriage under moving lower jaw | S01 pp. 1, 5, S02, S04 shaft/screw module and S11 direction outputs |
| 2 | YF-31 controller, D9/D8 and D2 control lines | S01 pp. 1, 5, S11, S13 |
| 3 | LRS-100-24 listed at 24 V, 4.5 A for drive and transmitter | S01 pp. 2, 3, 5. Verify actual ratings. |
| 4 | 0–20 kg cell between fixed grip and support, M8×1.25 listing | S01 p. 2, S06, S16 |
| 5 | GJ-4057A, DC 24 V supply and selected 0–5 V output to A0 | S01 p. 3, S11, S16 |
| 6 | Common horizontal datum, 2080 × 600 mm | S01 p. 3 and S02 |
| 7 | 100 mm upright section from 500 mm listing | S01 p. 4, S07. The matching Fusion reference appears in v2–v4. STP import history is unknown. |
| 8 | Four 2040 end plates, exact mounting positions unknown | S01 pp. 4–5, S04 |

### Printed parts

Choose matched halves by path, digest and fit. See the [mesh inventory](prints.md) for exact spans. These are mesh coordinates, with no declared unit. Three candidate sets do not imply three installed grips.

| Location | Available combinations | Evidence and use |
|---|---|---|
| Moving grip | Original-grip upper/lower about 47 × 106 × 15/12. Nested Grip pair 50 × 130 × 17/13. October pair 50 × 140 × 30/13. | S05/S08. Lower mounts on the carriage, upper clamps the specimen. |
| Fixed grip | Original upper/lower about 42 × 106 × 15 and 79 × 106 × 18. Second 50 × 130 × 17 and 70 × 130 × 31. Third 50 × 116 × 30 and 88 × 116 × 39. | S05/S08. Lower interfaces to the cell. Upper clamps the fixed end. |
| Later fixed lowers | Revised 73 × 130 × 31 and adjustable 81 × 116 × 46 | S08. Specific mating set unknown. |
| Diagonal support | Revised 95 × 87 × 80 or two byte-identical 105 × 87 × 80 paths | S08. Reinforces the upright and base connection. |
| Flat mold | Upper 120 × 70 × 5 and lower 120 × 70 × 5.625. Body1 matches upper spans only. | S08. Separate tooling. Body1 unassigned. |
| Dumbbell molds | Two final width-15, gauge-30 designs, earlier W20/W25/Narrow12 and pure silicone STL | S09/S30. Choose by specimen geometry. November 2 mold unknown. |
| Cover1, Support1, Connector1/2 | Four unassigned meshes | S08. No assembly reference. |

The supplementary moving upper has Z span 15.950 versus 16.950 in the original nested path. Check both halves, holes and opening against the physical parts ([S32](docs/additional-sources.csv)).

### Other controls and consumables

The [unquoted items](procurement.md) include an Uno with CH340 and a data-capable USB cable, two end switches with brackets, independent emergency stop, fasteners, adapters, terminals, wiring and protection. The HC-12 pair, test adapter and separate 5 V arrangement apply to radio use. The optional light branch uses a common-anode RGB LED, A2 sensor and divider. Confirm actual quantities and routing.

## 2. Assembly sequence

For each operation record path, SHA-256, quantity, measurement and photograph. Use approved drawings for tolerances. Record results in the [worksheets](docs/records.md).

| Step | Work | Check and source |
|---|---|---|
| 0. Select revisions | Compare four [machine designs](docs/final-components.csv) with the September 22 assembly. Record each selected mesh and print batch. | S02/S30. Two grip models represent four halves. No one-to-one export log exists. |
| 1. Trial fit | Confirm units and scale. Fit grip pairs and brace separately from the molds. | S08. Record polymer grade, orientation, layer height, walls, infill, mass and dimensions. PLA is an archive classification. |
| 2. Base | Set the 2080 base level. Verify the delivered 4080 section. Check plate fit before positioning the upright and brace on the right. | S01/S07. Check slots, spacing, squareness, plate locations and bolts. |
| 3. Stage | Mount on the left. Identify home D5 and far D6 and inspect clearance against the actual installation drawing. | S01/S11/S21. The 100 mm listing and 45 mm historical stroke serve different purposes. Measure effective travel and stopping margins unloaded. |
| 4. Moving grip | Fit the lower to the carriage and install the matching upper. Confirm clamping screws and contact-face alignment. | S05/S08. Check clearance to frame and fixed side without a specimen. |
| 5. Fixed grip | Align the cell and upright with the jaw centerline. Verify both interfaces and mounting direction. | S01/S06. Confirm M8×1.25, adapters, torque and allowable misalignment independently. |
| 6. Jaw inspection | Isolate energy and release residual force. Check parallelism, centering, fasteners and gauge clearance. | S21. Leave unloaded until controls and authorized range have been verified. |
| 7. Electrical review | Qualified personnel must check actual diagrams, terminals, grounding, power and analog levels against the [interface list](docs/interfaces.md). | S11/S16. Firmware comments do not constitute a wiring diagram. Check the independent stop separately. |
| 8. Drive | Record board ID, communication, panel mode, current and microstepping. Preserve `VERSION` and `GET`. | S11/S13. v5.56 fixes motion at 3 for P-3. Confirm actual interfaces if different. |
| 9. Unloaded verification | Follow the [protocol](docs/verification.md) for zero, endpoints, travel and stop events. Calibrate separately with a reference instrument. | S11/S16. Zero readings do not establish gain accuracy. |
| 10. Test and archive | After approval, assign specimen and run IDs. Record dimensions, materials, target, endpoints, stroke, speed, frequency and protection readback. | S18/S24. Save samples, summaries, configuration, stop events and photographs in the actual export format. |

## 3. Materials and tools

The eight [quotes](procurement.md) exclude grip and brace production, molds, consumables, electronics listed above and most fastening hardware. The November 2 specimen used silicone, elastic fabric and silicone, 12 mm wide and 4.3 mm thick. Formulation and mixing ratio are unknown. The historical grip and brace variants are alternatives.

Suggested preparation, with purchase and availability still unverified:

- Mechanical work: hex keys, screwdrivers, adjustable wrench, calipers, square or level, abrasive paper and deburring tool. Threadlocker use is undocumented.
- Electrical work: suitable meter, wire stripper, crimper, leads, terminals, ties, insulation and USB data cable.
- Fabrication: FDM printer, PLA, slicer, tweezers or scraper, mixing cups, demolding and cutting tools.
- Records: camera, Windows computer, CH340 driver and console.

## 4. Reassembly sign-off

| Inspection | Evidence | Result |
|---|---|---|
| Level base, square upright, fitted plates and rigid joints | Square and photographs | Pending |
| Trigger positions, travel, margins and interference | Independent displacement and switch events | Pending |
| Jaw centering and gauge clearance | Measurements and photographs | Pending |
| Axial force response, repeatability and zero | Reference loading and unloading records | Pending |
| Endpoints, D2, software and physical stops | Trigger, rest and manual reset times | Pending |
| Supply polarity and signal reference | Qualified electrical inspection | Pending |
| IDs, material, target and event consistency | Version-specific data reconciliation | Pending |
| Installed bill, hashes, slicer files, calibration, images and readback | Run directory and archive record | Pending |
