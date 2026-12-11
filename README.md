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

## License & Citation (Dual Agreement)

All datasets and derivatives in this collection are distributed under a **Dual Agreement** — users must fulfill **both** agreements, and where terms differ, the **more restrictive** agreement governs:

- **Original Dataset Agreement:** Underlying data remain subject to each source dataset's original license or Data Use Agreement (including original author/consortium citation and any commercial vs. non-commercial or controlled-access restrictions).
- **Fiber Data Hub Derivative Agreement:** DSI Studio processed and harmonized derivatives (`.sz`, `.gqi.fz`, `.qsdr.fz`, `.dz`, QC tables) are licensed under **Creative Commons Attribution-ShareAlike 4.0 International (CC BY-SA 4.0)** (https://creativecommons.org/licenses/by-sa/4.0/), requiring citation of Yeh, FC (2025), *DSI Studio: an integrated tractography platform and fiber data hub for accelerating brain research*, *Nature Methods* (https://doi.org/10.1038/s41592-025-02762-8), and acknowledgment of ACCESS allocation `CIS200026` (Boerner et al., *PEARC '23*, https://doi.org/10.1145/3569951.3597559).
