[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm001337-blue)](https://doi.org/10.82901/nemar.nm001337)

# Theta and alpha power across fast and slow timescales in cognitive control

## What this dataset is

BIDS (raw) EEG dataset: Theta and alpha power across fast and slow timescales in cognitive control. This deposit contains 30 participant(s); 30 EEG recording(s); task(s): stimulusactionlearning. Source record: https://zenodo.org/records/4659714.
This dataset contains the raw EEG data collected in a study investigating the neural signatures of extensive training. Specifically, 30 subjects performed a simple stimulus-action association task in which they learned to respond with one out of two key presses to a stimulus presented on screen. In each block, four different stimuli were presented, meaning that half of the stimuli was associated with a right response (press 'j') and the other half was associated with a left response (press 'f'). To investigate distinct timescale, stimuli repeated both within experimental blocks (each stimulus 8 times), and one set of stimuli repeated across experimental blocks (8/16 blocks contained the same four stimuli). This dataset contains the raw EEG data collected using a BioSemi 64 channel setup. Also, six external electrodes were used to measure eye activity (left and right mastoid; lateral canthi of both eyes; above and below left eye). The electrodes were placed using the 10-20 system, and this system contained a posterior CMS-DLR electrode combination. The SUBID.npy files contain the behavioral data of the experiment phase (512 trials; i.e. exercise phase data is not included). The SUBI

This BIDS dataset contains 30 recordings (30 BDF) from 30 subject labels, 33.1 h of data in total (measured from the file headers).


## Citation and contact

Huycke, Pieter, Verbeke, Pieter, Boehler, Carsten Nico, Verguts, Tom. "Theta and alpha power across fast and slow timescales in cognitive control". https://zenodo.org/records/4659714. This deposit packages that release into BIDS format.

## Source
Upstream record: Theta and alpha power across fast and slow timescales in cognitive control, https://doi.org/10.5281/zenodo.4659714 (version 1.0.0, CC-BY-4.0), retrieved 2026-12-06.
Associated publication: https://doi.org/10.1111/ejn.15320

## What was converted
- Every EEG/physiological recording in BDF format found in the upstream record, one BIDS recording per upstream file. Subject, session, task, run and acquisition labels come from a mapping of the upstream recording files written by reading the upstream record, its documentation files and its publication (the basis of each file's labels is quoted in the mapping, which is not part of this deposit).
- EDF/BDF files are copied unmodified (no filtering, resampling or channel removal); only the header date, patient and recording fields were anonymised.
- The file names of this upstream record do not carry subject or task labels. Subject, session, task, run and acquisition labels were assigned file by file by reading the upstream record, its documentation files and its publication; 30 subject labels result.

## What was left out
Files of the upstream record that are not recordings are not part of this deposit: 31 .npy file(s); 1 .csv file(s). See the upstream record above for those files. No per-subject demographics were added: `participants.tsv` lists the subject labels only.

## Conversion

Packaged as BIDS EEG (`DatasetType`: `raw`) with BIDS sidecars with original recordings packaged into BIDS. Sidecar sampling frequency: 1024.0 Hz.

## Licence and ethics status (2026-12-06)

- Licence recorded for this deposit: CC-BY-4.0 (matching the open licence stated by the source record).
- Ethics approvals recorded in dataset_description.json: The experimental procedure was approved by the Ghent University Ethical committee (Faculty of Psychology and Educational Sciences).

## At a glance

- 30 participant(s); 30 EEG recording(s); task(s): stimulusactionlearning; device (sidecar): Biosemi; sampling 1024.0 Hz (raw recordings packaged into BIDS; details in Conversion above).
