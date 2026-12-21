# Policy Register

Schema: `schemas/policy-register.schema.json`.
Owned by `modules/release-and-legal.md`; every platform-specific rule in the package points here.

| POL ID | Platform | Rule | Source URL | Date checked | Conservative value used | Owner | Next review date |
|---|---|---|---|---|---|---|---|
| — | — | No policy rows checked yet. Rows `POL-001`..`POL-010` are added and URL-checked in Gate 3 Batch D (`release-legal.md`). | — | — | No policy claim is made in this Gate 1 package; all store/age-rating limits say "verify current platform policy". | Producer / legal reviewer | Gate 3 Batch D |

Rules:
- One row per platform rule, limit, age rating, privacy rule, store asset requirement or portal constraint.
- Source URL must be a real link to the policy page checked; include the date checked.
- Use the conservative value where a limit or rule is uncertain; say "verify current platform policy" in the consuming section.
- Owner and next review date are required; expired rows are re-checked before release.
- If a policy changes before build, update the row, any affected requirement and test, and record a `DEC` entry.
