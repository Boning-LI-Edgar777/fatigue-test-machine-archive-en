# Evidence register

Use the source number and the [file index](file-index.csv) together. English aliases describe paths relative to the original `lab/` collection. The index preserves row order, byte counts and SHA-256 values. S30–S33 supplement or reuse the original inventory. Treat specimen IDs and acquisition intervals separately from file counts.

## Sources

In S11–S24, control directories are under `Tester/control_test/`. Portable refers to `Fatigue-console_Portable/`. Folders named logs and Test-reports for November 2 are under fatigue_control.

| ID | Original or link | Category and purpose | Qualification |
|---|---|---|---|
| S01 | Procurement-list(3).pdf | Six-page selection and quote record, eight items on page 5 | No order, invoice or receipt. Page 4 shows 12.56. |
| S02 | Tester/Tester.f3z through Tester4.f3z | Five assemblies, reference versions, timestamps, previews | External references omit internal geometry. |
| S03 | Early-parts/Early-tester1-version(No-fixed-grip).f3z and Early-tester2-version.f3z | September 1 design exploration | No run established. |
| S04 | Tester/image_1789544946914.pdf | September 16 assembly browser, motion module and hardware | Truncated item names cannot establish installed hardware. |
| S05 | Tester/Tester-grip(Moving).f3d and Tester-grip(Fixed).f3d | Custom grip sources and previews | No mesh export log or installation sign-off. |
| S06 | Tester/Load-cell.f3d | Purchased-part interface placeholder | Authorship and delivery unknown. |
| S07 | Tester/WX-DY-8-4080A-100(_BB).stp | 40 × 80 × 100 mm upright model | Check delivered section separately. |
| S08 | 3DPrinting-revised, Tester/3DPrinting and five root STL files | 25 structural and tooling meshes | Scale, material and actual prints unverified. |
| S09 | Tester/Dumbbell-mold variants, Flat-moldv3.1, Serrated-plate-v3 and cylindrical molds | Tooling and grip face history | No as-molded dimensions or weights. |
| S10 | New-grip2.step, New-grip3.step and Early-selection | Two early grips, two plate designs and six catalog candidates | No order or external reference identified. |
| S11 | Portable/fatigue_p7/fatigue_p7.ino | v5.56 pins, scaling, protections, mode 3, watchdog | Read actual board version. |
| S12 | fatigue_control/fatigue_p7/fatigue_p7.ino and _backup_v2 | Firmware history v4.2–v5.38 | Names and headers can differ. |
| S13 | Portable/v3/README.md, v3/lite_main.py and Instructions-Portable.txt | UI 5.50, dependencies, controls, wiring | Instructions line 66 says v5.51 versus packaged v5.56. |
| S14 | Portable/v3/HANDOVER.md | November 2 handover and module roles | Earlier v5.26 and 4 s watchdog. |
| S15 | Portable and try_test copies of lite_settings.json | All three saved monitoring settings zero | See [initialization and readback](docs/interfaces.md). |
| S16 | fatigue_control/adc_test/adc_test.ino and try_test/led_ldr_test/led_ldr_test.ino | ADC and lighting diagnostics | No reference calibration. |
| S17 | .workbuddy/memory/2026-11-02.md, 2026-11-09.md and 2026-11-10.md | Development dates, radio and lighting | Cross-check with code. These notes are not measurements. |
| S18 | logs/results_20261102_193402.csv, results_20261102_192023.csv, results_20261105_184856.csv | Run-level events, counts, peaks, time and specimen ID | Separate manual and emergency stop events. ID reused. |
| S19 | logs/samples_*.csv for the same three timestamps | Time, state, instantaneous indication and cycle peaks | No independent calibration or local strain. |
| S20 | logs/cycles_20261102_193402.csv | 4,998 cycle rows, peak, mean and duration | Labels 1 and 5,000 absent. |
| S21 | Test-reports/2026-11-2_01.docx and corresponding summary PDF | Geometry, 45 mm, 5,000 counts, 8,516 s, 95 rpm, four proposals | Damage at 4,400 was observed. Continued fabric load bearing is a hypothesis. 75% is nominal. |
| S22 | Test-reports/2026-11-6_01.docx | Same report with reduced image | One observation together with S21. |
| S23 | logs/fatigue_20261106_22_40_27_01Specimen-3h25min.csv and fatigue_20261106_120014.csv | Long and short November 6 recordings | No corresponding result or metadata. Duration differs from name. |
| S24 | try_test/logs/Specimen-test01 | November 10 snapshot, v5.49, 30 Hz, count 5 | UI build missing. Screen 3,354 versus metadata 3,355 samples, six labels and peak 0.67 N. |
| S25 | HC-12-kit | 24 vendor documents, drivers and examples including eight packages | Delivery, module revision and installation unknown. |
| S26 | References/Fatigue-references.pptx | Four slides created September 5 by Edgar | Standards summarized on slide 2 require verification against original publications. |
| S27 | References PDFs and Fatigue-references.zip | 14 papers, 13 in ZIP plus slides | Use original bibliographic fields. |
| S28 | Legacy-tester-report_Design_Procurement_Assembly.docx | Secondary source for finding earlier claims | See [issue 32](discrepancies.md). |
| S29 | [Files](file-index.csv) and [archive members](archive-members.csv) | Initial survey excluding archive itself and six unrelated CAD files | Later Final folder outside this count. |
| S30 | [Final](docs/final-components.csv) | Four machine components and two molds identified December 25 | November 2 hardware still unknown. |
| S31 | [Test inventory](docs/test-inventory.csv) | 277 CSV paths, 221 original and 56 additional | Partial and overlapping saves exist. |
| S32 | [Additional sources](docs/additional-sources.csv) | 33 print candidates, 15 metadata files, two software copies, one laboratory note | Matching names cannot establish run identity. |
| S33 | [Samples](examples/samples.csv) and [summary](examples/legacy_cycles.csv) | Original S24 files Specimen-test01.csv and Specimen-test01_cycles.csv | Same SHA-256 as source. No additional test. |

