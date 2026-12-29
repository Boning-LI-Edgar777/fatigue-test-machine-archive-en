# Test records and reproducible calculations

## November 2, 2026 · 19:34

The specimen comprised elastic fabric between two silicone layers, 12 mm wide and 4.3 mm thick. The reported one-way stroke was 45 mm. The gauge and transition regions together measured 60 mm (30 + 30). Dividing stroke by free length gives a nominal extension of 75%. No independent measurement of local strain in the narrow section is available.

S21 describes a small edge notch near the transition at about 4,400 cycles and increasing tearing through 5,000. The operator stopped the test before separation. The first visible damage was reported without synchronized images or crack-length measurements. No predefined crack threshold was measured, so neither rupture life nor a crack growth rate follows from this observation.

### Records for the same run

[S18–S22](../evidence.md) refer to originals in `Tester/control_test/fatigue_control/logs/` and `Test-reports/`. The [inventory](test-inventory.csv) contains statistics and hashes for these files. The full November 2 logs are external.

| Source | Recorded values | Use |
|---|---|---|
| S18 `results_20261102_193402.csv` | Target 10,000. Manual stop at 5,000 and 8,514.0 s. Emergency stop at 5,000 and 8,547.7 s. | Two events in one run. Use the manual stop for average count frequency. |
| S19 `samples_20261102_193402.csv` | 854,876 rows. Maximum `force_N` 19.80 N and maximum `cycle_peak_N` 20.24 N. | Largest exported reading and largest reported cycle peak, respectively. Neither has independent force calibration. |
| S20 `cycles_20261102_193402.csv` | 4,998 consecutive labels from 2 to 4,999. First `period_ms=0`. | Labels 1 and 5,000 are absent. Excluding the initial zero, the median of 4,997 periods is 1,703 ms. |
| S21 and S22 | November 2 reports 8,516 s, about 0.58 Hz, 34.7 cycles/min and 95 rpm. November 6 repeats the text, tables and image. | One observation. The separate long S23 log has no established specimen match. |

**Elapsed time.** State 1 first appears at 2.559 s and last appears at 8,516.539 s. Their difference is 8,513.980 s, consistent with 8,514.0 s to one decimal. States 0 and 7 follow. Sampling ends at 8,582.507 s. The report's 8,516 s is close to the last state-1 timestamp. Its time origin and rounding convention are unknown.

**Frequency.** 5,000 / 8,514.0 = 0.5873 Hz or 35.24 cycles/min, averaging 1.703 s per count. Using 8,516 s gives 35.23 cycles/min. Neither calculation reproduces 34.7. The reported 95 rpm describes the motor. Screw lead, gearing and dwell are insufficiently documented to reconstruct cycle frequency from speed.

**Force.** The maximum S20 `peak_N` is 20.20 N, matching S18 `peak_max_N`. The arithmetic mean over 4,998 exported peaks is 18.874 N. The result row gives `peak_avg_N=18.90`. Two cycles are absent and the exact internal sample set and rounding are unknown.

### Other files with specimen ID S-20261102-01

The following timestamps identify separate sessions. It is unknown whether they used the same physical specimen.

- **November 2, 19:20**, `20261102_192023`. The material note says about 90 mm extension. The result lists 119.1 s, 4,679 counts, 19.80 N maximum and 0.30 N average peak. There are 809 adjacent count increases greater than one and only 70 cycle rows. Check timing and continuation history.
- **November 5, 18:48**, `20261105_184856`. Both result rows give five counts and 0.00 N peaks at 49.7 and 79.8 s. The 10,043 sample rows have a maximum `force_N` of 0.59 N. The cycle table has only a header. Specimen installation is unknown.

## November 10 example

[Samples](../examples/samples.csv) and [historical summary](../examples/legacy_cycles.csv) are byte-preserving copies from S24, `try_test/logs/Specimen-test01/`. Their checksums match the [source index](../file-index.csv). Firmware v5.49 and a 30 Hz output rate were recorded. The UI 5.50 export method reproduces the historical summary byte for byte, but the actual UI build was not logged.

