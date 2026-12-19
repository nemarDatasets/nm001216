[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm001216-blue)](https://doi.org/10.82901/nemar.nm001216)

# Simulated Manual and Automated Driving Scalp EEG Recordings in 50 Adults (manD 1.0 EEG Subset)

- **Upstream dataset title (Harvard Dataverse):** `"manD 1.0"` (expanded in BIDS `Name` to state task, modality, and population per UID 223699).
Upstream source dataset: Dargahi Nobari, Khazar; Bertram, Torsten (2024), "manD 1.0", Version 2.0, Harvard Dataverse, https://dataverse.harvard.edu/dataset.xhtml?persistentId=doi:10.7910/DVN/SG9TMD&version=2.0 (DOI: 10.7910/DVN/SG9TMD, Version 2.0). Licence: CC-BY-4.0.
Associated publication: Dargahi Nobari & Bertram (2024), Scientific Data, DOI: 10.1038/s41597-024-03137-y (PMC10981655).

This derivative BIDS EEG dataset contains 256 Hz BIOPAC B-ALERT X10 9-channel scalp EEG recordings (Poz, Fz, Cz, C3, C4, F3, F4, P3, P4 referenced to two mastoids) from 50 participants (279 EDF recordings, 37.0928 hours total) during simulated manual and automated driving. Per the associated paper (PMC10981655), the upstream EDF files are preprocessed rather than raw: initial signal processing was performed by the original authors in AcqKnowledge 4 (0.1-67 Hz band-pass filter, bad-channel and frozen-segment interpolation or removal, and discarding the initial 6000 steps / ~24 s of each recording) before export to 256 Hz EDF via the upstream `upstream source (10.7910/DVN/SG9TMD, not bundled here) script (not bundled in this release).

## Scope
The upstream Harvard Dataverse release ("manD 1.0", Version 2.0, DOI: 10.7910/DVN/SG9TMD) is a multimodal driver-monitoring dataset, whereas this NEMAR deposit contains only the EEG subset. All 50 upstream participants and 279 of 280 EEG EDF recordings from `EEG-BIDS.7z` are included (one recording, `sub-29_ses-Surprise`, was omitted because all EEG channels in the upstream EDF are 100% flatline). Upstream `upstream source (10.7910/DVN/SG9TMD, not bundled here) raw BIOPAC text exports (280 oversized CSV files), upstream `upstream source (10.7910/DVN/SG9TMD, not bundled here) scripts (including `upstream source (10.7910/DVN/SG9TMD, not bundled here) which are not bundled in this release; see the upstream Harvard Dataverse deposit), and the non-EEG sensor archives (`P*.7z` vehicle/environment, Empatica E4, SmartEye, BodiTrak, and video) from the Dataverse record were omitted.

## Label Key
- `task-driving`: simulated manual and automated driving with non-driving secondary tasks.
- Sessions (10): ses-Anger, ses-Familiarization, ses-Familiarization01, ses-Familiarization02, ses-Familiarization03, ses-Familiarization04, ses-Fear, ses-NoEmotion, ses-Sadness, ses-Surprise, reflecting emotion-induction and familiarization drives per upstream folder names.

## Derivatives (NeuralReport QC)
- `derivatives/neuralreport/`: automated EEG quality control and feasibility summary (`README.md`, `dataset_description.json`, sanitized inline-SVG `report.html`, and `summary.json`) generated during curation by `nemar-digestion-framework` (`NeuralReport` light tier). This directory is not part of the upstream Harvard Dataverse deposit.

## Ethics
The study is first approved by the ethics commission of TU Dortmund University.

## Conversion Notes
- Standardized filenames to include the BIDS `task-driving` entity (`sub-*_ses-*_task-driving_eeg.edf`).
- Replaced the EDF header start date (the 24-JAN-2024 export date of the upstream files) with `01.01.85` (`X X X X` subject/recording fields) and omitted redundant `upstream source (10.7910/DVN/SG9TMD, not bundled here) CSVs.
