# Harmonized 2-Shell (2.0 mm, MNI) Focal Structural Lesion Clinical Diffusion MRI Database (`data-harmonized/disease2`)

Harmonized clinical human diffusion MRI database for **focal structural lesion cohorts** (including brain tumor, stroke, surgical resection, epilepsy surgery, multiple sclerosis, and traumatic brain injury), resampled onto the standardized 2-shell 2.0 mm MNI template.

## Scope & Harmonization Design

- **Population:** Clinical patient cohorts with focal structural pathology (tumor, stroke, resection, epilepsy surgery, MS, TBI), separated from `data-harmonized/disease` to account for lesion-related registration and tractography considerations.
- **Target Template:** 2-shell 2.0 mm isotropic MNI template (`human_2mm_b1000o3_b2000o4.sz`).
- **Subject Naming Convention:** Option A (`sub-<cohort><origID>`), preserving deterministic traceability back to each source cohort and original subject identifier.
- **Distribution:** Open Storage Network (OSN) primary storage with GitHub Releases mirror.

## Mirrors & Access

- **Open Storage Network (OSN — Primary):** `https://uma1.osn.mghpcc.org/fiber-data-hub-public/data-harmonized/disease2/`
- **GitHub Releases (Mirror):** `https://github.com/data-harmonized/disease2/releases`

## License & Citation

Harmonized derivatives retain the licensing terms and attribution requirements of each contributing source cohort (documented in per-release metadata and `participants.tsv`). Please cite the contributing source cohorts and:

- Yeh F-C. *Nature Methods* (2025) — Fiber Data Hub (`https://brain.labsolver.org`).
