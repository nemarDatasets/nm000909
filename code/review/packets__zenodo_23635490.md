# Review packet: zenodo_23635490

- cid: zenodo:23635490 | family: csv | census format: csv | device: ISS Imagent (frequency-domain) | licence: CC-BY-4.0 | census hours  | census participants 68
- BIDS tree: /voyager/ceph/groups/sdp190/bpinto/fnirs-bids-20261104/work/zenodo_23635490/bids
- converter snapshot: /voyager/ceph/groups/sdp190/bpinto/fnirs-bids-20261104/code/451bba8c48/scripts/fnirs_bids (commit 451bba8c48)
- dataset config: /voyager/ceph/groups/sdp190/bpinto/fnirs-bids-20261104/code/451bba8c48/scripts/fnirs_bids/configs/zenodo_23635490.json

## Gate report
```json
{
 "id": "zenodo_23635490",
 "validator": {
  "rc": 0,
  "errors": 0,
  "warnings": 6597,
  "codes": {
   "warning:SIDECAR_KEY_RECOMMENDED": 6597
  },
  "schema": "1.2.7",
  "validator": null
 },
 "roundtrip": {
  "n": 2176,
  "ok": 2176,
  "data_exact": 2176,
  "n_times_ok": 2176,
  "time_equal": 2176,
  "mne_ok": 2176
 },
 "events": {
  "expected": 2176,
  "tsv": 2176,
  "src_stim_rows": 2176,
  "duplicate_rows": 0,
  "placeholder_rows": 0,
  "from_source_events_tsv": 0,
  "onsets_beyond_recording": 0,
  "onset_unparsable": 0
 },
 "warnings": [],
 "privacy": {
  "n_files": 8847,
  "findings": 0,
  "kinds": {},
  "tokens_checked": 0
 },
 "files": 8847,
 "bytes": 110006136,
 "subjects": 68,
 "hours": 49.518,
 "verdict": "GATE_OK",
 "reasons": []
}
```
## Conversion report summary
- selected format table; formats seen {'table': 68, 'duplicates_by_fingerprint': 0, 'added_from_archive_listing': 0}; selected 2176; ok 2176; fail 0; subjects 68 (census measured unknown); hours 49.518; subject rules {'regex': 2176}
- errors: 0
- first and last recordings (of 2176):
  - {"bids": "sub-01/nirs/sub-01_task-nback_acq-intensity_run-1_nirs.snirf", "n_times_src": 426, "n_times_out": 426, "n_ch_src": 4, "data_exact": true, "time_equal": true, "events_src": 1, "events_tsv": 1, "events_from": "reader_stim", "fs": 5.2, "duration_s": 81.9231, "pos_dim": 0, "mne_ok": true, "notes": ["one task block per run: the table stacks the blocks back to back without a time column and a new block starts where the label column changes; time = sample index / 5.2 Hz from the first sample of the block (dataset website https://tufts-hci-lab.github.io/code_and_datasets/fNIRS2MW.html: 'All measurements are recorded at a regular sampling rate of 5.2 Hz'; paper section 4.3: 'for each subject we have a multivariate fNIRS time-series recorded at 5.2 Hz'); the samples between blocks are not in the release, so blocks are separate runs and never joined", "column set 'intensity' of the table 
  - {"bids": "sub-01/nirs/sub-01_task-nback_acq-phase_run-1_nirs.snirf", "n_times_src": 426, "n_times_out": 426, "n_ch_src": 4, "data_exact": true, "time_equal": true, "events_src": 1, "events_tsv": 1, "events_from": "reader_stim", "fs": 5.2, "duration_s": 81.9231, "pos_dim": 0, "mne_ok": true, "notes": ["one task block per run: the table stacks the blocks back to back without a time column and a new block starts where the label column changes; time = sample index / 5.2 Hz from the first sample of the block (dataset website https://tufts-hci-lab.github.io/code_and_datasets/fNIRS2MW.html: 'All measurements are recorded at a regular sampling rate of 5.2 Hz'; paper section 4.3: 'for each subject we have a multivariate fNIRS time-series recorded at 5.2 Hz'); the samples between blocks are not in the release, so blocks are separate runs and never joined", "column set 'phase' of the table in this 
  - {"bids": "sub-01/nirs/sub-01_task-nback_acq-intensity_run-2_nirs.snirf", "n_times_src": 426, "n_times_out": 426, "n_ch_src": 4, "data_exact": true, "time_equal": true, "events_src": 1, "events_tsv": 1, "events_from": "reader_stim", "fs": 5.2, "duration_s": 81.9231, "pos_dim": 0, "mne_ok": true, "notes": ["one task block per run: the table stacks the blocks back to back without a time column and a new block starts where the label column changes; time = sample index / 5.2 Hz from the first sample of the block (dataset website https://tufts-hci-lab.github.io/code_and_datasets/fNIRS2MW.html: 'All measurements are recorded at a regular sampling rate of 5.2 Hz'; paper section 4.3: 'for each subject we have a multivariate fNIRS time-series recorded at 5.2 Hz'); the samples between blocks are not in the release, so blocks are separate runs and never joined", "column set 'intensity' of the table 
  - {"bids": "sub-97/nirs/sub-97_task-nback_acq-intensity_run-16_nirs.snirf", "n_times_src": 426, "n_times_out": 426, "n_ch_src": 4, "data_exact": true, "time_equal": true, "events_src": 1, "events_tsv": 1, "events_from": "reader_stim", "fs": 5.2, "duration_s": 81.9231, "pos_dim": 0, "mne_ok": true, "notes": ["one task block per run: the table stacks the blocks back to back without a time column and a new block starts where the label column changes; time = sample index / 5.2 Hz from the first sample of the block (dataset website https://tufts-hci-lab.github.io/code_and_datasets/fNIRS2MW.html: 'All measurements are recorded at a regular sampling rate of 5.2 Hz'; paper section 4.3: 'for each subject we have a multivariate fNIRS time-series recorded at 5.2 Hz'); the samples between blocks are not in the release, so blocks are separate runs and never joined", "column set 'intensity' of the table
  - {"bids": "sub-97/nirs/sub-97_task-nback_acq-phase_run-16_nirs.snirf", "n_times_src": 426, "n_times_out": 426, "n_ch_src": 4, "data_exact": true, "time_equal": true, "events_src": 1, "events_tsv": 1, "events_from": "reader_stim", "fs": 5.2, "duration_s": 81.9231, "pos_dim": 0, "mne_ok": true, "notes": ["one task block per run: the table stacks the blocks back to back without a time column and a new block starts where the label column changes; time = sample index / 5.2 Hz from the first sample of the block (dataset website https://tufts-hci-lab.github.io/code_and_datasets/fNIRS2MW.html: 'All measurements are recorded at a regular sampling rate of 5.2 Hz'; paper section 4.3: 'for each subject we have a multivariate fNIRS time-series recorded at 5.2 Hz'); the samples between blocks are not in the release, so blocks are separate runs and never joined", "column set 'phase' of the table in this
- aggregates over recordings: {'data_exact': 2176, 'time_equal': 2176, 'mne_ok': 2176, 'optodes_differ_from_first_run': 0, 'pos_dim_0': 2176, 'events_from_reader_stim': 2176}

## Tree (top level + first subject; tree total 8847 files)
- README
- code
- dataset_description.json
- participants.json
- participants.tsv
- sub-01
- sub-05
- sub-07
- sub-13
- sub-14
- sub-15
- sub-20
- sub-21
- sub-22
- sub-23
- sub-24
- sub-25
- sub-27
- sub-28
- sub-29
- sub-31
- sub-32
- sub-34
- sub-35
- sub-36

## dataset_description.json
```
{
  "Name": "Forehead frequency-domain fNIRS during n-back working memory tasks in 68 adults (Huang et al. 2021)",
  "BIDSVersion": "1.10.0",
  "DatasetType": "derivative",
  "License": "CC-BY-4.0",
  "Authors": [
    "Huang, Zhe",
    "Wang, Liang",
    "Blaney, Giles",
    "Slaughter, Christopher",
    "McKeon, Devon",
    "Zhou, Ziyu",
    "Jacob, Robert",
    "Hughes, Michael C."
  ],
  "ReferencesAndLinks": [
    "https://doi.org/10.5281/zenodo.23635491",
    "https://zenodo.org/doi/10.5281/zenodo.23635490",
    "https://datasets-benchmarks-proceedings.neurips.cc/paper/2021/file/bd686fd640be98efaae0091fa301e613-Paper-round2.pdf",
    "https://tufts-hci-lab.github.io/code_and_datasets/fNIRS2MW.html"
  ],
  "GeneratedBy": [
    {
      "Name": "Depositor processing (as released)",
      "Description": "Preprocessed/epoched as released by the depositor: this copy converts the released derivative files, not a raw recording. Zenodo record: 'Unmodified mirror of the preprocessed data of the Tufts fNIRS Mental Workload Dataset'. Paper section 4.3 / App. C.5: dual-slope changes of HbO/HbR computed from frequency-domain intensity and phase (ISS Imagent, 690/830 nm, 110 MHz), each series band-pass filtered (3rd-order zero-phase Butterworth, 0.001-0.2 Hz); Fig. C.2: 'only the task periods (trials 1-40) were pre-processed'. Each file stacks the 16 n-back blocks of 426 samples without the rest periods between them; each block is written as its own run (the gaps are not in the release). The raw Imagent recordings are not in this mirror."
    },
    {
      "Name": "fnirs_bids converter (ieeg-discovery-agent, scripts/fnirs_bids)",
      "Version": "451bba8c48",
      "CodeURL": "https://github.com/bruAristimunha/ieeg-discovery-agent/tree/fnirs-bids/scripts/fnirs_bids",
      "Description": "Conversion of the public release to BIDS-NIRS for a private NEMAR copy"
    }
  ],
  "SourceDatasets": [
    {
      "DOI": "doi:10.5281/zenodo.23635491",
      "URL": "https://zenodo.org/doi/10.5281/zenodo.23635490"
    }
  ],
  "HowToAcknowledge": "Please cite the original data release (see SourceDatasets)."
}

```
## participants.tsv
```
participant_id
sub-01
sub-05
sub-07
sub-13
sub-14
sub-15
sub-20
sub-21
sub-22
sub-23
sub-24
sub-25
sub-27
sub-28
sub-29
sub-31
sub-32
sub-34
sub-35
sub-36
sub-37
sub-38
sub-40
sub-42
sub-43
sub-44
sub-45
sub-46
sub-47
sub-48
sub-49
sub-51
sub-52
sub-54
sub-55
sub-56
sub-57
sub-58
sub-60
sub-61
sub-62
sub-63
sub-64
sub-65
sub-68
sub-69
sub-70
sub-71
sub-72
sub-73
sub-74
sub-75
sub-76
sub-78
sub-79
sub-80
sub-81
sub-82
sub-83
sub-84
sub-85
sub-86
sub-91
sub-92
sub-93
sub-94
sub-95
sub-97

```
## participants.json
```
{
  "participant_id": {
    "Description": "BIDS subject label (source code kept when it is a plain code; otherwise replaced by p### to avoid identifying names)"
  }
}

```
## README
```
# [MIRROR] Tufts fNIRS Mental Workload Dataset (whole_data mirror)

Private NEMAR copy of a public fNIRS data release, converted to BIDS-NIRS (BIDS 1.10, SNIRF). It is not for publication by this deposit; please obtain and cite the original release.

## Dataset type: derivative

- Preprocessed/epoched as released by the depositor: this copy converts the released derivative files, not a raw recording. Zenodo record: 'Unmodified mirror of the preprocessed data of the Tufts fNIRS Mental Workload Dataset'. Paper section 4.3 / App. C.5: dual-slope changes of HbO/HbR computed from frequency-domain intensity and phase (ISS Imagent, 690/830 nm, 110 MHz), each series band-pass filtered (3rd-order zero-phase Butterworth, 0.001-0.2 Hz); Fig. C.2: 'only the task periods (trials 1-40) were pre-processed'. Each file stacks the 16 n-back blocks of 426 samples without the rest periods between them; each block is written as its own run (the gaps are not in the release). The raw Imagent recordings are not in this mirror.
- dataset_description.json therefore says DatasetType "derivative", with this statement in GeneratedBy.
- Each released epoch (trial segment) is its own run (sidecar RecordingType "epoched"); epochs are separate segments, they were not joined, and the time between them is not in the release.

## Source

- Repository: zenodo (zenodo:23635490)
- Dataset DOI: https://doi.org/10.5281/zenodo.23635491
- Also cited: https://tufts-hci-lab.github.io/code_and_datasets/fNIRS2MW.html
- URL: https://zenodo.org/doi/10.5281/zenodo.23635490
- Creators (repository metadata): Huang, Zhe; Wang, Liang; Blaney, Giles; Slaughter, Christopher; McKeon, Devon; Zhou, Ziyu; Jacob, Robert; Hughes, Michael C.
- Publication year: 2026
- Licence stated by the source: CC-BY-4.0

## Contents of this copy

- Recordings converted: 2176 of 2176 selected (table files in the release); subjects: 68; total duration: 49.518 h.
- fNIRS recording files found by the census, by format: {'table': 68}. Only the table files were converted.
- Other files in the release, not converted (file type: count, from the census inventory): {'': 1}. They stay available from the source repository.
- Nothing else is in the release (whole_data.zip holds only the 68 csv files). Demographics, task performance, NASA-TLX, the sliding-window data and the raw recordings are on the original host (tufts.app.box.com), not in this mirror.
- Tasks (BIDS task labels): nback.
- Device (census): ISS Imagent (frequency-domain).
- BIDS channel types in the converted files (channel count over all runs): {'NIRSCWHBO': 4352, 'NIRSCWHBR': 4352}. channels.tsv units are n/a unless the SNIRF file states a dataUnit or the Data provenance section below gives the unit.

## Participants

- participants.tsv lists the 68 converted subjects. No per-subject demographic table was found in the release, so only participant_id is given.

## Conversion

- Epoch-only release files (each epoch written as its own run) were written to SNIRF 1.1. Hemoglobin columns became processed channels (SNIRF dataType 99999 with dataTypeLabel HbO/HbR; BIDS types NIRSCWHBO/NIRSCWHBR); values are unchanged. Each forehead dual-slope probe is written as one pseudo source-detector pair: AB = S1_D1, CD = S2_D2. A dual-slope value combines 2 sources and 2 detectors (paper Fig. C.1: S1 D1 D2 S2 at 25/10/25 mm), so these indices are not single optodes and no positions are written. The release does not say which of AB/CD is the left or the right probe. The two optical data types (Hb from AC intensity, Hb from phase) are separate runs: acq-intensity and acq-phase of the same block hold the same time samples; no positions are stored (optodes n/a). Event codes from the marker (or Task) column became stim groups.
- Subject labels: plain source codes are kept; other source codes (names, initials, dates in folder names) are replaced by p###. The source-file -> BIDS mapping is kept by the depositor and not included.
- No signal was filtered, resampled, cropped or rescaled by this conversion (the released files are already processed by the depositor, see Dataset type). The conversion was checked by re-reading every output SNIRF and comparing samples, time vector and channel list with the source file (all equal), and by counting events independently in the source.
- 2176 of 2176 converted files open with mne.io.read_raw_snirf (MNE-Python).
- Original files are not included under sourcedata/ in this copy (they keep acquisition dates and source folder names that this copy removes); they remain available from the source repository.
- Notes from the readers: column set 'intensity' of the table in this run (one run per block and column set); column set 'phase' of the table in this run (one run per block and column set); event: one per run covering the whole block, trial_type = the label value; one task block per run: the table stacks the blocks back to back without a time column and a new block starts where the label column changes; time = sample index / 5.2 Hz from the first sample of the block (dataset website https://tufts-hci-lab.github.io/code_and_datasets/fNIRS2MW.html: 'All measurements are recorded at a regular sampling rate of 5.2 Hz'; paper section 4.3: 'for each subject we have a multivariate fNIRS time-series recorded at 5.2 Hz'); the samples between blocks are not in the release, so blocks are separate runs and never joined; probe wavelengths [690.0, 830.0] nm (hemoglobin-only source file) from stated by the associated paper (Huang et al., The Tufts fNIRS Mental Workload Dataset & Benchmark for Brain-Computer Interfaces that Generalize, NeurIPS 2021 Datasets and Benchmarks Track, sec); stimulus names mapped to one spelling per trigger code (dataset config trial_type_map).

## Data provenance

Acquisition facts that the recording files do not state, with where each value comes from. Confidence: stated (the release), paper (associated paper), device-spec (manufacturer specification of the named model), software-convention (documented export convention of the software that wrote the files), derived-from-data (a test on the data).

| Fact | Value | Source | Quote | Confidence |
|---|---|---|---|---|
| Wavelengths (nm) | 690.0, 830.0 | Huang et al., The Tufts fNIRS Mental Workload Dataset & Benchmark for Brain-Computer Interfaces that Generalize, NeurIPS 2021 Datasets and Benchmarks Track, ... | Raw FD-NIRS measurements contain temporal traces of alternating-current intensity (I; units: 1/mm2) and changes in phase (phi; units: rad) at two wavelengths (690 and 830 nm), using a 110 MHz modulation frequency. | paper |
| Hemoglobin unit | uM | dataset website named by the Zenodo record's source (https://tufts-hci-lab.github.io/code_and_datasets/fNIRS2MW.html); paper section 4.3 | The units of each measurement are (change in) micro-moles of (oxy-/deoxy-)hemoglobin per liter of tissue. -- paper: 'we can recover time traces of dynamic changes in oxyhemoglobin (dHbO; units: umol/L) and deoxyhemoglobin (dHb
```
## sample sub-01/nirs/sub-01_task-nback_acq-intensity_run-10_nirs.json
```
{
  "TaskName": "nback",
  "SamplingFrequency": 5.2,
  "NIRSChannelCount": 4,
  "NIRSSourceOptodeCount": 2,
  "NIRSDetectorOptodeCount": 2,
  "RecordingDuration": 81.9231,
  "RecordingType": "epoched",
  "FactsProvenance": {
    "wavelengths": {
      "Value": [
        690.0,
        830.0
      ],
      "Confidence": "paper",
      "Source": "Huang et al., The Tufts fNIRS Mental Workload Dataset & Benchmark for Brain-Computer Interfaces that Generalize, NeurIPS 2021 Datasets and Benchmarks Track, section 4.3 (https://datasets-benchmarks-proceedings.neurips.cc/paper/2021/file/bd686fd640be98efaae0091fa301e613-Paper-round2.pdf)",
      "Quote": "Raw FD-NIRS measurements contain temporal traces of alternating-current intensity (I; units: 1/mm2) and changes in phase (phi; units: rad) at two wavelengths (690 and 830 nm), using a 110 MHz modulation frequency."
    },
    "hb_unit": {
      "Value": "uM",
      "Confidence": "stated",
      "Source": "dataset website named by the Zenodo record's source (https://tufts-hci-lab.github.io/code_and_datasets/fNIRS2MW.html); paper section 4.3",
      "Quote": "The units of each measurement are (change in) micro-moles of (oxy-/deoxy-)hemoglobin per liter of tissue. -- paper: 'we can recover time traces of dynamic changes in oxyhemoglobin (dHbO; units: umol/L) and deoxyhemoglobin (dHbR; units: umol/L)'",
      "Note": "magnitude check (derived-from-data, sub_14 and sub_21): HbO columns within -2.9 ... 3.2, HbR within -1.2 ... 1.04, i.e. mic
```
## sample sub-01/nirs/sub-01_task-nback_acq-intensity_run-10_channels.tsv
```
name	type	source	detector	wavelength_nominal	units	status
S1_D1 hbo	NIRSCWHBO	S1	D1	n/a	uM	good
S1_D1 hbr	NIRSCWHBR	S1	D1	n/a	uM	good
S2_D2 hbo	NIRSCWHBO	S2	D2	n/a	uM	good
S2_D2 hbr	NIRSCWHBR	S2	D2	n/a	uM	good

```
## sample sub-01/nirs/sub-01_task-nback_acq-intensity_run-10_events.tsv
```
onset	duration	trial_type	value
0.0	81.9231	3-back	1.0

```
## sample sub-01/nirs/sub-01_optodes.tsv
```
name	type	x	y	z	template_x	template_y	template_z
S1	source	n/a	n/a	n/a	n/a	n/a	n/a
S2	source	n/a	n/a	n/a	n/a	n/a	n/a
D1	detector	n/a	n/a	n/a	n/a	n/a	n/a
D2	detector	n/a	n/a	n/a	n/a	n/a	n/a

```
## sample sub-01/nirs/sub-01_coordsystem.json
```
{
  "NIRSCoordinateSystem": "Other",
  "NIRSCoordinateUnits": "n/a",
  "NIRSCoordinateSystemDescription": "The source file stores no optode positions; optodes.tsv coordinates are n/a."
}

```
