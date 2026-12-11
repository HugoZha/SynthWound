# Reproducing the SynthWound archive (release 1.0.0)

Code repository: https://github.com/HugoZha/SynthWound (release `v1.0.0`).
Data archive: Zenodo version DOI PENDING_NEW_ZENODO_RECORD (concept DOI PENDING_NEW_ZENODO_RECORD), CC BY 4.0.

1. Clone https://github.com/HugoZha/SynthWound.git and check out release `v1.0.0`.
2. Create a Python environment and install `requirements.txt`.
3. Regenerate the released 320-scene archive with:

   ```text
   python -m wg_train.synth3d --dump <output_directory> --dump_n 320 --img_size 384
   ```

   The dump routine uses its internal seed 0 and has no `--seed` option. The `--n`
   option alone runs a short demonstration and does not export the archive. The
   renderer attaches a wound to an analytically known surface (plane, cylinder or
   sphere), renders a colour image and a binary mask under a known camera, and exports
   the true curved-surface area `A_GT = integral over Omega of sqrt(det(J^T J)) du dv`.
   Geometry and true area are independent of rendering appearance.

4. `results/*.json` in the Zenodo archive contains summaries and, where indicated,
   numeric run records. Some files are aggregate only. The two 60-scene evaluation
   cohorts are numeric cohorts and are not a split of the 320-scene archive; no split
   CSV is included. The controlled appearance cohort uses seed 7, image size
   256 × 256 and part type `limb_forearm`, releases 60 row-level numeric records per
   arm without scene identifiers, and requires third-party appearance patches plus a
   checkpoint that are not distributed.

5. Analytic integration floor: 0.62%. Complete-pipeline geometric floor in the
   controlled appearance cohort: 1.73%. The 0.62%, 1.50% and 1.73% values belong to
   different stages and cohorts and must not be read as one sequence.

6. No third-party wound image, mask, point cloud or derived dataset, and no trained
   checkpoint, is distributed with the archive or this repository. Reproducing either
   appearance arm requires a compatible checkpoint obtained independently; the
   real-appearance arm additionally requires independently obtained appearance patches.