## Literature

English title and publication translations below identify the original works. Names are given in source order. Bibliographic fields come from the PDF title or copyright pages. Missing fields were not inferred from filesystem dates. Six works appear in S26 slides 2–4. The ZIP omits Al-Raheem.

| Authors | Work | Publication and identifier |
|---|---|---|
| Saddam K Al-Raheem, Muhsin J Jweeg, Abdul kareem F Hassan | Design and Construction of Device for Rubber Material Fatigue Test | 2021, IOP Conference Series: Materials Science and Engineering 1094, 012173, INTCSET 2020. DOI 10.1088/1757-899X/1094/1/012173 |
| Zhu Dongsheng | A simple biaxial fatigue loading device | 1996, Journal of Wuhan University of Metallurgical Science and Technology 19(2), 236–239 |
| Wang Wentao, Xiao Suhua, Huang Jianlong, Xie Xinxing | Fatigue life prediction of rubber isolators under uniaxial tension | 2014, Journal of Vibration and Shock 33(5), 24–30, 75. DOI 10.13465/j.cnki.jvs.2014.05.005 |
| Zhang Yang, Zhao Yuanzheng, Di Quanwei, Liang Zhuo, Yu Ming, Sun Xinlei | Finite-element development of a rubber bushing fatigue fixture | 2022, Engineering & Test 62(2), 111–113. DOI 10.3969/j.issn.1674-3407.2022.02.035 |
| Fang, translated abstract | Rapid fatigue tester | Original Metal and Materials 1971, 5(9), 302. Translation p. 18, journal and year unknown |
| Zhang Liwei, Changchun Research Institute of Testing Machines | A compact tensile grip for fatigue testers | 1989, Testing Technology and Testing Machines (2), 28 |
| Wang Guibin, Liu Zhihua, Wang Tingting, Li Ziming | Crank-slider mechanisms in fatigue testers | 2015, Engineering & Test 55(3), 99–103. DOI 10.3969/j.issn.1674-3407.2015.03.027 |
| Cao Jianping, Yan Meng, Zhang Hongbo, Wang Jin | Crank-rocker mechanism in a fatigue tester for elastomer products | 2009, Machine Design and Research 25(4), 30–32. DOI 10.13952/j.cnki.jofmdr.2009.04.019 |
| Zu Haiying, Geng Chunli, Wang Mingqi | Predicting fatigue life of rubber materials | 2017, Machine Design and Manufacturing Engineering 46(6), 116–119. DOI 10.3969/j.issn.2095-509X.2017.06.027 |
| Li Jia, Yong Zhanfu, Wang Qingchun, Xie Yimeng | Design of a rubber fatigue tester and development of a fatigue life model | 2018, Rubber Science and Technology (3), 12–18. Cites GB/T 1688—2008 |
| Zhu Ming, Jiangsu Mingzhu Testing Machinery | History, present status and development of rubber testing machines | 12th China Rubber Fundamentals Symposium, abstract SS03, p. 52. Year unknown |
| Xie Xinxing, supervisor Shangguan Wenbin | Evaluation and prediction of uniaxial fatigue life of rubber isolators | South China University of Technology, master's thesis, 91 pages, submitted June 2, 2011 |
| Huang Kai, Yang Haibo, Tian Ming, Zhang Liqun | Multiaxial fatigue life calculation and optimization of silicone rubber composites | 2022, China Synthetic Rubber Industry 45(2), 85–90. DOI 10.19908/j.cnki.ISSN1000-1255.2022.02.0085 |
| Liu Haijun, Li Jinglu | Resonant crankshaft bending fatigue tests and dynamic simulation | 2012, Internal Combustion Engine & Powerplant (1), issue 127, 42–44, 54 |

## Coverage and methods

The historical index contains 18,676 records totaling 2,055,302,044 bytes (about 1.91 GiB). Of 6,454 distinct hashes, 5,215 occur at multiple paths. Excluding dependencies and runtime artifacts leaves 418 files and 21 duplicate groups. Examples include duplicate braces, serrated plates, images, reports and software copies.

