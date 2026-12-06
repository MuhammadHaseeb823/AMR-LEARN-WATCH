# AMR-LEARN and AMR-WATCH

![AMR-WATCH](docs/images/social-preview-watch.png)
![AMR-LEARN](docs/images/social-preview-learn.png)

Two browser applications for teaching and research demonstration (AMR-WATCH is one HTML file; AMR-LEARN is one HTML file that also loads two model files) (version 1.0 interface):

- **AMR-WATCH**: rule-based review of antimicrobial-resistance trends and warnings on synthetic data (trends with Wilson intervals, moving-average, EWMA and CUSUM detectors, investigation worksheets, stewardship flags, a drift simulator and a rule playground).
- **AMR-LEARN**: learning AMR interpretation and colony-image reasoning (laboratory interpretation, practice cases with confidence tracking, learning paths, a research colony-image model with a model card, a plain-language photo check explaining why the model may decline, and an optional tidy-up of badly framed photographs).

> **Teaching and research demonstration. Synthetic data only. Not a medical device, not validated for clinical use, not for patient care or real surveillance reporting. Do not enter real patient data.**

## Open the applications online
- AMR-LEARN: https://muhammadhaseeb823.github.io/AMR-LEARN-WATCH/software/apps/AMR-LEARN-0.21.0.html
- AMR-WATCH: https://muhammadhaseeb823.github.io/AMR-LEARN-WATCH/software/apps/AMR-WATCH-0.23.0.html

The file names keep their original version numbers so that earlier links keep working. The version shown inside both applications is 1.0.

## Run them on your computer
Download all the files in `software/apps/` (both HTML files and the two model files) into one folder and open the HTML file in a current browser. Nothing to install. AMR-LEARN also needs `amr_image_model.js` and `amr_image_model_crop.js` in the same folder.

## Privacy
By default everything runs in your browser and nothing is sent anywhere. Settings and progress are kept in browser local storage on your device. There are no analytics or trackers.

Two optional features can contact an outside service, and only after you switch them on with your own key: an explanation layer (Evidence page) and the **AI second opinion** (AMR-LEARN photographs) or **AI assistant** (AMR-WATCH questions). The AI add-on asks for explicit consent each time, sends only the photo or text shown in its panel, plus any follow-up messages and files you choose to attach in its chat, to the provider you choose (OpenAI, Google Gemini, Anthropic Claude or any OpenAI-compatible address), holds your key in memory in the tab only, and labels every answer as AI-generated and not validated. Never enter patient-identifiable information. See `docs/AI_ADDON.md`.

## Version numbers
Both applications show version **1.0**, the public interface number. The repository release that carries this update is **v1.0.2**. **0.21.0** (AMR-LEARN) and **0.23.0** (AMR-WATCH) are the internal engine versions that appear in the file names and that the papers and tests refer to. Release tags on GitHub and Zenodo (v1.0.2 for this release) number the package as a whole.

## New in this release (v1.0.2) for AMR-LEARN: Model evidence (Reliability page)
- **Confusion matrix**: pooled held-out predictions of the 19-species cross-validation (950 photographs), with counts or percentages, a plain-language reading of each cell and the agar of each species. 229 of 230 errors stay within the same agar.
- **Two tasks kept apart (Laboratory page)**: a panel at the top separates Task 1, identification (which organism?), from Task 2, AMR assessment (which antibiotics are likely to work?). The image model names a species only and says nothing about resistance; interpretation of S, I and R results uses no image and no model.
- **Calibration plot**: stated top probability against observed accuracy for the same pooled held-out predictions (six groups, with a table). The model is overconfident in every group from 50% upward.
- **What does the network rely on?**: follow-up experiments from the paper (greyscale, plate surround removed, colonies only or hidden, agar-only classifier, species models within one agar, simple colour and texture baselines, heat-map weights), with a table and a cautious reading. Files and notebook are in `software/experiments/`.
- **Data sheet and shortcut fingerprints**: what the model was trained on and what the controls showed (shuffled labels 5.5%, corner patches 16.8%, patches without colonies 33.6%, colony-crop model 94.6%).
- **Photograph analysis panel** (after a whole-plate answer): an in-browser evidence map for the chosen class (it adds up exactly to the model's score for that class), a what-if comparison on greyscale and background-masked copies, and a downloadable report. These are teaching demonstrations of how an answer can depend on colour, surround or colonies. They are not evidence of what the model uses and not a validation.
- **Quiz and worksheet** on why a high accuracy figure can mislead; a learning path "Why a high accuracy can mislead".
The classifier, the model files and the answer rules are unchanged from 1.0.2. No usability study has been done.

## AST quality-control log
Both applications have an **AST quality control** tab on the Reliability page: a log for reference-strain results where you enter your own target ranges from the current EUCAST or CLSI tables (none are built in). It shows a status for each series (in control, watch, investigate), a control chart, plain-language reasons, and saves to CSV. It is a practice and research tool, does not change any other result, and was checked only with constructed cases.

## Optional AI add-on (off by default)
AMR-LEARN: an AI second opinion on an uploaded photograph. AMR-WATCH: an AI assistant for surveillance questions about aggregate evidence. It is advisory only, is shown separately from the trained model and the detectors, and cannot change any detector result, threshold, alert or audit record. It is not validated for microbiology identification. The panel also has a follow-up chat (streaming answers, attachments such as photographs, PDFs and CSV/text files, a reading-level switch, a quiz, report export). The chat needs your own key. Details in `docs/AI_ADDON.md`; a plan for measuring the AI (not yet run) is in `docs/AI_EVAL_PLAN.md`.

## Verification
See `docs/VERIFICATION.md`. Detector, rule and model code is unchanged from the previously tested builds (AMR-LEARN 0.21.0, AMR-WATCH 0.23.0).

## Screenshots
![AMR-WATCH trends](docs/images/watch-trends-light.png)
![AMR-LEARN learning paths](docs/images/learn-learning-paths-light.png)

More in `docs/images/` (dark and phone views; screen recordings `demo-watch.mp4` and `demo-learn.mp4`).

## Original release, scripts and results
The tested v1.0.0 files, the 183-file validation suite and the scripts and result files behind the two papers are in Zenodo release v1.0.0: https://doi.org/10.5281/zenodo.23926262 (all versions: https://doi.org/10.5281/zenodo.23926261).

## Licence and citation
MIT (see `LICENSE` and `LICENSES.md`). Cite using the "Cite this repository" button on GitHub (from `CITATION.cff`) or the Zenodo record above.
