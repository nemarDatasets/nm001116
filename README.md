[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm001116-blue)](https://doi.org/10.82901/nemar.nm001116)

# Musicianship EEG Dataset (BIDS version)

## What this dataset is

Single-channel (Cz) frequency-following response (FFR) EEG from 296 adults at six university sites, recorded while each participant listened passively to the speech syllable /da/ in multi-talker babble. The study compared musicians with non-musicians and found no association between musical training and early auditory neural sound encoding: Whiteford, K.L., Baltzell, L.S., Chiu, M. et al., "Large-scale multi-site study shows no association between musical training and early auditory neural sound encoding", Nature Communications 16, 7152 (2025), https://doi.org/10.1038/s41467-025-62155-5.

This is a copy of the upstream BIDS dataset, not an original conversion by NEMAR, and it is a derivative dataset: the signals are the study authors' exports of one ear-referenced channel (the University of Rochester signal was also resampled by the authors), not the amplifiers' original files. The upstream details are:

- Upstream title: Musicianship EEG Dataset (BIDS version)
- Upstream record: Zenodo, version 1.0, published 2026-09-25, DOI 10.5281/zenodo.22967622, https://zenodo.org/records/22967622 (the same DOI and version are in `SourceDatasets` of dataset_description.json).
- Upstream description of the record: "This is the BIDS-formatted version of the Musicianship EEG Dataset (collected in 296 participants across 6 sites). Version 1 includes single-channel (Cz) frequency-following responses to a /da/ syllable (6000 trials per participant, two stimulus polarities), with participant, phenotype and per-recording metadata. The dataset was converted from the authors' processed .mat exports (Whiteford et al., 2025; doi:10.7910/DVN/SKOWNK) with permission of the original author. As with the original dataset, this dataset is licensed under CC BY-NC 4.0."
- The Zenodo record lists Kevin Sitek (Northwestern University) as data curator. The original data are on Harvard Dataverse, doi:10.7910/DVN/SKOWNK (CC BY-NC 4.0).

## What is in the tree

- 296 participants (`sub-*`, one folder each) and 296 EEG recordings, one EDF file per participant (`task-da`, `run-01`, no `ses-` entity). Their durations, read from the EDF headers, add up to 461,760 s, which is 128.27 hours; each recording is counted once.
- `participants.tsv` / `participants.json`: site, group (Mus = musician, NMus = non-musician, Var = varying amounts of formal training), age and gender, identical to the upstream file. The counts are 74 Mus, 88 NMus and 134 Var; 177 female, 115 male and 4 who did not identify as male or female; ages 18 to 69.
- `sub-*/sub-*_scans.tsv`: per-recording notes copied from the sites' EEG logs (upstream file names of the original recordings and free-text notes; `n/a` where the site kept no log; the Purdue site kept none), plus, in 8 University of Western Ontario recordings (sub-uwo018, sub-uwo019, sub-uwo032, sub-uwo033, sub-uwo037, sub-uwo040, sub-uwo042, sub-uwo068), a note that starts with `[conversion]`, written by the upstream curator and not by the site, which records trigger entries removed from the authors' export (see "Events").
- `sub-*/eeg/`: `*_eeg.edf`, `*_eeg.json`, `*_channels.tsv`, `*_events.tsv`, `*_events.json`.
- `phenotype/musicalability.tsv`: melody-discrimination score (`dp`) and years of formal musical training for the 296 participants, copied from the authors' analysis table; `dp` is `n/a` for two participants and the years of training for two.
- `derivatives/whiteford2025-ffr-metrics/`: pre-computed FFR metrics for the 296 participants, copied by the upstream curator from the authors' analysis tables (the code that produced them is not part of the dataset).
- `derivatives/neuralreport/`: an automated metadata and timeline quality summary produced by the NeuralReport tool (version 0.1.0) for this deposit; it reports 296 of 296 recordings loaded, no corrupt, all-NaN or flat-line recording, and makes no statement about the science.

## Participants and how the counts relate to the paper

The paper reports that 296 participants (115 male, 177 female, 4 who did not identify as male or female), including 74 musicians and 88 non-musicians, completed the syllable-in-noise (/da/) study and that 295 completed the linguistic-pitch study. All 296 /da/ participants are in this tree and none was left out, so the participant count here equals the paper's and the upstream record's. The paper says each site aimed to recruit 60 participants; the recruited numbers in `participants.tsv` are BU 38, CMU 33, PU 26, UMN 89, UR 63 and UWO 47 (sum 296). Those per-site numbers are upstream's and were not compared with the paper's Supplementary Table 4, which was not read.

A participant who was re-run after a failed session appears once; the site-log notes in `scans.tsv` name the source files and say where a re-run happened.

## Labels

- `task-da`: passive listening to the speech syllable /da/ (170 ms, fundamental frequency 100 Hz, 80 dB SPL) presented in multi-talker babble 10 dB below the syllable level through insert earphones, while the participant watched a silent video. 6000 presentations in two blocks of 3000, inter-stimulus interval about 83 ms (paper, Methods, "EEG: syllable in noise"). `da` is the upstream label.
- `run-01`: the participant's only recording of this task. It contains both blocks of 3000 presentations: in 295 of the 296 events files there is exactly one gap longer than 1 s between consecutive stimulus onsets (the break between the blocks) and in one CMU recording (sub-cmu027) there are two.
- Site prefix in the participant label: `bu` Boston University, `cmu` Carnegie Mellon University, `pu` Purdue University, `umn` University of Minnesota, `ur` University of Rochester, `uwo` Western University (University of Western Ontario). Labels are upstream's and are not consecutive.

## Recording and equipment (paper, Table 3)

| Site | EEG system | Channels recorded (paper) | Earphones | Stimulus delivery | Stimulus Fs | Recordings | Hours |
|---|---|---|---|---|---|---|---|
| BU | BioSemi ActiveTwo | 32 | Etymotic ER3C | RME Fireface UCX | 44.1 kHz | 38 | 16.07 |
| CMU | BioSemi ActiveTwo | 32 | Etymotic ER2 | RME Fireface UCX | 44.1 kHz | 33 | 14.31 |
| PU | BioSemi ActiveTwo | 32 | Etymotic ER2 | TDT S3 (RZ6) | 24.414 kHz | 26 | 11.11 |
| UMN | BioSemi ActiveTwo | 32 | Etymotic ER1 | TDT S3 (RP2) | 24.414 kHz | 89 | 38.95 |
| UR | Brain Products ActiChamp with EP-Preamps (the paper writes "BrainVision ActiChamp") | 2 | Etymotic ER2 | RME Babyface Pro | 48 kHz | 63 | 27.30 |
| UWO | BioSemi ActiveTwo | 16 | Etymotic ER2 | RME Fireface 400 | 48 kHz | 47 | 20.52 |

Each EDF holds one EEG channel, Cz, stored in microvolts at 16384 Hz (named `A32` at BU, CMU, PU and UMN, which are BioSemi systems, and `Cz` at UR and UWO). The other recorded channels are not part of this dataset. Recording durations range from 1433 s to 1814 s. Line frequency is 60 Hz. Reference: the ear electrodes, averaged (linked ears), in 228 recordings (all BU, PU, UMN and UWO recordings and 28 CMU recordings; in sub-umn098 the ear electrodes are EXG7 and EXG2). In five CMU recordings (sub-cmu018, sub-cmu019, sub-cmu020, sub-cmu021, sub-cmu023) linked mastoids were used instead of earlobes, which the upstream record and `eeg.json` state. The 63 UR recordings are described below.

The University of Rochester recorded two channels (Cz referenced to the left and to the right auricular electrode) at 25 kHz with a forehead ground (paper, Table 3). The upstream deposit holds one Cz channel at 16384 Hz for UR as for the other sites; the paper states that the UR recordings were down-sampled so that all sites have the same sampling rate. How the two auricular channels were combined is not documented upstream, so the UR reference is described in `eeg.json` as the left and right auricular electrodes without further detail.

## Preprocessing: what upstream did and what was done here

- The signals are the authors' "rawRefCz" exports (file names such as `da_s1_bu_rawRefCz.mat`, quoted in `*_events.json`): the Cz channel referenced to the ears. The upstream record calls them "processed .mat exports". The Dataverse also holds separately named "Preprocessed" exports, which are not used here.
- The paper's analysis bandpass (70 to 2000 Hz, zero-phase), epoching (-40 to 213 ms) and artefact rejection (trials above 35 microvolts) belong to its analysis and were not applied to these files. As a check, Welch spectra of one recording from each site (sub-bu010, sub-cmu011, sub-pu015, sub-umn041, sub-ur030, sub-uwo040) contain power below 5 Hz (13 to 30 squared microvolts per Hz) and between 2 and 8 kHz, which a 70 to 2000 Hz band-pass would have removed. The upstream record does not state the amplifier filter settings, so `HardwareFilters` and `SoftwareFilters` are `n/a`.
- The EDF headers contain a "prefilter" field with `HP:0.0Hz LP:8192.0Hz` (zero and half the sampling rate). These values are not filter settings known from the record or the paper; `low_cutoff` and `high_cutoff` in `channels.tsv` are therefore `n/a` (earlier versions of this dataset carried 0.0 and 8192.0).
- Event lists: the trigger entries were taken from the authors' export, and upstream's converter removed 11 of them in 8 UWO recordings (details under "Events"); no entries were added or removed in this deposit.
- Because only one re-referenced channel is kept and the UR signal was resampled by the authors, the recordings are not the amplifiers' original files, so `DatasetType` is `derivative` (the upstream dataset says `raw`) and `GeneratedBy` describes this. No filtering, epoching or averaging is documented or evident in the deposited signals.
- Header anonymisation: the EDF headers carry the placeholders supplied upstream (patient and recording fields `X X X X` / `Startdate X X X X`, start date 01.01.85 00.00.00); `acq_time` is `n/a` in `scans.tsv`. The EDF files were not modified for this deposit, so these placeholders are still what the headers say.

## Events

Each `*_events.tsv` lists the trigger entries of the authors' export, minus 11 entries that the upstream converter removed from 8 UWO recordings (see below): `onset` (seconds from the start of the recording, including the site's fixed trigger-to-sound delay stated in `events.json`), `duration` (0), `trial_type`, `value` (the trigger code as recorded), `sample` (trigger position in samples without the delay) and `stim_polarity` (a polarity label equivalent to `trial_type` for stimulus events: `polarity-1` for `da_pol-1`, `polarity-2` for `da_pol-2`; `n/a` for `marker`). The `onset` column adds the site's delay as a whole number of samples (for example 16 samples, 0.977 ms, at BU for a stated delay of 1 ms), as `events.json` says. In total there are 1,776,660 rows: 1,776,038 stimulus events and 622 `marker` events, which occur in 181 recordings.

