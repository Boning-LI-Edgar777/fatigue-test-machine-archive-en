# CAD files and assembly revisions

The first survey counted 42 CAD files excluding STL (7 F3Z, 25 F3D and 10 STEP, STP or SLDPRT). Removing six unrelated files leaves 36 in the [index](file-index.csv). Six separately confirmed designs bring the project total to 42. [Print meshes](prints.md) have a separate inventory. All paths below use English labels for originals under `lab/`.

F3Z assembly snapshots contain `DesignDescription.json` with dates, root objects and external references. F3D containers include geometry and previews, but do not establish installation or authorship. STEP and SolidWorks headers may identify a generator, product and export date. Delivery history requires separate documentation.

## 1. Assembly snapshots

### 1.1 Early assemblies (S03)

| File under Early-parts | September 1, 2026 UTC / UTC+8 | Reference revisions |
|---|---|---|
| Early-tester1-version(No-fixed-grip).f3z | 05:00:27 / 13:00:27 | 1.1 v4, 1.2 v6, 1.3 v22 |
| Early-tester2-version.f3z | 11:08:56 / 19:08:56 | 1.1 v8, 1.2 v7, 1.3 v34 and combined 1.3/1.1 v1 |

### 1.2 Later assemblies (S02)

The first column is an editorial label. Fusion numbers its root and individual referenced objects independently.

| Label | File under Tester | Saved in 2026 (UTC) | Root | Moving grip | Fixed grip | Cell | 4080 upright |
|---|---|---|---:|---:|---:|---:|---:|
| v1 | Tester.f3z | Sep 16 07:10:56 | 12 | 5 | 3 | 1 | — |
| v1.1 | Tester1.f3z | Sep 18 03:00:39 | 16 | 5 | 3 | 1 | — |
| v2 | Tester2.f3z | Sep 18 15:47:08 | 21 | 9 | 5 | 1 | 3 |
| v3 | Tester3.f3z | Sep 21 11:18:27 | 23 | 10 | 6 | 1 | 3 |
| v4 | Tester4.f3z | Sep 22 12:59:25 | 27 | 10 | 6 | 1 | 4 |

The first September 18 save changed the root alone. The second updated the grips and introduced the upright reference. Both grips changed again on September 21 and the upright on September 22. Compare the [first preview](assets/assembly-v1.png) and [last preview](assets/assembly-v4.png). A frame is visible even before the upright appears in the external list. Internal geometry and hardware quantities require independent checks. Versions do not identify individual hole or fastener changes.

## 2. Component register

### 2.1 Frame, grips and tooling

S05 contains the two September 16 grip models, with 45 and 41 container entries for the moving and fixed parts, respectively. The S06 box-shaped sensor placeholder has 31 entries and two mounting interfaces. The S07 upright file names STEP product `WX-DY-8-4080A-100(,BB)`, with 607 Cartesian points and a 40 × 80 × 100 mm span. The matching Fusion object appears in v2 through v4. Its import history is unknown.

Each September 22 dumbbell mold (W20, W25 and Narrow12) has a September 23 counterpart marked (1). All have 31 entries. Each pair has different SHA-256 values. File names and container counts do not determine the geometric change.

### 2.2 Early components

Parts 1.2 and 1.3 have 30 and 31 entries, respectively. Part 1 and the root-level 1.1 both have 30 entries. Only 1.1, 1.2 and 1.3 appear in the versioned assemblies. New-grip2 and New-grip3 have product timestamps 2026-08-27 15:23:42.620 and 15:33:01.679 with 3,055 and 3,383 points.

### 2.3 Final designs

The owner identified these six designs on December 25, 2026. The four machine components accompany a 600 mm 2080 base. The two molds are specimen tooling. Check the [hash manifest](docs/final-components.csv) before use. Neither the September assembly nor the November 2 installation can be inferred from this later selection.

| Final file | Bytes | Function and preview |
|---|---:|---|
| Fixed-brace.f3d | 284,652 | Fixed-side ribs, foot holes and upper circular opening |
| Tester-grip(1Moving)New.f3d | 758,928 | Split moving grip, serrations and screw holes |
| Tester-grip(1Fixed).f3d | 1,154,731 | Fixed serrated grip with curved support or recess |
| WX-DY-8-4080A-100(_BB).f3d | 215,797 | 100 mm upright |
| Dumbbell-mold-W15,Gauge30.f3d | 1,023,507 | Width 15, gauge 30 |
| Dumbbell-mold-W15,Gauge30_Pure-silicone.f3d | 1,015,038 | Pure silicone variant |

