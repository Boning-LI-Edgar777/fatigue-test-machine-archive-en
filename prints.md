# PLA print inventory

The original [index](file-index.csv) includes 25 STL paths totaling 1,613,300 bytes. Custom structural parts and tooling are classified as PLA for planning. Actual material, quantities and installed versions require manufacturing records.

Spans are vertex maxima minus minima along each axis, rounded to three decimals. STL does not state length units. Orientation changes the spans. Use drawings for design dimensions and tolerances. Dates are local modification dates, not print dates. “First match” identifies an earlier path with the same SHA-256.

## Batches

| 2026 | Parts | Observations |
|---|---|---|
| Sep 23–24 | Four original grip halves | Moving pair 47 wide. Fixed upper 42 and lower 79 wide. |
| Sep 28 | Second set and revised brace | Upper halves 50 × 130 × 16.95. Moving lower 50 × 130 × 12.95, fixed lower 70 × 130 × 31. Brace 95 × 87 × 80. All five match the parent directory's 7z archive. |
| Oct 14–17 | Brace and fixed lower | Two identical 105 × 87 × 80 braces. Revised lower 73 × 130 × 31. |
| Oct 30 | Third grip set | Upper halves 50 × 140 × 29.95 and 50 × 116 × 29.95. Lower halves 50 × 140 × 12.95 and 88 × 116 × 39. |
| Nov 1 | Flat mold pair and Body1 | Upper and Body1 share spans and triangle counts only. |
| Nov 14 | Adjustable fixed lower | 81 × 116 × 46, 1,494 triangles |
| Nov 15 | Cover, support, two connectors | No assembly reference confirms location. |
| Nov 30 | Pure silicone mold | Width 15 and gauge 30 in filename, 476 triangles |

## Original STL files

S08 identifies the project meshes. Their names describe intended use. Body1, Connector1, Connector2, Support1 and Cover1 have no verified mounting position.

| ID | Source path | Modified | Triangles | XYZ span | First match |
|---:|---|---|---:|---|---|
| 1 | `Tester/3DPrinting/Original-grip(Moving-upper).stl` | 2026-09-24 | 2480 | 47.000 × 106.138 × 14.950 | — |
| 2 | `Tester/3DPrinting/Original-grip(Moving-lower).stl` | 2026-09-23 | 1408 | 47.000 × 106.028 × 11.950 | — |
| 3 | `Tester/3DPrinting/Original-grip(Fixed-upper).stl` | 2026-09-23 | 2168 | 42.000 × 106.138 × 14.950 | — |
| 4 | `Tester/3DPrinting/Original-grip(Fixed-lower).stl` | 2026-09-23 | 1216 | 79.000 × 106.028 × 17.950 | — |
| 5 | `Tester/3DPrinting/3DPrinting/Grip(Moving-upper).stl` | 2026-09-28 | 1492 | 50.000 × 130.000 × 16.950 | — |
| 6 | `Tester/3DPrinting/3DPrinting/Grip(Moving-lower).stl` | 2026-09-28 | 2292 | 50.000 × 130.000 × 12.950 | — |
| 7 | `Tester/3DPrinting/3DPrinting/Grip(Fixed-upper).stl` | 2026-09-28 | 1444 | 50.000 × 130.000 × 16.950 | — |
| 8 | `Tester/3DPrinting/3DPrinting/Grip(Fixed-lower).stl` | 2026-09-28 | 1164 | 70.000 × 130.000 × 31.000 | — |
| 9 | `Tester/3DPrinting/3DPrinting/Fixed-brace-rev.stl` | 2026-09-28 | 1328 | 95.000 × 87.000 × 80.000 | — |
| 10 | `Tester/3DPrinting/Fixed-brace.stl` | 2026-10-14 | 1672 | 105.000 × 87.000 × 80.000 | — |
| 11 | `Tester/3DPrinting/Fixed-brace-rev-rev.stl` | 2026-10-17 | 1672 | 105.000 × 87.000 × 80.000 | `Tester/3DPrinting/Fixed-brace.stl` |
| 12 | `Tester/3DPrinting/Fixed-lower-revised.stl` | 2026-10-17 | 1152 | 73.000 × 130.000 × 31.000 | — |
| 13 | `3DPrinting-revised/Moving-upper.stl` | 2026-10-30 | 1456 | 50.000 × 140.000 × 29.950 | — |
| 14 | `3DPrinting-revised/Moving-lower.stl` | 2026-10-30 | 2208 | 50.000 × 140.000 × 12.950 | — |
| 15 | `3DPrinting-revised/Fixed-upper.stl` | 2026-10-30 | 1496 | 50.000 × 116.000 × 29.950 | — |
| 16 | `3DPrinting-revised/Fixed-lower.stl` | 2026-10-30 | 1370 | 88.000 × 116.000 × 39.000 | — |
| 17 | `3DPrinting-revised/Flat-mold-upper.stl` | 2026-11-01 | 1112 | 120.000 × 70.000 × 5.000 | — |
| 18 | `3DPrinting-revised/Flat-mold-lower.stl` | 2026-11-01 | 1012 | 120.000 × 70.000 × 5.625 | — |
| 19 | `3DPrinting-revised/Body1.stl` | 2026-11-01 | 1112 | 120.000 × 70.000 × 5.000 | Same triangle count and span as ID 17, different hash |
| 20 | `3DPrinting-revised/Dumbbell-mold-W15,Gauge30_Pure-silicone.stl` | 2026-11-30 | 476 | 120.000 × 70.000 × 5.500 | — |
| 21 | `Adjustable-fixed-lower.stl` | 2026-11-14 | 1494 | 81.000 × 116.000 × 46.000 | — |
| 22 | `Cover1.stl` | 2026-11-15 | 384 | 180.000 × 50.000 × 96.000 | — |
| 23 | `Support1.stl` | 2026-11-15 | 48 | 180.000 × 50.000 × 184.000 | — |
| 24 | `Connector1.stl` | 2026-11-15 | 260 | 13.000 × 60.000 × 113.500 | — |
| 25 | `Connector2.stl` | 2026-11-15 | 308 | 13.000 × 60.000 × 21.500 | — |

## Duplicates and interchangeability

Only Fixed-brace and Fixed-brace-rev-rev share a digest in the original set, leaving 24 distinct files. The successive upper pairs span 106.138/106.138, 130/130 and 140/116 in Y. Check units, hole spacing and fit before combining revisions. The [7z members](archive-members.csv) add no new designs. Fusion references changed from v5 to v10 for the moving grip and v3 to v6 for the fixed grip before the first dated STL on September 23. No export log ties each mesh to a specific revision.

## Supplementary directory

Of 33 additional paths, 22 match the original inventory. The combined 58 paths represent 35 distinct contents. [Additional sources](docs/additional-sources.csv) gives every path, digest, triangle count and match.

| Additional files | Spans in mesh units | Check |
|---|---|---|
| Four Grip halves | Uppers 50 × 130 × 15.95, moving lower 50 × 130 × 11.95, fixed lower 70 × 130 × 30 | Each height differs by one unit from the corresponding nested original. |
| Original-grip(Moving-upper) | 47 × 106.138 × 14.95 | 2,528 triangles versus 2,480. Confirm the matching lower. |
| Fixed-brace and Fixed-brace-rev | 71 × 80.2 × 64 and 95 × 86 × 80 | Verify height and foot holes. |
| Serrated upper/lower, wide 20 and narrow 12 | Upper 120 × 70 × 5, lower 120 × 70 × 5.625 | Similar to flat mold spans. Intended pairing remains unknown. |
