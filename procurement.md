# Sourcing parts for the build

I sourced the drive, electrical and frame components around the layout I modeled. The purchasing list records which sizes and options I chose. The grip halves, brace and molds have separate design records, so they can be traced alongside the standard parts at each assembly interface. [Design history](design.md) · [Print inventory](prints.md)

Edgar compiled `Procurement-list(3).pdf` (S01) on October 8, 2026 at 18:29:42. Pages 1–4 combine product pages, selected options, customer-service messages and project CAD images. Page 5 summarizes quotes. Page 6 has only a page number. The timestamp dates the document. There is no order number, payment, freight invoice or receiving inspection.

The page 5 total is **CNY 700.00** (170 + 132 + 57.50 + 95 + 164 + 34 + 34.50 + 13). Unquoted items may have been bundled, drawn from stock or sourced separately. Their origin remains open.

## 1. Quoted items

| ID | Item and quantity | Selected specification and alternatives | CNY | Location, purpose and evidence |
|---|---|---|---:|---|
| 1 | One stage and motor | 1610-100 mm effective travel, motor included. Alternatives shown include 1610-50/200 and 1605-400/500/600. | 170.00 | S01 pp. 1, 5. Carriage drives the lower moving jaw. The earlier 775 candidate is excluded. |
| 2 | One integrated stepper controller | YF-31 integrated board. Main board alone 76, option with black remote 153. | 132.00 | S01 pp. 1, 5 and S11. D9/D8 direction signals and D2 stop. Panel P-3. |
| 3 | One DC supply | Listed as 24 V, 4.5 A. MEAN WELL LRS-100-24, JD item 10160558622868. Displayed 85.72, discounted 57.50, estimated delivery Oct 11. | 57.50 | S01 pp. 2, 5. Motor power. Transmitter image also says DC 24 V. Actual terminals and installation require inspection. |
| 4 | One force cell | 0–20 kg, M8×1.25 holes. Image gives width 13, height 63.5 and length 51 mm. 0–5 and 0–10 kg alternatives at 80. | 95.00 | S01 pp. 2, 5 and S06. Between fixed grip and upright. CAD placeholder only. |
| 5 | One transmitter | Single-channel 0–5 V, GJ-4057A analog weighing transmitter. DC 24 V supply. Product family also lists 0–10 V and 4–20 mA. | 164.00 | S01 pp. 3, 5 and S16. Conditions the sensor signal for Uno A0. |
| 6 | One base extrusion | Silver European-profile 2080, custom 600 mm. Seller message confirms one length at 34. | 34.00 | S01 pp. 3, 5 and S02. Common mounting datum for stage and fixed support. |
| 7 | One side support stock length | Silver European-profile 4080, 500 mm listing. Seller specifies a minimum 500 mm order with a requested 100 mm cut and possible return of offcut. 550 mm option 37.70. | 34.50 | S01 pp. 4, 5 and S07. Fixed 40 × 80 × 100 mm upright. No cutting or delivery record. |
| 8 | One four-piece set | Silver European-profile 2040 end plates. Page 4 shows 12.56 for four at 3.14 each. | 13.00 | S01 pp. 4–5 and S04. End connections. Mounting positions, slot compatibility and hardware unconfirmed. |

### Reconciliation

1. The listing does not define “1610”. Confirm diameter and lead from a drawing or actual part.
2. Motor model, phase count, step angle, current and driver microstep/current switches are undocumented.
3. The upright and the 500 mm listing refer to one stock item. The nominal difference is 400 mm before cutting loss. Offcut delivery is unknown.
4. Check 2040 plate holes, slots and bolts against both 2080 and 4080.
5. Substituting the screenshot price for item 8 gives CNY 699.56. The plan retains page 5. Actual cost remains unknown.

## 2. Requirements outside the quote

| Component | Source and function | Missing information |
|---|---|---|
| Uno CH340 and USB data cable | S11/S13, controller and PC connection | Board ID, cabling, power and source |
| Two end switches | S11 lines 24–32, 78–79, D5/D6 active low | Type, contacts, brackets and measured locations |
| Physical emergency stop | S11 line 32 mentions the power circuit | Hardware, wiring, isolation and test record |
| HC-12 pair and PC adapter or test stand | S17, S25. FU1 at 115200, separate 5 V plan | Module revisions, actual purchase and runs using radio |
| Common-anode RGB LED, light sensor, divider and resistors | S11 lines 83–110 and S16. D4/D7/D12, A2 instead of A1, thresholds 620/520. | Quantities, component ratings, 10 kΩ divider and as-built wiring |
| PLA | S08/S32, jaws, braces and molds | Grade, color, mass, layer height, walls, infill, orientation and printer |
| Silicone, elastic fabric, cutting and release materials | S21 table 1, 12 × 4.3 mm composite cross section, mold records | Formulation, proportions, cure, fabric orientation and lots |
| Bolts, nuts, washers, T-nuts, adapters | S04 shows McMaster fragments 91828A241, 92855A519 and 91310A533. S01 gives the cell thread. | Count, length, grade, position and actual supplier |
| Wires, plugs and protection | S11 and S17, supply and signal connections | Wire gauge, colors, terminals, 5 V source, fusing and grounding records |

## 3. Vendor material and third-party models

### HC-12

The only identifiable vendor bundle is `HC-12-kit/` (S25, 24 files, about 30.5 MB). Delivery with a purchase is unconfirmed.

- Manuals include V2.6_180905 (10 scanned pages), HC-12V2.6 (13 pages), V3.0_20230506 (9 pages) and V4.0_260330 (12 pages).
- Tools include HC-T terminals V2.6 and V2.8, HC-T drivers, HID V3.2 and a generic PC terminal.
- Serial examples cover 51, STM8, AVR, MSP430 and STM32. The bundle includes `HC-XX-220926.LIB` and Arduino lamp-control notes.
- Images show V3.0, V4.0 and earlier V2.6 boards, plus a quick HC-T guide and contact file.

The 26-byte terminal capture dated 11-10 21:21:41 contains two `OK+B115200` responses. November 9 development notes discuss radio selection and November 10 notes cover serial, wireless and lighting tests. Neither identifies a purchase or a particular wireless fatigue run.

### Model classification

The cell F3D and upright STP provide interface references for items 4 and 7. The upright header mentions CADENAS PARTsolutions and CC BY-ND 4.0. The six drive, joint and screw candidates in [CAD section 2.5](cad.md) are absent from both the quote and external references. File generators alone do not establish vendor delivery, authorship or permission to redistribute a model.

### Missing manufacturer records

Use S01 dates and page numbers because marketplace short links may expire. The 18,676 indexed paths contain no independent YF-31 manual or switch chart, power supply datasheet, cell/transmitter manual or calibration certificate, stage drawing or motor table, or original profile and plate drawings or certificates. Check each interface against hardware before [assembly](assembly.md).

## 4. System cross-reference

| System | Quote IDs | Additional requirements |
|---|---|---|
| Frame | 6, 7, 8 | Fixed brace, slot bolts and nuts |
| Linear drive | 1 | Mounting bolts and coupling if not bundled |
| Motion and power | 2, 3 | Uno, USB, switches, independent stop, terminals |
| Grips | Custom halves | Filament, fasteners and adapters |
| Force | 4, 5 | M8×1.25 interfaces, shielded wiring, reference force |
| Specimen | None | Mold pair, silicone, fabric and release/cutting tools |
| Optional radio and lighting | None | Modules, RGB components, light sensor and 5 V supply |