| Category | Files | Scope |
|---|---:|---|
| Dependencies and runtime artifacts | 18,258 | Libraries, vendored packages, backup dependencies, cached plots. Indexed by directory and hash without individual semantic review. |
| Test records | 232 | Reports, logs, plots and 178 archived entries |
| Controls | 71 | Firmware, UI, instructions, backups and development |
| Structural design and PLA | 43 | 25 STL, 15 F3D, two STEP, one 7z |
| HC-12 | 24 | Vendor reference pack |
| Literature | 16 | 14 PDFs, slides, ZIP |
| Assemblies | 9 | Seven F3Z, one PDF and one ZIP |
| Third-party code | 9 | Examples or dependencies |
| Selection candidates | 6 | Early drive and joint models |
| Source designs | 4 | Early parts |
| Purchased-part models | 2 | Load cell and upright |
| Secondary report and procurement | 2 | One each |

Top-level totals are Tester 18,599, HC-12-kit 24, References 16, Early-selection 8, 3DPrinting-revised 8, Early-parts 5 and 16 at root. The six Final designs are separate.

| Package | Entries | Comparison |
|---|---:|---|
| Portable console ZIP | 5,614 | All match local files, November 18 at 23:09 |
| Literature ZIP | 14 | Thirteen PDFs and slides match |
| Tester.zip | 5 | Matches September 16 collection |
| 3DPrinting.7z | 5 | September 28 set, all match |
| Eight HC-12 subpackages | 170 | Four members match same-named external files |
| Total | 5,808 | Twelve packages |

The original survey recorded relative paths, size, SHA-256 and local modification times recursively. PDF text and rendered pages, Office XML and media, Fusion metadata and previews, STEP headers and points, STL vertices, CSV records and control constants supplied the primary evidence. Archive entries were inspected with bsdtar and hashed. F3Z dates are UTC and take precedence over filesystem dates. CAD geometry was not regenerated in Fusion or SolidWorks. No separate payment, delivery, weighing, dimensional or calibration certificates were available. See [open questions](discrepancies.md) and [verification](docs/verification.md).

## Images

The original images below retain their source text. English labels follow the visual order of the controls.

### S02 · First assembly

![First assembly](assets/assembly-v1.png)

September 16, 2026, 07:10:56 UTC. Root v12, grips v5/v3 and cell v1. The stage and motor sit on a horizontal base with flat jaws, a rounded fixed opening and right upright. No external 4080 reference or dimensioned fastener schedule. Extracted from the root `Previews/big.png` of Tester.f3z.

### S02 · Last September assembly

![September 22 assembly](assets/assembly-v4.png)

September 22, 12:59:25 UTC. Root v27, grips v10/v6, cell v1 and upright v4. Slots on the moving plate, a curved opening and three reinforcing ribs on the fixed support distinguish this view. Source is the root `Previews/big.png` of Tester4.f3z. The December selection is recorded separately.

### S04 · Fusion assembly browser

![Fusion component tree and early frame](assets/assembly-tree.jpg)

September 16 at 15:49:06 UTC+8, rendered from page 1 of image_1789544946914.pdf. The left browser lists the guide-shaft screw module, grip assembly, origin, fixed grip and moving grip. Expanded nodes show document settings, origin, relationships, bodies, sketches and component references. The cube reads “Front”. Fastener fragments 91828A241, 92855A519 and 91310A533 identify model references only.

### S21 · Grip and specimen

![Black specimen entering a printed jaw](assets/grip-photo.jpeg)

The November 2 report was created at 15:06 UTC. Its original `word/media/image1.jpeg` shows a layered, rough-edged printed jaw, dark specimen, spring, wiring and extrusion. The 3,072 × 4,096 image lacks a scale and EXIF time. It cannot establish load, travel, crack location, timing or the mesh revision. S22 reuses a 672 × 896 version.

### S24 · Acquisition console

![November 10 console](assets/console.png)

November 10, 18:17:52 Beijing time. The original screen and local timestamp agree. The accompanying metadata identifies firmware v5.49. No UI revision is recorded.

| Screen location | English reading, left to right |
|---|---|
| Header | Fatigue test bench, YF-31 P-3 single reciprocation, Beijing time, serial port COM5 CH340, Refresh, Disconnect, Ready |
| Four indicators | Cycle count 5, current force 0.0 N, current peak 0.7 N, home active and far end inactive |
| Chart | Force (N) versus time (s), sampling 30 Hz, firmware 30 Hz, follow latest |
| Main buttons | Start, Stop, Emergency stop |
| Run settings | Specimen/file Specimen-test01, maximum 5 cycles, wait 5 s per trip, Apply, firmware 5.0 s |
| Recording | Autosave every 10 minutes, link timeout off, no-cycle protection off, break monitor off, 3,354 rows and 0.8 MB |
| File controls | Save data, Open history, Choose directory, awaiting initial save |
| Status | Firmware accepted five cycles and 5.0 s dwell, settings stored |

The display rounds 0.67 N to 0.7 N. The CSV contains one more row than the display. See the [calculation](docs/data-review.md).