| File order | Interval (s) | Counter | Contiguous groups | Maximum sample (N) |
|---|---|---|---:|---:|
| First sequence | 0.000–50.832 | 0 to 5 | 6 | 4.76 |
| After reset | 50.865–110.996 | 0 to 5 | 6 | 4.50 |

The historical export groups by label. Label 0 combines 380 rows at 0.000–12.572 s with seven at 50.865–51.063 s. Its 51.063 s span includes intervening labels and cannot represent a single cycle period.

In `meta.json`, `cycles=6` matches the distinct labels, `cycle_count=5` the final label and `peak_force_N=0.67` the last group's maximum. The [screen](../assets/console.png) shows 3,354 rows. Metadata and CSV both show 3,355. The reason for the difference is unresolved.

Keep file order. Start a segment when time or count decreases and a group whenever the label changes within a segment. Keep label zero and incomplete end groups. Compute the arithmetic mean of points and last minus first time within each group. Check gaps, jumps, idle intervals and complete traversals against independent events.

## Inventory and overlap

[277 CSV paths](test-inventory.csv) comprise 221 original entries and 56 additions. They represent 188 distinct SHA-256 values. Different hashes can still describe overlapping exports.

| Table type | Files | Header only | Distinct hashes |
|---|---:|---:|---:|
| Samples | 123 | 8 | 109 |
| Cycles | 86 | 51 | 37 |
| Stop events | 63 | 26 | 39 |

Two schedules and three empty files complete the inventory. The 23,844,798 sample rows include duplicates and overlapping intervals. In all 16 packages with metadata, row counts agree with `samples` and `cycles`, while `peak_force_N` differs from the maximum of `force_N`.

There are 63 sample files starting with `t_s` and 60 with `t_ms,time_s`. Use `t_s` or `time_s` for seconds and select other columns by name. The spreadsheet letters below apply only to the example.

| Source | Observation | Restriction |
|---|---|---|
| S31, 50% I-notch specimen 1, folders ending _3, _4, _5 | Files of 299,443 and 850,915 rows are exact byte prefixes of the 2,351,727-row export. Its final label is 20,000 with 105 time reversals. | Keep snapshots separate. Do not sum them as independent tests or treat the last label as verified travel. |
| S31, `Data1/fatigue_20261121_110711` | Starts at 4,191 and ends at 36,985 with 130 time reversals and one count jump. | Prior loading and reset causes are unknown. Last time is insufficient to infer active duration. |
| S32, `Fatigue-life-notes.docx` | Width 15 mm, original gauge 30 mm and initial single-edge I-notch 3 mm. Observations near 90% extension. Some filenames specify 50%. | Missing run IDs prevent assigning the 20,000 observation to a 50% file or distinguishing repeat and resumed tests. |

A reversal is a decrease between adjacent times. A jump is a count increase greater than one. No interpolation, despiking or concatenation was applied. Supplementary firmware is labeled v5.49. UI copies labeled 5.50 can have different hashes. Use run-specific readbacks. [Sources](additional-sources.csv) · [Discrepancies](../discrepancies.md)

## Spreadsheet procedure

Work on a copy and keep the original row order.

1. Import [samples.csv](../examples/samples.csv) as comma-separated UTF-8 with its header. B is relative time, C force, E cycle.
2. Put 1 in G2 and H2. Enter `=G2+IF(OR(B3<B2,E3<E2),1,0)` in G3 and `=H2+IF(OR(G3<>G2,E3<>E2),1,0)` in H3. Fill down through row 3356. G identifies segments and H contiguous groups.
3. Verify G3356 = 2, H3356 = 12 and E3356 = 5. `=MAX(C2:C3356)` returns 4.76 N. `=MAXIFS(C2:C3356,H2:H3356,12)` returns 0.67 N. Alternatively filter H to 12 and use `=SUBTOTAL(104,C2:C3356)`.
4. Check the 387 observations under label 0 in [legacy_cycles.csv](../examples/legacy_cycles.csv) against the two groups of 380 and seven. Save the recalculation separately.
