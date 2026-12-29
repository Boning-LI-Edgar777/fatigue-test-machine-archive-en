# Horizontal uniaxial tensile fatigue tester

A screw-driven stage moves one grip back and forth. A load cell connects the opposite grip to a fixed upright. An Arduino Uno reads force and end switches, while the console logs time, force and cycle number. The rig was designed for silicone and silicone–fabric specimens.

![September 22 assembly with the stage on the left and the fixed grip and upright on the right](assets/assembly-v4.png)

## What you can reproduce

[Recalculate the November 10 example](docs/data-review.md) using the two CSV files in this repository. The 3,355 readings contain two sequences numbered 0 through 5. The maximum over all samples is **4.76 N**. The maximum in the last contiguous group is **0.67 N**.

The full CAD files, software package and other original logs remain in the project collection. This archive provides [source references](evidence.md) and checksums. Physical replication requires those originals, as-built measurements and independent checks of the load and travel limits.

## Rebuilding the rig

- [Design history](design.md) · [CAD revisions](cad.md) · [Final component hashes](docs/final-components.csv)
- [Eight quoted items, CNY 700](procurement.md) · [Print inventory](prints.md) · [Assembly](assembly.md) · [Open questions](discrepancies.md)
- [Control and acquisition interfaces](docs/interfaces.md) · [Verification protocol](docs/verification.md) · [Blank record sheets](docs/records.md)

The archived firmware is v5.56 and the portable interface is 5.50. Check the installed versions and settings before testing.

## Interpreting the November 2 test

The report describes an edge notch at about 4,400 cycles. The operator stopped the machine at 5,000 before complete separation. This observation documents damage progression. **Cycles to rupture were not measured.** Force accuracy and permissible load still require verification.

## Citation and access

Use [CITATION.cff](CITATION.cff) and identify the commit. For individual tests, include the source ID, original file SHA-256, measured field and stopping event. [Test inventory](docs/test-inventory.csv) · [Archive maintenance](docs/maintenance.md) · [Revision history](CHANGELOG.md)

This English edition follows source revision `14870cc3b033d089cdc6294d5cb55c21d13e4a96`. English path labels correspond to the same records by row and checksum. Original images retain their on-screen text, with [English captions and a control legend](evidence.md#images).

The repository is publicly readable. No open license is granted. Third-party materials remain subject to their respective rights.
