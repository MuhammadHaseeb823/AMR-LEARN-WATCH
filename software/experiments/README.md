# Follow-up experiments (5 December 2026)

Results reported in Table 4 and Figure 6 of the paper on hidden limitations of colony-image classifiers, and on the Model evidence page of AMR-LEARN 1.1.

- `AMR_LEARN_shortcut_experiments.ipynb`: the notebook (Kaggle, two T4 GPUs). Steps 1 to 15 were run and their results are in this folder. Steps 16 to 18 (isolate-level results for every experiment; a colony-only, colonies-hidden and random-hidden experiment using the dataset's own colony annotations) were added afterwards and are written so that anyone can run them; their results are not in this release unless a file named `results_isolate_level.csv` is present. It downloads the Jilin images (Zenodo 10.5281/zenodo.18256864, version 2), matches them to the 151 isolates and five folds of the paper (the fold list is embedded), and trains ResNet-18 (ImageNet weights, 224 px, 8 epochs, AdamW 3e-4, batch 32).
- `results_summary.csv`: accuracy mean, range of seed means and isolate-resampled 95% interval for each experiment.
- `runs/`: held-out predictions for every run (`variant__sSEED__fFOLD.csv`: photograph index, true class, predicted class, top probability).
- `gradcam_mass.csv`, `gradcam_examples.png`: Grad-CAM share of map weight on the rim and outside the plate, and 24 example maps. `check_variants.png`: the greyscale and plate-masked versions of six photographs.

Limits: same 950 photographs and the same folds as the main analysis; species and agar remain fully confounded; the plate outline is found automatically; Grad-CAM shows where the network looks, not what it uses. The images are not included (CC BY 4.0, from the Zenodo record).