- `da_pol-1` and `da_pol-2` are the lower and the higher of the two stimulus trigger codes of a recording. Whether they are rarefaction or condensation is not confirmed upstream. Codes differ by site: 32514 and 32516 (BU), 65282 and 65284 (CMU), 65281 and 65282 (PU), 65409 and 65410 (83 UMN recordings) or 1 and 2 (6 UMN recordings), 1 and 2 (UR), 1 and 2 (UWO).
- 291 recordings contain exactly 3000 events of each stimulus code (in 8 of them, the UWO recordings named below, this is the count after upstream's removals). Five contain other counts, as recorded: sub-cmu003 (2998 and 2999), sub-cmu008 (2995 and 2997), sub-cmu027 (3026 and 3027), sub-umn071 (3000 and 2998) and sub-uwo002 (2998 and 3000). The site logs in `scans.tsv` explain some of them.
- The paper describes the polarities as alternating; in the recorded codes 50.3 percent of consecutive stimulus pairs carry the same code, so no alternation is claimed here.
- Upstream removed 11 trigger entries from the authors' export before writing `events.tsv`, in 8 UWO recordings, and documents this in the record's description and in the `[conversion]` notes of those recordings' `scans.tsv`. In sub-uwo018 (3 entries), sub-uwo019, sub-uwo032, sub-uwo033, sub-uwo037, sub-uwo040 and sub-uwo042 (1 entry each) the removed entries were duplicates located 2 samples after a real trigger. In sub-uwo068 the converter removed two isolated entries that were not stimuli (one before the first stimulus and one between the two blocks), by manual override, on the basis of an FFR polarity-difference check that the lab did not confirm. These removals are not recoverable from the files here: `events.tsv` of those 8 recordings lists the export's triggers minus those entries (3000 events of each code), and the removed entries are neither `marker` rows nor present anywhere in this dataset.
- `marker` rows are the trigger codes in the recording other than the two stimulus codes, except for the two sub-uwo068 entries just described, which were removed and are absent. Their meaning is not documented upstream and `events.json` says so; the one exception is code 3 in sub-umn071, which the site log calls an aberrant trigger.
- No HED tags are given.

## What was left out

- The second EEG task of the study, linguistic pitch (the Mandarin word /mi3/), is not in version 1 of the upstream record; the record says it will be added in its Version 2.
- The upstream Zenodo files are archives (`musicianship-eeg-bids_*.zip`); their contents are deposited unpacked, the archives themselves are not. The Dataverse's session logs (workbooks), analysis tables and its within-subject pilot recordings are not part of the upstream BIDS dataset and are not here, except for the per-recording log notes in `scans.tsv`, the metrics table and the musical-ability table named above.
- The recorded channels other than Cz (see the table) and the original BDF/BrainVision files are not available in this dataset.
- `code/events_code_table.json`, added in version 1.0.1, was removed because it listed code meanings that the upstream record does not give.

## Changes made to the upstream BIDS files for this deposit

The 296 EDF files and the 296 `events.tsv` files are byte-identical to those in the upstream Zenodo archives (CRC-32 compared for every file); `participants.tsv`, `participants.json` and `scans.json` are identical to the upstream files; the 296 `scans.tsv` files differ only in that a UTF-8 byte-order mark was removed from 148 of them. Changed in this deposit: `channels.tsv` (units are `uV` for all 296 recordings, as in the EDF headers; the upstream files say `V` for 149 recordings and `µV` for 147; cutoffs `n/a`; one description for the channel; the UR reference column no longer says presumed), `*_eeg.json` (`TaskDescription` from the paper, `HardwareFilters` added as `n/a`, the UR `EEGReference` text, `SubjectArtefactDescription` `n/a` instead of the text `None` for Purdue), `*_events.json` (rewritten from the recorded codes; only documented meanings; the delay in the `onset` description is given as a whole number of samples), `derivatives/whiteford2025-ffr-metrics/dataset_description.json` (the source of the values is now named as the authors' analysis tables on Harvard Dataverse, not as a path in this tree), `dataset_description.json`, this README, `sourcedata/README` and `CHANGES`.

## Ethics

The following sentence is quoted from the paper's Methods (Whiteford et al. 2025, https://doi.org/10.1038/s41467-025-62155-5) and is the value of `EthicsApprovals`: "All participants provided written informed consent and were given monetary compensation or course credit for their in-person participation. All study protocols were approved by the Institutional Review Board at the corresponding university site prior to any data collection: Boston University (4942E), Carnegie Mellon University (STUDY2018_00000367), Purdue University (1609018209), University of Minnesota (0605S85872 and 1306S37081), University of Rochester (STUDY00004020), and by the Nonmedical Research Ethics Board of the University of Western Ontario (NMREB 112604)."

## Licence

CC-BY-NC-4.0 (https://creativecommons.org/licenses/by-nc/4.0/), as stated by the Zenodo record 22967622 and by the original Dataverse record. Reuse is allowed with attribution and not for commercial purposes.

## How to cite

Cite the paper above, the original dataset (Whiteford et al., Musicianship EEG dataset, Harvard Dataverse, https://doi.org/10.7910/DVN/SKOWNK) and this BIDS version (Whiteford et al., Musicianship EEG Dataset (BIDS version), Zenodo, version 1.0, https://doi.org/10.5281/zenodo.22967622). Conversion tools named by the upstream record: MNE-BIDS (Appelhoff et al., 2019, doi:10.21105/joss.01896) and the EEG-BIDS specification (Pernet et al., 2019, doi:10.1038/s41597-019-0104-8).
