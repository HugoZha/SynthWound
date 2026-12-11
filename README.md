# SynthWound

**SynthWound: an analytic curved-surface wound dataset with rendered images, masks and verification records**

[![DOI](https://zenodo.org/badge/DOI/PENDING_NEW_ZENODO_RECORD.svg)](https://doi.org/PENDING_NEW_ZENODO_RECORD)
[![License: CC BY 4.0](https://img.shields.io/badge/License-CC%20BY%204.0-lightgrey.svg)](https://creativecommons.org/licenses/by/4.0/)

SynthWound is a **data-descriptor dataset** for evaluating photographic wound-area
measurement. Each of the 320 scenes places a wound on an analytically known surface
(plane 64, cylinder 192, sphere 64), renders a 384 × 384 colour image and binary mask
under a known camera, and records the **true curved-surface area** computed analytically
from the surface Jacobian:

```
A_GT = integral over Omega of sqrt(det(J^T J)) du dv
```

Because the reference area is derived from geometry, it is independent of texture,
illumination, colour and segmentation. Appearance effects and geometric effects can
therefore be separated in an area-measurement pipeline.

---

## Data and code

| Item | Location |
|---|---|
| Data archive (320 images, 320 masks, manifest, protocol, 15 result JSONs) | Zenodo record **PENDING_NEW_ZENODO_RECORD** (concept DOI PENDING_NEW_ZENODO_RECORD), CC BY 4.0 |
| Renderer and reproduction protocol | this repository (**https://github.com/HugoZha/SynthWound**), release `v1.0.0` |
| Manuscript | Scientific Data Data Descriptor, *SynthWound: an analytic curved-surface wound dataset with rendered images, masks and verification records* |

The Zenodo record and this repository are linked in both directions: the record lists
this repository as its code/alternate identifier, and this README cites the exact
Zenodo version DOI. The data files are **not** duplicated on GitHub.

## Authors / creators (four, authoritative for every version and release)

Guopei Lu, Chi Zhang, Wenjie Han, Yuguo Zha.

## Quick start

```bash
git clone https://github.com/HugoZha/SynthWound.git
cd SynthWound
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
python -m wg_train.synth3d --dump <output_directory> --dump_n 320 --img_size 384
```

The dump routine uses its internal seed 0 and has no `--seed` option; `--n` alone
runs a short demonstration and does not export the archive. See
`protocol/REPRODUCTION.md` for cohort boundaries and for what cannot be reproduced
from the public archive alone.

## Layout

```
wg_train/synth3d.py            SynthWound renderer and --dump archive export
wg_algorithms/geometry.py      camera geometry helpers used by the renderer
wg_algorithms/curvature_prior.py  plane / cylinder / sphere analytic surfaces
protocol/REPRODUCTION.md       regeneration command, cohort boundaries, limits
requirements.txt               Python dependencies
CITATION.cff                   four-author citation metadata
LICENSE                        MIT licence for the code
.zenodo.json                   Zenodo metadata for the linked record
```

## Scope and licensing

This is **two-dimensional wound surface area** (cm²) measured from one photograph
with a scale reference; it is not 3D reconstruction, volume estimation or tissue
classification. The rendered images, masks, manifest and result files are CC BY 4.0;
the code in this repository is MIT. No WoundsDB, FUSeg, AZH or Medetec image, mask,
point cloud, crop or derived dataset, and no trained checkpoint, is distributed here.
FUSeg is CC BY-ND 4.0, which prohibits redistribution of derived datasets; obtain
third-party source images from their distributors under their own terms.

Numeric results computed on third-party datasets are released as aggregate or
row-level numeric records only, with no patient images or personal identifiers.
Two 60-scene evaluation cohorts are **numeric** cohorts, not a split of the
320-scene image archive; no split CSV is included.