### 2.4 Grip faces and mold evolution

The July 27 and July 30 serrated plates each contain 30 entries. The later plate occurs at two identical paths by content. The August 26 flat mold v3.1 names increased retention-hole diameter and depth. The September 4, 5 and 7 cylindrical molds have 43, 43 and 44 entries. The last preview shows a tube with mounting ears.

### 2.5 Early selection and provenance

The 60 servo bracket is a November 13, 2025 SolidWorks file without a named author. The brushed 775 STEP was exported from SolidWorks 2025 on May 1, 2026 (AP214, 2,841 points). IAC11-H13-L200 is an AP214 CADENAS model with 631 points. The two igubal joint candidates 27628-106 and -108 were exported by Nex3D on May 16, 2025 (112 points each). GN 103-8x1_5-500-RH-ST is a CADENAS AP203 trapezoidal lead screw. The IAC11 and GN 103 headers mention CC BY-ND 4.0. These are header observations, not repository licenses or proof of vendor delivery.

## Indexed originals

The following rows retain the original inspection fields and categories. Use [procurement](procurement.md) for sourcing and [evidence](evidence.md) for source IDs.

| Source path | Category and use | Local date | Inspection |
|---|---|---|---|
| `Cylindrical-silicone-mold-v4--rev.f3d` | Structural design / PLA classification. Specimen tooling | 2026-09-05 | 43 directory entries |
| `Cylindrical-silicone-mold-v4--rev1.f3d` | Structural design / PLA classification. Specimen tooling | 2026-09-07 | 44 directory entries |
| `Cylindrical-silicone-mold-v4.f3d` | Structural design / PLA classification. Specimen tooling | 2026-09-04 | 43 directory entries |
| `Serrated-plate-v3.f3d` | Structural design / PLA classification. Gripping, support or associated print bundle | 2026-07-30 | 30 directory entries |
| `Flat-moldv3.1_Larger-deeper-retention-holes.f3d` | Structural design / PLA classification. Specimen tooling | 2026-08-26 | 31 directory entries |
| `Early-parts/Early-tester1-version(No-fixed-grip).f3z` | Assembly record. Assembly and revision tracking | 2026-09-01 | 2026-09-01T05:00:27+0000; Early-parts1.2 v6, Early-parts1.3 v22, Early-parts1.1 v4 |
| `Early-parts/Early-tester2-version.f3z` | Assembly record. Assembly and revision tracking | 2026-09-01 | 2026-09-01T11:08:56+0000; Early-parts1.3_Early-parts1.1 v1, Early-parts1.2 v7, Early-parts1.1 v8, Early-parts1.3 v34 |
| `Early-parts/Early-parts1.2.f3d` | Source design. Early design and assembly reference | 2026-08-31 | 30 directory entries |
| `Early-parts/Early-parts1.3.f3d` | Source design. Early design and assembly reference | 2026-08-31 | 31 directory entries |
| `Early-parts/Early-parts1.f3d` | Source design. Early design and assembly reference | 2026-08-31 | 30 directory entries |
| `Early-parts1.1.f3d` | Source design. Early design and assembly reference | 2026-08-29 | 30 directory entries |
| `New-grip2.step` | Structural design / PLA classification. Gripping, support or associated print bundle | 2026-08-27 | STEP product 2026-08-27-15-23-42-620; Cartesian points 3055 |
| `New-grip3.step` | Structural design / PLA classification. Gripping, support or associated print bundle | 2026-08-27 | STEP product 2026-08-27-15-33-01-679; Cartesian points 3383 |
| `Tester/WX-DY-8-4080A-100(_BB).stp` | Purchased-part model, author unconfirmed. Frame or load interface | 2026-09-18 | STEP product WX-DY-8-4080A-100(,BB); Cartesian points 607 |
| `Tester/Load-cell.f3d` | Purchased-part model, author unconfirmed. Frame or load interface | 2026-09-16 | 31 directory entries |
| `Tester/Dumbbell-mold-W20(1).f3d` | Structural design / PLA classification. Specimen tooling | 2026-09-23 | 31 directory entries |
| `Tester/Dumbbell-mold-W20.f3d` | Structural design / PLA classification. Specimen tooling | 2026-09-22 | 31 directory entries |
| `Tester/Dumbbell-mold-W25(1).f3d` | Structural design / PLA classification. Specimen tooling | 2026-09-23 | 31 directory entries |
| `Tester/Dumbbell-mold-W25.f3d` | Structural design / PLA classification. Specimen tooling | 2026-09-22 | 31 directory entries |
| `Tester/Dumbbell-mold-Narrow12(1).f3d` | Structural design / PLA classification. Specimen tooling | 2026-09-23 | 31 directory entries |
| `Tester/Dumbbell-mold-Narrow12.f3d` | Structural design / PLA classification. Specimen tooling | 2026-09-22 | 31 directory entries |
| `Tester/Tester.f3z` | Assembly record. Assembly and revision tracking | 2026-09-16 | 2026-09-16T07:10:56+0000; Tester v12, Tester-grip(Fixed) v3, Load-cell v1, Tester-grip(Moving) v5 |
| `Tester/Tester1.f3z` | Assembly record. Assembly and revision tracking | 2026-09-18 | 2026-09-18T03:00:39+0000; Tester-grip(Fixed) v3, Load-cell v1, Tester v16, Tester-grip(Moving) v5 |
| `Tester/Tester2.f3z` | Assembly record. Assembly and revision tracking | 2026-09-18 | 2026-09-18T15:47:08+0000; Tester-grip(Moving) v9, WX-DY-8-4080A-100(_BB) v3, Tester v21, Load-cell v1, Tester-grip(Fixed) v5 |
| `Tester/Tester3.f3z` | Assembly record. Assembly and revision tracking | 2026-09-21 | 2026-09-21T11:18:27+0000; Tester v23, Tester-grip(Moving) v10, WX-DY-8-4080A-100(_BB) v3, Load-cell v1, Tester-grip(Fixed) v6 |
| `Tester/Tester4.f3z` | Assembly record. Assembly and revision tracking | 2026-09-22 | 2026-09-22T12:59:25+0000; WX-DY-8-4080A-100(_BB) v4, Tester-grip(Moving) v10, Load-cell v1, Tester-grip(Fixed) v6, Tester v27 |
| `Tester/Tester-grip(Moving).f3d` | Structural design / PLA classification. Gripping, support or associated print bundle | 2026-09-16 | 45 directory entries |
| `Tester/Tester-grip(Fixed).f3d` | Structural design / PLA classification. Gripping, support or associated print bundle | 2026-09-16 | 41 directory entries |
| `Early-selection/60Servo-bracket.SLDPRT` | Candidate model, provider unconfirmed. Early candidate absent from procurement list | 2025-11-13 | bytes read; binary header 84c6c3b100000004 |
| `Early-selection/DC Motor 775.STEP` | Candidate model, provider unconfirmed. Early candidate absent from procurement list | 2026-05-01 | STEP product ; Cartesian points 2841 |
| `Early-selection/IAC11-H13-L200.stp` | Candidate model, provider unconfirmed. Early candidate absent from procurement list | 2026-08-03 | STEP product IAC11-H13-L200, IAC11-H13-L200_001, IAC11-H13-L200_002; Cartesian points 631 |
| `Early-selection/Elesa-Ganter_GN 103-8x1,5-500-RH-ST.stp` | Candidate model, provider unconfirmed. Early candidate absent from procurement list | 2026-08-04 | STEP product Trapezoidal Lead Screw GN 103-8x1,5-500-RH-ST; Cartesian points 8 |
| `Early-selection/Serrated-plate-v3.f3d` | Structural design / PLA classification. Gripping, support or associated print bundle | 2026-07-30 | 30 directory entries |
| `Early-selection/Serrated-plate.f3d` | Structural design / PLA classification. Gripping, support or associated print bundle | 2026-07-27 | 30 directory entries |
| `Early-selection/Norelem_27628-106 (1).step` | Candidate model, provider unconfirmed. Early candidate absent from procurement list | 2026-08-04 | STEP product 27628_igubal joint [partly unreadable source label]; Cartesian points 112 |
| `Early-selection/Norelem_27628-108.step` | Candidate model, provider unconfirmed. Early candidate absent from procurement list | 2026-08-04 | STEP product 27628_igubal joint [partly unreadable source label]; Cartesian points 112 |
