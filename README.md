[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm000909-blue)](https://doi.org/10.82901/nemar.nm000909)

# [MIRROR] Tufts fNIRS Mental Workload Dataset (whole_data mirror)

This BIDS-NIRS derivative contains preprocessed forehead fNIRS measurements from 68 participants performing an n-back working memory task. Each participant contributed 16 task blocks. The conversion covers all 68 participant CSV files in the Zenodo mirror of whole_data.zip. The release excludes the original ZIP and the three large conversion, validation and loading logs. [The compact summary](code/summary.json) gives aggregate conversion counts. The paper reports 87 participants who completed the protocol. The mirror covers the 68 selected for analysis and omits the 19 excluded by the authors. Raw optical signals and intervening rest periods are outside the mirror's scope.

## Source

[Zenodo v1](https://zenodo.org/records/23635491) · DOI [10.5281/zenodo.23635491](https://doi.org/10.5281/zenodo.23635491) · [CC BY 4.0](LICENSE)

Zhe Huang, Liang Wang, Giles Blaney, Christopher Slaughter, Devon McKeon, Ziyu Zhou, Robert Jacob and Michael C. Hughes. [The Tufts fNIRS Mental Workload Dataset & Benchmark for Brain-Computer Interfaces that Generalize](https://datasets-benchmarks-proceedings.neurips.cc/paper_files/paper/2021/file/bd686fd640be98efaae0091fa301e613-Paper-round2.pdf). NeurIPS Datasets and Benchmarks, 2021.

## Directory layout

The 2176 SNIRF recordings are in `sub-*/nirs/` alongside their NIRS sidecars, channels and events tables. There are no session directories. Each file has 4 channels. The participant list and data dictionaries are at the dataset root. The conversion scripts in `code/conversion/` enumerate the CSV files from a separately supplied whole_data.zip. Quality reports are under `derivatives/neuralreport/`.

## Reading the recordings

- `task-nback` identifies the working memory task. Each run represents one block in source order. The event table specifies the load as 0-back, 1-back, 2-back or 3-back. Each condition occurs in 272 blocks across participants.
- Each block has two simultaneous views. `acq-intensity` uses intensity and `acq-phase` uses phase. Each SNIRF file contains four channels of oxyhemoglobin and deoxyhemoglobin changes in µmol/L from probes AB and CD, represented by S1_D1 and S2_D2. Each pair represents a dual-slope measurement. The source lacks optode coordinates, so positions are recorded as NaN in SNIRF and n/a in the optode tables.
- The ISS Imagent recorded at 5.2 Hz. The authors derived dual-slope hemoglobin changes and applied a 0.001–0.2 Hz bandpass filter. The deposited series retain 5.2 Hz and 426 samples per block.
- The 1,088 blocks cover 24.759 hours of task time. Summing the 2,176 files counts each interval twice, giving 49.518 hours in the [quality report](derivatives/neuralreport/report.html).

## Working with the blocks

Each event starts at zero and spans one block. There are no pre-block samples for baseline correction. The two acquisitions share the same n-back condition and timing. Count each run once when calculating task duration or counting blocks. Individual digit onsets and behavioral responses are outside the scope of the mirror.

The optional [processing example](code/processing/README) starts with hemoglobin concentrations. The original intensity and phase measurements cannot be recovered from these files.

## Ethics

The [Tufts study website](https://tufts-hci-lab.github.io/code_and_datasets/fNIRS2MW.html) states “Procedures to collect data were approved by Tufts institution's IRB, and our deidentified dataset was approved for public release (STUDY00000959).” Section 4.1 of the paper states “Each participant gave informed written consent and was compensated $20 US.”
