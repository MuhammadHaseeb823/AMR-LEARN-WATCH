# Follow-up experiments (final run, 6 December 2026)

Results reported in Table 4 and Figure 6 of the paper on hidden limitations of colony-image classifiers, and on the Model evidence page of AMR-LEARN (release v1.0.2).

- `AMR_LEARN_shortcut_experiments.ipynb`: the notebook (Kaggle, two T4 GPUs). It downloads the Jilin images (Zenodo 10.5281/zenodo.18256864, version 2), matches them to the 151 isolates and five folds of the paper (the fold list is embedded), and trains ResNet-18 (ImageNet weights, 224 px, 8 epochs, AdamW 3e-4, batch 32). Step 17 reads the dataset's colony annotations (`label.zip`; the same 59,221 colonies are supplied in four file formats and one format is used, so that no colony is counted twice).
- `results_summary.csv`: accuracy mean, range of seed means and isolate-resampled 95% interval for each experiment (photograph level).
- `results_isolate_level.csv`: the same experiments with each isolate counted once, the share of isolates whose majority answer was correct, and the difference from the reference with an isolate-resampled interval.
- `runs/`: held-out predictions for every run (`variant__sSEED__fFOLD.csv`: photograph index, true class, predicted class, top probability).
- `gradcam_mass.csv`, `gradcam_examples.png`: Grad-CAM share of map weight on the rim and outside the plate, and 24 example maps.
- `check_variants.png`, `check_variants2.png`, `check_boxes.png`: the greyscale and plate-masked versions of six photographs; the colonies-only, colonies-hidden and random-patch versions of five photographs; colony boxes drawn on six photographs.

The whole set was run twice in separate sessions. The second complete run is reported. In the first run the reference reached 76.6% (seed means 73.7 to 80.1%) and greyscale lowered accuracy by 9.5 points; in the second run the reference reached 73.4% (71.4 to 76.2%) and greyscale lowered it by 6.5 points. The size of this difference between sessions is itself a measure of run-to-run variation. A first version of the colony experiments counted every colony four times and was discarded and re-run; its run files are not included.

Limits: same 950 photographs and the same folds as the main analysis; species and agar remain fully confounded; the plate outline is found automatically; the colony ellipses approximate the colony outline and keep some agar; Grad-CAM shows where the network looks, not what it uses. The images are not included (CC BY 4.0, from the Zenodo record).
