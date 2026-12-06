# CR-JT-CAT-03: Canonical Admission Wave (142 Journey Touchpoints)

| Field | Value |
|---|---|
| CR id | CR-JT-CAT-03 |
| Owner | Emmanuel A. Otchere |
| Author | Emmanuel A. Otchere |
| **Reviewer** | Emmanuel A. Otchere |
| Status | Proposed |
| Date | 2026-12-06 |
| Scope | dea-catalog-journey-touchpoints (entities/, CATALOG.yaml) |
| Metamodel | dea-metamodel (`dea:JourneyTouchpoint`, OpenDEAM v0.8.0 pin) |
| Related | CR-JT-CAT-02 (corpus), CR-INR-CAT-05 (admission precedent), CR-PHR-CAT-03 (sibling admission wave), CR-MET-024 (storage layout) |

## Objective

Admit the journey-touchpoint candidate corpus to the canonical state
(INR/PHR admission shape): ladder passage completed per record,
governance approval recorded, records promoted `candidates/` → subtree
root. Counts move to `canonical: 142, candidates: 0`.

## Admission transform

Identical to CR-PHR-CAT-03 (same mechanics, same dated ladder passage,
same governance block, same id/path preservation), applied to the 142
CR-JT-CAT-02 records.

## Evidence basis

Each record's evidence is its CR-JT-CAT-02 citation set (the published
channel/stage enumerations; sector extensions cite the sector
journey-map publication). No new evidence is invented.

## Acceptance criteria

1. `counts: {candidates: 0, canonical: 142, entities: 142}`; no
   `candidates/` directories remain.
2. All gates green (parse, pointer, posture, schema, documentation,
   authorship, catalog-index --strict, regen --check).
3. Spot check: a record at its subtree root carries the 4-stage ladder
   passage and the approved governance block.

## NOT-List

- Does NOT change ids, paths, descriptions or evidence.
- Does NOT add stored relationship edges (0..* deferral conformant).
- Does NOT widen vocabularies.
