# Designing and building a uniaxial fatigue tester

I designed, modeled, sourced the parts for, assembled and ran this horizontal tensile fatigue tester on my own. I built it to cycle silicone and silicone–fabric specimens in tension. A screw stage moves one grip. The other grip transfers the reaction through a load cell into a fixed upright. An Arduino Uno reads force and end switches, and a PC console logs the run.

![September 22 CAD assembly showing the drive and moving grip on the left and the braced upright on the right](assets/assembly-v4.png)

## How I built it

1. **Choose the layout.** I considered a motor and lead-screw assembly before choosing a motorized screw stage. A 600 mm 2080 extrusion serves as the base for the stage and a short 4080 upright. Keeping the load cell at the fixed end gives it a direct connection to the upright. [Design decisions](design.md)
2. **Model the frame and grips.** The first Fusion assembly had no fixed grip. Across five later assembly snapshots I added the upright reference and revised both grips. I developed split jaws, a fixed-side brace and separate specimen molds, then selected four final machine models and two molds. [CAD revisions](cad.md) · [Print inventory](prints.md) · [Final designs](docs/final-components.csv)
3. **Source standard parts.** The eight-item quotation covers the stage and motor, driver, power supply, force sensor, transmitter and three frame items. It totals CNY 700, with a 100 mm cut requested from the quoted 500 mm 4080 stock. The archive records the quoted cost. [Procurement record](procurement.md)
4. **Fit the parts and wire the controls.** The lower moving jaw mounts on the carriage. At the other end, the cell connects the fixed grip to the braced upright. I integrated the YF-31 driver, end switches and force acquisition around the Uno, then brought up the wired console. The archive also records the later HC-12 option. [Assembly sequence](assembly.md) · [Control interfaces](docs/interfaces.md)
5. **Operate the assembled rig.** I used the bench to cycle a silicone–fabric specimen and record force. The November 2 run was stopped manually when the counter reached 5,000. [Grip and specimen photograph](assets/grip-photo.jpeg) · [Run record](docs/data-review.md)

## Replication and citation

This archive contains assembly previews, source indexes, file hashes and two recorder exports. The original CAD, software package and full logs remain in the project collection. As-built dimensions, force calibration and operating limits still need to be checked for a physical rebuild. [Evidence register](evidence.md) · [Open questions](discrepancies.md) · [Verification protocol](docs/verification.md) · [Record sheets](docs/records.md)

Cite the repository commit together with the source ID and original file hash for any record you use. The English path labels follow the source archive at revision `14870cc3b033d089cdc6294d5cb55c21d13e4a96`. The original screenshots have English captions and a control legend. [Citation metadata](CITATION.cff) · [Image notes](evidence.md#images) · [Revision history](CHANGELOG.md)

The repository is publicly readable. No open license is granted. Third-party materials remain subject to their respective rights.
