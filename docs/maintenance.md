# Maintaining the archive

## Run identity

Give each run its own identifier. Link the installed parts, control software, configuration and logs to that run. Record each part's source path, size and SHA-256, together with the Fusion root and referenced object revisions for the assembly. Record firmware header, board response, UI version and settings separately. Documentation revisions describe the archive only.

## Locating and checking originals

1. Find the S number in the [evidence register](../evidence.md), then locate the record in the [file index](../file-index.csv). English labels translate the original relative paths under `lab/`. Match the same row in the source edition and verify the digest. For duplicate hashes, use the path context and row together. In PowerShell use `Get-FileHash -Algorithm SHA256 -LiteralPath 'path-to-original'`.
2. Count [archive members](../archive-members.csv) separately from files on disk. The [final design list](final-components.csv) includes four machine components and two molds outside the initial inventory.
3. When dimensions, pins, limits or settings change, review the corresponding design, assembly and verification records. Preserve results with the tested configuration and attach new measurements to the new version. Distinguish design values, software defaults and unmeasured quantities.
4. Log the date, change, source and affected records in the [revision history](../CHANGELOG.md). Check relative links, images, CSV columns and the Git diff before committing.

| Missing information | Supporting record | Update |
|---|---|---|
| As-built parts and versions | Part IDs, fastener specifications and counts, hashes, assembly photos | Procurement, CAD, assembly |
| Wiring and controller | Wiring diagram, panel settings, switch and independent stop tests | Interfaces, assembly |
| Travel and force | Reference instruments, loading and unloading readings, errors, range and travel | Verification |
| Run settings and protection | Contemporaneous readback, configuration, timed events and actual response | Run record, evidence, discrepancies |

Where historical readback is missing, label the installed version unknown. Report the nearest backup separately. A later power-up belongs to a new run.

## Supplements and citation

[Additional sources](additional-sources.csv) lists 51 originals. The [test inventory](test-inventory.csv) contains 277 CSV paths, 221 already indexed. Compare paths and hashes for file counts, and specimen IDs, runs and intervals for independent experiments.

Verify the two [example exports](data-review.md) before opening and resaving them. Spreadsheet software can change precision, encoding and line endings. [Citation metadata](../CITATION.cff) credits the repository account. Press `y` on a GitHub file page to get a permanent link to the revision.
