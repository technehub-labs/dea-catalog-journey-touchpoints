# CR-JT-CAT-02: Customer Journey Touchpoint Corpus (142 Candidates)

| Field | Value |
|---|---|
| CR id | CR-JT-CAT-02 |
| Owner | Emmanuel A. Otchere |
| Author | Emmanuel A. Otchere |
| **Reviewer** | Emmanuel A. Otchere |
| Status | Proposed |
| Date | 2026-12-06 |
| Scope | dea-catalog-journey-touchpoints (entities/, CATALOG.yaml, scripts/) |
| Metamodel | dea-metamodel (`dea:JourneyTouchpoint`, OpenDEAM v0.8.0 pin) |
| Related | CR-JT-CAT-01 (foundation), CR-JT-CAT-03 (canonical admission, companion), CR-MET-024 (storage layout), CR-CATALOG-STRUCT-06a (index regenerator) |

## Objective

Stand up the evidence-backed candidate corpus for the journey-touchpoints
catalog: 142 candidate records built as **published channel × published
journey stage** compositions, each constituent traceable to a cited
published enumeration — the corpus stops where the published sources
stop rather than padding to an arbitrary target.

## Corpus

| Property | Value |
|---|---|
| Channel enumerations | Nielsen Norman Group customer-journey mapping guide (https://www.nngroup.com/articles/customer-journey-mapping/); Salesforce customer-journey channels inventory (https://www.salesforce.com/resources/articles/customer-journey/) — 24 channels |
| Stage framework | The canonical five-stage journey (awareness, consideration, purchase/decision, service & support, loyalty & advocacy) per the NN/g journey-mapping guide stage taxonomy |
| Cross-industry base | 120 archetypes (`<channel> — <stage>`), each citing both enumerations |
| Industry extensions | 22 widely published sector forms (banking branch/advisor, healthcare patient portal & clinic visit, retail checkout & order tracking, telecom retention desk, insurance claims portal, travel check-in kiosk, utilities technician visit, public-sector service counter & survey, education admissions chat & open day, technology developer community, media catalogue browsing), each citing the sector journey-map publication and carrying the sector tag with the sub-classification denoted |
| Records | `entities/v1-alpha/<shard>/<id>/candidates/<id>.yaml` + per-record README (candidate state by subtree placement) |
| Ids | `dea:journey-touchpoint-<channel>-<stage>` (base) / `dea:journey-touchpoint-<sector>-<channel>-<stage>` (extension); shard spread max 22 entries |
| Composition disclosure | Per-record evidence states the composition method: the channel and the stage are each traceable to the cited publications; no unpublished touchpoint is asserted |

## Tooling

- `tools/gen_jt_corpus.py` (workspace driver) — deterministic emitter.
- Shard-aware `check_catalog_index.py` + `regenerate_catalog.py`
  re-vendored from dea-catalog-intangible-resources (same re-vendor as
  CR-PHR-CAT-02).

## Acceptance criteria

1. `check_parse`, `check_pointer`, `check_record_posture`,
   `check_record_documentation`, `check_authorship` all green.
2. `regenerate_catalog.py --check` green (`counts: {candidates: 142,
   canonical: 0, entities: 142}`).
3. `check_catalog_index.py --strict` green.
4. Spot check: a base archetype carries both published citations; a
   sector extension carries the sector publication and the denoted
   sub-classification.

## NOT-List

- Does NOT admit anything to canonical: admission is CR-JT-CAT-03.
- Does NOT pad the corpus beyond what the cited published enumerations
  support — 142 is the honest size of the composition space the sources
  ground.
- Does NOT add stored relationship edges (deferral stated per README).
- Does NOT alter schemas, pointers, or the authorship registry.
